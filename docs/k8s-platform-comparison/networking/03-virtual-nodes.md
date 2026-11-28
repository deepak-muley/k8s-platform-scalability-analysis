# When the 2,000 Kubernetes nodes are virtual machines

The rack counts, the switch layout, and the pod and Service address plan are in [Networking one cluster of 2,000 bare-metal nodes](02-bare-metal-2000-nodes.md). VLAN, VXLAN, Geneve, leaf-spine, and BGP are defined in [Data center networking concepts](01-data-center-concepts.md).

This page is the other case. Each Kubernetes node is a virtual machine.

---

## When the 2,000 nodes are VMs

Each of the 2,000 nodes is a virtual machine, and that VM runs one kubelet. A hypervisor runs many of those VMs on one physical host. In the bare-metal design the node and the host are the same machine. Here the host is what the leaf switches plug into.

The examples below are Nutanix AHV, Linux KVM, and AWS EC2. The same split applies to a vSphere port group or an NSX segment. Cilium, inside each VM, is the Kubernetes network. The platform under the VMs provides a VLAN, its own VXLAN or Geneve tunnel, or a cloud VPC.

### What stays the same

The Kubernetes limits do not change because the node is a VM.

- You still have 2,000 kubelets. The pod block is still a `/12` with a `/24` per node. The Service block is still sized for Service objects. The [IP plan](02-bare-metal-2000-nodes.md#ip-plan) is the pod and Service plan.
- DNS, connection tracking, and the 250-endpoint Service limit are still node and API problems. The [DNS and conntrack section](02-bare-metal-2000-nodes.md#dns-conntrack-and-watch-load) still applies.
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

Flow's network controller runs on Prism Central, and enabling it has its own Prism Central size. That size is in [11-prism-central-tshirt-sizing.md](../11-prism-central-tshirt-sizing.md). It is not the size of the Kubernetes nodes.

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

The citations for the address sizes, Cilium's tunnel ports, and Flow's Geneve overhead are in [Sources](02-bare-metal-2000-nodes.md#sources). VLAN, VXLAN, and Geneve are defined in [Data center networking concepts](01-data-center-concepts.md#vxlan-geneve-and-how-they-differ-from-a-vlan).

---
