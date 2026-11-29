# CAREN Cluster for 2,000 nodes on Nutanix

**Audience:** someone creating the same 2,000 AHV VMs through one `Cluster` object, the way NKP does. NKP does not hand-write `NutanixMachineTemplate` objects. It applies a Cluster API `Cluster` whose `spec.topology.class` is a CAREN `ClusterClass`, and CAREN's runtime extension fills in the CAPX objects.  
**Snapshot:** [cluster-api-runtime-extensions-nutanix](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix) **v0.41.10**. Class name `nutanix-quick-start`. User docs: [Create a cluster on Nutanix](https://nutanix-cloud-native.github.io/cluster-api-runtime-extensions-nutanix/getting-started/create-cluster/nutanix/).  
**Related:** the hand-written CAPX objects are in [04-capx-2000-nodes.md](04-capx-2000-nodes.md). The VLAN ranges are in [03-virtual-nodes.md](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms).

Worker count is `spec.topology.workers.machineDeployments[].replicas`. This Cluster has one worker entry, and that field is 2000.

---

## What the Cluster holds

CAREN v0.41.10's Nutanix quick start is a topology `Cluster`. `clusterctl generate cluster --from examples/capi-quick-start/nutanix-cluster-cilium-helm-addon.yaml` is the starting file. A second example, `nutanix-cluster-with-failuredomains-cilium-helm-addon.yaml`, adds one `failureDomain` per worker `MachineDeployment`.

| On the Cluster | Field | What it becomes |
| --- | --- | --- |
| Pod and Service ranges | `spec.clusterNetwork` | kubeadm's pod and Service CIDRs |
| How many control-plane VMs | `spec.topology.controlPlane.replicas` | `KubeadmControlPlane.spec.replicas` |
| How many workers in one group | `spec.topology.workers.machineDeployments[].replicas` | one `MachineDeployment.spec.replicas` |
| Which failure domain that group uses | `spec.topology.workers.machineDeployments[].failureDomain` | `Machine.spec.failureDomain` |
| VM size and the NIC list | `spec.topology.variables` named `workerConfig` and `clusterConfig` | `NutanixMachineTemplate.spec.template.spec`, including `subnet` |

The quick start does not set `replicas`. It sets the cluster-autoscaler annotations `cluster.x-k8s.io/cluster-api-autoscaler-node-group-min-size` and `max-size` to `${WORKER_MACHINE_COUNT}`, and `clusterctl --worker-machine-count` fills that placeholder. This page sets `replicas` instead, because the 2,000 is a fixed count.

CAREN copies `machineDetails.subnets` onto the machine template as `subnet`. The [machine details](https://nutanix-cloud-native.github.io/cluster-api-runtime-extensions-nutanix/customization/nutanix/machine-details/) page shows that mapping. Each entry is still one NIC. The list on the Cluster variable is capped at **16**, which is tighter than CAPX's 32:

```go
// api/v1alpha1/nutanix_node_types.go
// +kubebuilder:validation:MaxItems=16
Subnets []capxv1.NutanixResourceIdentifier `json:"subnets,omitempty"`
```

That marker is in [`nutanix_node_types.go`](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/blob/v0.41.10/api/v1alpha1/nutanix_node_types.go#L55-L62) at tag `v0.41.10`. The other `MaxItems=32` markers in that file are on categories and GPUs, not on subnets.

Control-plane failure domains are a list of `NutanixFailureDomain` names, at most **5**, in the same file at [lines 16–22](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/blob/v0.41.10/api/v1alpha1/nutanix_node_types.go#L16-L22).

The `NutanixFailureDomain` objects are still separate resources. The failure-domain example creates them next to the `Cluster` and then names them from the topology.

---

## Where the 2,000 is written

CAREN v0.41.10 depends on Cluster API v1.10.4. In that release `MachineDeployment.spec.replicas` is an `int32` with no `Maximum` marker ([`machinedeployment_types.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.10.4/api/v1beta1/machinedeployment_types.go#L247-L267)). The topology field `spec.topology.workers.machineDeployments[].replicas` is the same type. `2000` is a legal value.

`MaxItems=2000` on `WorkersTopology.machineDeployments` ([`cluster_types.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.10.4/api/v1beta1/cluster_types.go#L653-L659)) is how many entries that list may contain. One entry is inside that cap. CAREN's subnet list is capped at 16 NICs, and CAPX's is capped at 32. Both lists are NICs on each VM. A longer list does not add machines, so it does not change how many MachineDeployments this cluster needs.

The worker subnet is `node-workers`, `10.233.64.0/21`, from the [VLAN plan](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms). Create that pool on AHV before applying the Cluster. The commands and the checks are in [Creating the worker VLAN on AHV](03-virtual-nodes.md#creating-the-worker-vlan-on-ahv). A `/21` has 2,046 host addresses, which covers 2,000 VMs after the gateway and the Prism DHCP server address. One failure domain names that subnet. One machine deployment sets `replicas: 2000` and `failureDomain: fd-workers`.

```text
spec.topology.workers.machineDeployments
  - name: workers   replicas: 2000   failureDomain: fd-workers   subnets: [node-workers]
spec.topology.controlPlane.replicas: 5
```

The cluster-level `workerConfig` carries that one subnet. There is no per-deployment override, because there is only one worker group.

---

## The Cluster

Install the class in the same namespace first. CAREN documents that a `ClusterClass` has to live in the `Cluster`'s namespace:

```shell
kubectl apply --server-side \
  -f https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/releases/download/v0.41.10/nutanix-cluster-class.yaml
```

`version` under `topology` is the Kubernetes version. The v0.41.10 quick start passes it with `clusterctl --kubernetes-version` and does not hard-code one. `v1.33.0` below is a stand-in.

The quick start's default pod CIDR is `192.168.0.0/16` (256 node slots at a `/24` mask) and its default Service CIDR is `10.128.0.0/12`. This Cluster uses the ranges from the rest of this folder. `10.80.0.0/12` and `10.65.0.0/16` do not overlap `10.233.64.0/18`. On current `main`, a preflight check rejects a pod prefix of `/24` or longer and warns at `/21` or longer (`pkg/webhook/preflight/nutanix/cidrvalidation.go`). A `/12` is outside that warning. That file is not in the v0.41.10 tree.

Cilium is the addon `clusterConfig.addons.cni.provider: Cilium`. The chart shipped at v0.41.10 sets `routing-mode: tunnel` and `tunnel-protocol: vxlan`, and `ipam: kubernetes`, so pod addresses come from `spec.clusterNetwork.pods`. `kubeProxy.mode: disabled` is what the quick start sets next to that addon. The handler waits until Cilium's `kube-proxy-replacement` is `true` and then removes kube-proxy.

`fd-cp-1` through `fd-cp-5` and `fd-workers` are not fields of the `Cluster`. The topology names them, and they have to exist in the same namespace. CAREN writes the control-plane names onto `NutanixCluster.spec.controlPlaneFailureDomains` ([`inject.go`](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/blob/v0.41.10/pkg/handlers/nutanix/mutation/controlplanefailuredomains/inject.go#L100-L106)). The list is capped at 5 ([`nutanix_node_types.go`](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/blob/v0.41.10/api/v1alpha1/nutanix_node_types.go#L16-L22)). This Cluster uses all 5 slots, one per control-plane VM. `fd-workers` is not one of them. A control-plane VM in `fd-workers` would take a NIC on `node-workers`, and kube-vip's ARP answer for `10.233.115.5` would not be on that NIC.

`KubeadmControlPlane` from Cluster API v1.10.4, the release CAREN v0.41.10 depends on, puts the next control-plane machine in the control-plane failure domain with the fewest control-plane machines ([`NextFailureDomainForScaleUp`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.10.4/controlplane/kubeadm/internal/control_plane.go#L195-L204)). Five names and `replicas: 5` produce one VM in each of `fd-cp-1` through `fd-cp-5`. Each of those failure domains uses subnet `node-vlan-cp` and a different Prism Element, `pe-1` through `pe-5`. VLAN 101 has to exist on each Prism Element. Each Prism Element's IPAM pool is a single address, `10.233.115.10` through `10.233.115.14`, and none of the pools contain `10.233.115.5`. A site with one Prism Element lists only `fd-cp-1`. The address layout is the same one as the [CAPX page](04-capx-2000-nodes.md#where-the-five-control-plane-vms-land). The five VMs reach each other on VLAN 101 through the physical switches. AHV does not join that VLAN across Prism Elements, and Cilium is not that path. The checks are in [How the five control-plane VMs reach each other](04-capx-2000-nodes.md#how-the-five-control-plane-vms-reach-each-other).

```yaml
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
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: capx-2000
  namespace: capx-2000
  labels:
    cluster.x-k8s.io/cluster-name: capx-2000
    cluster.x-k8s.io/provider: nutanix
spec:
  clusterNetwork:
    pods:
      cidrBlocks:
      - 10.80.0.0/12
    services:
      cidrBlocks:
      - 10.65.0.0/16
    serviceDomain: cluster.local
  topology:
    class: nutanix-quick-start
    version: v1.33.0
    controlPlane:
      replicas: 5
    variables:
    - name: clusterConfig
      value:
        addons:
          ccm:
            credentials:
              secretRef:
                name: capx-2000-pc-creds
            strategy: HelmAddon
          cni:
            provider: Cilium
          csi:
            providers:
              nutanix:
                strategy: HelmAddon
        controlPlane:
          nutanix:
            failureDomains:
            - fd-cp-1
            - fd-cp-2
            - fd-cp-3
            - fd-cp-4
            - fd-cp-5
            machineDetails:
              bootType: uefi
              cluster:
                type: name
                name: pe-1
              image:
                type: name
                name: capi-ubuntu-REPLACE
              memorySize: 16Gi
              systemDiskSize: 120Gi
              vcpuSockets: 4
              vcpusPerSocket: 1
              subnets:
              - type: name
                name: node-vlan-cp
        kubeProxy:
          mode: disabled
        nutanix:
          controlPlaneEndpoint:
            host: 10.233.115.5
            port: 6443
            virtualIP:
              provider: KubeVIP
          prismCentralEndpoint:
            credentials:
              secretRef:
                name: capx-2000-pc-creds
            insecure: false
            url: https://prism-central.example:9440
    - name: workerConfig
      value:
        nutanix:
          machineDetails:
            bootType: uefi
            cluster:
              type: name
              name: pe-1
            image:
              type: name
              name: capi-ubuntu-REPLACE
            memorySize: 16Gi
            systemDiskSize: 120Gi
            vcpuSockets: 4
            vcpusPerSocket: 1
            subnets:
            - type: name
              name: node-workers
    workers:
      machineDeployments:
      - class: default-worker
        name: workers
        replicas: 2000
        failureDomain: fd-workers
```

`version: v1.33.0` is a stand-in. Set it to a Kubernetes release the installed CAREN chart supports.

`replicas: 2000` is the worker count. `controlPlane.replicas: 5` is one VM in each of `fd-cp-1` through `fd-cp-5`. `node-workers` is `10.233.64.0/21`.

### kube-vip does not load-balance the API

CAREN v0.41.10 selects kube-vip with `virtualIP.provider: KubeVIP`. The variable can set the address and the port ([`ControlPlaneVirtualIPConfiguration`](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/blob/v0.41.10/api/v1alpha1/common_types.go#L57-L70)). It has no field for kube-vip's load-balancer switch. CAREN copies the static pod out of the `nutanix-quick-start` ClusterClass and fills in the address ([`kubevip.go`](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/blob/v0.41.10/pkg/handlers/generic/mutation/kubeadm/controlplanevirtualip/providers/kubevip.go#L68-L90)).

That pod, in the v0.41.10 class, sets `vip_arp=true`, `cp_enable=true`, and `vip_leaderelection=true`. It does not set `lb_enable` ([`nutanix-cluster-class.yaml`](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix/blob/v0.41.10/charts/cluster-api-runtime-extensions-nutanix/defaultclusterclasses/nutanix-cluster-class.yaml#L194-L221)). The image is kube-vip v0.9.2. One leader owns `10.233.115.5/32`. The 2,000 kubelets talk to the `kube-apiserver` on that node, because the kubelet kubeconfig uses `controlPlaneEndpoint`. Pods that call `kubernetes.default.svc` (`10.65.0.1`) do not. Cilium sends those to the five control-plane node IPs. etcd still has five members. Which clients use which address, and when `lb_enable` is worth editing into the class, is in [Who reaches kube-vip](06-capi-scale-2000-nodes.md#who-reaches-kube-vip).

Check the lease, the address, and IPVS after the control plane is up:

```shell
kubectl get lease -n kube-system plndr-cp-lock -o jsonpath='{.spec.holderIdentity}{"\n"}'
kubectl get machines -n capx-2000 -l cluster.x-k8s.io/control-plane \
  -o custom-columns=NAME:.metadata.name,FAILURE-DOMAIN:.spec.failureDomain
```

`ip -4 addr show | grep 10.233.115.5` matches on the lease holder only. `ipvsadm -Ln` on that node has no TCP service for port 6443. A worker's connection to `10.233.115.5:6443` is answered by the holder's `kube-apiserver`. Turning on IPVS means changing the static pod in the ClusterClass. The Cluster object on this page cannot do that.

The Prism credential `Secret` uses the shape in the quick-start file (`stringData.credentials` with a `basic_auth` entry). It is not pasted here.

Raise `replicas` in batches. Setting `replicas: 2000` on the first apply asks Prism for every worker VM in one wave. Controller flags for the Cluster API release this Cluster runs on, and the rolling-update surge, are in [Scaling Cluster API to 2,000 nodes](06-capi-scale-2000-nodes.md).
