# Networking

Read these in order. The first page defines the words. The second page is the bare-metal design, with the rack counts and the address numbers. The third page is the same cluster when each node is a virtual machine. The fourth page is the Cluster API manifest for those virtual machines on Nutanix. The fifth page is the same cluster as the single topology `Cluster` that NKP applies through CAREN.

| Read | Page |
| --- | --- |
| VLAN, VXLAN, Geneve, leaf-spine, BGP, and slash sizes | [01-data-center-concepts.md](01-data-center-concepts.md) |
| 2,000 bare-metal nodes: racks, ports, IP plan, Kubernetes settings | [02-bare-metal-2000-nodes.md](02-bare-metal-2000-nodes.md) |
| 2,000 nodes as VMs on AHV, KVM, or EC2, and a cloud VPC | [03-virtual-nodes.md](03-virtual-nodes.md) |
| Cluster API objects for those 2,000 VMs on Nutanix | [04-capx-2000-nodes.md](04-capx-2000-nodes.md) |
| The same 2,000 VMs as one CAREN topology Cluster, which is what NKP applies | [05-caren-2000-nodes.md](05-caren-2000-nodes.md) |
| How the management cluster reconciles those 2,000 machines | [06-capi-scale-2000-nodes.md](06-capi-scale-2000-nodes.md) |

Short definitions of the same words are in the [glossary](../glossary.md). Videos are on the [concepts page](01-data-center-concepts.md#videos). The address blocks that add up to 2,000 nodes, with pods and Services drawn separately, are in [the bare-metal IP plan](02-bare-metal-2000-nodes.md#how-the-blocks-add-up-to-2000-nodes) and [the VM VLAN split](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms). The AHV commands that create the worker pool, and the checks that the 2,000 addresses are there, are in [Creating the worker VLAN on AHV](03-virtual-nodes.md#creating-the-worker-vlan-on-ahv).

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
| VLAN or platform tunnel | This is the network the node NIC sits on. Do not put 2,000 nodes in one VLAN. A platform VXLAN or Geneve already hides VM addresses from the physical switches. [What Geneve is](01-data-center-concepts.md#what-geneve-is). Private ranges (`10.0.0.0/8`, `172.16.0.0/12`) must not overlap the pod or Service blocks. |
| Bare-metal host | One node is one server, or one host runs many node VMs. Two data ports go to the leaf switches. The BMC port goes to the out-of-band network and stays up when the operating system is down. |
| Leaf and spine switches | These boxes route. BGP is how they learn each node's addresses. Two leaf switches per rack, four spines, and no single VLAN across the building. The spine runs out of ports before it runs out of bandwidth. |
| Border routers and firewall | This is the path in and out. Learn a default route here. Publish a few ingress and egress addresses, not 2,000 node addresses. Pod-to-pod traffic stays on the leaf-spine network. |

The numbers behind each row are in the [bare-metal design](02-bare-metal-2000-nodes.md). The VM and cloud rows are worked out in [virtual nodes](03-virtual-nodes.md).
