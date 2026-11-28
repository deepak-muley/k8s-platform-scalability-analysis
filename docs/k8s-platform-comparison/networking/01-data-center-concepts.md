# Data center networking concepts

This page defines the words used in the 2,000-node design. Rack counts, switch-port counts, and the address numbers are in [Networking one cluster of 2,000 bare-metal nodes](02-bare-metal-2000-nodes.md). The case where those nodes are virtual machines is in [When the 2,000 nodes are virtual machines](03-virtual-nodes.md). One consideration per layer, from the pod down to the cable, is in the [folder index](README.md#layers).

A shorter copy of each term is in the [glossary](../glossary.md).

---

## A switch and a router

A **switch** forwards traffic inside one Ethernet network. It learns which cable a machine is on. Machines on the same LAN use that job to reach each other.

A **router** forwards traffic from one IP network to another. It looks up the destination address in a routing table and hands the packet to the next hop. That is the job at the edge of a site, where the site meets the outside. It is also the job between racks in this design. A packet from a server in one rack to a server in another rack is routed at the first leaf, routed at a spine, and routed at the far leaf. The hardware is sold as a switch. The decision it makes for that packet is a routing decision.

The leaf and spine boxes in the bare-metal design do both jobs. Inside a rack they can switch. Between racks they route.

---

## VLAN

A VLAN is a separate Ethernet network that shares the same physical switches.

On an Ethernet LAN, a machine finds another machine by broadcasting a question: who has this address? Every machine on that LAN hears the question. The set of machines that hear each other's broadcasts is one broadcast domain.

A VLAN puts a number, called a tag, on each Ethernet frame. The tag is 12 bits, so the numbers that are used run from 1 to 4094. Frames that carry the same tag are one broadcast domain. Frames that carry a different tag are a different broadcast domain, even when they travel the same cable and the same switch. A machine in VLAN 10 does not hear a broadcast from VLAN 20. A packet from VLAN 10 to VLAN 20 is forwarded by a router.

Operators use VLANs so one switch can serve several groups, such as servers, storage, and management, without a separate switch for each group.

A VLAN is the wrong way to connect 2,000 Kubernetes nodes to each other. If those servers are in one VLAN, every broadcast is heard by all of them. The switches remember every server's Ethernet address. A misbehaving NIC can flood the building. The bare-metal design does not put the servers in one VLAN. Each server is routed, and a packet between racks is an IP packet that the leaf looks up in a routing table. A VLAN, when one is used at all, stays inside one rack, or it is the network a hypervisor presents to a virtual machine's network card. That second use is covered in [When the 2,000 nodes are virtual machines](03-virtual-nodes.md).

---

## Leaf-spine

A leaf-spine network is two rows of switches.

The **leaf** row is where servers plug in. In a rack, the leaf switches sit at the top, so a leaf is also called a top-of-rack switch. The bare-metal design uses two leaf switches per rack. Each server has one cable to each leaf.

The **spine** row is where the leaves plug in. Servers do not plug into a spine. A spine connects leaves to each other.

Every leaf has a cable to every spine. Leaves do not have cables to other leaves. Spines do not have cables to other spines. A packet from a server in rack 3 to a server in rack 40 goes up from that rack's leaf to any spine, then down to the leaf in rack 40.

```mermaid
flowchart TB
  fw[Firewall and campus routers]
  border[Border switches]
  spine[Spine switches]
  leaf[Leaf switches, two per rack]
  srv[Servers]
  fw --- border --- spine --- leaf --- srv
```

The drawing is one column so it fits on a page. In the building, every leaf connects to every spine. There is no cable from leaf to leaf, and no cable from spine to spine.

This shape is a Clos network, named for Charles Clos, who described the pattern. In this pack, "leaf-spine" and "Clos" mean this layout.

An older building uses one core switch, or a pair of core switches, and every rack connects only to that core. The building then depends on that one place. Adding a rack means finding a free port on the core. A leaf-spine network grows on two axes. Adding servers means adding a leaf, until the spines run out of ports. Adding bandwidth between racks means adding another spine and cabling every leaf to the new spine. The bare-metal design uses four spines. Why four is enough, and why a 64-port spine does not fit this cluster, is in [Spine port count is the real limit](02-bare-metal-2000-nodes.md#spine-port-count-is-the-real-limit). How much server bandwidth the uplinks can carry is in [Oversubscription](02-bare-metal-2000-nodes.md#oversubscription).

The leaf and spine switches in that design route with BGP. They do not extend one VLAN across the building.

---

<a id="what-bgp-is"></a>

## Static routes, dynamic routing, and BGP

The routing table can be filled in two ways.

A **static route** is a line a person configures and leaves in place. It fits a few paths that rarely change, such as the firewall's route to a summary of the cluster. A server replacement or a leaf reboot leaves that line unchanged until someone edits it. With 2,000 servers, that edit cannot be done by hand in time.

**Dynamic routing** means the devices tell each other which address blocks they can reach, and they take back the announcement when they no longer can. The tables follow the links that are up.

**BGP is dynamic routing.** The name is Border Gateway Protocol. ISPs use it to exchange routes on the public internet. This cluster uses the same protocol inside the building, on private numbers that are not announced outside. Other dynamic protocols exist, including OSPF and IS-IS. This design uses BGP so that each server can announce the single pod block it owns, and each leaf can announce the rack.

The announcements in the bare-metal design are:

1. The server tells its two leaf switches "I own this node address and this pod `/24`." The speaker on the server is Cilium, Calico, or FRR.
2. The leaf tells all four spines "this rack can reach these addresses."
3. The spines tell the other leaves, so a packet can be sent toward the right rack.
4. The border switches tell the firewall a summary of the cluster, and they learn a default route from the firewall. The default route is the path out of the building.

A leaf reboot withdraws that leaf's announcements. Traffic uses the server's other uplink. No one changes a static route to make the failover happen.

The private ASN numbers, and the choice to advertise one `/24` per node, are in [BGP, without MLAG](02-bare-metal-2000-nodes.md#bgp-without-mlag).

Cilium's tunnel mode, used for many of the [virtual-machine layouts](03-virtual-nodes.md#when-the-2000-nodes-are-vms), does not need this conversation. The platform only has to deliver packets between the node VMs. BGP is required for the bare-metal design, and for a VM design that routes pod addresses on the underlay.

---

## How to read /24, /16, and the rest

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

The full reservation, and the reason a default `/16` stops the install, are in the [IP plan](02-bare-metal-2000-nodes.md#ip-plan).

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

The same rules are in the [glossary](../glossary.md#how-to-count-addresses-in-a-slash).

---

<a id="what-geneve-and-the-other-names-mean"></a>

## VXLAN, Geneve, and how they differ from a VLAN

A VLAN separates machines with a tag, and the switches still see the machines' Ethernet addresses. VXLAN and Geneve do a different job. They put the original packet inside a UDP packet and send that UDP packet across a routed network. The switches in the middle only see the outer addresses. They do not learn the addresses of the pods or the VMs on the inside.

Use VXLAN or Geneve when the network under you can carry traffic between nodes and cannot, or should not, learn every pod address. The bare-metal reference routes the pod address with BGP and uses neither envelope.

| | VLAN | VXLAN | Geneve |
| --- | --- | --- | --- |
| What it is | A tag on an Ethernet frame | A UDP envelope around the original packet | A UDP envelope around the original packet, with room for extra header fields |
| What the switches in the middle see | The machine's Ethernet address, inside that VLAN | The outer IP address of the tunnel endpoint | The outer IP address of the tunnel endpoint |
| Tag or port | VLAN ID 1–4094 | UDP **8472** in Cilium. The port in the VXLAN standard is UDP 4789. Cilium's default is 8472 | UDP **6081** |
| Where this pack uses it | Not as one VLAN for all 2,000 nodes. A hypervisor may put VM NICs on a VLAN | Cilium's default tunnel, and often KVM or Open vSwitch | Nutanix Flow between AHV hosts, and Cilium if you select Geneve |

<a id="what-geneve-is"></a>

### Geneve

Geneve puts one packet inside another packet. The name is Generic Network Virtualization Encapsulation.

The inner packet is the one the pod or the VM sent. It still has the pod address or the VM address. The outer packet is a UDP packet addressed to the other node, or to the other hypervisor. Switches and routers in between only have to deliver that outer packet. They do not need a route for the address on the inside.

Cilium's tunnel mode can use VXLAN or Geneve. VXLAN is the default. Nutanix Flow Virtual Networking uses Geneve between AHV hosts, on UDP 6081.

The envelope takes bytes out of the packet. A VXLAN header is about **50 bytes**. Nutanix documents Flow's Geneve header as **58 bytes**, which is why those guest VMs are given an MTU of 1,442 (1,500 minus 58). If Cilium then adds its own tunnel inside that guest, subtract about 50 bytes again. One tunnel is the normal choice. Two tunnels means two headers.

### VXLAN

VXLAN means Virtual Extensible LAN. It is the other common envelope for the same idea as Geneve. The node or the hypervisor wraps the original packet in UDP and sends it to a tunnel endpoint on the far side. That endpoint is a VTEP. The far VTEP removes the outer packet and delivers the inner one.

### Overlay and underlay

The **underlay** is the network that actually forwards the packet you can see on the cable: host addresses, switch addresses, and the routes for those addresses.

The **overlay** is the tunnel on top of that. Pod addresses, or VM addresses, live in the overlay. The underlay only sees the outer UDP packet.

Native routing has no overlay. The pod address is on the underlay, which is why BGP has to advertise it.

---

## What a BMC is

**BMC** means **baseboard management controller**. It is a small computer on the server motherboard, separate from the CPUs that run the operating system and Kubernetes. It has its own Ethernet port. It stays powered as long as the power supplies are plugged in, including when the main operating system is switched off, has crashed, or has not been installed.

From that controller you power the machine on or off, open its console, mount an install image, read the hardware sensors, and update firmware. The 1 GbE cable in the bare-metal design, the one that is not a 25 GbE data cable, is the BMC's cable. It plugs into the out-of-band switch.

Dell iDRAC, HPE iLO, Lenovo XClarity Controller, and Cisco CIMC are vendor names for this same controller. IPMI is the older protocol a tool uses to talk to it. Redfish is the newer protocol. The controller is the BMC. The protocol is how you send it commands.

A virtual machine does not have a BMC. The physical host it runs on does. On EC2, the instance serial console is the service AWS offers in place of that cable.

**Out of band** means a management network that is separate from application traffic. The design's addresses for that network, `172.20.0.0/16`, are in [Out-of-band network (OOB)](02-bare-metal-2000-nodes.md#out-of-band-network-oob).

The same definition is in the [glossary](../glossary.md#bmc).

---

## Other names used next to these

### ECMP

ECMP means equal-cost multi-path. BGP has learned more than one path of the same length, so the device uses all of them. A server with two leaf switches sends traffic on both uplinks. A leaf with four spines sends traffic to all four. If one path is withdrawn, the others remain.

### eBGP and ASN

eBGP is the form of BGP used between two participants that have different ASNs. An ASN is the number BGP uses as that participant's name. In this design the numbers are private (65000 and up). They identify the border, the spines, each leaf, and each rack of servers. They are not announced on the public internet.

### BFD

BFD means bidirectional forwarding detection. It is a fast "are you still there" between two BGP neighbors. BGP's own timer is slow. Without BFD, a dead leaf stays in the ECMP set until that timer expires, and about half of the flows are dropped during the wait.

### MLAG

MLAG means multi-chassis link aggregation. It makes two physical switches look like one Ethernet switch, so a server can bond both cables into a single link. The bare-metal design does not do that. Each server is a router with two BGP sessions. The reason, and the ASN table, are in [Why the servers are not bonded into one switch](02-bare-metal-2000-nodes.md#why-the-servers-are-not-bonded-into-one-switch).

### eBPF

eBPF is a way to run a small program inside the Linux kernel when a packet arrives. Cilium uses it to decide where the packet goes and to apply network policy. The packet does not walk a long list of iptables rules. That is why the design prefers Cilium's eBPF path at 2,000 nodes.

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

The same definitions are in the [glossary](../glossary.md#geneve).

---

## Videos

One video per topic. Watch them in this order. The first one is the general networking picture. The rest match a section of this folder.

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
