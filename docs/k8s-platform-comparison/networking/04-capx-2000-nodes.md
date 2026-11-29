# Cluster API on Nutanix for 2,000 nodes

**Audience:** someone writing the Cluster API objects for the [2,000 VM address plan](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms).  
**Snapshot:** Cluster API Provider Nutanix (CAPX) **v1.10.4**. API group `infrastructure.cluster.x-k8s.io/v1beta1`. Re-check the types before applying. Prism Central and Prism Element for CAPX 1.10 are **7.5+**.  
**Sources:** [CAPX v1.10 getting started](https://opendocs.nutanix.com/capx/v1.10.x/getting_started/), [cluster-api-provider-nutanix](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix) at tag `v1.10.4` (`api/v1beta1/nutanixmachine_types.go`, `nutanixfailuredomain_types.go`, `controllers/nutanixmachine_controller.go`).

The `Cluster` object does not list AHV subnets, does not hold the node count, and does not list worker `MachineDeployment`s. On this API the `Cluster` has two object references: `spec.infrastructureRef` names the `NutanixCluster`, and `spec.controlPlaneRef` names the `KubeadmControlPlane`. Each worker `MachineDeployment` points at the `Cluster` through `spec.clusterName`. The subnet list the provider reads is on `NutanixMachine` (copied from `NutanixMachineTemplate`) and on `NutanixFailureDomain`.

---

## Where the subnet array sits

`NutanixMachineSpec` has a field whose Go name is `Subnets` and whose YAML name is `subnet`. It is a list. Each entry must be unique. When the VM is created, the controller builds one NIC per entry (`vm.Nics` has the same length as the list, in `controllers/nutanixmachine_controller.go`). The same list on `NutanixFailureDomain` is named `subnets`, and it is immutable after it is set.

The cap of **32** is OpenAPI validation on the custom resource, generated from a kubebuilder marker. It is not a measured limit of how many nodes one cluster can run. In [`api/v1beta1/nutanixmachine_types.go`](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/api/v1beta1/nutanixmachine_types.go#L137-L142) at tag `v1.10.4`:

```go
// subnet is to identify the cluster's network subnet to use for the Machine's VM
// +kubebuilder:validation:MaxItems=32
// +kubebuilder:validation:Optional
Subnets []NutanixResourceIdentifier `json:"subnet,omitempty"`
```

That marker is emitted into the CRD as `maxItems: 32` on `.spec.subnet`. The published file is [`config/crd/bases/infrastructure.cluster.x-k8s.io_nutanixmachines.yaml`](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/config/crd/bases/infrastructure.cluster.x-k8s.io_nutanixmachines.yaml#L430-L468). The Kubernetes API server rejects a `NutanixMachine` or `NutanixMachineTemplate` whose `subnet` list is longer than 32.

`NutanixFailureDomain.spec.subnets` has the same marker, plus `MinItems=1`, in [`nutanixfailuredomain_types.go`](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/api/v1beta1/nutanixfailuredomain_types.go#L41-L47). The CRD states both bounds: [`infrastructure.cluster.x-k8s.io_nutanixfailuredomains.yaml`](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/config/crd/bases/infrastructure.cluster.x-k8s.io_nutanixfailuredomains.yaml#L82-L118) has `minItems: 1` and `maxItems: 32` on `subnets`.

A machine that references a failure domain must already carry the same Prism Element cluster and the same subnet list as that failure domain. The controller copies the failure-domain list onto the machine at VM create time, and it rejects the machine if the two lists differ.

| Object | Field | What one entry is |
| --- | --- | --- |
| `NutanixMachineTemplate` | `spec.template.spec.subnet` | One NIC on every VM cloned from this template. Maximum 32 |
| `NutanixFailureDomain` | `spec.subnets` | The NIC list for every machine placed in this failure domain. Maximum 32. Immutable |
| `NutanixCluster` | `spec.controlPlaneFailureDomains` | Names of `NutanixFailureDomain` objects for the control-plane VMs |
| `Cluster` | `spec.clusterNetwork` | The pod CIDR and the Service CIDR. No AHV subnet and no VLAN |

Each entry in that list is one NIC. CAPX v1.10.4 depends on Cluster API v1.13.1. In that release `MachineDeployment.spec.replicas` is an `int32` with no `Maximum` marker ([`machinedeployment_types.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/api/core/v1beta1/machinedeployment_types.go#L247-L265)). The API server accepts `replicas: 2000`. The `MaxItems=2000` marker on `spec.topology.workers.machineDeployments` in the same release ([`cluster_types.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/api/core/v1beta1/cluster_types.go#L682-L689)) is how many MachineDeployment entries a topology Cluster may list. It is not a cap on `replicas`. This manifest is not a topology Cluster, so that list is not present. One worker deployment is enough.

Adding subnets to the NIC list does not raise the node count. The controller copies the failure-domain subnet list onto the machine and then creates one NIC per entry. Thirty-two subnets would be thirty-two NICs on every VM.

### Where the 2,000 is written

`MachineDeployment/workers` sets `spec.replicas: 2000`. Every replica is attached to the one subnet on `fd-workers`, `node-workers`, which is `10.233.64.0/21` ([VLAN blocks](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms)). A `/21` has 2,046 host addresses. The gateway and the Prism DHCP server address stay out of the VM pool, and 2,000 VMs fit in what remains.

```text
MachineDeployment/workers   spec.replicas: 2000   failureDomain: fd-workers
                                                     subnet: [node-workers]
KubeadmControlPlane         spec.replicas: 5
```

The `Cluster` does not point at the worker deployment. A `cluster.x-k8s.io/v1beta1` `Cluster` without `spec.topology` has no workers list. The link is written on the deployment:

| From | Field | To |
| --- | --- | --- |
| `Cluster` | `spec.infrastructureRef` | `NutanixCluster/capx-2000` |
| `Cluster` | `spec.controlPlaneRef` | `KubeadmControlPlane/capx-2000-cp` |
| `NutanixCluster` | `spec.controlPlaneFailureDomains` | `fd-cp-1` through `fd-cp-5`. `fd-workers` is not in this list |
| `KubeadmControlPlane` | `spec.machineTemplate.infrastructureRef` | `NutanixMachineTemplate/nmt-cp` |
| `MachineDeployment/workers` | `spec.clusterName` | `Cluster/capx-2000` |
| `MachineDeployment/workers` | `spec.template.spec.failureDomain` | `NutanixFailureDomain/fd-workers` |
| `MachineDeployment/workers` | `spec.template.spec.infrastructureRef` | `NutanixMachineTemplate/nmt-workers` |
| `MachineDeployment/workers` | `spec.template.spec.bootstrap.configRef` | `KubeadmConfigTemplate/capx-2000-worker` |

```text
Cluster/capx-2000
  infrastructureRef  -->  NutanixCluster/capx-2000
                            controlPlaneFailureDomains: [fd-cp-1, fd-cp-2, fd-cp-3, fd-cp-4, fd-cp-5]
  controlPlaneRef    -->  KubeadmControlPlane/capx-2000-cp
                            replicas: 5
                            infrastructureRef --> NutanixMachineTemplate/nmt-cp

MachineDeployment/workers
  spec.clusterName: capx-2000          this is the reference to the Cluster
  spec.replicas: 2000
  spec.template.spec.failureDomain: fd-workers
  spec.template.spec.infrastructureRef --> NutanixMachineTemplate/nmt-workers
                                              subnet: [node-workers]
```

A `Cluster` that lists the worker group inside its own spec is the topology form in [CAREN Cluster for 2,000 nodes on Nutanix](05-caren-2000-nodes.md). CAREN's `replicas` field is the same `int32`, so that page is also one worker entry of 2,000.

---

## Names that match the VLAN plan

The ranges are the ones in [VLAN blocks that add up to 2,000 VMs](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms). Create each subnet in Prism first, with an IPAM pool. The commands and the checks are in [Creating the worker VLAN on AHV](03-virtual-nodes.md#creating-the-worker-vlan-on-ahv). The YAML below only stores the subnet's name. Prism owns the pool.

| Group | Prism subnet name | Pool in Prism | CAPX objects | Replicas |
| --- | --- | --- | --- | --- |
| Workers | `node-workers` | `10.233.64.0/21`, 2,000 VMs | `fd-workers`, `nmt-workers`, `MachineDeployment/workers` | 2000 |
| Control plane | `node-vlan-cp` | `10.233.115.0/24` on each Prism Element | `fd-cp-1` … `fd-cp-5`, `nmt-cp`, `KubeadmControlPlane` | 5, one VM in each failure domain |
| API VIP | address `10.233.115.5` | Reserved outside the IPAM pool of `node-vlan-cp` | `NutanixCluster.spec.controlPlaneEndpoint.host` and kube-vip | 1 address |
| Hosts | `ahv-hosts` | `10.233.114.0/24` | None. AHV hosts are not Cluster API machines | 100 hosts |
| Pods | none | `10.80.0.0/12`, one `/24` per node after join | `Cluster.spec.clusterNetwork.pods` | 4,096 slots |
| Services | none | `10.65.0.0/16` | `Cluster.spec.clusterNetwork.services` | one cluster-wide pool |

One worker deployment of 2,000 replicas is **2,000 workers**. The control plane adds **5** machines. The pod `/12` has 4,096 node slots, so 2,005 nodes fit.

The stock `clusterctl` template sets the pod CIDR to `172.20.0.0/16`. That prefix is the out-of-band network in this design. The `Cluster` below uses `10.80.0.0/12` and `10.65.0.0/16` instead.

### Where the five control-plane VMs land

CAPX copies each name in `NutanixCluster.spec.controlPlaneFailureDomains` into `NutanixCluster.status.failureDomains` and sets `controlPlane: true` on it ([`reconcileFailureDomains`](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/controllers/nutanixcluster_controller.go#L558-L630)). Worker failure domains are not copied there. `KubeadmControlPlane` then places the next control-plane machine in the control-plane failure domain that currently has the fewest control-plane machines ([`NextFailureDomainForScaleUp`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/controlplane/kubeadm/internal/control_plane.go#L238-L247), the Cluster API release in CAPX v1.10.4's `go.mod`).

This manifest lists `fd-cp-1` through `fd-cp-5`. Five replicas and five failure domains put one control-plane VM in each. `fd-workers` stays off that list. A control-plane machine placed in `fd-workers` would have its NIC moved to `node-workers`, and the API address `10.233.115.5` would no longer be on that NIC.

Each of those five failure domains names `node-vlan-cp` and a different Prism Element, `pe-1` through `pe-5`. At VM create, the controller replaces the machine's cluster and subnet with the failure domain's values ([`validateMachineConfig`](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/controllers/nutanixmachine_controller.go#L1122-L1136)), so one `NutanixMachineTemplate` can feed all five. `pe-1` through `pe-5` have to be Prism Element clusters that exist. VLAN 101 has to be present on each of them, because kube-vip answers ARP for `10.233.115.5` and that answer only reaches NICs on the same VLAN. A site with one Prism Element lists only `fd-cp-1`. Five names that all point at `pe-1` still lose every control-plane VM when that Prism Element is lost.

Each Prism Element has its own IPAM. On one stretched VLAN, give each cluster one address and do not reuse an address:

| Failure domain | Prism Element | Pool on `node-vlan-cp` |
| --- | --- | --- |
| `fd-cp-1` | `pe-1` | `10.233.115.10` only |
| `fd-cp-2` | `pe-2` | `10.233.115.11` only |
| `fd-cp-3` | `pe-3` | `10.233.115.12` only |
| `fd-cp-4` | `pe-4` | `10.233.115.13` only |
| `fd-cp-5` | `pe-5` | `10.233.115.14` only |

`10.233.115.5` is in none of those pools. `10.233.115.1` is the gateway. The commands that create one of these networks are in [Creating the worker VLAN on AHV](03-virtual-nodes.md#creating-the-worker-vlan-on-ahv). Repeat `node-vlan-cp` on each Prism Element with that Prism Element's single address.

After the machines exist:

```shell
kubectl get machines -n capx-2000 -l cluster.x-k8s.io/control-plane \
  -o custom-columns=NAME:.metadata.name,FAILURE-DOMAIN:.spec.failureDomain,NODE:.status.nodeRef.name
```

The five rows name `fd-cp-1` through `fd-cp-5`, each once.

### How the five control-plane VMs reach each other

etcd, kube-apiserver, and the kubelet on these VMs use the node addresses `10.233.115.10` through `10.233.115.14`. Those packets leave the guest on the `node-vlan-cp` NIC. Cilium is not on that path. Cilium encapsulates pod packets after the node network already works. A control plane that cannot ping its peers never reaches the point of installing Cilium.

AHV does not connect VLAN 101 on `pe-1` to VLAN 101 on `pe-2`. A VLAN basic subnet is a port group on that Prism Element's virtual switch. The frame is tagged when it exits the host NIC. The physical switches have to carry VLAN 101 as one broadcast domain across every leaf that has a host from `pe-1` through `pe-5`. The five addresses are one subnet, `10.233.115.0/24`, so the path is layer 2. A router cannot join two copies of the same subnet.

On each Prism Element:

- The virtual switch uplink trunks VLAN 101.
- The guest network `node-vlan-cp` uses VLAN ID 101.
- The pool is that Prism Element's single address from the table above, and `10.233.115.5` is not in it.

On the physical network:

- Every AHV host uplink for `pe-1` through `pe-5` trunks VLAN 101.
- The leaves and spines forward VLAN 101 between those uplinks. The five VM MAC addresses are learned in that VLAN.
- The gateway `10.233.115.1` exists once on that VLAN.

Workers sit on `10.233.64.0/21`. They reach `10.233.115.5` through that gateway. The control-plane peers do not. They are on the same subnet as each other.

From the guest that owns `10.233.115.10`, the other four addresses answer ping, and TCP connects to the etcd peer port and the API port:

```shell
ping -c 2 10.233.115.11
ping -c 2 10.233.115.12
ping -c 2 10.233.115.13
ping -c 2 10.233.115.14
nc -vz 10.233.115.11 2380
nc -vz 10.233.115.11 6443
ip neigh show | grep 10.233.115
```

Repeat from one guest on each Prism Element. `ip neigh` shows the other four addresses as reachable on the `node-vlan-cp` NIC. A failed ping with the pool looking correct means VLAN 101 is not one broadcast domain between those Prism Elements.

On the switches, the MAC table for VLAN 101 contains all five VM MACs. `acli net.list_vms node-vlan-cp` on one Prism Element lists only the VM that Prism Element owns.

After etcd is up, `etcdctl endpoint health` reports all five members healthy. That command is the same check as the pings, made from inside etcd. After Cilium is installed, `cilium status` on each control-plane node shows the other nodes reachable over UDP 8472. That check is the pod network. It passes only when the pings above already pass.

### The API address is one kube-apiserver

The CAPX v1.10.4 failure-domain template runs kube-vip v0.9.2 as a static pod. The pod sets `vip_arp=true`, `cp_enable=true`, and `vip_leaderelection=true`. `lb_enable` is `${KUBEVIP_LB_ENABLE=false}` ([the template](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/templates/cluster-template-failure-domains.yaml#L456-L481)). With that default, kube-vip elects one leader and that node owns `10.233.115.5/32`. The 2,000 kubelets open their API connections to that one process, because kubeadm writes `controlPlaneEndpoint` into the kubelet kubeconfig. Pods that call `kubernetes.default.svc` (`10.65.0.1`) do not. Cilium sends those to the EndpointSlice, which is the five control-plane node IPs. etcd still runs on all five machines, so the quorum is five members. Losing the leader moves the address. The split, and the point at which `lb_enable` is worth setting, is in [Who reaches kube-vip](06-capi-scale-2000-nodes.md#who-reaches-kube-vip).

`lb_enable=true` is the kube-vip switch that builds an IPVS service for the VIP. The default forwarding method, `local`, only adds a backend whose address is on the leader, so turning the switch on by itself does not add the other four apiservers. The template leaves `lb_enable` false, and this manifest does not turn it on.

Check it on the running cluster. The lease holder is the only node that should own the address, and IPVS on that node should not have a service for port 6443.

```shell
kubectl get lease -n kube-system plndr-cp-lock -o jsonpath='{.spec.holderIdentity}{"\n"}'
```

On each control-plane node, `ip -4 addr show | grep 10.233.115.5` prints a line on the holder and prints nothing on the other four. On the holder, `ipvsadm -Ln` has no TCP service on port 6443 while `lb_enable` is false. A connection from a worker to `10.233.115.5:6443` is served by the `kube-apiserver` on the holder. The getting-started page also requires this address to stay outside the subnet IPAM pool.

---

## The objects

Namespace `capx-2000`. Replace `pe-1` through `pe-5` with Prism Element names that exist, and replace the Kubernetes version. CAPX v1.10.4 does not pin one Kubernetes version in `metadata.yaml`. The image name is the Prism image built for that version.

`providerID` is omitted. The upstream machine template sets `providerID: nutanix://${CLUSTER_NAME}-m1`, which is a single-machine placeholder. A template used for 2,000 machines leaves that field empty so each VM gets its own id.

Nutanix CCM is required from CAPX v1.3.0 onward. `clusterctl init` needs `EXP_CLUSTER_RESOURCE_SET=true` so the CCM manifests are installed. The credential `Secret` and the Prism Central CA `ConfigMap` are the ones in the getting-started flow. They are not repeated here.

```yaml
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: capx-2000
  namespace: capx-2000
  labels:
    ccm: nutanix
    cluster.x-k8s.io/cluster-name: capx-2000
spec:
  clusterNetwork:
    pods:
      cidrBlocks:
      - 10.80.0.0/12
    services:
      cidrBlocks:
      - 10.65.0.0/16
    serviceDomain: cluster.local
  infrastructureRef:
    apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
    kind: NutanixCluster
    name: capx-2000
  controlPlaneRef:
    apiVersion: controlplane.cluster.x-k8s.io/v1beta2
    kind: KubeadmControlPlane
    name: capx-2000-cp
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixCluster
metadata:
  name: capx-2000
  namespace: capx-2000
spec:
  controlPlaneEndpoint:
    host: 10.233.115.5
    port: 6443
  controlPlaneFailureDomains:
  - name: fd-cp-1
  - name: fd-cp-2
  - name: fd-cp-3
  - name: fd-cp-4
  - name: fd-cp-5
  prismCentral:
    address: prism-central.example
    port: 9440
    insecure: false
    credentialRef:
      kind: Secret
      name: capx-2000
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixFailureDomain
metadata:
  name: fd-cp-1
  namespace: capx-2000
spec:
  prismElementCluster:
    type: name
    name: pe-1
  subnets:
  - type: name
    name: node-vlan-cp
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixFailureDomain
metadata:
  name: fd-cp-2
  namespace: capx-2000
spec:
  prismElementCluster:
    type: name
    name: pe-2
  subnets:
  - type: name
    name: node-vlan-cp
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixFailureDomain
metadata:
  name: fd-cp-3
  namespace: capx-2000
spec:
  prismElementCluster:
    type: name
    name: pe-3
  subnets:
  - type: name
    name: node-vlan-cp
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixFailureDomain
metadata:
  name: fd-cp-4
  namespace: capx-2000
spec:
  prismElementCluster:
    type: name
    name: pe-4
  subnets:
  - type: name
    name: node-vlan-cp
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixFailureDomain
metadata:
  name: fd-cp-5
  namespace: capx-2000
spec:
  prismElementCluster:
    type: name
    name: pe-5
  subnets:
  - type: name
    name: node-vlan-cp
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixFailureDomain
metadata:
  name: fd-workers
  namespace: capx-2000
spec:
  prismElementCluster:
    type: name
    name: pe-1
  subnets:
  - type: name
    name: node-workers
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixMachineTemplate
metadata:
  name: nmt-cp
  namespace: capx-2000
spec:
  template:
    spec:
      cluster:
        type: name
        name: pe-1
      subnet:
      - type: name
        name: node-vlan-cp
      bootType: uefi
      vcpuSockets: 4
      vcpusPerSocket: 1
      memorySize: 16Gi
      systemDiskSize: 120Gi
      image:
        type: name
        name: capi-ubuntu-REPLACE
---
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: NutanixMachineTemplate
metadata:
  name: nmt-workers
  namespace: capx-2000
spec:
  template:
    spec:
      cluster:
        type: name
        name: pe-1
      subnet:
      - type: name
        name: node-workers
      bootType: uefi
      vcpuSockets: 4
      vcpusPerSocket: 1
      memorySize: 16Gi
      systemDiskSize: 120Gi
      image:
        type: name
        name: capi-ubuntu-REPLACE
---
apiVersion: controlplane.cluster.x-k8s.io/v1beta2
kind: KubeadmControlPlane
metadata:
  name: capx-2000-cp
  namespace: capx-2000
spec:
  replicas: 5
  version: v1.33.0
  machineTemplate:
    infrastructureRef:
      apiGroup: infrastructure.cluster.x-k8s.io
      kind: NutanixMachineTemplate
      name: nmt-cp
  kubeadmConfigSpec:
    clusterConfiguration:
      controllerManager:
        extraArgs:
        - name: cloud-provider
          value: external
        - name: node-cidr-mask-size
          value: "24"
    initConfiguration:
      nodeRegistration:
        kubeletExtraArgs:
        - name: cloud-provider
          value: external
    joinConfiguration:
      nodeRegistration:
        kubeletExtraArgs:
        - name: cloud-provider
          value: external
---
apiVersion: cluster.x-k8s.io/v1beta1
kind: MachineDeployment
metadata:
  name: workers
  namespace: capx-2000
  labels:
    cluster.x-k8s.io/cluster-name: capx-2000
spec:
  clusterName: capx-2000
  replicas: 2000
  selector:
    matchLabels: {}
  template:
    metadata:
      labels:
        cluster.x-k8s.io/cluster-name: capx-2000
    spec:
      clusterName: capx-2000
      version: v1.33.0
      failureDomain: fd-workers
      bootstrap:
        configRef:
          apiVersion: bootstrap.cluster.x-k8s.io/v1beta2
          kind: KubeadmConfigTemplate
          name: capx-2000-worker
      infrastructureRef:
        apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
        kind: NutanixMachineTemplate
        name: nmt-workers
---
apiVersion: bootstrap.cluster.x-k8s.io/v1beta2
kind: KubeadmConfigTemplate
metadata:
  name: capx-2000-worker
  namespace: capx-2000
spec:
  template:
    spec:
      joinConfiguration:
        nodeRegistration:
          kubeletExtraArgs:
          - name: cloud-provider
            value: external
```

`version: v1.33.0` is a stand-in. Set it to a Kubernetes release the installed CAPX build supports. The getting-started sample still shows `v1.22.9`, which is only that page's sample.

The worker objects in this manifest are `fd-workers`, `nmt-workers`, and `MachineDeployment/workers`. `spec.replicas` on that deployment is 2000. `KubeadmConfigTemplate/capx-2000-worker` is the bootstrap object it names. The `Cluster` does not gain a field for these objects.

The worker `KubeadmConfigTemplate` is the join configuration from the CAPX template (`cloud-provider: external` on the kubelet). The control-plane kube-vip static pod is also copied from [that template](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/templates/cluster-template-failure-domains.yaml). Set its `address` to `10.233.115.5` and `vip_subnet` to `32`. Leave `lb_enable` at its default `false` until the leader apiserver is the hot one. The forwarding method that has to change with it is in [When to turn on kube-vip's load balancer](06-capi-scale-2000-nodes.md#when-to-turn-on-kube-vips-load-balancer).

`node-cidr-mask-size: "24"` makes `kube-controller-manager` cut `10.80.0.0/12` into `/24` blocks. That is 4,096 node slots. The flag has to be present at init. kubeadm does not widen the pod CIDR later.

---

## After the VMs exist

Install one CNI. For this VLAN layout that is Cilium in VXLAN tunnel mode, UDP **8472** between the node VMs, with the pod MTU about 50 bytes below the VM NIC. The pod and Service CIDRs are already on the `Cluster`. The AHV subnet does not carry them. The pairing of VLAN, Flow, and Cilium is in [When the 2,000 nodes are VMs](03-virtual-nodes.md).

Raise `replicas` in batches. Setting `replicas: 2000` on the first apply asks Prism for every worker VM in one wave. The [build order](02-bare-metal-2000-nodes.md#build-order) for the bare-metal cluster is the same idea: a pilot, then the rest. Controller flags, the CAPX workqueue, and the rolling-update surge are in [Scaling Cluster API to 2,000 nodes](06-capi-scale-2000-nodes.md).

Prism Central X-Small is published for **500 VMs** or fewer. This cluster is past that size. The VM caps for Small, Large, and X-Large are in the Prism Central configuration maximums for the version you run. This manifest uses VLAN-backed subnets. Flow Virtual Networking is a separate AHV feature, and it is the one that requires an X-Large Prism Central. Sizing notes are in [Prism Central t-shirt sizing](../11-prism-central-tshirt-sizing.md).

NKP does not apply this manifest. It applies one topology `Cluster` and lets CAREN generate these objects. That `Cluster` is in [CAREN Cluster for 2,000 nodes on Nutanix](05-caren-2000-nodes.md). The replica arithmetic is the same.
