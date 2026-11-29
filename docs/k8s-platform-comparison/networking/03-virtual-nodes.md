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
- A `/21` holds 2,048 addresses. After the gateway and the addresses a cloud subnet reserves, it does not leave a useful spare for 2,000 VMs. Use a `/20`, or several smaller subnets. One worked example of several subnets is [VLAN blocks that add up to 2,000 VMs](#vlan-blocks-that-add-up-to-2000-vms).
- A VM does not have its own BMC cable. The host still has a BMC, on the out-of-band network, and you still want that network separate from VM traffic. The VM console is Prism, the KVM host, or the EC2 serial console.
- The failure domain you plan for is the host. Losing one host takes every VM on it. The five control-plane VMs go on five hosts. On EC2, spread them across availability zones.

### VLAN blocks that add up to 2,000 VMs

The pod block and the Service block do not change because the node is a VM. Those two bars are drawn in [How the blocks add up to 2,000 nodes](02-bare-metal-2000-nodes.md#how-the-blocks-add-up-to-2000-nodes). This section replaces only the node-address bar.

The linked [subnet calculator](https://www.davidc.net/sites/default/subnets/subnets.html?network=10.233.64.0&mask=18&division=127.f399c9c4e9c4e462f9c4e462f4627231) splits `10.233.64.0/18` into 64 equal `/24` blocks, `10.233.64.0/24` through `10.233.127.0/24`. This example uses that split as the addresses of the virtual machines and their hosts. Confirm `10.233.64.0/18` is free in the company before using it. It sits outside `10.64.0.0/11`, so it does not collide with the pod `/12` or the Service `/16`.

```text
10.233.64.0/18

[ workers 10.233.64.0/21 ][ unused ][ hosts ][ cp ][ unused ]
  2,000 node VMs              100      5
```

| Group | Block | Range | What is in it |
| --- | --- | --- | --- |
| Workers | `10.233.64.0/21` | `10.233.64.0`–`10.233.71.255` | 2,048 addresses, 2,046 host addresses. Gateway `10.233.64.1`. 2,000 node VMs. Prism's DHCP server address stays out of the VM pool |
| Hosts | `10.233.114.0/24` | `10.233.114.0`–`10.233.114.255` | 100 hypervisors, `.10`–`.109`, at the example density of 20 VMs per host |
| Control plane | `10.233.115.0/24` | `10.233.115.0`–`10.233.115.255` | 5 control-plane VMs. API address `10.233.115.5` stays out of the IPAM pool |
| Empty | the rest of `10.233.64.0/18` | `10.233.72.0`–`10.233.113.255` and `10.233.116.0`–`10.233.127.255` | Unused |
| Total node VMs | | | 2,000 workers, plus 5 control-plane VMs |

One worker subnet is one VLAN and one broadcast domain of 2,000 VM MAC addresses. That is the layout the Cluster API pages use, because one `MachineDeployment` places every replica on one subnet and `replicas` has no cap below 2,000. Splitting this `/21` into many smaller VLANs is a broadcast-domain choice. Each extra VLAN is another `MachineDeployment`.

The bare-metal `/26` per rack is a route, and the servers are not on a VLAN together. The rack design is still 50 groups of 40. That count is the server and switch layout, and it is not a MachineDeployment size.

**What one VM contains.** The first worker VM is `10.233.64.10`. That address is one of the 2,000. Its pods and its Services are the same blocks as the bare-metal server.

```text
first node VM

node VM address           pod block for this VM only            Service block (the whole cluster)
[ 10.233.64.10/21 ]       [ 10.80.0.0 – 10.80.0.255 ]           [ 10.65.0.0 – 10.65.255.255 ]
  on the worker VLAN        up to 110 pods                        ClusterIPs, shared by every node
  1 of 2,000

host that runs this VM: 10.233.114.10/24 on the host VLAN
BMC: on that host, on 172.20.0.0/16. The VM has no BMC address
```

| Block | Example | How many | Where it lives |
| --- | --- | --- | --- |
| Node VM | `10.233.64.10/21` | 1 per VM. 2,000 in the cluster, all on `10.233.64.0/21` | On the worker VLAN. With Cilium's VXLAN tunnel, the leaf switches see this address and the VM MAC. They do not see the pod addresses |
| Pods | `10.80.0.0/24` | 256 addresses, at most 110 used for pods. The next VM gets the next free `/24` from `10.80.0.0/12` | Inside the Cilium tunnel (UDP 8472) in the usual VM layout. The VLAN does not contain these addresses |
| Services | `10.65.0.0/16` | 65,536 ClusterIPs for the whole cluster | Rewritten to a pod address on the source VM. The VLAN has no Service subnet |
| Host | `10.233.114.10/24` | 100 in this example, one per hypervisor | The host VLAN, `10.233.114.0/24`. A host is not one of the 2,000 Kubernetes nodes |
| BMC | one address in `172.20.0.0/16` | 1 per host, so about 100, not 2,000 | The out-of-band network of the physical host |

On EC2 there is no VLAN tag to configure. Use the same arithmetic on a VPC subnet: one subnet whose usable addresses cover 2,000 instances, and keep `10.80.0.0/12` and `10.65.0.0/16` out of that subnet. A `/21` is 2,048 addresses. After the addresses the subnet reserves, 2,000 instances fit.

The Cluster API objects that name this subnet are in [Cluster API on Nutanix for 2,000 nodes](04-capx-2000-nodes.md). One worker subnet is one `NutanixFailureDomain` and one `MachineDeployment` with `replicas: 2000`. The `subnet` list on a `NutanixMachine` is the VM's NIC list, at most 32 entries. A longer list adds NICs to each VM. Create the Prism subnet first, with the steps in [Creating the worker VLAN on AHV](#creating-the-worker-vlan-on-ahv). The YAML only stores the name `node-workers`.

### Creating the worker VLAN on AHV

AHV calls a guest network with address assignment a **managed network**. Managed means **IPAM** (IP address management) is on: Acropolis keeps the pool and answers DHCP for VM NICs on that VLAN. The DHCP replies stay inside the cluster. They do not come from a DHCP server on the physical network. IPAM is chosen when the network is created.

The worker network is one VLAN, one prefix, and one pool of 2,000 addresses.

| Field | Value |
| --- | --- |
| Name | `node-workers`. CAPX and CAREN look this name up in Prism |
| VLAN ID | The tag the physical switches already trunk to the AHV hosts. The commands below use `100`. Replace `100` with that tag |
| Gateway and prefix | `10.233.64.1/21`. Acropolis derives the network `10.233.64.0` and prefix `21` from this |
| DHCP server address | `10.233.71.254`. Acropolis picks the last usable address of the prefix when you do not set one. Leave it out of the pool |
| Pool | `10.233.64.10` through `10.233.71.217`. That range is 2,000 addresses. `.1` is the gateway. `.2`–`.9` stay free. `.218`–`.253` stay free |

`acli` is the AHV command line. It runs on a Controller VM (CVM), the Nutanix VM that runs on each host. The [Nutanix Cloud Bible CLI page](https://www.nutanixbible.com/19b-cli.html) (PC 7.5 / AOS 7.5) shows `net.create` with `ip_config=<gateway>/<prefix>` and `net.add_dhcp_pool` with `start` and `end`. Run `acli net.create --help` on the CVM and follow that help if a flag differs.

```shell
acli net.create node-workers vlan=100 ip_config=10.233.64.1/21
acli net.add_dhcp_pool node-workers start=10.233.64.10 end=10.233.71.217
```

The same dialog in Prism Element is **Network Configuration**, then **Create Network**, with IP address management enabled and one pool of those two addresses. The network name has to be `node-workers`.

The control-plane subnet is the same kind of object with a small pool. The API address `10.233.115.5` stays outside the pool, because kube-vip claims it with ARP and Prism must not give it to a VM.

```shell
acli net.create node-vlan-cp vlan=101 ip_config=10.233.115.1/24
acli net.add_dhcp_pool node-vlan-cp start=10.233.115.10 end=10.233.115.14
```

`10.233.115.10`–`10.233.115.14` is five addresses, one per control-plane VM, when one Prism Element owns the VLAN. `10.233.115.254` is the DHCP server address Acropolis reserves on a `/24`. VLAN `101` is a placeholder, the same way `100` is. When the control plane spans `pe-1` through `pe-5`, each Prism Element gets one of those five addresses and none of the pools include `10.233.115.5`. AHV keeps each of those networks on its own Prism Element. The physical switches have to forward VLAN 101 between them, because the five addresses are one subnet. The split and the ping checks are in [How the five control-plane VMs reach each other](04-capx-2000-nodes.md#how-the-five-control-plane-vms-reach-each-other).

### Checking the pool

`acli net.get` reads the network back. For `node-workers` the fields that matter are:

| Field | Expected |
| --- | --- |
| `identifier` | `100`, or whichever VLAN tag you passed |
| `ip_config.network_address` | `10.233.64.0` |
| `ip_config.prefix_length` | `21` |
| `ip_config.route_list.gateway` | `10.233.64.1` |
| `ip_config.dhcp_server_address` | `10.233.71.254` |
| `ip_config.ip_pool_list` | start `10.233.64.10`, end `10.233.71.217` |

```shell
acli net.get node-workers
acli net.get node-vlan-cp
```

On `node-vlan-cp`, confirm `10.233.115.5` is absent from `ip_pool_list`. A pool of `.10`–`.14` leaves it out.

The pool length is `end − start + 1`. From `10.233.64.10` to `10.233.71.217` that difference is 2,000. Prism Element shows the same pool and a count of free addresses on the network page.

Creating a NIC assigns an address from the pool immediately. This check uses one scratch VM and then deletes it.

```shell
acli vm.create pool-check
acli vm.nic_create pool-check network=node-workers
acli vm.nic_list pool-check
acli net.list_vms node-workers
acli vm.delete pool-check
```

`vm.nic_list` prints an IP in `10.233.64.10`–`10.233.71.217` and the network name `node-workers`. `net.list_vms` prints that same NIC while the VM exists. After `vm.delete`, the address returns to the pool.

Those commands prove Acropolis has the pool and will hand addresses out. They do not prove the physical switches carry VLAN 100. Power the scratch VM on before deleting it, give it the address Acropolis assigned, and ping `10.233.64.1` from the guest. A reply means the host NIC, the switch trunk, and the gateway are on that VLAN. No reply means the pool is fine and the path from the host to the gateway is not. The AHV host addresses in `10.233.114.0/24` are configured on the hosts. They are not this guest pool.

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
