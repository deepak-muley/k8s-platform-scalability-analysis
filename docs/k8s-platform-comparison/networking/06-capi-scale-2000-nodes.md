# Scaling Cluster API to 2,000 nodes

**Audience:** someone applying the [CAPX manifest](04-capx-2000-nodes.md) or the [CAREN Cluster](05-caren-2000-nodes.md) and deciding how the management cluster should reconcile those machines.  
**Snapshot:** Cluster API **v1.13.1** (what CAPX v1.10.4 is built against) and Cluster API **v1.10.4** (what CAREN v0.41.10 is built against). CAPX controller behavior is from [cluster-api-provider-nutanix v1.10.4](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/main.go) `main.go`, which requires controller-runtime **v0.23.3**.  
**Related:** the workload cluster's API and etcd load is in [DNS, conntrack, and watch load](02-bare-metal-2000-nodes.md#dns-conntrack-and-watch-load). This page is the management cluster.

2,000 nodes is inside the upstream node envelope of 5,000. The same page caps the cluster at 150,000 pods, and 2,000 × 110 pods is past that. That arithmetic is in the [bare-metal design](02-bare-metal-2000-nodes.md#assumptions). The management cluster feels 2,000 nodes as Machine objects, infrastructure objects, bootstrap objects, and Prism (or cloud) API calls. It does not feel them as kubelets.

---

## Where the objects sit

One worker is four objects on the management cluster while it is joining, and three after the bootstrap secret is gone.

| Object | Cluster | Count at 2,000 workers |
| --- | --- | --- |
| `Machine` | Management | 2,000 |
| `NutanixMachine` | Management | 2,000 |
| `KubeadmConfig` | Management | 2,000 |
| Bootstrap `Secret` | Management, until the node has joined | Up to 2,000 |
| `MachineDeployment` and its `MachineSet` | Management | 1 of each in the manifests on this site |
| `Node` and its lease | Workload | 2,000 |

A fleet whose nodes add up to 2,000 still stores about 2,000 `Machine` objects when one management cluster owns all of them. Each workload cluster adds a `Cluster`, a control plane, and one cluster-cache client. The client limits are below. Grouping the nodes into many clusters does not remove the Machine cache.

The manifests here use one `MachineDeployment` with `replicas: 2000`. That value is legal. `replicas` is an `int32` with no maximum. The details are on the [CAPX page](04-capx-2000-nodes.md#where-the-2000-is-written) and the [CAREN page](05-caren-2000-nodes.md#where-the-2000-is-written).

---

## MachinePool and MachineDeployment

`MachinePool` asks the infrastructure provider to own the instances as one cloud object (an AWS Auto Scaling group, an Azure scale set, and the other pools in the table). The core controller then reconciles the pool, and the provider reconciles the group. The [MachinePool page](https://cluster-api.sigs.k8s.io/tasks/experimental-features/machine-pools) lists the implementations and still requires the `MachinePool` feature gate.

| Provider | Pool types | Book status |
| --- | --- | --- |
| AWS | `AWSMachinePool`, `AWSManagedMachinePool`, `ROSAMachinePool` | Implemented |
| Azure | `AzureMachinePool`, `AzureManagedMachinePool`, `AzureASOManagedMachinePool` | Implemented |
| OCI | `OCIMachinePool`, `OCIManagedMachinePool` | Implemented |
| Scaleway | `ScalewayManagedMachinePool` | Implemented |
| GCP | `GCPMachinePool` | In progress |

CAPX v1.10.4 creates one `NutanixMachine` per `Machine`. It has no `InfraMachinePool` type. The Nutanix manifests stay on `MachineDeployment`. vSphere and Metal3 are in the same position: the book sends those environments to `MachineDeployment`.

One `MachineDeployment` is one `MachineSet`. `--machineset-concurrency` is how many MachineSet objects reconcile at once, so a single deployment does not go faster when that flag goes up. `--machine-concurrency` is how many `Machine` objects reconcile at once. On Nutanix the VM calls are further limited by the CAPX workqueue, in the next section.

### Rolling update of one deployment

The MachineDeployment CRD defaults a rolling update to **maxSurge 1** and **maxUnavailable 0** ([`cluster.x-k8s.io_machinedeployments.yaml`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/config/crd/bases/cluster.x-k8s.io_machinedeployments.yaml), `maxSurge` / `maxUnavailable` descriptions). The [CAPX manifest](04-capx-2000-nodes.md) does not set a strategy, so a Kubernetes upgrade of `workers` replaces one machine at a time: 2,000 Prism creates and 2,000 deletes, in series.

On a `v1beta1` MachineDeployment the fields are `spec.strategy.rollingUpdate.maxSurge` and `maxUnavailable`. On the v1beta2 hub that Cluster API v1.13 stores, the same values are `spec.rollout.strategy.rollingUpdate`. `KubeadmControlPlane` is a different object. Its webhook accepts maxSurge of 0 or 1, and the control plane in these manifests is 5 replicas.

A higher `maxSurge` on the worker deployment, or several deployments that each surge, is what makes that upgrade parallel. Several deployments can share `fd-workers` and `node-workers`. The subnet list is the NIC list. The node count is the sum of `replicas`, and that sum still has to fit the `/21` in the [VLAN plan](03-virtual-nodes.md#vlan-blocks-that-add-up-to-2000-vms). Keep the number of machines created at once inside the batch size in [Provision in batches](#provision-in-batches). A surge of hundreds is the same Prism wave as setting `replicas: 2000` on the first apply.

---

## Controller flags on the two Cluster API releases

Core, kubeadm bootstrap, and Kubeadm control plane are three deployments. Each has its own flags. The numbers below are the defaults in `InitFlags` at the two tags this series already uses.

| Flag | v1.10.4 (CAREN v0.41.10) | v1.13.1 (CAPX v1.10.4's Cluster API) |
| --- | --- | --- |
| `--machine-concurrency` | 10 | 100 |
| `--machineset-concurrency` | 10 | 50 |
| `--machinedeployment-concurrency` | 10 | 50 |
| `--machinepool-concurrency` | 10 | 50 |
| `--machinehealthcheck-concurrency` | 10 | 50 |
| `--cluster-concurrency` | 10 | 50 |
| `--clustertopology-concurrency` | 10 | 50 |
| `--kubeadmconfig-concurrency` | 10 | 100 |
| `--kubeadmcontrolplane-concurrency` | 10 | 100 |
| `--kube-api-qps` | 20 | 100 |
| `--kube-api-burst` | 30 | 200 |
| `--clustercache-client-qps` | 20 | 20 |
| `--clustercache-client-burst` | 30 | 30 |
| `--sync-period` | 10m | 10m |

Sources, core manager: [v1.10.4 `main.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.10.4/main.go#L197-L252) and [v1.13.1 `main.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/main.go#L190-L246). Bootstrap: [`bootstrap/kubeadm/main.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/bootstrap/kubeadm/main.go) at each tag. Control plane: [`controlplane/kubeadm/main.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/controlplane/kubeadm/main.go) at each tag. The v1.13 defaults landed in [#13317](https://github.com/kubernetes-sigs/cluster-api/pull/13317) (QPS and burst) and [#13496](https://github.com/kubernetes-sigs/cluster-api/pull/13496) (concurrency). v1.10.4 predates both.

`--clustercache-client-qps` and `--clustercache-client-burst` are the client that reads the **workload** cluster. Both releases leave them at 20 and 30. One 2,000-node cluster is one such client. A fleet is one client per workload cluster, each with that budget.

`--sync-period` requeues every watched object. The [tuning page](https://cluster-api.sigs.k8s.io/developer/core/tuning.html) says to lengthen it when that resync shows up as a latency spike, and to change any of these flags from a measurement. The log line that means the client limiter is the one in front is `client-side throttling`.

v1.13 also sets the manager's cache sync timeout to 5 minutes, with a comment that the controller-runtime default of 3 minutes is short when the cache is large ([v1.13.1 `main.go`](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/main.go) `CacheSyncTimeout`). The same 5 minutes is set on the v1.13 bootstrap and control-plane managers.

On a CAREN management cluster the move is toward the v1.13 column, after the throttling log or the API latency says the default is the limit. On a v1.13 management cluster those core defaults are already the raised values.

---

## CAPX v1.10.4 is a separate limiter

The Nutanix controllers do not read `--kube-api-qps`. `initializeConfig` takes the config from `ctrl.GetConfig()` and does not set `QPS`. controller-runtime v0.23.3 then sets `QPS` to **-1**, which turns that client-side limiter off and leaves admission to API priority and fairness ([`pkg/client/config/config.go`](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.23.3/pkg/client/config/config.go) at `GetConfigWithContext`). Raising `--kube-api-qps` on the core Cluster API deployment does not change the CAPX client.

What does limit CAPX is the workqueue, and the flags that look like they configure it are not the limiter the process runs.

| Flag | Default in v1.10.4 | What the process actually uses |
| --- | --- | --- |
| `--max-concurrent-reconciles` | 10 | Passed to the cluster and machine controllers. This one is live. [Lines 199–200 and 239–240](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/main.go#L199-L240) |
| `--rate-limiter-qps` | 10 | Stored on `config.rateLimiter` and never read again. [Line 246](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/main.go#L242-L246) |
| `--rate-limiter-bucket-size` | 100 | Same. The flag is parsed. The controllers do not receive it |

`runManager` builds a new limiter inline for the cluster controller and again for the machine controller: token bucket **10 QPS**, bucket **100**, exponential backoff from 1ms to 1000s. [Lines 469–485](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/main.go#L469-L485). The failure-domain controller reuses that machine-controller option list.

A steady 10 reconciles per second means a pass over 2,000 `NutanixMachine` objects takes a little over three minutes before Prism time is counted. The bucket of 100 is the burst in front of that rate. `--max-concurrent-reconciles` can be raised on the CAPX deployment. `--rate-limiter-qps` cannot, on this tag. A higher queue rate means a different build, one that passes `config.rateLimiter` into `WithRateLimiter`.

`initializeManager` also leaves `CacheSyncTimeout` unset, so CAPX keeps the controller-runtime default of 3 minutes while the v1.13 core managers wait 5. A CAPX pod that exits during cache sync at this object count is that timeout.

---

## Provision in batches

The [large-cluster page](https://kubernetes.io/docs/setup/best-practices/cluster-large/) tells you to bring nodes up in batches because cloud APIs rate-limit instance creation. Prism is the API in this design. Both manifests already say to raise `replicas` in steps: [CAPX](04-capx-2000-nodes.md#after-the-vms-exist), [CAREN](05-caren-2000-nodes.md). The first apply with `replicas: 2000` asks for every worker VM in one wave.

This page does not pick the batch size. Size it from Prism latency and from the CAPX queue above, then use the same ceiling for `maxSurge` during upgrades. Prism Central's published VM caps are a separate limit. X-Small is 500 VMs, and this cluster is past that. The rest of the t-shirt table is in [Prism Central t-shirt sizing](../11-prism-central-tshirt-sizing.md).

---

## MachineHealthCheck

A health check that remediates a machine deletes it and creates a replacement. At this size a shared blip, or a join that is slower than the timeout because Prism is busy, turns into another Prism wave.

`nodeStartupTimeout` defaults to **10 minutes**. A machine with no `Node` by then is unhealthy. The comparison is against infrastructure-ready and creation time, not against wall clock from the start of the whole pool. The field description is on the [MachineHealthCheck CRD](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/config/crd/bases/cluster.x-k8s.io_machinehealthchecks.yaml). Set the timeout from a join you have timed on this image, with the management cluster under the load of the batch.

With no unhealthy cap, remediation continues for every selected machine. On the `v1beta1` object the cap is `spec.maxUnhealthy`. On v1beta2 it is `spec.remediation.triggerIf.unhealthyLessThanOrEqualTo`, and the startup timeout is `spec.checks.nodeStartupTimeoutSeconds` (default 600). The [healthchecking page](https://cluster-api.sigs.k8s.io/tasks/automated-machine-management/healthchecking) uses 40% in its example. Use a percentage you can lose, not a copy of that example, and point the selector at the worker deployment.

```yaml
apiVersion: cluster.x-k8s.io/v1beta1
kind: MachineHealthCheck
metadata:
  name: workers
  namespace: capx-2000
spec:
  clusterName: capx-2000
  selector:
    matchLabels:
      cluster.x-k8s.io/deployment-name: workers
  maxUnhealthy: "40%"
  nodeStartupTimeout: 10m
  unhealthyConditions:
  - type: Ready
    status: Unknown
    timeout: 5m
  - type: Ready
    status: "False"
    timeout: 5m
```

`cluster.x-k8s.io/deployment-name` is the label Cluster API puts on machines that belong to `MachineDeployment/workers`. Health checks apply to machines owned by a MachineSet or a KubeadmControlPlane. The healthchecking page lists the other limits.

---

## Cluster Autoscaler

The manifests in this series set `replicas` because 2,000 is a fixed count. The CAREN quick start instead writes the autoscaler annotations `cluster.x-k8s.io/cluster-api-autoscaler-node-group-min-size` and `cluster.x-k8s.io/cluster-api-autoscaler-node-group-max-size`. Those annotations, and the capacity annotations used when a group scales from zero, are on the [autoscaling page](https://cluster-api.sigs.k8s.io/tasks/automated-machine-management/autoscaling).

The autoscaler process is separate from the Cluster API managers. In cluster-autoscaler 1.36, `--max-nodes-total` defaults to **0**, which means no cap, and `--scan-interval` defaults to **10s** ([`flags.go`](https://github.com/kubernetes/autoscaler/blob/cluster-autoscaler-1.36.1/cluster-autoscaler/config/flags/flags.go)). `--max-node-startup-time` defaults to 15 minutes. Set `--max-nodes-total` when the autoscaler is what grows the cluster, and lengthen `--scan-interval` when its LIST traffic shows up on the management API. Each scan still has to pass through the CAPX queue if the new replicas are Nutanix VMs.

---

## Who reaches kube-vip

The CAPX and CAREN manifests run kube-vip v0.9.2 with `vip_arp=true`, `cp_enable=true`, `vip_leaderelection=true`, and `lb_enable` left false. One leader owns `10.233.115.5/32`. That is the address behavior, documented on the [CAPX page](04-capx-2000-nodes.md#the-api-address-is-one-kube-apiserver) and the [CAREN page](05-caren-2000-nodes.md#kube-vip-does-not-load-balance-the-api). It is not the path of every API client.

| Client | Address it dials | Where the packet goes |
| --- | --- | --- |
| A pod in the workload cluster | `kubernetes.default.svc`, `10.65.0.1:443` | Cilium on the source node. `10.65.0.1` is the first address of the Service CIDR `10.65.0.0/16`. The EndpointSlice holds the five control-plane node IPs on port 6443. The VIP is not one of them |
| `kube-controller-manager` and `kube-scheduler` | `127.0.0.1:6443`, the kubeconfig kubeadm writes for those static pods | The `kube-apiserver` on the same machine |
| etcd | The other members, port 2380 | The control-plane subnet. Not the VIP |
| Worker kubelets, and the kubelets on the control-plane machines | `controlPlaneEndpoint`, `10.233.115.5:6443` | The leader. Cluster API puts that endpoint into the kubelet kubeconfig |
| `kubectl`, CI, and the Cluster API cluster-cache client on the management cluster | The same endpoint | The leader. The cluster-cache budget is 20 QPS, from the [flag table](#controller-flags-on-the-two-cluster-api-releases) |

Cilium does this rewrite. The CAREN quick start sets `kubeProxy.mode: disabled`, and the bare-metal design uses the same datapath. A pod that calls `10.65.0.1` is load-balanced on the node where the pod runs, and the packet that leaves that node is addressed to a control-plane node IP. In-cluster operators, informers, and watches already spread across the five apiservers.

Workers are on `10.233.64.0/21`. They reach `10.233.115.5` through the gateway `10.233.115.1`. They do not ARP for the VIP. The gateway's ARP entry points at whichever control-plane NIC currently holds the lease. Every kubelet connection, and every external client, arrives on that one NIC and is accepted by that one `kube-apiserver`.

The workload cluster's steady write is the node lease: about 200 renewals a second at 2,000 nodes, because each node renews every 10 seconds. Those renewals are kubelet calls to `10.233.115.5`, so they pile up on the leader, together with each kubelet's watches. The five-member etcd and the option of a second etcd for Events are in [DNS, conntrack, and watch load](02-bare-metal-2000-nodes.md#dns-conntrack-and-watch-load).

### When to turn on kube-vip's load balancer

`lb_enable` builds an IPVS service for the VIP and can hand new connections to the other control-plane nodes. The [kube-vip architecture](https://kube-vip.io/docs/about/architecture/) describes it. Leave it false while the leader and the other four apiservers show similar CPU and similar in-flight requests. That shape means the busy clients are already using `10.65.0.1`, and an IPVS service on the VIP does not move them.

Turn it on when the leader is the hot apiserver and the other four are idle. The clients you are spreading are the kubelets and the external callers.

Set `lb_fwdmethod` to `masquerade` in the same change. The default method is `local` ([flags](https://kube-vip.io/docs/installation/flags/)). With `local`, kube-vip adds an apiserver to IPVS only when that address is configured on the leader, so the other four control-plane addresses never become backends. After the edit, `ipvsadm -Ln` on the leader shows a TCP service for `10.233.115.5:6443` and five real servers. While `lb_enable` is false, that command shows no service on port 6443, which is the check already on the CAPX and CAREN pages.

The leader still owns the address. ARP is unchanged, so every packet still arrives on the leader's NIC. Masquerade then opens a connection from the leader to another apiserver, and the leader's NIC carries both. IPVS spreads new connections. A kubelet watch that is already open stays on the leader until that kubelet reconnects.

If the full resource is the leader's NIC, its connection-tracking table, or softirq, masquerade adds packets on that NIC. Spreading the packets themselves is BGP with leader election off: every control-plane node advertises `10.233.115.5`, and the upstream router uses ECMP. The [BGP health check](https://kube-vip.io/docs/usage/bgp-health-check/) withdraws a node whose apiserver is down, which matters because a dead apiserver would otherwise keep a share of the flows. These manifests are the ARP design. kube-vip answers ARP for `10.233.115.5` on VLAN 101, and `10.233.115.1` has one ARP entry for it. ECMP means that gateway, or the router behind it, has an equal route to each control-plane node. It is a different network, not a second environment variable on the ARP pod.

On the CAPX manifest the static pod reads `lb_enable` from `KUBEVIP_LB_ENABLE`, which defaults to false. The template does not set `lb_fwdmethod`. Add that variable on the pod when you enable the balancer. CAREN v0.41.10's Cluster variable has no field for either setting. The pod is copied from the ClusterClass, and changing it means changing that class.

---

## Workload cluster control plane

The lease renewals above are the steady write on the workload apiserver that holds the VIP. The 5 control-plane nodes, and moving Events to a second etcd, are in [DNS, conntrack, and watch load](02-bare-metal-2000-nodes.md#dns-conntrack-and-watch-load).

The kubelet posts `.status` on the Node when something changes, and otherwise on a much longer interval. The [node status page](https://kubernetes.io/docs/reference/node/node-status/) gives the default status interval as 5 minutes and the lease interval as 10 seconds. `--node-status-update-frequency` still defaults to 10s and has to stay consistent with `--node-monitor-grace-period` on the workload controller manager. Lengthening it is a follow-up after you have measured status writes. The lease renewals are the load that is already there at an idle cluster.

Join the nodes in the same batches as the MachineDeployment. A thousand kubelets registering together is an API-server problem on the workload cluster, which is the same reason the [large-cluster page](https://kubernetes.io/docs/setup/best-practices/cluster-large/) batches cloud creates.
