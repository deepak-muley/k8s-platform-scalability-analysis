# Networking a 2,000-node Kubernetes cluster

**Audience:** platform and network engineers sizing one cluster of about 2,000 nodes.  
**Scope:** how to think about the stack (addresses, datapath, edge, DNS), then a concrete on-prem Clos. Cloud VPC differences are called out where the IP math changes. Not a CNI product bake-off and not a multi-cluster fleet design.  
**Snapshot:** November 2026. Kubernetes scale numbers below are from the upstream large-cluster page (v1.37) and the SIG-Scalability thresholds. Re-check both before you buy switches or reserve a VPC.

This is a **reference design**, with every CIDR and port count derived from the assumptions in the next section. Copy the shape. Do not copy the prefixes until enterprise IPAM says they are free.

---

## TLDR

- **2,000 nodes is inside the upstream envelope** (tested to 5,000 nodes / 150,000 pods / 110 pods per node). The network fails first if you put those nodes in one VLAN or hand the cluster a pod CIDR that is too small.
- **Build a routed leaf-spine Clos.** 50 racks, two leaf switches per rack, four spines. Servers dual-home with BGP. They do not share a broadcast domain.
- **A default pod `/16` with a `/24` per node only covers 256 nodes.** This design uses `10.80.0.0/12`, which covers 4,096 nodes at `/24`.
- **Replace iptables kube-proxy** with an eBPF datapath (Cilium or Calico) or with kube-proxy `nftables` mode. IPVS is deprecated (off by default in v1.40, removed in v1.43). Run NodeLocal DNSCache. Do not advertise a Service that selects all 2,000 nodes: the published endpoint threshold is far below that.
- **Keep the cluster in one building.** Two sites means two clusters. OOB/BMC is a separate network with its own switches.

---

## How to think about it

Work top down. Each answer constrains the next one. Teams that start at “which CNI” end up renumbering, because the CNI cannot invent addresses the fabric or the VPC does not have.

```mermaid
flowchart TD
  site["1. One building or one cloud region"]
  route["2. Does the network route pod IPs?"]
  density["3. Max pods per node"]
  mask["4. Per-node block size"]
  cidr["5. Pod CIDR sized for nodes plus churn"]
  svc["6. Service CIDR sized for Service objects"]
  data["7. Datapath: eBPF or nftables"]
  edge["8. Small ingress tier, sharded egress"]
  tune["9. DNS cache, conntrack, one MTU"]
  site --> route --> density --> mask --> cidr --> svc --> data --> edge --> tune
```

Four things break at this size, and they break independently:

