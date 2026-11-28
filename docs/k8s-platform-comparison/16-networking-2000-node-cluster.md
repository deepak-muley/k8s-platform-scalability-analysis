# Networking a 2,000-node Kubernetes cluster

**Audience:** platform and network engineers sizing one cluster of about 2,000 nodes. Terms such as rack unit, OOB, and CIDR are defined in the [glossary](glossary.md).  
**Scope:** how to size the stack (addresses, packet path, edge, DNS), then a concrete on-prem leaf-spine network for bare-metal servers. A later section covers the same 2,000 nodes as virtual machines (Nutanix AHV, KVM, AWS EC2) with Cilium on a platform VLAN, VXLAN, or VPC. This is not a comparison of CNI products, and it is not a multi-cluster fleet design.  
**Snapshot:** November 2026. Kubernetes scale numbers below are from the upstream large-cluster page (v1.37) and the SIG-Scalability thresholds. Re-check both before you buy switches or reserve a VPC.

This is a **reference design**. Every CIDR and port count follows from the assumptions in the next section. Use the layout as a reference. Do not reuse these IP prefixes until your address-management team confirms they are unused.

---

## TLDR

- **2,000 nodes is inside the upstream node limit** (tested to 5,000 nodes, 150,000 pods, and 110 pods per node). The network fails first if those nodes share one VLAN, or if the pod address block is too small.
- **Build a routed leaf-spine network (a Clos).** Use 50 racks, two leaf switches per rack, and four spine switches. Each server connects to both leaf switches and exchanges routes with BGP. BGP is dynamic routing: the devices announce the addresses they own, and they withdraw the announcement when a link fails. A plain-language account is in [What BGP is](#what-bgp-is). Servers in different racks do not share one Ethernet broadcast domain.
- **A default pod `/16` with a `/24` per node only covers 256 nodes.** This design uses `10.80.0.0/12`, which holds 4,096 node blocks of `/24`.
- **Replace iptables kube-proxy** with an eBPF datapath (Cilium or Calico) or with kube-proxy `nftables` mode. IPVS is deprecated (off by default in v1.40, removed in v1.43). Run NodeLocal DNSCache on every node. Do not create a Service that selects all 2,000 nodes. The published limit is about 250 endpoints per Service.
- **Keep the cluster in one building, or in one cloud region.** If the nodes are split across two sites, build two clusters. The out-of-band network (OOB) uses its own switches. That network reaches each server's BMC, the small controller on the motherboard that stays on when the operating system is off. [What a BMC is](#what-a-bmc-is) explains it. Virtual machines do not each have a BMC cable. Their hosts still do.
- **The rack drawing is bare metal.** If the 2,000 nodes are VMs on AHV, KVM, or EC2, the physical cables follow the hosts, and Cilium runs inside the VMs. See [When the 2,000 nodes are VMs](#when-the-2000-nodes-are-vms).

Read [Layers](#layers) for one check at each layer, from the pod down to the cable. Plain-language videos for those topics are in [Videos](#videos). Start with the first one.

---

## Layers

Read this from the top down. The top is what a pod sees. The bottom is the cable and the path out of the building. On bare metal there is no hypervisor row. On EC2 the switch and router rows are Amazon's VPC, which you do not cable.

```mermaid
flowchart TB
  k8s[Kubernetes]
  cilium[Cilium]
  os[Operating system]
  hv[Hypervisor — only when the node is a VM]
  vlan[VLAN or platform tunnel]
  metal[Bare-metal host]
  sw[Leaf and spine switches]
  edge[Border routers and firewall]
  k8s --> cilium --> os --> hv --> vlan --> metal --> sw --> edge
```

| Layer | What to get right at 2,000 nodes |
| --- | --- |
| Kubernetes | One `/24` per node inside a pod `/12`. Service range must not overlap. Stay near 110 pods per node. Do not put all 2,000 nodes behind one Service. Keep ingress to a small set of nodes. Place the five control-plane nodes on five hosts. |
| Cilium | Cilium gives each node its pod block. Use BGP when the network will route those blocks. Use Cilium's VXLAN tunnel when the network only delivers node-to-node traffic. Do not add that tunnel on top of a platform tunnel. Set the pod MTU below the network MTU. Prefer eBPF over iptables kube-proxy. |
| Operating system | Size the connection-tracking table. Run a DNS cache on every node. Join nodes in batches so the API server is not flooded. |
| Hypervisor | Present only when the node is a VM (AHV, KVM, or EC2). Cables and racks follow hosts, not VMs. Keep the control-plane VMs on different hosts. The hypervisor's VLAN or VXLAN is the row below, not a second Cilium. |
| VLAN or platform tunnel | This is the network the node NIC sits on. Do not put 2,000 nodes in one VLAN. A platform VXLAN or Geneve already hides VM addresses from the physical switches. [What Geneve is](#what-geneve-is). Private ranges (`10.0.0.0/8`, `172.16.0.0/12`) must not overlap the pod or Service blocks. |
| Bare-metal host | One node is one server, or one host runs many node VMs. Two data ports go to the leaf switches. The BMC port goes to the out-of-band network and stays up when the operating system is down. |
| Leaf and spine switches | These boxes route. BGP is how they learn each node's addresses. Two leaf switches per rack, four spines, and no single VLAN across the building. The spine runs out of ports before it runs out of bandwidth. |
| Border routers and firewall | This is the path in and out. Learn a default route here. Publish a few ingress and egress addresses, not 2,000 node addresses. Pod-to-pod traffic stays on the leaf-spine network. |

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

A **1U server** is one complete computer that fills one of those slots. In this design it contains the CPUs, memory, local disk, two 25 GbE data ports, one 1 GbE port for the BMC, and power supplies. The BMC is the motherboard's management controller, described in [What a BMC is](#what-a-bmc-is). One 1U server runs one kubelet. It is one node.

**40 x 1U** means 40 of those servers in one rack. Forty is an assumption for this design, not a rule that a rack holds 40 machines. A 42U rack is not filled with 42 servers, because the switches, power strips, and cable management use some of the height. The leaf switch also has 48 downstream ports, and using 40 of them leaves 8 free. The arithmetic is then 2,000 servers / 40 = 50 racks, which fits the spine switches chosen above.

A longer definition, including 2U servers and power limits, is in the [glossary](glossary.md#why-the-network-design-says-40-x-1u).

This rack count is for bare metal, where one node is one server. When the nodes are virtual machines, a host runs many nodes, and the leaf switches connect to the hosts. That layout is in [When the 2,000 nodes are VMs](#when-the-2000-nodes-are-vms).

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

### How to read /24, /16, and the rest

An IPv4 address is four numbers separated by dots, each from 0 to 255. `10.80.1.25` is one address. The four numbers together are 32 bits. The number after the slash says how many of those bits are fixed. The bits that are left free are what you use to number machines inside the block.

**A smaller number after the slash is a larger block.** A `/16` contains many `/24`s. A `/24` does not contain a `/16`.

The count is a power of two:

```text
addresses in the block = 2 ^ (32 − slash)
```

You do not need to memorize every row. Memorize three landmarks, then double or halve.

| Slash | What is free | Addresses | How to remember it |
| --- | --- | --- | --- |
| `/32` | Nothing | 1 | One machine. `10.64.0.1/32` is only `10.64.0.1`. |
| `/24` | The last number, 0–255 | 256 | The first three numbers stay fixed. |
| `/16` | The last two numbers | 65,536 | 256 × 256. The first two numbers stay fixed. |
| `/8` | The last three numbers | 16,777,216 | The first number stays fixed. `10.0.0.0/8` is every address that starts with 10. |

Each step of 1 in the slash doubles or halves the block. A `/25` is half of a `/24` (128). A `/23` is two `/24`s (512). Eight steps is a factor of 256, which is why a `/16` holds 256 copies of a `/24`.

**A `/24` in this design.** `10.80.0.0/24` is the addresses `10.80.0.0` through `10.80.0.255`. That is 256 addresses, and Kubernetes gives the whole block to one node. The next node gets `10.80.1.0/24`, which is `10.80.1.0` through `10.80.1.255`. A `/24` does not hold 256 pods. A few addresses at the ends are reserved for the network itself, so the usable pod count is lower. The upstream limit used here is 110 pods on that node.

**A `/16` in this design.** `10.65.0.0/16` is `10.65.0.0` through `10.65.255.255`. That is 65,536 addresses. It is 256 separate `/24`s (`10.65.0.0/24`, `10.65.1.0/24`, and so on up to `10.65.255.0/24`). This plan uses that `/16` for Service addresses, not for nodes. If it were split into node blocks of `/24`, it would cover 256 nodes, not 65,536 pods.

**The pod block is a `/12`.** `10.80.0.0/12` runs from `10.80.0.0` through `10.95.255.255`. Free bits are 32 − 12 = 20, and 2^20 is 1,048,576 addresses. The number of `/24`s inside it is 2^(24 − 12) = 4,096. That is why this cluster can have 2,000 nodes with a spare `/24` for replacements. The same slash on any other starting address is the same size. `172.16.0.0/12` is also 1,048,576 addresses. The slash decides the count. The starting address decides which numbers those are.

On a traditional office LAN, the first and last addresses of a block are reserved (the network number and the broadcast), so people say a `/24` has 254 usable hosts. That subtraction is for that kind of LAN. It is not a reason to remember 254 instead of 256. Remember 256, then subtract the few reserved addresses for the specific use.

### Private address ranges

A private address is an address for use inside a network you operate. Routers on the public internet do not forward these ranges. Two companies can both use `10.1.1.1`. Those two networks cannot be connected to each other until one of them renumbers, because both sides would claim the same address.

These three ranges are the private ranges defined by RFC 1918:

| Range | Slash | Addresses | Where this design uses it |
| --- | --- | --- | --- |
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | 16,777,216 | The whole cluster reservation. `10.64.0.0/11` is a slice of this range. |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | 1,048,576 | The out-of-band network, `172.20.0.0/16`. `172.20` is inside the private range. `172.15` and `172.32` are not. |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | 65,536 | Not used here. This is the block a home router usually hands out. |

Three other ranges look internal and are not these private ranges:

- `127.0.0.0/8` is localhost. `127.0.0.1` means "this machine." It is never a node or a pod address.
- `169.254.0.0/16` is the address a machine assigns itself when it cannot get one from DHCP. It is a symptom of a missing address, not a block you allocate.
- Everything else that is assigned to someone is a public address. This design does not put the cluster on public addresses. The company still has to confirm that the chosen `10.x` slice is free inside the company, because other teams may already be using other parts of `10.0.0.0/8`.

The same rules are in the [glossary](glossary.md#how-to-count-addresses-in-a-slash).

### The mistake that stops the install

`kube-controller-manager` divides the cluster CIDR into equal node blocks of `--node-cidr-mask-size-ipv4` (default **/24**) and gives one block to each node. It does not pack pods tightly into the remaining addresses. A `/24` has 256 addresses. A `/16` contains 256 such blocks, so a `/16` covers 256 nodes, not 65,536 pods. The counting rule is in [How to read /24, /16, and the rest](#how-to-read-24-16-and-the-rest).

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

### IPv6, if you turn on dual-stack

Enable dual-stack when the cluster is created. Adding IPv6 later is, in practice, a new cluster.

IPv6 node blocks are **/64**, not `/24`. The mask may be at most 16 bits longer than the cluster prefix, so the pod prefix must be **/48 or shorter**. A `/52` contains 4,096 `/64`s, the same node count as the IPv4 `/12`.

| Family | Pods | Services | Node block |
| --- | --- | --- | --- |
| IPv4 | `10.80.0.0/12` | `10.65.0.0/16` | `/24` |
| IPv6 example | `fd64:80::/52` | `fd64:65::/112` | `/64` |

Generate a real unique local address (ULA, RFC 4193) instead of copying `fd64`. If two sites copy this example and you later connect those clusters, their IPv6 addresses will overlap.

Bare-metal dual-stack nodes need kubelet `--node-ip` set to both addresses. Cloud-provider logic will not fill that in.

### What a BMC is

**BMC** means **baseboard management controller**. It is a small computer on the server motherboard, separate from the CPUs that run the operating system and Kubernetes. It has its own Ethernet port. It stays powered as long as the power supplies are plugged in, including when the main operating system is switched off, has crashed, or has not been installed.

From that controller you power the machine on or off, open its console, mount an install image, read the hardware sensors, and update firmware. The 1 GbE cable in this design, the one that is not a 25 GbE data cable, is the BMC's cable. It plugs into the out-of-band switch described next.

Dell iDRAC, HPE iLO, Lenovo XClarity Controller, and Cisco CIMC are vendor names for this same controller. IPMI is the older protocol a tool uses to talk to it. Redfish is the newer protocol. The controller is the BMC. The protocol is how you send it commands.

A virtual machine does not have a BMC. The physical host it runs on does. On EC2, the instance serial console is the service AWS offers in place of that cable.

The same definition is in the [glossary](glossary.md#bmc).

### Out-of-band network (OOB)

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

Jumbo frames are a storage optimization. They are safe only when the NIC, both leaf switches, every spine, the border, and the firewall all use the same size. One hop left at 1,500 bytes drops the large packets. The symptom is that some TCP connections work and large transfers hang. If the platform requires VXLAN or Geneve, subtract the tunnel overhead from the pod MTU, and record that value before the first DaemonSet is rolled out. VXLAN is about 50 bytes. Nutanix Flow's Geneve header is 58 bytes. Both are defined in [What Geneve is](#what-geneve-is).

---

## BGP, without MLAG

### What BGP is

A switch and a router do different jobs. In this building the leaf and spine boxes do both.

A **switch** forwards traffic inside one Ethernet network. It learns which cable a machine is on. That is the internal job: machines on the same LAN.

A **router** forwards traffic from one IP network to another. It looks up the destination address in a routing table and hands the packet to the next hop. That is the job at the edge of a site, where the site meets the outside, and it is also the job between racks here. A packet from a server in rack 3 to a server in rack 40 is routed at the leaf, routed at a spine, and routed at the far leaf. The hardware is sold as a switch. The decision it makes for that packet is a routing decision.

The routing table can be filled in two ways.

A **static route** is a line a person configures and leaves in place. It is appropriate for a few paths that rarely change, such as the firewall's route to the cluster summary. A server replacement or a leaf reboot leaves that line unchanged until someone edits it. With 2,000 servers, that edit cannot be done by hand in time.

**Dynamic routing** means the devices tell each other which address blocks they can reach, and they take back the announcement when they no longer can. The tables follow the links that are up.

**BGP is dynamic routing.** The name is Border Gateway Protocol. ISPs use it to exchange routes on the public internet. This cluster uses the same protocol inside the building, on private numbers that are not announced outside. Other dynamic protocols exist, including OSPF and IS-IS. This design uses BGP so that each server can announce the single pod block it owns, and each leaf can announce the rack.

The announcements in this design are:

1. The server tells its two leaf switches "I own this node address and this pod `/24`." The speaker on the server is Cilium, Calico, or FRR.
2. The leaf tells all four spines "this rack can reach these addresses."
3. The spines tell the other leaves, so a packet can be sent toward the right rack.
4. The border switches tell the firewall a summary of the cluster, and they learn a default route from the firewall. The default route is the path out of the building.

A leaf reboot withdraws that leaf's announcements. Traffic uses the server's other uplink. No one changes a static route to make the failover happen.

Cilium's tunnel mode, used for many of the [virtual-machine layouts](#when-the-2000-nodes-are-vms), does not need this conversation. The platform only has to deliver packets between the node VMs. BGP is required for the bare-metal design, and for a VM design that routes pod addresses natively.

A shorter copy of this definition is in the [glossary](glossary.md#bgp). Geneve, VXLAN, and the other names used beside BGP are in [What Geneve and the other names mean](#what-geneve-and-the-other-names-mean).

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

## What Geneve and the other names mean

These are the words this document uses next to BGP. Each one is a definition you can read on its own.

### Geneve

Geneve puts one packet inside another packet. The name is Generic Network Virtualization Encapsulation.

The inner packet is the one the pod or the VM sent. It still has the pod address or the VM address. The outer packet is a UDP packet addressed to the other node, or to the other hypervisor. Switches and routers in between only have to deliver that outer packet. They do not need a route for the address on the inside.

VXLAN does this same job with a different envelope. Use Geneve or VXLAN when the network under you can carry traffic between nodes and cannot, or should not, learn every pod address. The bare-metal reference in this document does not use either envelope. It routes the pod address with BGP.

Cilium's tunnel mode can use VXLAN or Geneve. VXLAN is the default, on UDP port **8472**. Geneve is UDP port **6081**. Nutanix Flow Virtual Networking uses Geneve between AHV hosts, also on UDP 6081. Open vSwitch on KVM more often uses VXLAN for the same purpose.

The envelope takes bytes out of the packet. A VXLAN header is about **50 bytes**. Nutanix documents Flow's Geneve header as **58 bytes**, which is why those guest VMs are given an MTU of 1,442 (1,500 minus 58). If Cilium then adds its own tunnel inside that guest, subtract about 50 bytes again. One tunnel is the normal choice. Two tunnels means two headers.

### VXLAN

VXLAN means Virtual Extensible LAN. It is the other common envelope for the same idea as Geneve. The node or the hypervisor wraps the original packet in UDP and sends it to a tunnel endpoint on the far side. That endpoint is a VTEP. The far VTEP removes the outer packet and delivers the inner one.

A VLAN keeps machines separate by a tag on an Ethernet frame, and the machines still share one switched network. VXLAN and Geneve carry that separation across a routed network, so the physical switches do not have to hold one VLAN for every group of pods or VMs.

### Overlay and underlay

The **underlay** is the network that actually forwards the packet you can see on the cable: host addresses, switch addresses, and the routes for those addresses.

The **overlay** is the tunnel on top of that. Pod addresses, or VM addresses, live in the overlay. The underlay only sees the outer UDP packet.

Native routing has no overlay. The pod address is on the underlay, which is why BGP has to advertise it.

### Clos

A Clos is the shape of the leaf-spine network in this document. Every leaf switch connects to every spine switch. Leaves do not connect to each other. Spines do not connect to each other. A packet from one rack to another goes up to any spine and back down. The name comes from Charles Clos, who described this pattern. "Leaf-spine" and "Clos" are the same layout in this document.

### ECMP

ECMP means equal-cost multi-path. BGP has learned more than one path of the same length, so the device uses all of them. A server with two leaf switches sends traffic on both uplinks. A leaf with four spines sends traffic to all four. If one path is withdrawn, the others remain.

### eBGP and ASN

eBGP is the form of BGP used between two participants that have different ASNs. An ASN is the number BGP uses as that participant's name. In this design the numbers are private (65000 and up). They identify the border, the spines, each leaf, and each rack of servers. They are not announced on the public internet.

### BFD

BFD means bidirectional forwarding detection. It is a fast "are you still there" between two BGP neighbors. BGP's own timer is slow. Without BFD, a dead leaf stays in the ECMP set until that timer expires, and about half of the flows are dropped during the wait.

### MLAG

MLAG means multi-chassis link aggregation. It makes two physical switches look like one Ethernet switch, so a server can bond both cables into a single link. This design does not do that. Each server is a router with two BGP sessions instead of one bonded Ethernet link.

### eBPF

eBPF is a way to run a small program inside the Linux kernel when a packet arrives. Cilium uses it to decide where the packet goes and to apply network policy. The packet does not walk a long list of iptables rules. That is why this design prefers Cilium's eBPF path at 2,000 nodes.

### kube-proxy, iptables, nftables, and IPVS

kube-proxy is the Kubernetes program that turns a Service address into a pod address. It does that rewrite on the node that sent the packet.

It can store the rewrite rules in three Linux facilities:

- **iptables** walks a list of rules. The list grows with every Service and every pod, on every node. That is the default in Kubernetes 1.37, and it is the wrong choice at this size.
- **nftables** is the replacement. It updates the rules faster once there are tens of thousands of Services.
- **IPVS** is an older alternative. Kubernetes has deprecated it. It is off by default in v1.40 and removed in v1.43.

Cilium's eBPF path can do this rewrite without kube-proxy.

### Conntrack

Conntrack is the kernel's table of flows it has rewritten. When kube-proxy or an egress NAT changes an address, the kernel remembers the flow so the reply can be changed back. The table is on the node. It is not on the spine. When the table is full, new connections fail and existing ones keep working.

### DNAT, SNAT, and VRF

**DNAT** changes the destination address. That is what happens to a Service address on the source node. The packet that reaches the leaf is already addressed to a pod.

**SNAT** changes the source address. An egress gateway does this so the firewall sees a few source addresses instead of one per node.

A **VRF** is a separate routing table on a router or a switch. The out-of-band network is in its own VRF so a BMC address is not advertised into the pod network.

The same definitions are in the [glossary](glossary.md#geneve).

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

If the building network is already an EVPN/VXLAN overlay, do not put a second VXLAN tunnel on top of it. You would pay the CPU cost and the MTU reduction twice. Either peer BGP to the leaf and let the building network carry the pod prefix, or use the CNI overlay and keep pod addresses off the underlay switches.

---

## When the 2,000 nodes are VMs

The rack drawing earlier in this document is bare metal. One Kubernetes node is one physical server, and that server has its own cables to the leaf switches. This section is the other case. The 2,000 nodes are virtual machines. Each VM runs one kubelet. A hypervisor runs many of those VMs on one physical host.

The examples below are Nutanix AHV, Linux KVM, and AWS EC2. The same split applies to a vSphere port group or an NSX segment. Cilium, inside each VM, is the Kubernetes network. The platform under the VMs provides a VLAN, its own VXLAN or Geneve tunnel, or a cloud VPC.

### What stays the same

The Kubernetes limits do not change because the node is a VM.

- You still have 2,000 kubelets. The pod block is still a `/12` with a `/24` per node. The Service block is still sized for Service objects. The [IP plan](#ip-plan) is the pod and Service plan.
- DNS, connection tracking, and the 250-endpoint Service limit are still node and API problems. The [DNS and conntrack section](#dns-conntrack-and-watch-load) still applies.
- Ingress is still a small group of nodes, on the order of 16, not all 2,000.
- etcd still needs low latency. Two data centers, or two cloud regions, are still two clusters. Two availability zones in one AWS region are one cluster. Two AHV hosts in one building are one cluster.

### What changes

The physical network no longer has 2,000 server cables.

- A leaf switch port connects to a **host**, not to a VM. If each host runs 20 node VMs, 2,000 VMs are 100 hosts. Those 100 hosts are what you count for rack space and switch ports. The VM size sets the density. A 4 vCPU VM packs more nodes onto a host than a 16 vCPU VM. A GPU VM often packs one or two per host, which brings the host count back toward the bare-metal rack count.
- The node IP comes from the platform address pool (a Prism subnet, a KVM bridge subnet, or an AWS subnet). It is not a `/32` loopback you assign on the server. That node subnet must not overlap `10.80.0.0/12` or `10.65.0.0/16`.
- A `/21` holds 2,048 addresses. After the gateway and the addresses a cloud subnet reserves, it does not leave a useful spare for 2,000 VMs. Use a `/20`, or several smaller subnets.
- A VM does not have its own BMC cable. The host still has a BMC, on the out-of-band network, and you still want that network separate from VM traffic. The VM console is Prism, the KVM host, or the EC2 serial console.
- The failure domain you plan for is the host. Losing one host takes every VM on it. The five control-plane VMs go on five hosts. On EC2, spread them across availability zones.

### Two networks, one in front of the other

Cilium does not replace the platform network. A packet from one pod to a pod on another host crosses both.

```mermaid
flowchart LR
  podA[Pod on VM A]
  ciliumA[Cilium in VM A]
  plat[Platform network]
  ciliumB[Cilium in VM B]
  podB[Pod on VM B]

  podA --> ciliumA --> plat --> ciliumB --> podB
```

The platform network is one of these:

- A **VLAN**. The hypervisor places the VM's virtual NIC on a VLAN. If the two VMs are on different hosts, the frame goes out the host's physical NIC onto that VLAN. The physical switches see the VM's MAC address and the VM's IP address.
- A **platform tunnel**. AHV Flow Virtual Networking encapsulates VM traffic in Geneve. A KVM host can do the same with Open vSwitch VXLAN. The physical switches then see the host's IP address, not the VM's MAC address.
- A **VPC**, on EC2. You do not configure a VLAN. The instance gets an address from a subnet, and the VPC route table delivers instance-to-instance traffic.

Cilium then does one of two jobs on top of that:

- **Tunnel mode**, which is Cilium's default. Cilium encapsulates pod packets in VXLAN (UDP port **8472**) or Geneve (UDP port **6081**) between the node VMs. The platform only has to deliver traffic between the VMs. It does not learn pod routes. This is the mode with the fewest requirements on the platform network.
- **Native routing.** Cilium does not add a tunnel. The platform must have a route for each node's pod `/24`, with the node VM as the next hop. Use this when the platform will actually carry those routes. Do not turn it on just because a VLAN exists.

Use one tunnel, not two. If the platform already encapsulates the VM traffic, do not add Cilium's tunnel on top unless you have set the MTU for both headers and you have a reason for the second one. If the platform is a plain VLAN or a VPC that only routes VM addresses, Cilium's tunnel is the one tunnel, and that is the usual choice.

### Which Cilium mode matches the platform

| Platform network | What the switches or VPC see | Cilium mode | What you open or route |
| --- | --- | --- | --- |
| AHV or KVM VLAN for the node VMs | VM MAC and VM IP, on that VLAN | Tunnel (VXLAN) | UDP 8472 between the node VMs. Pod MTU about 50 bytes below the VM NIC MTU |
| AHV Flow overlay, or KVM/OVS VXLAN between hosts | Host IP only. VM traffic is already tunneled | Native routing, if you install pod routes. Otherwise a second tunnel | Pod `/24` routes via each VM, or a second MTU cut if you keep Cilium's tunnel |
| AWS EC2, Cilium cluster-pool IPAM | Instance IP. Pods are inside the VXLAN | Tunnel (VXLAN) | UDP 8472 between the node security groups, both directions. Subnet sized for instances, not for pods |
| AWS EC2, Cilium ENI IPAM | Pod IPs are VPC addresses | Native routing only. Tunnel mode is not available with ENI IPAM | One VPC address per pod, or a prefix delegation. Same shortage as the [VPC CNI table](#when-the-switches-are-a-cloud-vpc) |

### Nutanix AHV

AHV is Nutanix's hypervisor. Each VM NIC attaches to a subnet on an AHV virtual switch.

**VLAN-backed subnet.** VMs on the same subnet are on one layer-2 network. Traffic between VMs on the same host stays inside the host. Traffic between hosts leaves on the physical NIC as ordinary Ethernet. The leaf switches learn a MAC address per VM. Two thousand VM MAC addresses on one VLAN is the same broadcast problem as two thousand bare-metal servers on one VLAN. Split the node VMs across several subnets when you can. Run Cilium in VXLAN tunnel mode so the leaf switches do not also have to carry 2,000 pod prefixes. Allow UDP 8472 between the node VMs. If the VM NIC MTU is 1,500, set the pod MTU to about 1,450.

**Flow Virtual Networking overlay.** This is a separate AHV feature. Each host encapsulates VM traffic in Geneve and sends it to the other host on UDP 6081. The physical network only needs to route the AHV host IPs. Nutanix documents the Geneve overhead as 58 bytes. The guest MTU advertised to those VMs is **1,442** by default (1,500 minus 58), unless you raise it. The physical switches and the AHV virtual switch that carries this east-west traffic need a larger MTU than 1,500, and both should be set to the same value. Nutanix's enablement guide recommends a range of 1,600 to 9,000. The Nutanix Bible gives 1,558 as the minimum that fits the 58-byte header, and 9,000 as the preferred size.

If the node VMs sit on that overlay, Cilium's own tunnel is a second encapsulation. The guest MTU is already 1,442, and a Cilium VXLAN header of about 50 bytes leaves a pod MTU around 1,390. Prefer one of these instead of stacking the tunnels:

- Put the node VM NICs on a VLAN-backed subnet and use Cilium's VXLAN tunnel. The physical network carries VM IPs. Cilium carries pod IPs. One tunnel.
- Keep the Flow overlay and use Cilium native routing. The Flow virtual router knows the subnet you created for the VM NICs. It does not know the pod `/12` until something installs a route for each node's `/24` toward that VM. If those routes are not there, pod traffic is dropped. In that case use the VLAN-backed subnet and Cilium's single tunnel instead.

Flow's network controller runs on Prism Central, and enabling it has its own Prism Central size. That size is in [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md). It is not the size of the Kubernetes nodes.

### KVM

KVM is the Linux hypervisor. You build the network the VMs plug into. A Linux bridge or Open vSwitch is the virtual switch.

If the bridge is attached to a physical VLAN, the result matches the AHV VLAN case. Cilium in the VM uses VXLAN. The physical switches see VM MAC addresses. Do not put all 2,000 VMs on one bridge that is also bridged out to one VLAN.

If Open vSwitch, or a Linux VXLAN interface, already tunnels between the KVM hosts, the physical network sees host IPs. That host tunnel is the platform tunnel. Run Cilium in native routing mode only when each host or each VM has routes for the other nodes' pod blocks. Otherwise you have two tunnels. Pick one. Record the MTU from a packet between two VMs on different hosts before you set the pod MTU.

### AWS EC2

An EC2 instance is the Kubernetes node. You do not cable racks for the instances. AWS places the hosts. You size subnets, security groups, and quotas.

The VPC is the platform network. There is no VLAN ID for you to assign. Each instance gets one or more addresses from a subnet. Security groups are the firewall on the instance's elastic network interface.

**Cilium with its own pod block (cluster-pool IPAM) and VXLAN.** This matches "the platform carries node traffic, Cilium carries pod traffic." The subnet needs about one address per instance, plus spare, not 110 addresses per node. A `/20`, or a `/22` in each availability zone, is the right starting size for 2,000 instances. Allow UDP 8472 between the node security groups in both directions. The pod `/12` is not a route in the VPC route table. Pods that talk to the internet or to other VPCs still need an egress path. The instance security group sees the instance address, not the pod address. Pod policy is Cilium's NetworkPolicy.

**Cilium ENI IPAM.** Cilium asks AWS for addresses and puts them on extra network interfaces. Pods are reachable as ordinary VPC addresses. Tunnel mode does not work in this IPAM mode. The address budget is the same problem as the AWS VPC CNI row in the next section: 2,000 nodes at 110 pods do not fit in one `/16`. Use this when you want the VPC, security groups, and flow logs to see pod addresses.

**Do not run both pod networks.** The AWS VPC CNI and a Cilium tunnel should not both be assigning pod addresses. Cilium has a chaining mode that leaves addressing to the VPC CNI and turns Cilium's tunnel off, so Cilium can enforce policy on those VPC addresses. That is one address plan, not two.

Raise the instance vCPU quota, the address quota, and the load-balancer quota before the scale test. A load balancer aimed at all 2,000 instances pays for 2,000 health checks. Put ingress on a small group of instances.

### Control plane and ingress, on VMs

Place the five control-plane VMs on five hosts. On AHV, use host anti-affinity so the scheduler cannot land two of them on one host. On EC2, spread them across availability zones. On KVM, pin them to five hosts yourself. Powering off one host must leave etcd with a majority.

Do not live-migrate several etcd members at the same time. One migration is a short latency bump. Several at once can look like a network partition.

Keep the ingress and egress VMs on different hosts as well. A single host that runs the whole ingress group is one failure for every request into the cluster.

### Checks before you add the rest of the VMs

1. The node subnet, the pod `/12`, and the Service range do not overlap.
2. The Cilium tunnel port is open from every node VM to every other node VM. For the default VXLAN mode that port is UDP 8472.
3. The pod MTU is lower than the VM NIC MTU by the Cilium tunnel overhead. On a Flow overlay guest, start from the guest MTU of 1,442, not from 1,500, if you also tunnel in Cilium.
4. A pod on one host reaches a pod on another host. The reply can take a different path. That is expected.
5. Power off one host. The VMs on the other hosts stay Ready, and etcd still has a majority.
6. A default-deny NetworkPolicy drops a pod-to-pod flow. A platform firewall rule on the VM address does not do that job when Cilium is tunneling, because the platform does not see the pod address.

---

## When the switches are a cloud VPC

This section is the cloud's own address model, including the AWS VPC CNI. EC2 instances that use Cilium as the CNI are in [When the 2,000 nodes are VMs](#when-the-2000-nodes-are-vms).

The block sizes are the same. The router, and the way the design fails, are different.

| Model | Where pod addresses come from | What exhausts first at 2,000 nodes |
| --- | --- | --- |
| GKE VPC-native alias IPs | A secondary range, one block per node | The secondary range. Default max-pods 110 consumes a `/24` per node, so a `/13` holds 2,048 nodes and a `/12` holds 4,096. GKE can add a discontiguous pod range later; kubeadm cannot. Still start large |
| GKE node primary range | The subnet primary | 4 addresses are reserved in every primary range. One `/21` is 2,044 usable — enough for 2,000 nodes and almost no replacement churn. One subnet per zone is the better split: a `/22` is about 1,020 usable, which covers ~700 nodes in that zone |
| AWS VPC CNI | The subnet, one address per pod, or a `/28` prefix per delegation chunk | The subnet and the instance’s ENI budget. 2,000 × 110 addresses does not fit a single `/16`, the usual primary VPC CIDR. Prefix delegation, extra CIDRs, IPv6, or an overlay CNI is the way out. Check the current ENI table for the instance type; it is per SKU |
| Azure CNI, traditional | The VNet subnet, one address per pod | The same subnet exhaustion |
| Azure CNI Overlay, or any overlay on top of the cloud | A pod CIDR that is not taken from the VNet | Node count and the overlay MTU, not the VNet size. Use this when the VNet addresses are already allocated |

Quotas other than CIDRs still stop a 2,000-node create: instance vCPU, addresses in use, load balancers, and route or security-group rules. Raise them before the scale test, and add nodes in batches. The upstream large-cluster page lists those quotas because they fail before the kubelet does.

A cloud load balancer aimed at all 2,000 nodes pays for 2,000 health checks on each listener. Put ingress on a small node pool. That is the same idea as the 16-node ingress group in the on-prem design.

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

## Videos

One video per topic. Watch them in this order. The first one is the general networking picture. The rest match a section of this document.

| Watch this | Video |
| --- | --- |
| Switches, routers, and how a packet moves | https://youtu.be/ejzVUectnc4 |
| A static route | https://www.youtube.com/watch?v=z9e-6BATm0A |
| BGP, and why it is the dynamic protocol used here | https://www.youtube.com/watch?v=wxL5q9Nut74 |
| Slash sizes, including `/24` and `/16` | https://www.youtube.com/watch?v=BWZ-MHIhqjM |
| Private address ranges | https://www.youtube.com/watch?v=s1NLnxEULfw |
| VLANs | https://www.youtube.com/watch?v=x-QNtpD4_UU |
| Leaf and spine | https://www.youtube.com/watch?v=ZrYCcH3q4sY |
| VXLAN, the overlay tunnel | https://www.youtube.com/watch?v=YNqKDI_bnPM |
| BMC, iDRAC, and IPMI | https://www.youtube.com/watch?v=zKNclfwJiBc |
| Kubernetes pods, Services, CNI, kube-proxy, and conntrack | https://www.youtube.com/watch?v=mA6MqUb_htA |
| Cilium | https://www.youtube.com/watch?v=slJP_CS5XcE |
| DNS inside the cluster | https://www.youtube.com/watch?v=dz9S7R8r5gw |
| A VPC, for nodes that are EC2 instances | https://www.youtube.com/watch?v=hiKPPy584Mg |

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
- [Cilium routing](https://docs.cilium.io/en/stable/network/concepts/routing/) — tunnel mode is the default (VXLAN UDP 8472, or Geneve UDP 6081). Native routing requires the underlying network to forward pod addresses. AWS ENI mode is native routing and does not use the tunnel.
- [Cilium AWS ENI](https://docs.cilium.io/en/stable/network/concepts/ipam/eni/) — pod addresses come from the VPC. Tunnel routing is not available in this IPAM mode.
- [Cilium chained with the AWS VPC CNI](https://docs.cilium.io/en/stable/installation/cni-chaining-aws-cni/) — the VPC CNI allocates addresses, Cilium's tunnel stays off, and Cilium enforces policy.
- [Enabling Flow Virtual Networking on AHV](https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/) — Geneve encapsulation; underlay MTU above 1,500, with a published recommendation of 1,600 to 9,000.
- [Nutanix Bible, Flow Virtual Networking](https://www.nutanixbible.com/) — VLAN-backed subnets are layer-2 on the physical VLAN. Overlay subnets use Geneve UDP 6081 between AHV hosts. Geneve overhead is 58 bytes, and the default guest MTU on those subnets is 1,442.
