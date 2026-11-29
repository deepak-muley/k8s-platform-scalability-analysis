# Networking one cluster of 2,000 bare-metal nodes

**Audience:** platform and network engineers sizing one cluster of about 2,000 nodes. VLAN, VXLAN, leaf-spine, BGP, and the slash sizes are defined in [Data center networking concepts](01-data-center-concepts.md). Short entries are in the [glossary](../glossary.md).  
**Scope:** the reference design for bare-metal servers: racks, switch ports, the IP plan, the packet path, and the Kubernetes settings. The same 2,000 nodes as virtual machines on Nutanix AHV, KVM, or AWS EC2 are in [When the 2,000 nodes are virtual machines](03-virtual-nodes.md). This is not a comparison of CNI products, and it is not a multi-cluster fleet design.  
**Snapshot:** November 2026. Kubernetes scale numbers below are from the upstream large-cluster page (v1.37) and the SIG-Scalability thresholds. Re-check both before you buy switches or reserve a VPC.

This is a **reference design**. Every CIDR and port count follows from the assumptions in the next section. Use the layout as a reference. Do not reuse these IP prefixes until your address-management team confirms they are unused.

---

## TLDR

- **2,000 nodes is inside the upstream node limit** (tested to 5,000 nodes, 150,000 pods, and 110 pods per node). The network fails first if those nodes share one VLAN, or if the pod address block is too small.
- **Build a routed leaf-spine network (a Clos).** Use 50 racks, two leaf switches per rack, and four spine switches. Each server connects to both leaf switches and exchanges routes with BGP. BGP is dynamic routing: the devices announce the addresses they own, and they withdraw the announcement when a link fails. A plain-language account is in [What BGP is](01-data-center-concepts.md#what-bgp-is). Servers in different racks do not share one Ethernet broadcast domain.
- **A default pod `/16` with a `/24` per node only covers 256 nodes.** This design uses `10.80.0.0/12`, which holds 4,096 node blocks of `/24`.
- **Replace iptables kube-proxy** with an eBPF datapath (Cilium or Calico) or with kube-proxy `nftables` mode. IPVS is deprecated (off by default in v1.40, removed in v1.43). Run NodeLocal DNSCache on every node. Do not create a Service that selects all 2,000 nodes. The published limit is about 250 endpoints per Service.
- **Keep the cluster in one building, or in one cloud region.** If the nodes are split across two sites, build two clusters. The out-of-band network (OOB) uses its own switches. That network reaches each server's BMC, the small controller on the motherboard that stays on when the operating system is off. [What a BMC is](01-data-center-concepts.md#what-a-bmc-is) explains it. Virtual machines do not each have a BMC cable. Their hosts still do.
- **The rack drawing is bare metal.** If the 2,000 nodes are VMs on AHV, KVM, or EC2, the physical cables follow the hosts, and Cilium runs inside the VMs. See [When the 2,000 nodes are VMs](03-virtual-nodes.md#when-the-2000-nodes-are-vms).

Read [Layers](README.md#layers) for one check at each layer, from the pod down to the cable. Plain-language videos for those topics are in [Videos](01-data-center-concepts.md#videos). Start with the first one.

---

## How to think about it

Decide in the order below. Each choice limits the choices that follow. A team that starts with “which CNI” often has to renumber later, because the CNI cannot create addresses that the physical network or the VPC does not have.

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
| Edge concentration | One NAT gateway, or a VIP advertised from all 2,000 nodes | [Traffic in and out](#traffic-in-and-out-of-the-cluster-north-south) |
| Watch load | Endpoint objects, DNS, cluster-wide NetworkPolicy | [DNS, conntrack, and watch load](#dns-conntrack-and-watch-load) |

The upstream limits (v1.37) are **5,000 nodes, 110 pods per node, 150,000 pods, and 300,000 containers**, and every limit applies at the same time. 2,000 nodes is inside the node limit. 2,000 × 110 = 220,000 pods is above the pod limit. The network can be built for 110 pods on every node. The control plane is only tested up to 150,000 pods in the whole cluster, which is about 75 pods per node if every node is full.

Pod, Service, and Node ranges must not overlap. Kubernetes routes pod and node addresses, and it rewrites Service addresses with DNAT. An overlap drops traffic in a way that looks like a random timeout. External load-balancer and egress ranges are real addresses too. Keep them out of the Service CIDR.

---

## Assumptions

| Choice | Value | Why it is in the design |
| --- | --- | --- |
| Nodes | 2,000 kubelets, including 5 dedicated control-plane nodes | “2,000-node cluster” means 2,000 machines running kubelet |
| etcd | On those same 5 control-plane nodes | Five members so the cluster still has a majority if one node is lost. A separate etcd is reasonable. It adds 5 machines and does not change the network |
| Rack density | 40 x 1U servers | 40 general-purpose servers per rack, so 2,000 / 40 = 50 racks. See [what 40 x 1U means](#what-40-x-1u-means). Power or GPU nodes often cut this to about 20 and double the leaf count |
| NIC | 2 × 25 GbE data, plus 1 GbE BMC | General compute. Each server has two 25-gigabit ports for traffic and one 1-gigabit port for the management controller. A storage or GPU cluster needs a second network, not a bigger pod CIDR |
| Leaf switch | 48 × 25 GbE + 8 × 100 GbE | A common fixed-port leaf switch. 40 server ports are used. 8 stay unused for growth or a repair |
| Redundancy | Two leaves per rack, server BGP to both | The server does not use MLAG, and there is no shared layer-2 network between racks |
| Spines | 4 × 128-port 100 GbE | One 100G link from every leaf to every spine |
| Oversubscription | 2.5:1 (1,000 Gbps toward servers, 400 Gbps toward spines) | Enough for microservice traffic. Storage replication, or servers sending at the full 25 Gbps to each other, needs 8 spines (1.25:1) |
| CNI | BGP native routing (Cilium or Calico) | The switches route pod prefixes. An overlay is a fallback, not the reference |
| Site | One building | etcd and the API do not span a wide-area network |

If power limits the rack to 20 servers, the same cluster is 100 racks and 200 leaf switches. The spine switches run out of ports before they run out of bandwidth. See [Spine port count](#spine-port-count-is-the-real-limit).

### What 40 x 1U means

A **rack** is the cabinet that holds the servers and switches. A common full-height rack is **42U** tall. **U** is a rack unit, which is a unit of height: 1.75 inches (44.45 mm). It is not a type of computer.

A **1U server** is one complete computer that fills one of those slots. In this design it contains the CPUs, memory, local disk, two 25 GbE data ports, one 1 GbE port for the BMC, and power supplies. The BMC is the motherboard's management controller, described in [What a BMC is](01-data-center-concepts.md#what-a-bmc-is). One 1U server runs one kubelet. It is one node.

**40 x 1U** means 40 of those servers in one rack. Forty is an assumption for this design, not a rule that a rack holds 40 machines. A 42U rack is not filled with 42 servers, because the switches, power strips, and cable management use some of the height. The leaf switch also has 48 downstream ports, and using 40 of them leaves 8 free. The arithmetic is then 2,000 servers / 40 = 50 racks, which fits the spine switches chosen above.

A longer definition, including 2U servers and power limits, is in the [glossary](../glossary.md#why-the-network-design-says-40-x-1u).

This rack count is for bare metal, where one node is one server. When the nodes are virtual machines, a host runs many nodes, and the leaf switches connect to the hosts. That layout is in [When the 2,000 nodes are VMs](03-virtual-nodes.md#when-the-2000-nodes-are-vms).

---

## Three networks, not one LAN

A node has three kinds of address. Only the node loopback and the pod prefix should exist as routes on the spine switches. The Service address should not.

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
| BMC | Yes, on the OOB network | DHCP reservations on the OOB network | The management controller must stay reachable when the data network is broken |

ClusterIP traffic is rewritten (DNAT) on the node that sent it. The spine never sees `10.65.0.0/16` in this design. If a firewall or a campus router learns the Service CIDR, the cluster is misconfigured.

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

Each server runs two BGP sessions, one to each leaf, and installs both as equal-cost default routes (ECMP). If one leaf switch reboots, the server still has the second uplink, so the rack stays online.

The OOB switch connects upward to a pair of OOB aggregation switches, not to these leaf switches. The management ports of the leaf and spine switches are on that OOB network as well. You can still log into a switch when the data-network routing is wrong.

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

The fiber between racks is a separate piece of work from installing the servers. Label both ends of every cable with the rack, the switch, and the port before the first server arrives. With 400 links between racks, tracing an unlabeled cable later is not practical.

### Oversubscription

Per leaf, server-facing capacity is 40 × 25 Gbps = **1,000 Gbps**. Four 100G uplinks are **400 Gbps**. Ratio **2.5:1**.

That ratio is the most the uplinks can carry. It is not a forecast of the traffic. If each server averages 2 Gbps and 70% of that traffic leaves the rack:

`40 servers × 2 Gbps × 0.70 = 56 Gbps`

against 400 Gbps of uplink. Ordinary microservice traffic does not fill this network. The traffic that does fill it is:

- Ceph, Portworx, or any storage replication on the same NICs
- Most servers sending at 25 Gbps at the same time (backup, shuffle, or model load)
- An overlay whose packet size does not match the network MTU, which shows up as dropped packets rather than as high utilization

Using the spare 4 × 100G uplinks on every leaf requires **eight** spines and produces a ratio of 1.25:1. The leaf switch model stays the same. Add those uplinks when storage traffic shares this network. Kubernetes microservice traffic alone does not need them.

### Spine port count is the real limit

You can add bandwidth by adding spine switches. You cannot add ports that way. Each leaf needs one port on every spine. With 100 leaves, every spine needs at least 100 downstream ports, regardless of how fast those ports are.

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

The 24 spare ports on each spine cover **12 more racks (480 nodes)** before this group of spines is full, which is about **2,480 servers**. Past that, add a second group with its own spines, or buy a larger spine. Do not connect leaf switches directly to each other as a temporary workaround. Leaves are supposed to forward only through the spines.

Upgrading server links from 25 GbE to 100 GbE does not add ports on the spine. Faster server links usually mean fewer servers per leaf, which means more leaf switches, and the spine runs out of ports sooner. Choose the spine model from the number of leaf switches, then check whether the bandwidth is enough.

### Where the five control-plane nodes sit

Place them in five racks in different rows, for example racks 1, 13, 25, 37, and 49. If one rack loses power, the cluster loses one etcd member. A 5-member cluster still has a majority, so it can keep accepting writes.

Do not place those five nodes in two data centers. etcd needs sub-millisecond delay and almost no packet loss between members, and you need a clear picture of which failures they share. If the nodes are in two buildings, run two clusters.

---

## IP plan

How a slash size is counted, and which ranges are private, is in [How to read /24, /16, and the rest](01-data-center-concepts.md#how-to-read-24-16-and-the-rest). The numbers below are the reservation for this cluster.

### The mistake that stops the install

`kube-controller-manager` divides the cluster CIDR into equal node blocks of `--node-cidr-mask-size-ipv4` (default **/24**) and gives one block to each node. It does not pack pods tightly into the remaining addresses. A `/24` has 256 addresses. A `/16` contains 256 such blocks, so a `/16` covers 256 nodes, not 65,536 pods. The counting rule is in [How to read /24, /16, and the rest](01-data-center-concepts.md#how-to-read-24-16-and-the-rest).

| Pod CIDR | Block | Node slots | Enough for 2,000? |
| --- | --- | --- | --- |
| `/16` (Flannel’s common example, 65,536 addresses) | `/24` | 256 | No — about 13% of the cluster |
| `/14` | `/24` | 1,024 | No |
| `/13` | `/24` | 2,048 | Barely — 48 spare node slots |
| **`/12` (this design)** | **`/24`** | **4,096** | **Yes — about half the slots used** |
| `/12` | `/25` (128 addresses, still fits 110 pods) | 8,192 | Yes, if you change the mask on day one |

You cannot widen the pod CIDR later without rebuilding the cluster. kubeadm will not change `podSubnet` or the Service range during an upgrade. Choose the `/12` before the first `kubeadm init`.

kubeadm also rejects a node mask more than **16 bits** longer than the pod prefix. `/12` to `/24` is 12 bits. That passes. `/12` to `/26` is 14 bits and also passes. A `/8` with a `/25` does not.

At 110 pods per node, a `/24` leaves roughly half of its addresses unused (256, minus a few reserved, minus 110). That unused space is cheaper than a mask you cannot change later. Keep `/24` unless the address plan really cannot spare a `/12`.

### A raw pod count under-sizes the prefix

2,000 × 110 = 220,000 addresses. A `/14` holds 262,144 addresses, so a raw count says a `/14` is enough. The allocator does not work that way. It gives each node one fixed block and will not give the spare addresses in that block to a different node.

```text
node slots = 2 ^ (per-node mask − cluster prefix)
```

| Max pods you configure | Smallest honest block | Slots in a `/14` | Slots in a `/13` | Slots in a `/12` |
| --- | --- | --- | --- | --- |
| 64 | `/26` (64) | 4,096 | 8,192 | 16,384 |
| 110 | `/25` (128) | 2,048 | 4,096 | 8,192 |
| 110, and GKE’s default | `/24` (256) | 1,024 | 2,048 | 4,096 |

GKE does not size the block to max pods. It takes the smallest power-of-two block that holds **2 × max pods**, so 110 becomes 220, which rounds to 256, which is a `/24`. A `/14` secondary range then holds **1,024 nodes**. The prefix that looked big enough for 220,000 pods holds half the cluster. GKE publishes the same table: 110 → `/24`, 64 → `/25`, 32 → `/26`.

Some IP worksheets use 256 pods per node. That is outside the upstream limit of 110. A `/24` is already full at 256 addresses. The habit of reserving twice the pod count would push the block to a `/23` (512 addresses), which cuts the number of node slots in half again. Stay at 110 pods per node unless you have decided to leave the configuration upstream tests.

**Replacing nodes uses the spare slots.** A replaced node keeps its block until the old Node object is deleted. A `/13` of `/24` blocks has 48 slots left at 2,000 nodes. If you replace more than 48 nodes before those old objects are deleted, the next node has no CIDR. The `/12` has 4,096 slots. That is the spare capacity for replacements, plus a few hundred nodes of growth.

Calico IPAM (default block `/26`) and Cilium multi-pool can give a node a second block when the first one fills, so they leave fewer addresses unused than Kubernetes’ default one-`/24`-per-node allocator. They also split a node’s addresses across more than one prefix, so the spine no longer carries exactly one route per node. This design keeps one `/24` per node so the advertisement stays stable. Use a tighter allocator only when you cannot obtain a `/12`, and test node replacement before you depend on it.

**The Service CIDR is a separate budget.** It counts Service objects, not nodes. SIG-Scalability’s threshold is 10,000 Services at the 5,000-node limit. A `/20` holds 4,096 addresses, which is short of that threshold. A `/18` holds 16,384 and covers it. This design uses `10.65.0.0/16` (65,536 addresses) because the reserved `/11` has the room, and headless Services plus dual-stack use ClusterIPs faster than a first estimate. Those addresses are never configured on a NIC. They still must not overlap node loopbacks, the pod `/12`, or the VIP range.

### One cluster reservation

Reserve **`10.64.0.0/11`** (`10.64.0.0`–`10.95.255.255`) for this cluster, then only use the rows below. Everything else inside the `/11` stays empty so a second prefix can be added without a renumber.

| CIDR | What it is | Used by the reference design |
| --- | --- | --- |
| `10.64.0.0/20` | Node loopbacks, one `/32` each, summarized as a `/26` per rack | 2,000 of 4,096 |
| `10.64.16.0/24` | Switch loopbacks | ~106 of 256 (100 leaves, 4 spines, 2 borders) |
| `10.64.24.0/21` | Leaf–spine `/31` point-to-point links | 400 of 1,024. Still fits the 8-spine variant (800 links) |
| `10.64.32.0/19` | Numbered host-to-leaf `/31`s, only if you cannot run BGP unnumbered | 4,000 of 4,096. Prefer unnumbered links and leave this block unused |
| `10.64.64.0/22` | Anycast VIPs: API, ingress, egress | Tens of addresses |
| `10.64.80.0/20` | Optional storage VRF on the same racks | Only if storage is a separate NIC and VLAN |
| `10.65.0.0/16` | Service ClusterIPs | Not present on the fabric |
| `10.66.0.0`–`10.79.255.255` | Reserved | Do not allocate |
| `10.80.0.0/12` | Pods | 2,000 of 4,096 node blocks |

`10.65.0.0/16` does not overlap `10.80.0.0/12` or the switch addresses. Do not move Services onto `10.96.0.0/12` to match a tutorial. That range is the kubeadm default, so the next cluster built from a tutorial will try to use the same addresses.

**Per rack, loopbacks summarize.** Rack `i` (0–49) owns `10.64.0.0 + i × 64` as a `/26`:

| Rack | Aggregate the leaves advertise |
| --- | --- |
| 1 | `10.64.0.0/26` |
| 2 | `10.64.0.64/26` |
| 3 | `10.64.0.128/26` |
| 50 | `10.64.12.64/26` |

These are not subnets with a gateway. `.0` and `.255` are usable `/32` loopbacks. The server’s default route is learned with BGP from the two leaf switches. It is not a gateway address on a VLAN.

Pod blocks do not line up one rack at a time. Kubernetes allocates the next free `/24` when the node joins, in join order. The spine will carry about **2,000 pod prefixes**. A leaf switch made in the last ten years can hold that many routes. Summarizing pods per rack requires an allocator that knows which rack a node is in (for example Cilium multi-pool IPAM). Do not delay the build for that summary.

### What a single node looks like

| Address | Example on rack 1, server 1 | Mask |
| --- | --- | --- |
| Loopback, both NICs | `10.64.0.1` | `/32` |
| Link to leaf A and leaf B | unnumbered | — |
| Pod block, assigned at join | `10.80.0.0` | `/24` |
| BMC | `172.20.0.11` | on the OOB `/26` for the rack |

The pod block is not configured in the installer. The CNI programs it after the node object exists.

### How the blocks add up to 2,000 nodes

The picture below is the same kind of split as a [visual subnet calculator](https://www.davidc.net/sites/default/subnets/subnets.html?network=10.233.64.0&mask=18&division=127.f399c9c4e9c4e462f9c4e462f4627231): one parent block, divided into equal child blocks, and each child given to a group. On bare metal the parent that holds the nodes is `10.64.0.0/20`, and the child is a `/26` per rack. The pod block and the Service block are different parents. They are drawn here so a node address is not mistaken for a pod address.

`10.64.0.0/11` is the whole reservation (`10.64.0.0`–`10.95.255.255`). Each cell below is 1/32 of that `/11`.

```text
10.64.0.0/11
[fabric][Svc][.............. reserved ..............][................ pods ................]
 10.64   10.65        10.66.0.0 – 10.79.255.255              10.80.0.0/12
```

| Cell | Block | What the addresses are |
| --- | --- | --- |
| fabric | `10.64.0.0/16`, and only the rows in the reservation table are used | Node loopbacks, switch loopbacks, point-to-point links, API and ingress VIPs, optional storage |
| Svc | `10.65.0.0/16` | Service ClusterIPs. One pool for the whole cluster. A node does not receive a slice of it |
| reserved | `10.66.0.0`–`10.79.255.255` | Empty. Left so another prefix can be added later |
| pods | `10.80.0.0/12` | One `/24` per node. 4,096 slots, 2,000 of them filled |

The fabric cell is the small one. A node is a single address. The pod cell is half the reservation because each of those nodes is handed 256 addresses.

**Node groups.** `10.64.0.0/20` is 64 equal `/26` blocks (64 addresses each). Fifty of them are racks. Forty servers per rack is 2,000 nodes. The other 14 blocks stay empty for later racks.

```text
10.64.0.0/20     64 equal /26 blocks

[R1][R2][R3] ... [R50][ spare ]
 40   40   40       40   14 blocks
                 50 × 40 = 2,000 nodes
```

| Group | Block | Range | Nodes in this cluster |
| --- | --- | --- | --- |
| Rack 1 | `10.64.0.0/26` | `10.64.0.0`–`10.64.0.63` | 40 (`.1`–`.40`) |
| Rack 2 | `10.64.0.64/26` | `10.64.0.64`–`10.64.0.127` | 40 |
| Rack 3 | `10.64.0.128/26` | `10.64.0.128`–`10.64.0.191` | 40 |
| Rack 50 | `10.64.12.64/26` | `10.64.12.64`–`10.64.12.127` | 40 |
| Spare | the next 14 `/26`s, through `10.64.15.192/26` | inside `10.64.0.0/20` | 0 |
| Total | | | 2,000 |

A `/26` in this design is the route the leaf advertises for that rack. The 40 servers are routers with `/32` loopbacks. They do not sit together on one VLAN. `.0` is a usable loopback here. It is not a reserved network number.

**What one of those nodes contains.** Rack 1, server 1 is `10.64.0.1`. That single address is one of the 2,000. The other addresses associated with it are separate blocks:

```text
Rack 1, server 1

node address          pod block for this node only          Service block (the whole cluster)
[ 10.64.0.1/32 ]      [ 10.80.0.0 – 10.80.0.255 ]           [ 10.65.0.0 – 10.65.255.255 ]
  1 of 2,000            up to 110 pods                        ClusterIPs, shared by every node

BMC, different network: 172.20.0.11 on the rack OOB /26
```

| Block | Example | How many | Where it lives |
| --- | --- | --- | --- |
| Node | `10.64.0.1/32` | 1 per server. 2,000 in the cluster | On the leaf-spine network, as a route |
| Pods | `10.80.0.0/24` | 256 addresses, of which this cluster uses at most 110 for pods. The next server gets `10.80.1.0/24`, in join order, not "the next address in the rack `/26`" | On the leaf-spine network, as one route per node |
| Services | `10.65.0.0/16` | 65,536 ClusterIPs for Service objects. None of them are assigned to a rack or a server | Only on the node that sent the packet. The spine has no route to this block |
| VIPs | `10.64.64.0/22` | Tens of addresses for the API, ingress, and egress | On the ingress nodes and the border, not on all 2,000 servers |
| BMC | `172.20.0.11` | 1 per server, on `172.20.0.0/16` | The out-of-band VLAN. A different switch from the leaf |

The pod `/12`, drawn the same way, is 4,096 equal `/24` blocks. The first 2,000 are nodes. The rest are spare slots for replacements.

```text
10.80.0.0/12     4,096 equal /24 blocks

[n1][n2][n3] ... [n2000][ spare ]
 /24  /24  /24        /24   2,096 blocks
```

`10.65.0.0/16` stays one block. It is not divided into 2,000 pieces.

When the 2,000 nodes are virtual machines, the pod block and the Service block stay exactly these sizes. The node addresses move off `10.64.0.0/20` and onto VLAN subnets. That split, using the `/18` from the calculator link, is in [VLAN blocks that add up to 2,000 VMs](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms).

### IPv6, if you turn on dual-stack

Enable dual-stack when the cluster is created. Adding IPv6 later is, in practice, a new cluster.

IPv6 node blocks are **/64**, not `/24`. The mask may be at most 16 bits longer than the cluster prefix, so the pod prefix must be **/48 or shorter**. A `/52` contains 4,096 `/64`s, the same node count as the IPv4 `/12`.

| Family | Pods | Services | Node block |
| --- | --- | --- | --- |
| IPv4 | `10.80.0.0/12` | `10.65.0.0/16` | `/24` |
| IPv6 example | `fd64:80::/52` | `fd64:65::/112` | `/64` |

Generate a real unique local address (ULA, RFC 4193) instead of copying `fd64`. If two sites copy this example and you later connect those clusters, their IPv6 addresses will overlap.

Bare-metal dual-stack nodes need kubelet `--node-ip` set to both addresses. Cloud-provider logic will not fill that in.

### Out-of-band network (OOB)

What a BMC is, and why this network is separate, is in [What a BMC is](01-data-center-concepts.md#what-a-bmc-is).

Out of band means a management network that is separate from application traffic. Each server’s BMC is cabled to an OOB switch, not to the leaf switches. The management ports of the leaf and spine switches use the same OOB network. If the data network is misconfigured, you can still log in, reboot a machine, or repair a switch.

This design uses `172.20.0.0/16` for that network, in its own VRF. A VRF is a separate routing table, so these addresses are not advertised into the pod network. One `/26` per rack is 64 addresses. That covers 40 BMCs plus the management addresses of both leaf switches and the OOB switch. Administrators reach the BMCs from a jump host attached to the OOB aggregation switches. A jump host is a login machine on the management network. You connect to it first, and from there you connect to a BMC. The OOB switches are 1 GbE because this traffic is console, firmware, and power control.

### A second cluster

Give the next cluster the next free `/11` that does not overlap this one, `10.96.0.0/12`, `10.244.0.0/16`, or any prefix the wide-area network already routes. Clusters that might later be connected with ClusterMesh or Submariner need different pod ranges and different Service ranges. Overlapping ranges work until the day you connect the clusters. They fail on that day.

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

The packet keeps its pod address. The node forwards it because that node owns the destination `/24`. The reply can take a different spine than the request. That is expected. The switches are forwarding packets. They are not keeping a firewall session.

Pods in the same rack still pass through a leaf switch unless the CNI delivers them on the node itself. Do not add a layer-2 link between servers to shorten that path.

### Pod to Service

The Service address is virtual. On the source node, kube-proxy or the eBPF program picks an endpoint and rewrites the destination (DNAT). The packet that enters the leaf switch is already addressed to a **pod IP**. The switches have no routes for Service addresses, and they should not.

At this size, iptables kube-proxy is the wrong way to move packets. It installs a few rules per Service and a few per endpoint, on **every** node, and reloads that set when EndpointSlices change. Kubernetes 1.37 still defaults to iptables. Set the mode explicitly:

| Datapath | Use it when | At 2,000 nodes |
| --- | --- | --- |
| Cilium or Calico eBPF, kube-proxy removed | You pick the CNI | The packet path does not walk a rule list. This is the reference |
| kube-proxy `nftables` | You keep kube-proxy. Needs kernel 5.13+ | The supported successor. Faster rule updates, and the gain shows up once Services reach the tens of thousands |
| kube-proxy `iptables` | Not at this size | It is the default in 1.37 so an upgrade does not change the backend under a running cluster. Set `nftables` or eBPF explicitly |
| kube-proxy `ipvs` | Existing clusters only | Deprecated. Disabled by default in v1.40, removed in v1.43. It was the old scale escape hatch and never covered every Service edge case |

Use EndpointSlices either way. One classic Endpoints object per Service creates needless API traffic once a Service has more than a handful of backends. A slice holds 100 backends by default.

SIG-Scalability’s published threshold is **250 endpoints per Service**, and 10,000 Services in the whole cluster. That Services figure is for the 5,000-node limit. Smaller clusters are expected to stay proportionally under it. A single Service that selects all 2,000 nodes is outside that limit. Metrics, logs, and DNS agents should be DaemonSets, without a Service in front of all 2,000 pods.

### Traffic in and out of the cluster (north-south)

North-south means traffic that enters or leaves the cluster. East-west means traffic between pods inside the cluster.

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

Advertising one virtual IP from all 2,000 nodes looks even, and it fails in practice. Return traffic often arrives at a node that does not hold the connection-tracking entry, so the connection resets. You also cannot plan capacity for the edge if every node is an edge. Use anycast only for the ingress group, not for every node.

**Outbound traffic is the case that usually surprises enterprise security teams.** If every node rewrites its source address to its own loopback, the campus firewall needs 2,000 source rules, and those rules change every time a rack is added. Send outbound traffic that must cross the firewall through an egress gateway (Cilium’s, or a small NAT pool). Give the security team those few addresses.

Pod-to-pod traffic stays on the leaf-spine network. It does not pass through the firewall. Source NAT belongs on the egress tier. If every internal flow is rewritten, policy and audit logs see the node instead of the pod, and the node spends a connection-tracking entry on traffic the switches could have routed.

Split the NAT across more than one gateway. One gateway pair is one connection-tracking table and one bandwidth limit for 2,000 nodes. Cloud NAT has the same shape: each gateway has a connection cap and a bandwidth ramp. One NAT per zone is a starting point, and a cluster that opens many connections still outgrows it. Spread egress-gateway nodes across racks the same way the control plane is spread, and give the security team that short prefix.

Across three rooms, or three cloud zones, a Service that picks endpoints at random sends most flows across the spine (and, in cloud, across a zone boundary). `trafficDistribution: PreferClose` keeps a client on a local endpoint when one exists. It does not change the CIDR plan.

### MTU

Native routing adds no tunnel header. **1,500 bytes on every hop** is the right default.

Jumbo frames are a storage optimization. They are safe only when the NIC, both leaf switches, every spine, the border, and the firewall all use the same size. One hop left at 1,500 bytes drops the large packets. The symptom is that some TCP connections work and large transfers hang. If the platform requires VXLAN or Geneve, subtract the tunnel overhead from the pod MTU, and record that value before the first DaemonSet is rolled out. VXLAN is about 50 bytes. Nutanix Flow's Geneve header is 58 bytes. Both are defined in [What Geneve is](01-data-center-concepts.md#what-geneve-is).

---

## BGP, without MLAG

What a switch, a router, a static route, and BGP are is in [What BGP is](01-data-center-concepts.md#what-bgp-is). VLAN, VXLAN, Geneve, and the leaf-spine shape are on that same page. This section is the ASN plan for this fabric.

### Why the servers are not bonded into one switch

MLAG would make the two leaf switches look like one Ethernet switch, so the server could bond both cables into a single link. This design does not do that. Each server is a router with two separate uplinks, and BGP is how both uplinks stay in use.

| Role | ASN | Peers with | Advertises |
| --- | --- | --- | --- |
| Border pair | 65000 | Firewalls and all spines | Default into the fabric; VIP and rack aggregates out |
| All spines | 65100 | Leaves and borders. Spines do not peer with each other | Whatever eBGP learned; equal AS-path length is what makes ECMP |
| Each leaf | 65201–65300, unique | Its servers and all four spines | The rack `/26` loopback aggregate, plus pod `/24`s for nodes on this rack |
| Servers in a rack | 65401–65450, one ASN per rack | The two leaves only | The node `/32` and, via the CNI, the node’s pod `/24` |

Advertise the **node’s `/24`**, not a `/32` for each pod. About 2,000 prefixes is the design goal. One route per pod would be about 220,000 routes. That fills the route table on a small top-of-rack switch, and it does not help, because every address in a node’s block already uses that node as its only next hop.

Run BFD on the server-to-leaf sessions. BFD is a fast keepalive. Without it, a dead leaf switch stays in the ECMP set until the BGP hold timer expires, and about half of the flows are dropped until then.

The CNI’s BGP speaker (Cilium’s BGP control plane, Calico, or FRR) is the process that announces the pod prefix. Do not also run a second agent that announces the same prefix.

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
| Nodes | 5,000 | Inside the tested limit |
| Pods in the cluster | 150,000 | 2,000 × 110 = 220,000 is **over** the pod ceiling if every node is full. Plan on ~75 pods/node average, or the network is fine and the control plane is not |
| Pods per node | 110 | Matches the `/24` |
| Containers | 300,000 | Two containers per pod at full packing also exceeds it |
| Services in the cluster | 10,000 at the 5,000-node limit | Stay well under this. The threshold doc says smaller clusters should stay proportionally lower |
| Endpoints per Service | 250 | Do not build a 2,000-member Service |

The pod-count row is the limit teams miss. The **network** design supports 110 pods on all 2,000 nodes. The **published control-plane limit** does not. Plan for a lower average density, or accept that the cluster is outside the configuration upstream tests.

Other settings that matter at this size, none of them optional:

- **NodeLocal DNSCache** on every node. Without it, CoreDNS receives every search-path query (`ndots: 5`) from every pod. `ndots: 5` means one lookup is tried against several suffixes before it is treated as a final name.
- **CoreDNS and other addons** need more CPU and memory than their small-cluster defaults. Otherwise they crash and restart while the cluster still looks available. The large-cluster page calls this out. Give cluster-critical addons the `system-cluster-critical` or `system-node-critical` priority class.
- **Move Events to a second etcd** if API latency grows after the cluster is busy. That growth is an etcd disk and watch problem. It is not a spine problem.
- **Set NetworkPolicy default-deny** in application namespaces. The CNI enforces the policy on each node. The cost is rule evaluation on the node, not memory on the leaf switch, as long as the policy stays in the CNI.
- **Join nodes in batches.** A thousand kubelets registering at once overloads the API server. The same batching advice upstream gives for cloud quotas applies to your own API server.

---

## DNS, conntrack, and watch load

These failures are on the node or the API server. The symptoms look like a network problem, but the spine switches are not busy.

### DNS

Every pod with the default `ndots: 5` turns one lookup into several queries. Most of those queries are “name does not exist” answers for the search suffixes. Every one of them goes to CoreDNS if nothing on the node caches it. At tens of pods per node and 2,000 nodes, that query rate is what takes DNS down.

- Run **NodeLocal DNSCache** as a DaemonSet. It answers from the node and forwards the queries it cannot answer. It also avoids the failure where UDP queries to the CoreDNS ClusterIP collide in the connection-tracking table and clients see intermittent timeouts.
- Give CoreDNS more CPU than the small-cluster manifest, set `system-cluster-critical`, and autoscale on CPU. Cache negative answers so a broken upstream is not asked once per pod.
- Point NodeLocal at more than one CoreDNS pod. A single upstream replica is a single point of failure, and the cache will send every miss to it.

### Conntrack

Service DNAT, and any NAT you did not remove, both create connection-tracking entries. When `nf_conntrack_count` reaches `nf_conntrack_max`, new connections fail and existing ones keep working. That looks like a random application bug.

| Knob | Starting point for this cluster | Watch |
| --- | --- | --- |
| `nf_conntrack_max` | `1048576` on ordinary nodes | Raise it on ingress and egress nodes; each entry is on the order of a few hundred bytes of kernel memory |
| `nf_conntrack_buckets` | about `max / 4` | A tiny bucket count means the table is large and every lookup is slow |
| Insert failures | — | `insert_failed` / table-full drops in the conntrack stats, not just NIC drops |

These are starting points, not a service target. A node running a service mesh or a busy ingress holds two entries for many flows, one in the sidecar and one on the node. Read the counter after a real traffic test, and then set the sysctl.

### Watches

EndpointSlice updates, NetworkPolicy, and pod status all fan out to agents on every node.

- Prefer narrow NetworkPolicy selectors. One policy that selects every pod makes every policy agent process every pod update.
- A DaemonSet does not need a Service in front of all 2,000 pods. The published line is 250 endpoints per Service. A Service with 2,000 members is past it.
- Node lease renewal is already about 200 writes per second at 2,000 nodes, because each node renews once every 10 seconds, before any workload changes. That load is on the API server and etcd. It is why adding the nodes all at once stalls while the network itself is fine.

---

## What people get wrong at this size

| Mistake | What you see | What to do instead |
| --- | --- | --- |
| One VLAN for all servers | Address-resolution broadcasts and a rack outage affect the whole building | Route between racks. Keep any layer-2 domain inside one rack |
| Pod CIDR `/16` | Node 257 stays `NotReady` with no pod CIDR, or the install refuses it | Reserve a `/12` before the first install |
| iptables kube-proxy | Node CPU and latency rise as Services are added | Use an eBPF datapath or kube-proxy `nftables` |
| One VIP advertised from every node | Connections reset at random | Use an ingress group of a few dozen nodes |
| Control plane in one rack | One rack power strip takes the etcd majority with it | Place the five control-plane nodes in five racks |
| Management traffic on the data leaf | You cannot reach the BMCs during the outage you needed them for | Use separate 1 GbE switches and a separate routing table (VRF) |
| Overlay with MTU left at 1500 on both the pod and the network | Large writes hang, and a small request still works | Use native routing, or set a lower pod MTU and record it |
| Same pod CIDR on more than one cluster | Works until the clusters are connected | Use a unique `/11` per cluster |
| Storage replication on the 25 GbE NICs | Uplinks fill, API heartbeats drop, and nodes become `NotReady` | Use a second NIC and a storage VRF, or eight spines |

---

## Overlay, if the platform insists

OpenShift’s default OVN-Kubernetes, and several RKE2 defaults, use an overlay (Geneve or VXLAN). The switches then route only **node loopbacks**. Pod prefixes stay inside the tunnel. That is a valid 2,000-node design:

- The spines hold about 50 rack summaries instead of 2,000 pod routes. That is a smaller routing table. It is not a reason to choose an overlay.
- Every pod packet costs CPU on the node, and the pod MTU has to be smaller than the network MTU.
- NetworkPolicy still works. The CNI enforces it, not the leaf switch.
- You still need the same racks, the same pair of leaf switches, and the same VIP and egress design. The overlay does not remove the leaf-spine network.

Prefer native BGP when you choose the CNI yourself. Use the overlay when the platform’s support statement requires it, and record the MTU in the same change as the CNI.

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

If the building network is already an EVPN/VXLAN overlay, do not put a second VXLAN tunnel on top of it. You would pay the CPU cost and the MTU reduction twice. Either peer BGP to the leaf and let the building network carry the pod prefix, or use the CNI overlay and keep pod addresses off the underlay switches. When the nodes are virtual machines, or the switches are a cloud VPC, those cases are in [When the 2,000 nodes are virtual machines](03-virtual-nodes.md).

---

## A GPU or RDMA cluster is a second fabric

If a large share of the 2,000 nodes are GPU hosts, they usually need a second network: InfiniBand, or a lossless Ethernet (RoCE), for GPU collectives (NCCL) and for storage. Do not turn on priority flow control (PFC) and explicit congestion notification (ECN) across this Kubernetes network to carry that traffic. Build a second set of switches and a second NIC, and keep Kubernetes pod traffic on the Ethernet network in this document. If both kinds of traffic share the leaf switches, a microservice rollout can congest a training job, and the leaf has to be operated as a storage switch.

---

## Build order

1. **Address management.** Enter the `/11`, the per-rack `/26` blocks, the switch loopbacks, and the VIP range. Mark `10.66.0.0`–`10.79.255.255` as reserved.
2. **OOB first.** Confirm that every BMC and every switch management port answers before any 100G link is up. The leaf-spine network will be reconfigured more than once.
3. **Spines and one pilot pair of racks.** Confirm that every leaf sees four equal BGP paths, and that disconnecting one spine does not take the rack offline.
4. **Two servers in different pilot racks.** Confirm that pod `/24` blocks are assigned, that pod traffic between the racks works without NAT, that NodeLocal DNS works, and that a default-deny NetworkPolicy works.
5. **Control plane** in five racks. Confirm that the API VIP moves when one control-plane node is powered off, and that etcd stays healthy through a leaf reboot.
6. **Ingress and egress.** The security team’s firewall rules should name the VIP and the egress addresses, not “the cluster subnet.”
7. **A traffic test.** Send pod-to-pod traffic between the pilot racks, and watch leaf packet drops, the BGP session count, and API server latency.
8. **The remaining racks, in batches.** Check cabling per rack. There are 400 links between racks and 4,000 server links. Check light levels and BGP session state for each rack as it is added, rather than for the whole building at the end.

---

Videos for VLAN, leaf-spine, BGP, addresses, and the rest are in [Videos](01-data-center-concepts.md#videos).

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
- [Cilium routing](https://docs.cilium.io/en/stable/network/concepts/routing/) — tunnel mode is the default (VXLAN UDP 8472, or Geneve UDP 6081). Native routing requires the underlying network to forward pod addresses. AWS ENI mode is native routing and does not use the tunnel.
- [Cilium AWS ENI](https://docs.cilium.io/en/stable/network/concepts/ipam/eni/) — pod addresses come from the VPC. Tunnel routing is not available in this IPAM mode.
- [Cilium chained with the AWS VPC CNI](https://docs.cilium.io/en/stable/installation/cni-chaining-aws-cni/) — the VPC CNI allocates addresses, Cilium's tunnel stays off, and Cilium enforces policy.
- [Enabling Flow Virtual Networking on AHV](https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/) — Geneve encapsulation; underlay MTU above 1,500, with a published recommendation of 1,600 to 9,000.
- [Nutanix Bible, Flow Virtual Networking](https://www.nutanixbible.com/) — VLAN-backed subnets are layer-2 on the physical VLAN. Overlay subnets use Geneve UDP 6081 between AHV hosts. Geneve overhead is 58 bytes, and the default guest MTU on those subnets is 1,442.
