# Glossary

Plain definitions for terms used in this pack. Each entry is a definition you can read on its own. Longer accounts of VLAN, VXLAN, leaf-spine, and BGP are in [Data center networking concepts](networking/01-data-center-concepts.md). The rack counts and address plan are in the [bare-metal design](networking/02-bare-metal-2000-nodes.md). The comparison docs use the platform terms.

---

## Racks and servers

### Rack

A rack is the metal cabinet that holds servers, switches, and power strips. A common full-height data-center rack is **42U** tall and 19 inches wide between the mounting rails. Some racks are taller (45U or 48U) and some are half-height. “42U” is a height, not a rule that the rack must contain 42 computers.

### Rack unit (U, 1U, 2U)

**U** means rack unit. It is a unit of height, not a kind of computer. One U is **1.75 inches (44.45 mm)**.

A **1U server** is one complete computer whose case occupies one of those slots. A **2U server** occupies two slots, so a rack holds about half as many of them. GPU servers are often 2U or taller because the GPUs, power supplies, and fans need the space.

### What is inside a 1U server

A 1U server in the [network design](networking/02-bare-metal-2000-nodes.md) is one physical machine and one Kubernetes node. It is purchased as a whole server. You do not fill an empty slot with separate parts on install day.

A typical general-purpose unit contains:

- One or two CPUs and a bank of memory.
- A boot disk, or a small set of local disks.
- Two **25 GbE** network ports for application traffic. GbE means gigabit Ethernet. 25 GbE is 25 gigabits per second.
- One **1 GbE** port that connects only to the management controller.
- Power supplies.
- A **BMC** (defined below), which stays powered when the main operating system is off.

### Why the network design says 40 x 1U

**40 x 1U** means 40 of those 1U servers in one rack. Forty is a planning assumption in that document. It is not a standard rack size.

The count is 40 rather than 42 for three reasons:

1. The rack is 42U, and the servers are not the only equipment in it. Two leaf switches, one out-of-band switch, power strips, and cable management use some of the height.
2. The leaf switch in that design has 48 ports facing the servers. Using 40 ports leaves 8 free, so a replacement server or a small amount of growth fits on the same switch.
3. 2,000 servers ÷ 40 servers per rack = 50 racks. Two leaf switches per rack is 100 leaf switches. Four spine switches with 128 ports each can connect those 100 leaves and still have spare ports. The server count and the switch size are chosen together.

If the servers are 2U, or if power and cooling can only feed about 20 machines, the same 2,000 servers need about 100 racks and 200 leaf switches. The spine switches then run out of ports. That limit is described in the network design under spine port count.

### PDU

A PDU is a power distribution unit. It is the power strip mounted in the rack. Each server plugs into a PDU. If one rack loses power, every server in that rack goes down together, which is why the Kubernetes control plane is spread across several racks.

### NIC

A NIC is a network interface card. It is the port, or the card that provides the port, that a server uses to send packets. “2 × 25 GbE” means the server has two 25-gigabit ports.

### DAC and AOC

A DAC is a direct-attach copper cable. An AOC is an active optical cable. Both are short, pre-made cables used inside one rack, from a server to the leaf switch. Longer runs between racks use fiber that is installed in the building, not these short cables.

---

## The physical network

### Leaf, spine, and Clos

A **leaf** switch (also called a top-of-rack switch, or **ToR**, when it sits at the top of the rack) is the switch the servers plug into. Servers in one rack share a pair of leaf switches. Servers do not plug into the spine.

A **spine** switch sits above the leaves. Every leaf has one link to every spine. Spines do not connect to servers, and spines do not connect to each other.

A **Clos** is this shape of network: a leaf stage and a spine stage, with every leaf connected to every spine. The name comes from Charles Clos, who described the topology. Traffic from a server in rack 3 to a server in rack 40 goes up to any spine and back down. There is no single switch in the middle that all traffic must cross.

A **border** switch (or border leaf) is the pair that connects this Clos to the rest of the building: the firewall and the campus routers. Application servers do not plug into the border.