| Failure | What runs out | Designed in |
| --- | --- | --- |
| Address exhaustion | Node **blocks**, not “total pod IPs” | [IP plan](#ip-plan) |
| Datapath CPU | iptables rules, overlay encapsulation, conntrack entries | [How packets move](#how-packets-move) |
| Edge concentration | One NAT gateway, or a VIP sprayed at all 2,000 nodes | [North-south](#north-south) |
| Watch load | Endpoint objects, DNS, cluster-wide NetworkPolicy | [DNS, conntrack, and watch load](#dns-conntrack-and-watch-load) |

The upstream envelope (v1.37) is **5,000 nodes, 110 pods/node, 150,000 pods, 300,000 containers**, and every limit applies together. 2,000 nodes is inside the node limit. 2,000 × 110 = 220,000 pods is **not** inside the pod limit. The network can be built for 110 pods on every node; the control plane is only tested up to 150,000 pods in the whole cluster (~75 pods/node if every node is full).

Pod, Service, and Node ranges must not overlap. Kubernetes will route or DNAT all three, and an overlap is a black hole that looks like a random timeout. External load-balancer and egress ranges are real addresses too: keep them out of the Service CIDR.

---

## Assumptions

| Choice | Value | Why it is in the design |
| --- | --- | --- |
| Nodes | 2,000 kubelets, including 5 dedicated control-plane nodes | “2,000-node cluster” means 2,000 machines running kubelet |
| etcd | Stacked on those 5 control-plane nodes | Odd quorum. External etcd is reasonable; it adds 5 machines and does not change the fabric |
| Rack density | 40 × 1U servers | 2,000 / 40 = 50 racks. Power or GPU nodes often cut this to ~20 and double the leaf count |
| NIC | 2 × 25 GbE data, plus 1 GbE BMC | General compute. A storage or GPU cluster wants a second fabric, not a bigger pod CIDR |
| Leaf SKU | 48 × 25 GbE + 8 × 100 GbE | Common fixed leaf. 40 server ports used, 8 left dark for growth or a repair |
| Redundancy | Two leaves per rack, server BGP to both | No MLAG, no L2 between racks |
| Spines | 4 × 128-port 100 GbE | One 100G link from every leaf to every spine |
| Oversubscription | 2.5:1 (1,000 Gbps down, 400 Gbps up) | Healthy for microservices. Line-rate east-west or storage-on-this-fabric wants 8 spines (1.25:1) |
| CNI | BGP native routing (Cilium or Calico) | The fabric routes pod prefixes. An overlay is a fallback, not the reference |
| Site | One building | etcd and the API do not span a WAN |

If power limits you to 20 servers per rack, the same design becomes 100 racks and 200 leaves. Spine **port count** is what breaks then, not bandwidth. See [Spine radix](#spine-radix-is-the-real-limit).

---

## Three networks, not one LAN

A node has three kinds of address, and only one of them should exist as a route on the spine switches.

```mermaid
flowchart LR
  subgraph fabric [Routed Clos — real packets]
    nodeIP[Node loopback /32]
    podIP[Pod CIDR /24 per node]
    vip[API and ingress VIPs]
  end
  subgraph virtual [Exists only on the node]
    svc[ClusterIP — not routed]
  end
  subgraph oob [Separate switches and VRF]
    bmc[BMC / IPMI]
  end
  nodeIP --- podIP
  nodeIP --- vip
  nodeIP -.- svc
```

| Plane | On the wire? | Who allocates it | 2,000-node consequence |
| --- | --- | --- | --- |
| Node loopback | Yes | Your IPAM (NetBox or equivalent), pushed by the installer | 2,000 routes, summarized per rack |
| Pod CIDR | Yes, as one prefix per node | `kube-controller-manager` carves the cluster CIDR | The cluster CIDR must contain ≥ 2,000 node blocks |
| Service ClusterIP | No | `kube-apiserver` | Size it for Service **objects**, not for nodes. Do not route it |
| External VIP | Yes | A small pool you BGP-advertise | API, ingress, egress. Tens of addresses, not thousands |
| BMC | Yes, on another network | OOB DHCP reservations | Must stay reachable when the Clos is broken |

ClusterIP traffic is DNATed on the node that sent it. The spine never sees `10.65.0.0/16` from this design. If a firewall or a campus router ever learns the Service CIDR, something is misconfigured.

---

## Physical fabric

### One rack

```mermaid
flowchart TB
  spines[Four spines — 100 GbE fiber]
  leafA[Leaf A]
  leafB[Leaf B]
  oob[OOB switch — 1 GbE]
  srv[40 servers]

  spines --- leafA
  spines --- leafB
  srv ---|25 GbE BGP| leafA
  srv ---|25 GbE BGP| leafB
  srv ---|BMC| oob
```

Each server runs two BGP sessions, one to each leaf, and ECMP-routes its default via both. A leaf reboot drops one path. It does not drop the rack.

The OOB switch uplinks to an OOB aggregation pair, not to these leaves. Management of the leaves and spines is on that OOB network too, so you can still log into a switch when the underlay routing is wrong.

### The building

```mermaid
flowchart TB
  campus[Campus routers and firewall]
  border[Border leaf pair]
  spines[4 spines — 128 x 100 GbE]
  leaves[100 leaves — 2 per rack x 50 racks]
  servers[2000 servers]

  campus --- border --- spines --- leaves --- servers
```

| Tier | How many | Port math |
| --- | --- | --- |
| Server | 2,000 | 2 × 25 GbE into the two leaves in its rack |
| Leaf | 100 | 40 × 25 GbE down, 4 × 100 GbE up (one per spine). 8 server ports and 4 uplink ports stay unused |
| Spine | 4 | 100 leaf ports + 4 border ports = 104 of 128 |
| Border | 2 | Face the firewall and all four spines. Default route into the cluster, cluster summaries out |
| OOB | 50 access + 1 aggregation pair | 1 GbE to BMCs and switch management ports |

**Cables in this design**

| Link | Count | Medium |
| --- | --- | --- |
| Server to leaf | 4,000 | 25G DAC or AOC, stays in the rack |
| Leaf to spine | 400 | 100G single-mode, structured fiber |
| Border to spine | 16 | 100G (2 borders × 4 spines × 2) |
| BMC | 2,000 | 1G copper |
| OOB uplink | 100 | 2 × 10G per rack switch |

That fiber plant is its own project. Label both ends with rack, switch, and port before the first server arrives. At 400 cross-rack links you will not “trace it later.”

### Oversubscription

Per leaf, server-facing capacity is 40 × 25 Gbps = **1,000 Gbps**. Four 100G uplinks are **400 Gbps**. Ratio **2.5:1**.

That ratio is a ceiling, not a forecast. If each server averages 2 Gbps and 70% of that leaves the rack:

`40 servers × 2 Gbps × 0.70 = 56 Gbps`

against 400 Gbps of uplink. Ordinary microservice traffic does not fill this fabric. What does fill it:

- Ceph, Portworx, or any storage replication on the same NICs
- Most servers driving 25G at once (backup, shuffle, model load)
- An overlay plus jumbo-frame mismatch, which shows up as drops rather than as “high utilization”

Lighting the spare 4 × 100G on every leaf means **eight** spines and 1.25:1. Same leaf SKU. Do that when storage shares this Clos. Do not do it by default “for Kubernetes.”

### Spine radix is the real limit

Bandwidth scales by adding spines. **Port count does not.** Each leaf needs one port on every spine. With 100 leaves, every spine needs at least 100 downstream ports, however fast those ports are.

```mermaid
flowchart LR
  subgraph ok [This design]
    s128[128-port spine]
    s128 --- used[104 ports used]
    s128 --- spare[24 ports left]
  end
  subgraph bad [64-port spine]
    s64[64-port spine]
    s64 --- overflow[100 leaves do not fit]
  end
```

The 24 spare ports per spine are **12 more racks (480 nodes)** before this pod is full, around **2,480 servers**. Past that, add a second pod with its own spines, or buy a larger spine. Do not “temporarily” mesh the leaves.

A 100 GbE-to-the-server refresh does not fix radix. It usually puts fewer servers on each leaf, which means **more** leaves and a worse port problem. Plan the spine SKU from leaf count, then check bandwidth.

### Where the five control-plane nodes sit

Spread them across five racks in different rows, for example racks 1, 13, 25, 37, and 49. Losing one rack loses one etcd member, and a 5-member cluster still has quorum.

Do not stretch those five nodes across two data centers. etcd wants sub-millisecond, loss-free links and a shared failure domain you understand. Two buildings are two clusters.

---

## IP plan

### The mistake that stops the install

`kube-controller-manager` slices the cluster CIDR into equal node blocks of `--node-cidr-mask-size-ipv4` (default **/24**) and gives one block to each node. It does not pack pods tightly.

| Pod CIDR | Block | Node slots | Enough for 2,000? |
| --- | --- | --- | --- |
| `/16` (Flannel’s common example, 65,536 addresses) | `/24` | 256 | No — about 13% of the cluster |
| `/14` | `/24` | 1,024 | No |
| `/13` | `/24` | 2,048 | Barely — 48 spare node slots |
| **`/12` (this design)** | **`/24`** | **4,096** | **Yes — about half the slots used** |
| `/12` | `/25` (128 addresses, still fits 110 pods) | 8,192 | Yes, if you change the mask on day one |

You cannot widen the pod CIDR later without rebuilding the cluster. kubeadm will not change `podSubnet` or the Service range during an upgrade. Pick the `/12` before the first `kubeadm init`.

kubeadm also rejects a node mask more than **16 bits** longer than the pod prefix. `/12` to `/24` is 12 bits. That passes. `/12` to `/26` is 14 bits and also passes. A `/8` with a `/25` does not.

At 110 pods per node a `/24` wastes roughly half its addresses (256 − a few reserved − 110). That waste is cheaper than a mask you cannot change. Keep `/24` unless IPAM is genuinely short.

### Raw pod count is the wrong denominator

2,000 × 110 = 220,000 addresses. A `/14` holds 262,144, so a raw count says `/14` is enough. The allocator does not work that way. It hands each node one fixed block and will not use the spare addresses in that block for a different node.

```text
node slots = 2 ^ (per-node mask − cluster prefix)
```

| Max pods you configure | Smallest honest block | Slots in a `/14` | Slots in a `/13` | Slots in a `/12` |
| --- | --- | --- | --- | --- |
| 64 | `/26` (64) | 4,096 | 8,192 | 16,384 |
| 110 | `/25` (128) | 2,048 | 4,096 | 8,192 |
| 110, and GKE’s default | `/24` (256) | 1,024 | 2,048 | 4,096 |

GKE does not size the block to max pods. It takes the smallest power-of-two block that holds **2 × max pods**, so 110 becomes 220, which rounds to 256, which is a `/24`. A `/14` secondary range then holds **1,024 nodes**. The prefix that looked big enough for 220,000 pods holds half the cluster. GKE publishes the same table: 110 → `/24`, 64 → `/25`, 32 → `/26`.

256 pods per node shows up in IP worksheets and is outside the upstream 110 line. A `/24` is already full at 256 addresses, and the 2× habit would push the block to a `/23` (512), which cuts the node slots in half again. Stay at 110 unless you have decided to leave the tested envelope.

**Churn spends the spare slots.** A replaced node keeps its block until the old Node object is deleted. A `/13` of `/24`s has 48 slots left at 2,000 nodes. Roll more than 48 nodes before the old objects disappear and the next node has no CIDR. The `/12` (4,096 slots) is that headroom, plus a few hundred nodes of growth.

Calico IPAM (default block `/26`) and Cilium multi-pool can hand a node a second block when the first fills, so they waste less than NodeIPAM’s eager `/24`. They also fragment, and the route count stops being “one prefix per node.” This design keeps one `/24` per node so the spine advertisement stays stable. Use the tighter allocator only when the enterprise `/12` is a real fight, and test node-replacement before you depend on it.

**The Service CIDR is a different budget.** It counts Service objects, not nodes. SIG-Scalability’s threshold is 10,000 Services at the 5,000-node envelope. A `/20` is 4,096 and is short of that. A `/18` is 16,384 and covers it. This design uses `10.65.0.0/16` (65,536) because the reserved `/11` has the room, and headless Services plus dual-stack spend ClusterIPs faster than a first estimate. Those addresses are never configured on a NIC. They still must not overlap node loopbacks, the pod `/12`, or the VIP range.

### One cluster reservation

Reserve **`10.64.0.0/11`** (`10.64.0.0`–`10.95.255.255`) for this cluster, then only use the rows below. Everything else inside the `/11` stays empty so a second prefix can be added without a renumber.

| CIDR | What it is | Used by the reference design |
| --- | --- | --- |
| `10.64.0.0/20` | Node loopbacks, one `/32` each, summarized as a `/26` per rack | 2,000 of 4,096 |
| `10.64.16.0/24` | Switch loopbacks | ~106 of 256 (100 leaves, 4 spines, 2 borders) |
| `10.64.24.0/21` | Leaf–spine `/31` point-to-point links | 400 of 1,024. Still fits the 8-spine variant (800 links) |
| `10.64.32.0/19` | Numbered host-to-leaf `/31`s, only if you cannot run BGP unnumbered | 4,000 of 4,096. Prefer unnumbered and leave this dark |
| `10.64.64.0/22` | Anycast VIPs: API, ingress, egress | Tens of addresses |
| `10.64.80.0/20` | Optional storage VRF on the same racks | Only if storage is a separate NIC and VLAN |
| `10.65.0.0/16` | Service ClusterIPs | Not present on the fabric |
| `10.66.0.0`–`10.79.255.255` | Reserved | Do not allocate |
| `10.80.0.0/12` | Pods | 2,000 of 4,096 node blocks |

`10.65.0.0/16` does not overlap `10.80.0.0/12` or the underlay. Do not “simplify” Services onto `10.96.0.0/12`: that is the kubeadm default, and the next cluster someone builds from a tutorial will claim it.

**Per rack, loopbacks summarize.** Rack `i` (0–49) owns `10.64.0.0 + i × 64` as a `/26`:

| Rack | Aggregate the leaves advertise |
| --- | --- |
| 1 | `10.64.0.0/26` |
| 2 | `10.64.0.64/26` |
| 3 | `10.64.0.128/26` |
| 50 | `10.64.12.64/26` |

These are not subnets with a gateway. `.0` and `.255` are usable `/32` loopbacks. The server’s default route is BGP, learned from the two leaves, not a VLAN SVI.

Pod blocks will **not** line up per rack. Kubernetes allocates the next free `/24` when the node joins, in join order. The spine will carry about **2,000 pod prefixes**. Any leaf switch from the last decade holds that. Summarizing pods per rack requires a rack-aware allocator (for example Cilium multi-pool IPAM). Do not block the build on that.

### What a single node looks like

| Address | Example on rack 1, server 1 | Mask |
| --- | --- | --- |
| Loopback, both NICs | `10.64.0.1` | `/32` |
| Link to leaf A and leaf B | unnumbered | — |
| Pod block, assigned at join | `10.80.0.0` | `/24` |
| BMC | `172.20.0.11` | on the OOB `/26` for the rack |

The pod block is not configured in the installer. The CNI programs it after the node object exists.

### IPv6, if you turn on dual-stack

Do it at init or not at all. Adding a second family later is a new cluster for practical purposes.

IPv6 node blocks are **/64**, not `/24`. The mask may be at most 16 bits longer than the cluster prefix, so the pod prefix must be **/48 or shorter**. A `/52` contains 4,096 `/64`s, the same node count as the IPv4 `/12`.

| Family | Pods | Services | Node block |
| --- | --- | --- | --- |
| IPv4 | `10.80.0.0/12` | `10.65.0.0/16` | `/24` |
| IPv6 example | `fd64:80::/52` | `fd64:65::/112` | `/64` |

Generate a real ULA (RFC 4193) instead of copying `fd64`. Two sites that both paste this document will collide the moment you mesh them.

Bare-metal dual-stack nodes need kubelet `--node-ip` set to both addresses. Cloud-provider logic will not fill that in.

### OOB

`172.20.0.0/16` in its own VRF. One `/26` per rack covers 40 BMCs plus the management addresses of both leaves and the OOB switch. No route from this VRF into the pod CIDR. A jump host on the OOB aggregation pair is how humans reach BMCs.

### A second cluster

Give it the next free `/11` that does not overlap this one, `10.96.0.0/12`, `10.244.0.0/16`, or anything your WAN already routes. Clusters that might ever join through ClusterMesh or Submariner need distinct pod and Service ranges. Overlapping ranges do not fail on day one. They fail on the day you connect them.

---

## How packets move

### Pod to pod, another rack

```mermaid
sequenceDiagram
  participant A as Pod rack 3
  participant LA as Leaf rack 3
  participant S as One of four spines
  participant LB as Leaf rack 40
  participant B as Pod rack 40
  A->>LA: Native IP, no VXLAN
  Note over LA: Longest match on the destination /24
  LA->>S: ECMP, equal BGP path to all spines
  S->>LB: ECMP
  LB->>B: Delivered to the node that owns the /24
```

The pod does not NAT. The node routes because it owns that `/24`. Return traffic is the same path class and may hit a different spine. That is fine: this is stateless forwarding, not a firewall session.

Same-rack pods still hairpin through a leaf unless the CNI shortcuts them on the node. Do not add an L2 shortcut between servers to “optimize” that.

### Pod to Service

The Service address is virtual. On the source node, kube-proxy or the eBPF datapath picks an endpoint and DNATs. The packet that enters the leaf is already destined to a **pod IP**. The fabric has no Service routes, and it should not.

At this size, iptables kube-proxy is the wrong datapath. It installs a few rules per Service and a few per endpoint, on **every** node, and resyncs that set as EndpointSlices change. Kubernetes 1.37 still defaults to iptables. Set the mode explicitly:

| Datapath | Use it when | At 2,000 nodes |
| --- | --- | --- |
| Cilium or Calico eBPF, kube-proxy removed | You pick the CNI | The packet path does not walk a rule list. This is the reference |
| kube-proxy `nftables` | You keep kube-proxy. Needs kernel 5.13+ | The supported successor. Faster rule updates, and the gain shows up once Services reach the tens of thousands |
| kube-proxy `iptables` | Nowhere at this size | Default in 1.37 only so an upgrade does not change the backend under you. Pin `nftables` or eBPF instead |
| kube-proxy `ipvs` | Existing clusters only | Deprecated. Disabled by default in v1.40, removed in v1.43. It was the old scale escape hatch and never covered every Service edge case |

EndpointSlices are required either way. One classic Endpoints object per Service is needless API traffic once backends number more than a handful. Slices chunk backends (100 per slice by default).

SIG-Scalability’s published threshold is **250 endpoints per Service** (and 10,000 Services in the whole cluster, that figure being for the 5,000-node envelope — smaller clusters are expected to stay proportionally under it). A single Service selecting all 2,000 nodes is outside that envelope. Metrics, logs, and DNS agents should be DaemonSets without a 2,000-endpoint Service in front of them.

### North-south

```mermaid
flowchart LR
  user[Users and other DC networks]
  fw[Firewall]
  border[Border leaves]
  ing[Ingress nodes — about 16, spread across racks]
  app[Workload pods]

  user --- fw --- border
  border --- ing
  ing --- app
```

| VIP | Advertised from | Not from |
| --- | --- | --- |
| Kubernetes API `10.64.64.10` | The 5 control-plane nodes, or a hardware LB in front of only those nodes | Workers |
| Ingress `10.64.64.20` | A dedicated ingress pool, on the order of 16 nodes in different racks | All 2,000 nodes |
| Egress identity | A handful of stable addresses on egress-gateway nodes | Whatever node happened to open the flow |

ECMP of one VIP onto all 2,000 nodes looks symmetric and fails in practice: return traffic misses conntrack, and you cannot capacity-plan the edge. Anycast is for the ingress tier, not for the whole cluster.

**Egress is the one that surprises enterprises.** If every node NATs to its own loopback, the campus firewall needs 2,000 source rules and they change every time a rack is added. Put outbound traffic that must cross the firewall through an egress gateway (Cilium’s, or a small NAT pool) and publish those few addresses to the security team.

Pod-to-pod traffic stays on the Clos. It does not detour through the firewall. SNAT belongs on the egress tier. If every east-west flow is masqueraded, policy and audit logs see the node instead of the pod, and you have spent a conntrack entry on traffic the fabric could have routed.

Shard the NAT. One gateway pair is one conntrack table and one bandwidth ceiling for 2,000 nodes. Cloud NAT has the same shape: per-gateway connection caps and a bandwidth ramp, so one NAT per zone is a starting point and a chatty cluster still outgrows it. Spread egress-gateway nodes the way the control plane is spread, and give the security team that short prefix.

Across three rooms or three zones, a Service that picks endpoints at random hairpins most flows across the spine (and, in cloud, across a zone boundary). `trafficDistribution: PreferClose` keeps a client on a local endpoint when one exists. It does not change the CIDR plan.

### MTU

Native routing has no encapsulation tax. **1500 bytes end to end** is the right default.

Jumbo frames are a storage optimization. They are safe only when the NIC, both leaves, every spine, the border, and the firewall all agree. One 1500-byte hop in the path black-holes large packets and shows up as “some TCP works.” If you do run VXLAN or Geneve because the platform requires an overlay, subtract the overhead (about 50 bytes) from the pod MTU and write it down before the first DaemonSet rolls out.

---

## BGP, without MLAG

Leaves do not run MLAG. Servers do not bond into a single logical switch. Each server is a router with two uplinks.

| Role | ASN | Peers with | Advertises |
| --- | --- | --- | --- |
| Border pair | 65000 | Firewalls and all spines | Default into the fabric; VIP and rack aggregates out |
| All spines | 65100 | Leaves and borders. Spines do not peer with each other | Whatever eBGP learned; equal AS-path length is what makes ECMP |
| Each leaf | 65201–65300, unique | Its servers and all four spines | The rack `/26` loopback aggregate, plus pod `/24`s for nodes on this rack |
| Servers in a rack | 65401–65450, one ASN per rack | The two leaves only | The node `/32` and, via the CNI, the node’s pod `/24` |

Advertise the **node’s `/24`**, not a `/32` per pod. 2,000 prefixes is a design goal. 220,000 pod host routes is how you fill a small ToR for no benefit: the node is the only legal next hop for every address in its block.

BFD on the server-to-leaf sessions. A dead leaf without BFD sits in the ECMP set until the BGP hold timer fires, and half the flows black-hole for that long.

The CNI’s BGP speaker (Cilium BGP control plane, Calico, or FRR) is the process that announces the pod prefix. Do not also run a second agent announcing the same prefix.

---

## Kubernetes settings that match this fabric

Set these before init. They are not live-tunable in kubeadm.

```text
podSubnet:                  10.80.0.0/12
serviceSubnet:              10.65.0.0/16
node-cidr-mask-size-ipv4:   24
maxPods:                    110
allocate-node-cidrs:        true
```

Dual-stack adds `fd64:80::/52` and `fd64:65::/112` (your real ULA), plus `--node-cidr-mask-size-ipv6=64` and a dual `--node-ip` on every kubelet.

| Upstream limit (v1.37 large-cluster page, SIG thresholds) | Value | Where 2,000 nodes lands |
| --- | --- | --- |
| Nodes | 5,000 | Inside the tested envelope |
| Pods in the cluster | 150,000 | 2,000 × 110 = 220,000 is **over** the pod ceiling if every node is full. Plan on ~75 pods/node average, or the network is fine and the control plane is not |
| Pods per node | 110 | Matches the `/24` |
| Containers | 300,000 | Two containers per pod at full packing also exceeds it |
| Services in the cluster | 10,000 at the 5,000-node envelope | Stay well under this; the threshold doc says smaller clusters should stay proportionally lower |
| Endpoints per Service | 250 | Do not build a 2,000-member Service |

The pod-count line is the one teams miss. The **network** design supports 110 pods on all 2,000 nodes. The **published control-plane envelope** does not. Either expect a lower average density, or accept you are outside the configuration upstream tests.

Other settings that matter at this size, none of them optional:

- **NodeLocal DNSCache** on every node. Without it, CoreDNS receives every search-path query (`ndots:5`) from every pod.
- **CoreDNS and other addons** need higher CPU and memory than their small-cluster defaults, or they CrashLoop while the cluster looks “up.” The large-cluster page calls this out specifically. Give cluster-critical addons `system-cluster-critical` / `system-node-critical`.
- **Events in a second etcd** if API latency grows after the cluster is busy. That is an etcd disk and watch problem, not a spine problem.
- **NetworkPolicy default-deny** in application namespaces. Enforcement is per node; the cost is rule evaluation on the node, not TCAM on the leaf, as long as policy stays in the CNI.
- **Join nodes in batches.** A thousand kubelets registering at once is an API storm. The same advice upstream gives for cloud quota applies to your own apiserver.

---

## DNS, conntrack, and watch load

These are node and apiserver problems. They show up as “the network is flaky” and the spines are idle.

### DNS

Every pod with the default `ndots: 5` turns one lookup into several, most of them NXDOMAIN against the search path, and every one of those is a query to CoreDNS if nothing on the node caches it. At tens of pods per node and 2,000 nodes, that is the DNS outage.

- Run **NodeLocal DNSCache** as a DaemonSet. It answers from the node and forwards misses. It also skips the classic failure where UDP queries to the CoreDNS ClusterIP race the conntrack table and clients see intermittent timeouts.
- Give CoreDNS more CPU than the small-cluster manifest, put it on `system-cluster-critical`, and autoscale on CPU. Cache negative answers so a broken upstream is not a query amplifier.
- Point NodeLocal at more than one upstream CoreDNS pod. A single upstream replica is a single point of failure the cache will faithfully overload.

### Conntrack

Service DNAT and any NAT you did not remove both create conntrack entries. When `nf_conntrack_count` hits `nf_conntrack_max`, new connections fail and existing ones keep working, which looks like a random application bug.

| Knob | Starting point for this cluster | Watch |
| --- | --- | --- |
| `nf_conntrack_max` | `1048576` on ordinary nodes | Raise it on ingress and egress nodes; each entry is on the order of a few hundred bytes of kernel memory |
| `nf_conntrack_buckets` | about `max / 4` | A tiny bucket count means the table is large and every lookup is slow |
| Insert failures | — | `insert_failed` / table-full drops in the conntrack stats, not just NIC drops |

These are starting points, not an SLO. A node running a service mesh or a busy ingress holds two entries for many flows (sidecar and node). Read the counter after a real traffic test and then set the sysctl.

### Watches

EndpointSlice updates, NetworkPolicy, and pod status all fan out to agents on every node.

- Prefer narrow NetworkPolicy selectors. One policy that selects every pod makes every policy agent process every pod update.
- A DaemonSet does not need a Service in front of all 2,000 pods. The 250-endpoints-per-Service threshold is the published line; a 2,000-member Service is past it.
- Node lease renewal is already ~200 writes/s at 2,000 nodes (one renew per node per 10 seconds) before any workload churn. That is apiserver and etcd capacity, and it is why “just add the nodes” stalls with the network green.

---

## What people get wrong at this size

| Mistake | What you see | What to do instead |
| --- | --- | --- |
| One VLAN for all servers | ARP and broadcast storms, CAM flaps, a rack outage that floods the building | Routed access. L2 stops at the rack, and even there it is optional |
| Pod CIDR `/16` | Node 257 stays `NotReady` with no pod CIDR, or the install refuses it | `/12` now |
| iptables kube-proxy | Node CPU and latency climb as Services are added | eBPF datapath or kube-proxy `nftables` |
| VIP ECMP to every node | Random connection resets | An ingress tier of a few dozen nodes |
| Control plane in one rack | Rack PDU takes the quorum | Five racks |
| OOB riding the data leaf | Cannot reach BMCs during the outage you needed them for | Separate 1G switches and VRF |
| Overlay, MTU left at 1500 inside and 1500 outside | Large writes hang, small `curl` works | Native routing, or an explicit lower pod MTU |
| Sharing pod CIDRs across clusters | Fine until ClusterMesh or a VPN | Unique `/11` per cluster |
| Storage replication on the 25G NICs | Uplinks congest, API heartbeats drop, nodes go `NotReady` | Second NIC and the storage VRF, or eight spines |

---

## Overlay, if the platform insists

OpenShift’s default OVN-Kubernetes and several RKE2 defaults use an overlay (Geneve or VXLAN). Then the fabric only routes **node loopbacks**. Pod prefixes stay inside the tunnel. That is a valid 2,000-node design:

- Spines hold ~50 rack aggregates instead of 2,000 pod routes. Nice, and not the reason to choose it.
- Every pod packet costs CPU and an MTU cut on the node.
- NetworkPolicy still works; it is implemented by the CNI, not by the leaf.
- You still need the same racks, the same dual leaves, and the same VIP and egress story. The overlay does not remove the Clos.

Prefer native BGP when you pick the CNI yourself. Take the overlay when the platform’s support statement requires it, and write the MTU down in the same change as the CNI.

```mermaid
flowchart TB
  subgraph native [Native BGP — this design]
    p1[Pod IP] --> n1[Node owns one /24]
    n1 --> f1[Leaf and spine carry about 2000 prefixes]
  end
  subgraph tunnel [VXLAN or Geneve]
    p2[Pod IP] --> n2[Node encapsulates]
    n2 --> f2[Fabric routes node loopbacks only]
  end
  subgraph cloud [Cloud VPC CNI]
    p3[Pod IP from the subnet or a secondary range] --> f3[Cloud router]
  end
```

VXLAN on a fabric that is already EVPN/VXLAN is two encapsulations. Pay the CPU and the MTU cut once. If the building is an overlay fabric, peer BGP to the leaf and let the fabric carry the pod prefix, or accept the CNI overlay and leave the underlay unaware of pods. Do not stack them.

---

## When the switches are a cloud VPC

The block math is the same. The router and the failure mode change.

| Model | Where pod addresses come from | What exhausts first at 2,000 nodes |
| --- | --- | --- |
| GKE VPC-native alias IPs | A secondary range, one block per node | The secondary range. Default max-pods 110 consumes a `/24` per node, so a `/13` holds 2,048 nodes and a `/12` holds 4,096. GKE can add a discontiguous pod range later; kubeadm cannot. Still start large |
| GKE node primary range | The subnet primary | 4 addresses are reserved in every primary range. One `/21` is 2,044 usable — enough for 2,000 nodes and almost no replacement churn. One subnet per zone is the better split: a `/22` is about 1,020 usable, which covers ~700 nodes in that zone |
| AWS VPC CNI | The subnet, one address per pod, or a `/28` prefix per delegation chunk | The subnet and the instance’s ENI budget. 2,000 × 110 addresses does not fit a single `/16`, the usual primary VPC CIDR. Prefix delegation, extra CIDRs, IPv6, or an overlay CNI is the way out. Check the current ENI table for the instance type; it is per SKU |
| Azure CNI, traditional | The VNet subnet, one address per pod | The same subnet exhaustion |
| Azure CNI Overlay, or any overlay on top of the cloud | A pod CIDR that is not carved from the VNet | Node count and the overlay MTU, not the VNet size. This is the path when the VNet is already spoken for |

Cloud quotas that are not CIDRs still stop a 2,000-node create: instance vCPU, in-use IPs, load balancers, and route or security-group rules. Raise them before the scale test, and add nodes in batches. The upstream large-cluster page lists those quotas because they fail before kubelet does.

A cloud load balancer aimed at all 2,000 nodes pays for 2,000 health checks per listener. Put ingress on a small node pool, the same idea as the 16-node tier in the on-prem design.

---

## A GPU or RDMA cluster is a second fabric

If a large share of the 2,000 nodes are GPU hosts, they usually need InfiniBand or a lossless RoCE network for NCCL and storage. Do not turn on PFC and ECN across this Kubernetes Clos to serve that traffic. Build a second set of switches, a second NIC, and keep Kubernetes pod traffic on the Ethernet fabric in this document. Mixing them makes every leaf a storage switch and every microservices deploy a congestion event for training jobs.

---

## Build order

1. **IPAM.** Enter the `/11`, the per-rack `/26`s, the switch loopbacks, and the VIP range. Mark `10.66.0.0`–`10.79.255.255` reserved.
2. **OOB first.** BMC reachability and switch management before any 100G link is up. You will reconfigure the Clos more than once.
3. **Spines and one pilot pair of racks.** Confirm every leaf sees four equal BGP paths and that pulling one spine does not drop the rack.
4. **Two servers in different pilot racks.** Pod `/24`s land, cross-rack pod traffic works without NAT, NodeLocal DNS works, NetworkPolicy default-deny works.
5. **Control plane** in five racks. API VIP moves cleanly when one control-plane node is powered off. etcd stays healthy through a leaf reboot.
6. **Ingress and egress** with the security team’s firewall rules aimed at the VIP and egress addresses, not at “the cluster subnet.”
7. **Soak.** East-west traffic between the pilot racks while you watch leaf drops, BGP session count, and apiserver latency.
8. **Remaining racks in batches.** Cabling checked per rack (400 data links is 4,000 server links — sample light levels and BGP session state per rack, not per building at the end).

---

## Sources

- [Considerations for large clusters](https://kubernetes.io/docs/setup/best-practices/cluster-large/) — 5,000 nodes, 150,000 pods, 110 pods/node, 300,000 containers; addon sizing; one or two control-plane instances per failure zone (docs current for v1.37 at time of writing).
- [SIG-Scalability thresholds](https://github.com/kubernetes/community/blob/main/sig-scalability/configs-and-limits/thresholds.md) — Services, endpoints-per-service, and the note that cluster-scope numbers are for the largest tested cluster.
- [IPv4/IPv6 dual-stack](https://kubernetes.io/docs/concepts/services-networking/dual-stack/) — per-family cluster CIDR, default node masks `/24` and `/64`, `--node-ip` on bare metal.
- [Dual-stack with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/dual-stack-support/) — pod and Service ranges are not editable in place by `kubeadm upgrade`.
- [Cluster networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/) — non-overlapping Pod, Service, and Node ranges; the CNI implements the model.
- [Virtual IPs and service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/) — iptables is still the default in v1.37; nftables is the successor; IPVS is deprecated (disabled by default in v1.40, removed in v1.43).
- [NodeLocal DNSCache](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/) — per-node DNS cache, including the conntrack interaction it avoids.
- [GKE alias IPs](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/alias-ips) and [GKE VPC troubleshooting](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/vpc-clusters) — per-node block = smallest power of two that holds 2 × max pods; primary ranges reserve 4 addresses.
- [How we increased Kubernetes node capacity from 64 to 2,000+](https://medium.com/@boruah.rajen/how-we-increased-kubernetes-node-capacity-from-64-nodes-to-2000-23399e4cdde4) — field report. Use it for symptoms; use the tables in this doc for the CIDR, because a raw pod count under-sizes the cluster prefix.
- [Cluster Networking 101](https://collabnix.github.io/kubelabs/ClusterNetworking101/) — Kubelabs walkthrough of the Kubernetes networking model, CNI, and pod/service IP ranges. Background for the address plan; the node-block math in this doc is the sizing rule.
- RFC 7938, *Use of BGP for Routing in Large-Scale Data Centers* — eBGP Clos, same ASN on the spine tier, no spine-to-spine peering.
- RFC 4193 — locally assigned IPv6 ULAs. Generate them; do not copy the example.