How this shape grows, and why it is used instead of one core switch, is in [Leaf-spine](networking/01-data-center-concepts.md#leaf-spine).

### OOB (out of band)

**Out of band** means a management network that is separate from the network that carries application traffic. It has its own switches and its own IP addresses.

You use it to power a server on or off, open a console, update firmware, or log into a switch when the data network is broken. If management ran on the same switches as application traffic, a bad data-network change would also take away the path you need to fix it.

In the network design, each rack has a 1 GbE OOB switch. Those rack switches connect to a pair of aggregation switches. 1 GbE is enough because this network carries console and power-control traffic, not application data.

### BMC

**BMC** means **baseboard management controller**. It is a small computer built onto the server motherboard, separate from the CPUs that run Kubernetes. It has its own network port, and it stays powered as long as the server is plugged in, including when the main operating system is off, crashed, or not installed yet.

You use it to do the jobs that have to work before the operating system does:

- Power the server on or off, or power-cycle it.
- Open a console, which is the screen and keyboard of the machine, from another computer.
- Mount an install image and load the operating system.
- Read health sensors and update firmware.

The 1 GbE port labeled for management on the back of the server is this controller's port. In the [bare-metal design](networking/02-bare-metal-2000-nodes.md#out-of-band-network-oob) that cable goes to the out-of-band switch, not to the leaf switches that carry pod traffic. If the data network is broken, the BMC is still reachable. The longer account is in [What a BMC is](networking/01-data-center-concepts.md#what-a-bmc-is).

Vendors sell the same function under their own names. Dell calls it **iDRAC**, HPE calls it **iLO**, Lenovo calls it **XClarity Controller**, and Cisco calls it **CIMC**. In this pack those names all mean the BMC.

A virtual machine does not have one. The physical host the VM runs on does. On EC2 the closest equivalent is the instance serial console, which AWS provides. It is not a cable you pull to a management switch.

**IPMI** is the older protocol for talking to a BMC. **Redfish** is the newer one. Both are ways to send the power, console, and firmware commands to that controller. The controller is the BMC. IPMI and Redfish are the languages a tool uses to speak to it.

### VRF

A VRF is a virtual routing and forwarding instance. It is a separate routing table on a router or switch. The OOB network is in its own VRF so a management address is not advertised into the network that pods use. A pod cannot reach a BMC by accident.

### Jump host

A jump host is a login machine that sits on the management network. An administrator connects to the jump host first, and from there connects to a BMC or a switch. The BMCs are not exposed directly to the office network.

### Oversubscription

Oversubscription is the ratio of bandwidth facing the servers to bandwidth leaving the rack. In the network design, 40 servers × 25 Gbps = 1,000 Gbps facing the servers, and 4 × 100 Gbps = 400 Gbps leaving the rack. The ratio is 1,000:400, which is **2.5:1**.

The ratio is a ceiling. It does not mean the servers are expected to fill those ports. Typical microservice traffic uses a small fraction of it. Storage replication on the same ports can fill it.

### Radix (port count)

Radix, in this pack, means how many ports a switch has. Adding a faster port does not add more ports. A spine with 64 ports cannot attach 100 leaf switches, even if every port is 100 GbE. That is why the design picks a 128-port spine.

### East-west and north-south

**East-west** traffic goes from one server, or one pod, to another inside the cluster. It stays on the Clos.

**North-south** traffic enters or leaves the cluster, through the border switches and the firewall. User requests and calls to systems outside the cluster are north-south.

### VLAN, L2, and broadcast domain

A **VLAN** is a virtual LAN. It is a way to split one physical Ethernet network into separate layer-2 networks.

**L2** means layer 2, Ethernet switching. Devices in one layer-2 network share a **broadcast domain**: a broadcast or an address-resolution request from one of them is seen by the others. Putting 2,000 servers in one VLAN makes those broadcasts a problem for the whole cluster. The network design keeps that domain inside one rack, and prefers routing instead of a shared VLAN. How the tag works, and how a VLAN differs from VXLAN and Geneve, is in [VLAN](networking/01-data-center-concepts.md#vlan).

### MLAG

MLAG is multi-chassis link aggregation. It makes two physical switches look like one switch, so a server can bond both uplinks into a single Ethernet link. This design does not use MLAG. Each server is a router with two separate uplinks. If one leaf switch reboots, the other uplink keeps the server reachable.

### Switch, router, and the routing table

A **switch** forwards traffic inside one Ethernet network. It learns which cable a machine is on by watching hardware addresses (MAC addresses). That is the job people mean by internal connectivity: machines on the same LAN.

A **router** forwards traffic between IP networks. It looks up the destination IP address in a routing table and sends the packet to the next router. People meet this job at the edge of a site, where the site meets an ISP. The same job happens between racks in this design, because the server, the leaf, and the spine are separate IP hops.

The leaf and spine boxes are sold as switches. In the bare-metal design they also route. A packet from rack 3 to rack 40 is routed at the leaf, routed again at a spine, and routed again at the far leaf. The box keeps the name "switch" because of its port count. The forwarding decision is the router's decision.

### Static route and dynamic routing

A **static route** is a line a person types into the routing table and leaves there. It says "to reach this block of addresses, send packets to that next device." It stays until someone edits it. It is a good fit for a handful of permanent paths, such as one default route to the firewall. It is a poor fit for 2,000 servers, because a replacement server or a failed link is wrong until a person updates every table that named it.

**Dynamic routing** means the devices tell each other which address blocks they can reach right now. When a link comes up, the announcement appears. When the link fails, the announcement is withdrawn. The tables follow the cables that are actually working.

### BGP

**BGP** (Border Gateway Protocol) is a dynamic routing protocol. It is the protocol the public internet uses between ISPs. This design uses that same protocol inside one building. The announcements stay on private autonomous-system numbers and are not sent to the public internet.

OSPF and IS-IS are other dynamic routing protocols. This design uses BGP because each server, each leaf, and each spine can be its own participant, and a server can announce the one pod block it owns.

In the bare-metal layout the conversation is:

1. The program on the server (Cilium, Calico, or FRR) tells the two leaf switches which node address and which pod `/24` that server owns.
2. Each leaf tells the four spines which addresses that rack can reach.
3. The spines tell the other leaves, so a packet can be forwarded toward the right rack.
4. The border switches tell the firewall a summary of the cluster, and they learn a default route, which is the path out of the building.

When a leaf reboots, BGP removes that leaf from the paths. The server still has the second leaf. Nobody edits a static route to make that happen.

On the [virtual-machine layout](networking/03-virtual-nodes.md#when-the-2000-nodes-are-vms), BGP is required when Cilium is in native-routing mode, because the platform has to learn each pod `/24`. In Cilium's tunnel mode the platform only delivers packets between the VMs, and it does not need a BGP session for the pod prefixes.

The numbers used for those sessions are in [BGP, without MLAG](networking/02-bare-metal-2000-nodes.md#bgp-without-mlag).

### ASN

An **ASN** is an autonomous system number. It is the identifier BGP uses for one routing participant. Private ASNs (65000 and up, in this design) are used inside the building and are not announced on the public internet.

### ECMP

**ECMP** is equal-cost multi-path. When several paths are equally good, traffic is spread across them. A server with two uplinks uses both. A leaf with four spines uses all four. BGP is what makes those paths look equally good, by giving them the same length.

### BFD

BFD is bidirectional forwarding detection. It is a fast keepalive between two routers. Without it, a dead leaf switch stays in the ECMP set until the BGP hold timer expires, and about half of the flows are dropped during that wait.

### Underlay

The underlay is the network that actually carries packets between machines: switches, cables, and the IP addresses on those links. An **overlay** is a tunnel carried on top of the underlay. In the bare-metal reference design, pod addresses are routed on the underlay, so there is no tunnel.

When the Kubernetes nodes are virtual machines, there can be two layers. The hypervisor or the cloud VPC is the underlay from Cilium's point of view. Cilium may then add its own tunnel for pod addresses. The [VM section](networking/03-virtual-nodes.md#when-the-2000-nodes-are-vms) says when that second tunnel is the right choice and when it is one tunnel too many.

### Hypervisor, VM, and vNIC

A **hypervisor** is the software that runs virtual machines on a physical host. AHV (Nutanix) and KVM (Linux) are hypervisors. AWS EC2 is the same idea operated as a service: you receive a virtual machine and you do not cable the host.

A **VM** used as a Kubernetes node runs one kubelet. Two thousand VMs are two thousand nodes. They are not two thousand physical servers.

A **vNIC** is the VM's virtual network port. It plugs into a virtual switch on the host. The physical switch sees that vNIC only when the platform extends it onto a VLAN. When the platform uses a tunnel, the physical switch sees the host's address instead.

### AHV virtual switch, VLAN-backed subnet, and Flow overlay

On AHV, a **virtual switch** is the host switch the VM NICs attach to. The default one is `vs0`.

A **VLAN-backed subnet** puts those NICs on a VLAN that also exists on the physical switches. VMs on that subnet share a broadcast domain across hosts.

**Flow Virtual Networking** is AHV's overlay. Each host wraps VM traffic in Geneve and sends it to the other host. The physical network routes host addresses. The guest is given a lower MTU because of that header. Details and the Cilium pairing are in the [VM section](networking/03-virtual-nodes.md#nutanix-ahv).

### VTEP

A VTEP is a virtual tunnel endpoint. It is the place a host encapsulates and decapsulates overlay traffic. On AHV Flow, each host is a Geneve VTEP. On Cilium's VXLAN mode, each Kubernetes node is a VTEP.

---

## IP addresses

### IP address and prefix

An IPv4 address is 32 bits. A prefix is a block of those addresses, written as an address, a slash, and a length, for example `10.80.0.0/24`. The length is how many bits are fixed. The remaining bits are free to vary. A **smaller length is a larger block.** A `/12` contains many `/24`s. A `/24` does not contain a `/12`.

| Prefix | Addresses in the block | How this pack uses it |
| --- | --- | --- |
| `/32` | 1 | One node loopback, a single host address |
| `/31` | 2 | One point-to-point link between two routers |
| `/26` | 64 | One rack’s loopbacks. 40 servers fit, with room left over |
| `/24` | 256 | One node’s pod block. Enough for the 110-pod-per-node limit |
| `/20` | 4,096 | All node loopbacks for this cluster |
| `/16` | 65,536 | Service addresses (ClusterIP) |
| `/12` | 1,048,576 | Pod addresses, divided into 4,096 node blocks of `/24` |
| `/11` | 2,097,152 | The whole reservation for one cluster, including space left unused |

**CIDR** is the name of this notation (Classless Inter-Domain Routing). “A pod CIDR” means the block Kubernetes uses for pod addresses.

### How to count addresses in a slash

The number of addresses is 2 raised to the power of the free bits. Free bits are 32 minus the slash. Worked examples, with the actual start and end addresses, are in [How to read /24, /16, and the rest](networking/01-data-center-concepts.md#how-to-read-24-16-and-the-rest).

Three counts are worth memorizing. Every other slash is a double or a half of the one next to it.

| Slash | Addresses | Memory |
| --- | --- | --- |
| `/32` | 1 | One machine |
| `/24` | 256 | The last number, 0 through 255, is free |
| `/16` | 65,536 | The last two numbers are free. 256 × 256 |
| `/8` | 16,777,216 | The last three numbers are free |

A `/16` holds 256 blocks of `/24`. A `/24` holds 256 individual addresses. A smaller slash number is a larger block.

### Private addresses

A private address is for a network you operate. The public internet does not route it. Two sites can use the same private address until the day those sites are connected. RFC 1918 defines three ranges:

| Range | Slash | Addresses |
| --- | --- | --- |
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | 16,777,216 |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | 1,048,576 |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | 65,536 |

`172.20.0.0` is private, because 20 is between 16 and 31. `172.32.0.0` is not. The cluster plan in this pack sits inside `10.0.0.0/8`. The out-of-band network sits inside `172.16.0.0/12`. `127.0.0.1` is localhost, this machine only. `169.254.0.0/16` is what a machine picks for itself when DHCP fails. Neither is a range you assign to nodes.

### Why a /24 per node only covers 256 nodes inside a /16

Kubernetes gives each node one fixed block, by default a `/24`. A `/16` contains 256 of those blocks, so it covers 256 nodes, not 65,536 pods packed tightly. The unused addresses inside one node’s `/24` cannot be given to another node. That is why the network design reserves a `/12` for pods: a `/12` contains 4,096 blocks of `/24`, which covers 2,000 nodes and leaves spare blocks for replacements.

### Loopback

A loopback address is an address configured on the server itself, not on a particular cable. Both of the server’s data ports use the same loopback. If one cable fails, the address is still reachable on the other port. In this design the loopback is a `/32`, a single address.

### Unnumbered

An unnumbered link has no IP subnet of its own. The server and the leaf switch identify the session by their loopbacks. This saves the large block of `/31` addresses that would otherwise be needed for 4,000 server uplinks.

### IPAM

IPAM is IP address management. It is the system of record for which prefixes are in use. NetBox is one product that does this. The network design’s prefixes are examples. They should be entered in IPAM only after someone confirms they do not overlap an existing network.

### NAT, SNAT, and DNAT

**NAT** is network address translation. The router rewrites the address on a packet.

**DNAT** changes the destination. Kubernetes does this for a Service: the packet arrives for a ClusterIP, and the node rewrites the destination to a pod IP before the packet leaves toward the network.

**SNAT** (source NAT, also called masquerade) changes the source. An egress gateway does this so outside systems see a few stable addresses instead of 2,000 node addresses.

### ClusterIP, VIP, and anycast

A **ClusterIP** is the virtual address of a Kubernetes Service. It is not configured on any switch. The node that sent the packet rewrites it, and the spines never see that address.

A **VIP** is a virtual IP. It is a real address that a small set of nodes advertise, such as the Kubernetes API or the ingress tier. Clients connect to the VIP, and routing delivers them to one of the nodes that advertised it.

**Anycast** means the same address is advertised from more than one place, and routing delivers the packet to the nearest advertisement. In this design that set is the ingress tier, on the order of 16 nodes, not all 2,000 nodes.

### MTU and jumbo frames

The **MTU** is the maximum transmission unit, the largest packet a hop will carry. Ethernet’s common MTU is **1,500 bytes**. A **jumbo frame** is a larger MTU, often about 9,000 bytes, used to make storage transfers more efficient. Every hop in the path has to agree. One hop left at 1,500 bytes drops the large packets, and the symptom is that small requests work and large transfers hang.

### Geneve

**Geneve** (Generic Network Virtualization Encapsulation) puts one packet inside another. The inner packet keeps the pod or VM address. The outer packet is UDP, addressed to the other node or the other hypervisor, on port **6081**. The network in between only routes that outer address.

VXLAN is the same idea with a fixed header, on UDP **8472** in Cilium. Geneve's header can carry extra fields, which is why Nutanix Flow uses it between AHV hosts and documents a **58-byte** overhead. A VXLAN header is about **50 bytes**. The pod MTU has to shrink by the header size. The bare-metal reference routes pod addresses with BGP and does not use either tunnel. The longer account is in [What Geneve and the other names mean](networking/01-data-center-concepts.md#what-geneve-and-the-other-names-mean).

### VXLAN

**VXLAN** (Virtual Extensible LAN) wraps the original packet in UDP and sends it to a tunnel endpoint, a **VTEP**, on the far node or hypervisor. The VTEP removes the outer packet. A VLAN separates machines with a tag on one switched network. VXLAN and Geneve carry that separation across a routed network.

### VPC, VNet, and ENI

A **VPC** (AWS, Google Cloud) or **VNet** (Azure) is the cloud account’s private network. It replaces the leaf-spine Clos. The same prefix math still applies: each node still needs its own block of pod addresses.

An **ENI** is an elastic network interface on AWS, an extra virtual NIC attached to an instance. The AWS VPC CNI is limited by how many ENIs and addresses the instance type allows.

### ULA

A ULA is a unique local address, the IPv6 equivalent of a private IPv4 block (`10.0.0.0/8` and similar). Each site generates its own. Two sites that copy the same example prefix will overlap if those clusters are later connected.

### Conntrack

Conntrack is the Linux connection-tracking table. When the node rewrites a packet with NAT, the kernel stores that flow so the reply can be rewritten back. If the table fills, new connections fail and existing ones keep working, which looks like an application bug. The table is on the node. It is not on the spine switch.

---

## Kubernetes words used next to the network

### Node, kubelet, pod

A **node** is one machine in the cluster. In the on-prem design, one node is one 1U server.

The **kubelet** is the agent on that machine. It registers the node and starts pods.

A **pod** is one or more containers that share a network address. The pod gets an address from the node’s block.

### Control plane, etcd, and quorum

The **control plane** is the set of machines that run the Kubernetes API. This design uses five of them.

**etcd** is the database those machines share. It holds the cluster’s objects. It needs a majority of its members to accept writes. Five members still have a majority if one rack is lost. Two members out of five do not. That majority is the **quorum**.

### CNI

A CNI is a container network interface plugin. It is the program that gives pods their addresses and enforces network policy. Cilium and Calico are two CNIs that can advertise the node’s pod block with BGP. Flannel is a CNI that usually uses an overlay instead.

### kube-proxy, iptables, nftables, IPVS, and eBPF

**kube-proxy** is the component that implements Service addresses on the node. It programs the kernel to rewrite ClusterIP packets to a pod address.

**iptables**, **nftables**, and **IPVS** are three Linux facilities kube-proxy can use to do that rewrite. iptables walks a list of rules and gets expensive as the number of Services grows. nftables is the current replacement. IPVS is an older alternative that Kubernetes is removing.

**eBPF** is a way to run small programs inside the kernel. Cilium and Calico can use it to do the same rewrite without kube-proxy’s rule list.

### Endpoint and EndpointSlice

An endpoint is one pod that can receive traffic for a Service. An **EndpointSlice** is a chunk of those endpoints, 100 per object by default. One Service that selects all 2,000 nodes is outside the published scalability limit of about 250 endpoints per Service.

### Ingress and egress

**Ingress** is traffic coming into the cluster, usually HTTP, terminated on a small group of nodes rather than on every node.

**Egress** is traffic leaving the cluster. An **egress gateway** is a small group of nodes that perform source NAT, so the firewall sees a few source addresses instead of one per node.

### DaemonSet and NetworkPolicy

A **DaemonSet** runs one pod on every node (or on a selected set). A log collector or a per-node DNS cache is usually a DaemonSet. It does not need a Service that lists all 2,000 pods.

A **NetworkPolicy** is a Kubernetes object that allows or denies traffic between pods. The CNI enforces it on the node. The leaf switch does not.

### CoreDNS, ndots, and NodeLocal DNSCache

**CoreDNS** is the DNS server inside the cluster. Pods resolve Service names through it.

**ndots** is a resolver setting. The default of 5 means a short name is tried against several search suffixes before it is treated as a final name. One application lookup becomes several queries, most of them “name does not exist.”

**NodeLocal DNSCache** is a cache that runs on each node. It answers those queries locally and only forwards a miss to CoreDNS.

---

## Platform comparison

### The products

| Name | What it is |
| --- | --- |
| **GKE** | Google Kubernetes Engine, Google Cloud’s managed Kubernetes. |
| **EKS** | Elastic Kubernetes Service, AWS’s managed Kubernetes. |
| **AKS** | Azure Kubernetes Service, Azure’s managed Kubernetes. |
| **OCP** | OpenShift Container Platform, Red Hat’s Kubernetes platform. |
| **ROSA** | Red Hat OpenShift Service on AWS, OpenShift operated on AWS. |
| **ARO** | Azure Red Hat OpenShift, OpenShift operated on Azure. |
| **ACM** | Advanced Cluster Management for Kubernetes, Red Hat’s product for managing many OpenShift clusters. |
| **ACS** | Advanced Cluster Security, Red Hat’s security product for those clusters. |
| **NKP** | Nutanix Kubernetes Platform. |
| **NCI** | Nutanix Cloud Infrastructure, the hypervisor and storage platform under Prism. It is not NKP. |
| **Rancher** | SUSE’s multi-cluster manager. It can manage clusters it created and clusters it imported. |
| **RKE2** | Rancher Kubernetes Engine 2, a Kubernetes distribution Rancher often installs. |
| **K3s** | A smaller Kubernetes distribution, often used at the edge. |
| **K8s** | An abbreviation for Kubernetes. |

A **hyperscaler** is a large public cloud: Google Cloud, AWS, or Azure in this pack.

### Fleet, hub, and management plane

A **cluster** is one Kubernetes API and the nodes that belong to it. A **fleet** is many clusters operated together.

A **hub** (or a management cluster, or a fleet host) is the cluster or service that holds the inventory, policy, and application definitions for other clusters. At a few hundred clusters one hub is often enough. At several thousand, the usual design is several hubs, one per region or per environment.

The **management plane** is that hub layer. It is separate from the workload clusters that run applications.

### GitOps

GitOps means the desired state of a cluster is stored in Git, and a controller in the cluster keeps the cluster matched to that Git state. A change is a commit. Config Sync, Argo CD, and Rancher Fleet are three controllers that do this.

### CR and CRD

A **CRD** is a custom resource definition. It extends the Kubernetes API with a new object type. A **CR** is one object of that type. Fleet products use CRDs for “this cluster is a member,” “apply this policy,” and “deploy this application.” The field-by-field list is in [13-fleet-management-crds.md](13-fleet-management-crds.md).

### HCI and VCF

**HCI** is hyperconverged infrastructure. Compute, storage, and the hypervisor are sold and operated as one system. Nutanix NCI is an HCI platform.

**VCF** is VMware Cloud Foundation, VMware’s packaged data-center stack. Tanzu is the Kubernetes layer that aligns with it.

### Air-gap

An air-gapped environment has no path to the public internet, or only a tightly controlled one. Install images, charts, and updates have to be carried in. A product that assumes it can pull from a vendor SaaS endpoint does not fit until it has a disconnected install path.

### ROBO, SNO, and edge

**ROBO** is remote office / branch office: many small sites, each with a little hardware.

**SNO** is a single-node OpenShift cluster, one machine that runs both the control plane and the workloads. It is used when a site is too small for a three-node control plane.

**Edge**, in these docs, means those small or distant sites, as opposed to a central data center.

### T-shirt size

A t-shirt size is a vendor’s fixed set of sizes, named like clothing (X-Small, Small, Large, X-Large), instead of choosing CPU, memory, and disk independently. Prism Central uses this for its management VM. The size has to cover both the number of objects and the features you turn on. The Prism Central sizes are documented in [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md). They are not the sizes for an NKP management cluster.

### CapEx, OpEx, PoC, and RFP

**CapEx** is capital expenditure, money spent to buy equipment. **OpEx** is operating expenditure, money spent to run it, including subscriptions and cloud bills.

A **PoC** is a proof of concept, a small build used to check a limit the vendor has not published.

An **RFP** is a request for proposal, the procurement document sent to vendors. Numbers in this pack should be re-checked before they are copied into one.

### SLA

An SLA is a service level agreement, a contractual uptime or response commitment. The 1-to-5 scores in the comparison tables are judgment for a fleet-scale organization. They are not vendor SLAs.
