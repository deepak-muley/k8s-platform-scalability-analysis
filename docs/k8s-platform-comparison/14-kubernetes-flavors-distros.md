# Kubernetes Flavors & Distributions (Learn and Choose)

**TLDR:** This section is a **form-factor and distro chooser**, not a repeat of the GKE / EKS / AKS / OpenShift / NKP / Rancher fleet comparison. Pick **where Kubernetes lives** (laptop vs edge vs datacenter vs SaaS-managed nodes) and **who packages it** (upstream kubeadm, batteries-included binaries, immutable OS, enterprise installer). Then attach a **fleet plane** from the rest of this pack. **kind / k3d / minikube = local-dev and CI only.** **k3s / MicroK8s / k0s / RKE2 / Talos / kubeadm+CAPI** can be production if you operate them as such. **OpenShift is a full platform, not a “flavor.”** Rancher commonly **provisions RKE2 (datacenter) and K3s (edge)**; Canonical’s lightweight path is **MicroK8s**.

**Audience:** platform architects teaching a global org how to standardize (or deliberately mix) Kubernetes runtimes.  
**Research snapshot:** August 2026 — defaults and support matrices change; re-check official docs before an RFP. Citations: [sources.md](sources.md).

---

## How this differs from docs 00–13

| This doc | The rest of the pack |
| --- | --- |
| Distros, installers, node OS, local-dev tools | Fleet products, quotas, catalogs, CRDs |
| “What Kubernetes *is* on the box” | “How hundreds/thousands of clusters are *managed*” |
| kubeadm, k3s, RKE2, Talos, MicroK8s, … | GKE Fleet, AKS Fleet, ACM, NKP, Rancher Manager |

You still need a **management plane** at geo scale. Distro choice does not replace [02-scale-and-fleet.md](02-scale-and-fleet.md) or [10-fleet-management-architecture.md](10-fleet-management-architecture.md).

---

## Taxonomy (start here)

```
Need Kubernetes on a laptop / in CI?
  → kind (upstream kubeadm-in-Docker)  or  minikube  or  k3d (k3s-in-Docker)
     Do NOT use these as production clusters.

Need production Kubernetes on real machines?
  Lightweight / edge / small sites?
    → k3s  |  MicroK8s  |  k0s   (then maybe Rancher / CAPI / Canonical CAPI)
  Datacenter / CIS-oriented / “looks like upstream”?
    → RKE2  |  kubeadm (+ CAPI)  |  Talos Linux
  Platform UI / multi-tenant PaaS on top of K8s?
    → KubeSphere (platform, not a distro)  |  Platform9 PMK (SaaS-managed K8s)
  Immutable container host OS (not a distro)?
    → Talos (K8s-first OS)  |  Bottlerocket (esp. EKS)  |  Flatcar
```

**OpenShift (OCP)** is a **full application platform** (operators, SCC, routes, opinionated lifecycle). Treat it as a **platform pick** in [06-platform-deep-dives/ocp.md](06-platform-deep-dives/ocp.md), not as a peer of k3s.

---

## Relation to already-documented platforms

| Pack platform | Typical Kubernetes “flavor” underneath |
| --- | --- |
| **SUSE Rancher** | Provisions **RKE2** (datacenter) and **K3s** (edge); can import GKE/EKS/AKS. See [rancher.md](06-platform-deep-dives/rancher.md). |
| **Canonical** | **MicroK8s** (snap, edge/workstation) and **Charmed Kubernetes** (Juju). Brief: [others.md](06-platform-deep-dives/others.md). |
| **OpenShift** | RHCOS + CRI-O + Operators — **not** “vanilla K8s with extras.” |
| **NKP** | CAPI-lineage managed clusters (Nutanix + attached). Not a public “flavor” like k3s. |
| **GKE / EKS / AKS** | Vendor-managed control planes. Node OS may be COS / AL2023 / Azure Linux / **Bottlerocket** (EKS). |
| **CNCF DIY** | **Cluster API** + kubeadm (default bootstrap) + GitOps. See [09-cncf-patterns.md](09-cncf-patterns.md). |

---

## Comparison table (directional)

Qualitative only. “Prod?” means the *project positions itself* for production on real hosts — you still own HA, backups, and upgrades. **No invented SLA numbers.**

| Flavor | Role | Prod on real hosts? | Default CNI | Default storage | HA (documented pattern) | Air-gap story | Who operates |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **kubeadm** | Upstream bootstrap | Yes (you assemble CNI/CSI/LB) | **None** (install a CNI; CoreDNS waits) | None | Stacked or external etcd; LB in front of API | Images must be present; not a packaged dark-site product | You / CAPI |
| **Cluster API** | Declarative LCM | Yes (mgmt cluster is production) | From bootstrap/provider | From provider | Workload HA via KubeadmControlPlane; **mgmt cluster HA is your problem** | Provider-dependent | Platform team |
| **k3s** | Lightweight distro | **Yes** (edge/IoT/small prod) | Flannel | local-path-provisioner | Embedded etcd (odd servers) or external DB | Official air-gap (tarball / registry / Spegel) | You / Rancher |
| **MicroK8s** | Snap distro | Yes (Canonical markets HA as production-grade) | Calico (VXLAN) from 1.19+ | Add-ons (not a single CSI default like k3s) | Auto HA at **≥3** nodes (Dqlite) | Official offline/snap + image sideload | You / Canonical |
| **k0s** | Single-binary distro | Yes | Kube-router (Calico optional) | CSI of your choice (none bundled as “the” default) | Multi-controller + TCP LB or CPLB | Official OCI image bundles + k0sctl | You / Mirantis support optional |
| **RKE2** | Enterprise-adjacent distro | **Yes** (CIS/FIPS focus) | Canal | No batteries-included default StorageClass — bring CSI | Odd number of servers + registration LB (port 9345 / API 6443) | Official air-gap tarballs | You / Rancher Prime |
| **Talos Linux** | Immutable K8s OS | Yes | Flannel (override to Cilium/etc.) | Bring CSI | Control-plane VIP or dedicated LB; Talos API :50000 | Registry mirrors / image cache; discovery/NTP caveats | You / Omni |
| **KubeSphere** | Platform **on** K8s | Platform yes; K8s via **KubeKey** | Installer-dependent | Installer-dependent | KubeKey HA clusters | Documented air-gapped installs | You (console + extensions) |
| **Platform9 PMK** | SaaS-managed K8s | Yes (vendor operates CP remotely) | Flannel / Calico / Cilium (support matrix) | CSI / cloud | Vendor HA of SaaS plane + your node HA | **SaaS plane typically needs connectivity** — verify disconnected SKU | Platform9 + your hosts |
| **kind** | kubeadm-in-containers | **No** (local/CI) | kindnet | Docker volumes | Multi-node **in Docker** ≠ prod HA | N/A | Developers / CI |
| **k3d** | k3s-in-Docker | **No** (local/CI; not a SUSE product) | k3s defaults | Docker | Same caveat | N/A | Developers / CI |
| **minikube** | Local cluster | **No** (learning/dev) | Add-ons | Add-ons / hostpath | Single-node typical | N/A | Developers |
| **Bottlerocket / Flatcar** | Node OS | Yes as **OS layer** | N/A (whatever K8s you run) | N/A | N/A | Image/update pipeline | Cloud/OS team |

---

## Upstream / vanilla

### kubeadm

**TLDR:** Official SIG Cluster Lifecycle **bootstrap tool**. Minimum viable, conformance-capable clusters. You supply runtime, CNI, CSI, API load balancer, and upgrades.

| Dimension | Notes |
| --- | --- |
| Typical use | Building block for DIY, CAPI kubeadm bootstrap, training, on-prem when you want **unopinionated upstream** |
| Control-plane footprint | Docs: **≥2 GiB RAM** per machine, **≥2 CPUs** on the control-plane host (Kubernetes v1.36 kubeadm page). Not a fleet-size table. |
| HA | [Stacked etcd](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/) (default, ≥3 CP nodes) or **external etcd** (≥3 CP + ≥3 etcd hosts). Stable `--control-plane-endpoint` behind a **TCP** load balancer on 6443. |
| CNI / storage | **No CNI until you install one** (CoreDNS will not schedule). **No default StorageClass.** |
| Air-gap | Possible if images already on hosts / private registry; kubeadm is not a turnkey dark-site distro. |
| Who operates | Your Linux + K8s team (or CAPI controllers). |
| When **not** | You want batteries-included edge (use k3s/MicroK8s/k0s); you want a supported platform (OCP/Rancher/NKP); you only need a laptop cluster (use kind/minikube). |

Official: [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/), [HA with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/).

### Cluster API (CAPI)

**TLDR:** Kubernetes-style APIs (`Cluster`, `Machine`, `MachineDeployment`, `KubeadmControlPlane`, ClusterClass) so a **management cluster** provisions **workload clusters**. Default bootstrap is **kubeadm**. This is **lifecycle**, not a node distro.

| Dimension | Notes |
| --- | --- |
| Typical use | Repeatable fleet create/upgrade/scale across AWS/Azure/GCP/vSphere/bare metal; embedded under EKS Anywhere, many Tanzu lineages, NKP-class products |
| Control-plane footprint | **Management cluster** must itself be production-grade (HA, etcd backup, tight cloud credentials). No universal public “N workload clusters per mgmt cluster.” |
| HA | Workload control planes via provider (often 3 kubeadm CP machines). **Pivot** pattern: bootstrap (often kind) → durable mgmt cluster → `clusterctl move`. |
| CNI / storage | Not CAPI’s job — charts/GitOps after bootstrap. |
| Air-gap | Depends on infrastructure + bootstrap providers and image mirrors. |
| Who operates | Platform engineering (GitOps the CAPI objects). |
| When **not** | Team cannot staff mgmt-cluster operations; you need a vendor UI/policy pack immediately (buy Rancher/ACM/NKP). |

Official: [cluster-api.sigs.k8s.io](https://cluster-api.sigs.k8s.io/introduction.html). Pack context: [09-cncf-patterns.md](09-cncf-patterns.md), [13-fleet-management-crds.md](13-fleet-management-crds.md).

---

## Lightweight / edge / IoT (and local-dev cousins)

**Production vs local-dev (do not mix these in an RFP):**

| Production-capable on real Linux/ARM hosts | Local-dev / CI only |
| --- | --- |
| **k3s**, **MicroK8s**, **k0s** | **kind**, **k3d**, **minikube** |

k3s in production ≠ k3d. MicroK8s on a NUC ≠ MicroK8s as a laptop snap for tutorials.

### k3s

**TLDR:** CNCF-related lightweight **certified** distro (SUSE/Rancher origin; donated). Single binary; SQLite default; Flannel + Traefik + local-path + Spegel bundled. **Designed for production** at the edge — not a toy.

| Dimension | Notes |
| --- | --- |
| Typical use | Edge, IoT, ARM/SBC, air-gapped small sites, Rancher downstreams, “K8s without a platform org” |
| Control-plane footprint | Single process wraps CP components. External-DB **sizing guide** (not a k3s-process SLA): Small ≤10 nodes / 1 vCPU 2 GB RAM on the DB, up through XX-Large 500+ nodes / 16 vCPU 64 GB — see [Requirements](https://docs.k3s.io/installation/requirements). |
| HA | **External DB** (MySQL/Postgres/etcd) with ≥2 servers, **or** embedded etcd with **odd** server count (`--cluster-init`). Agents tunnel to servers. |
| CNI / storage | **Flannel** default (disable for Calico/Cilium). **local-path-provisioner**. Traefik ingress, ServiceLB, kube-router network policy. |
| Air-gap | [Official](https://docs.k3s.io/installation/airgap): private registry, per-node image import, or **embedded registry mirror (Spegel)**. |
| Who operates | Site admins or Rancher/Fleet. |
| When **not** | You need CIS-hardened datacenter defaults and upstream-shaped CP pods → **RKE2**. You need OpenShift operators/SCC. You only wanted Docker-on-a-laptop → **k3d**. |

Official: [docs.k3s.io](https://docs.k3s.io/).

### MicroK8s

**TLDR:** Canonical **snap** of upstream Kubernetes. Calico default. HA **automatically** with three or more nodes (Dqlite). Strong Ubuntu/Core story; CAPI provider exists.

| Dimension | Notes |
| --- | --- |
| Typical use | Ubuntu estate, constrained edge, workstation clusters that might grow to small HA |
| Control-plane footprint | All HA nodes run the control plane; a subset vote on Dqlite. Worker-only joins from 1.23 (`--worker`) for low-end devices. |
| HA | ≥3 nodes → HA yes (docs). API LB/VIP is **not** fully automatic — plan kube-vip/HAProxy for a stable endpoint. Optional etcd HA is “more involved” (Canonical points at upstream kubeadm HA). |
| CNI / storage | **Calico VXLAN** default (1.19+). Storage via add-ons (hostpath, etc.). |
| Air-gap | [Offline install](https://canonical.com/microk8s/docs/install-offline): snap + assertions, default gateway requirement, image sideload or private registry. |
| Who operates | Linux/Ubuntu team; optional Canonical support. |
| When **not** | Non-snap/immutable OS policy (Talos); you standardized on Rancher+k3s; you need kubeadm-identical internals for CKA-style ops (kind/kubeadm closer). |

Official: [High availability](https://canonical.com/microk8s/docs/high-availability), [CNI](https://canonical.com/microk8s/docs/configure-cni). Pack: [others.md](06-platform-deep-dives/others.md).

### k0s

**TLDR:** Mirantis-stewarded **single binary**, kernel as the only host dep. Certified upstream K8s. Default **Kube-router**. k0sctl for LCM. Optional commercial support.

| Dimension | Notes |
| --- | --- |
| Typical use | Bare metal, mixed OS, edge, “no extra packages on the host” |
| Control-plane footprint | Docs: modest **1 vCPU / 1 GB RAM** to start. Controllers isolated from workers by default. |
| HA | Multiple controllers + **TCP load balancer**, or built-in **CPLB** (Keepalived VIP) when you have no external LB. etcd colocated on controllers by default. Two controllers ≠ HA. |
| CNI / storage | **Kube-router** default; Calico bundled alternative; `custom` CNI. **CSI of your choice** — k0s deliberately avoids opinionated storage add-ons. |
| Air-gap | [OCI image bundles](https://docs.k0sproject.io/head/airgap-install/) in `$K0S_DATA_DIR/images` on **workers**; `k0s airgap` tooling; optional `imagePullPolicy: Never`. |
| Who operates | You; Mirantis support subscriptions exist. Fleet-adjacent: **k0rdent** (CAPI-based, distribution-agnostic) is listed by the k0s project — evaluate separately, not a k0s default. |
| When **not** | You want Rancher-native RKE2/K3s; you need a full PaaS (OCP/KubeSphere). |

Official: [docs.k0sproject.io](https://docs.k0sproject.io/), [HA](https://docs.k0sproject.io/head/high-availability/).

### kind (Kubernetes IN Docker)

**TLDR:** SIG Testing tool: **kubeadm nodes as containers**. Built to test Kubernetes itself. CNCF-conformant installer. **Local development and CI — not production.**

| Dimension | Notes |
| --- | --- |
| Typical use | CI, multi-node tests, matching upstream versions, CAPI bootstrap throwaway mgmt cluster |
| HA | Multi-node including HA **inside Docker** — still a laptop/CI topology |
| CNI / storage | kindnet; host Docker disk |
| Who operates | Developers / pipelines |
| When **not** | Any shared production, edge site, or “HA” that must survive a Docker daemon reboot on one workstation |

Official: [kind.sigs.k8s.io](https://kind.sigs.k8s.io/). Upstream learning env: [kubernetes.io learning environment](https://kubernetes.io/docs/setup/learning-environment/).

### k3d

**TLDR:** Community wrapper to run **k3s inside Docker**. Explicitly for **local development**. **Not an official SUSE/Rancher product.**

| Dimension | Notes |
| --- | --- |
| Typical use | Fast inner-loop, Tilt, CI with k3s semantics (SQLite/Flannel/Traefik) |
| When **not** | Production, edge appliances, anything that must outlive Docker |

Official: [k3d.io](https://k3d.io/stable/).

### minikube

**TLDR:** Kubernetes project local cluster for **application developers and new users**. VM, container, or bare-metal drivers; rich add-ons. **Not a production distro.**

Official: [minikube.sigs.k8s.io](https://minikube.sigs.k8s.io/docs/).

---

## Full distros / enterprise-adjacent

### RKE2 (Rancher Kubernetes Engine 2)

**TLDR:** SUSE’s **datacenter** distribution (also “RKE Government”). CIS-oriented, FIPS path, control plane as **static pods** + containerd (not RKE1/Docker). Default CNI **Canal**. This is what Rancher creates for “real” on-prem clusters.

| Dimension | Notes |
| --- | --- |
| Typical use | Datacenter, regulated, Windows agents (Calico/Flannel), Rancher-provisioned prod |
| Control-plane footprint | Servers schedulable by default; **minimum HA = 3 servers + 0 agents**. Odd etcd quorum. |
| HA | Fixed **registration address** (LB) — supervisor **9345**, Kubernetes API **6443**. |
| CNI / storage | Canal default; Cilium/Calico/Flannel/Multus bundled. **Bring a CSI** (Longhorn, vSphere, cloud CSI, local-path chart). Changing CNI on a live cluster is unsupported. |
| Air-gap | [Official](https://docs.rke2.io/install/airgap) image tarballs (core + CNI). SELinux RPM if enforcing. |
| Who operates | You or Rancher Prime. |
| When **not** | Tiny IoT (k3s); you wanted OpenShift; you only needed kind. |

Official: [docs.rke2.io](https://docs.rke2.io/), [HA](https://docs.rke2.io/install/ha), [CNI](https://docs.rke2.io/networking/basic_network_options).

### Talos Linux (Sidero Labs)

**TLDR:** **Immutable OS built only to run Kubernetes.** No SSH/shell; **talosctl** + API. Flannel default. Production notes require a real Kubernetes endpoint (LB or VIP) and Talos API reachability (TCP **50000**).

| Dimension | Notes |
| --- | --- |
| Typical use | Hardened bare metal / cloud; GitOps node config; pairing with **Omni** for mixed-infra fleets |
| Control-plane footprint | Kubernetes CP + Talos machined; no general-purpose OS daemons |
| HA | Dedicated TCP LB on **6443** (and 50000 if nodes not directly reachable) **or** Talos **VIP**. KubePrism on nodes. |
| CNI / storage | **Flannel** managed by Talos; set `cni.name: none` for Cilium/Calico. **Bring CSI.** |
| Air-gap | Registry mirrors; Talos **image cache** (1.9+); local NTP; **self-hosted Discovery Service** (license) if fully disconnected from `discovery.talos.dev`. |
| Who operates | Platform team via API; Omni optional (SaaS or self-hosted). |
| When **not** | Teams that debug via SSH on nodes; need a distro with Traefik/local-path bundled (k3s). |

Official: [docs.siderolabs.com](https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started), [prod notes](https://docs.siderolabs.com/talos/v1.13/getting-started/prodnotes), [air-gapped](https://docs.siderolabs.com/talos/v1.13/platform-specific-installations/air-gapped).

### KubeSphere

**TLDR:** **Distributed OS / multi-tenant platform** with Kubernetes as the kernel — **not** a kubeadm replacement by itself. **KubeKey** installs Kubernetes (and can install K3s). Console + extensions (DevOps, observability, multi-cluster). CNCF member / conformance-certified platform messaging.

| Dimension | Notes |
| --- | --- |
| Typical use | Enterprises wanting a wizard UI and app ecosystem, especially CN-centric ops |
| HA / CNI / storage | Via KubeKey cluster config (installer-driven), not a single global default like k3s Flannel |
| Air-gap | Documented for Kubernetes + KubeSphere installs |
| Who operates | Platform team on ks-core + Extensions Center |
| When **not** | You already standardized on OCP/Rancher/hyperscaler consoles; you only needed a distro |

Official: [kubesphere.io](https://www.kubesphere.io/), [docs v4.2](https://docs.kubesphere.co/v4.2.0/), [KubeKey](https://github.com/kubesphere/kubekey/).

### Platform9 Managed Kubernetes (PMK)

**TLDR:** **SaaS management plane** remotely deploys/upgrades Kubernetes on **your** private/public/edge infrastructure. Closer to “managed kubeadm-class clusters anywhere” than to a unique node binary.

| Dimension | Notes |
| --- | --- |
| Typical use | Hybrid/edge when you want a vendor to operate Kubernetes LCM without moving data to a hyperscaler |
| HA | SaaS plane HA is vendor-side; cluster HA follows PMK topology. Support matrix lists Flannel/Calico/Cilium, MetalLB, etc. |
| Air-gap | **Unverified as a first-class dark site** in public HTML used for this pack — outbound to SaaS is the default model. Confirm with Platform9 if air-gap is mandatory. |
| Who operates | Platform9 SRE + your host/OS team |
| When **not** | Air-gapped / no SaaS; you already have Rancher/ACM; you wanted a specific binary distro only |

Official: [docs.platform9.com/managed-kubernetes](https://docs.platform9.com/managed-kubernetes).

---

## OS layer (not Kubernetes distros)

These are **node operating systems**. You still pick kubeadm, RKE2, EKS, Talos (Talos *is* both OS and K8s host), etc.

| OS | What it is | Typical pairing | When **not** |
| --- | --- | --- | --- |
| **Talos Linux** | Immutable, API-only, K8s-only OS | Self-managed / Omni | Need SSH, general-purpose Linux |
| **Bottlerocket** | AWS-sponsored immutable container host; EKS-optimized AMIs include containerd/kubelet | **EKS** managed/self-managed/Karpenter; also ECS | Multi-cloud bare metal as primary (possible but AWS-centric tooling) |
| **Flatcar Container Linux** | Immutable, Ignition, CoreOS successor; CNCF-associated community | kubeadm / CAPI / cloud images | Want Talos-style no-SSH or Bottlerocket+EKS support path |

Official: [Bottlerocket on EKS](https://docs.aws.amazon.com/eks/latest/userguide/eks-optimized-ami-bottlerocket.html), [bottlerocket.dev](https://bottlerocket.dev/en/), [aws.amazon.com/bottlerocket](https://aws.amazon.com/bottlerocket/). Flatcar: project docs at [flatcar.org](https://www.flatcar.org/) (community OS; not a K8s installer).

---

## Learning path

### 1. Official docs (read in this order)

1. [Kubernetes: production vs learning](https://kubernetes.io/docs/setup/learning-environment/) — internalize **kind/minikube ≠ prod**.
2. [kubeadm create](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/) + [HA topology](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/).
3. [Cluster API book](https://cluster-api.sigs.k8s.io/).
4. Pick **one** lightweight: [k3s](https://docs.k3s.io/) **or** [MicroK8s](https://canonical.com/microk8s/docs) **or** [k0s](https://docs.k0sproject.io/).
5. If datacenter: [RKE2](https://docs.rke2.io/) and [Rancher deep dive](06-platform-deep-dives/rancher.md).
6. If immutable: [Talos getting started](https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started) + [prod notes](https://docs.siderolabs.com/talos/v1.13/getting-started/prodnotes).

### 2. Verified videos (YouTube oEmbed, Aug 2026)

Prefer these over random “Top 10 distros” listicles. Durations from oEmbed/watch metadata where available; talks age — pair with current docs.

| Topic | Title | Channel | URL |
| --- | --- | --- | --- |
| Cluster API | Cluster API Providers: Intro, Deep Dive, and Community | CNCF | https://www.youtube.com/watch?v=QA4OhqLKJn4 |
| CAPI + MicroK8s | Learn Cluster API: Hands on deploying MicroK8s | Cloud Native Skunkworks | https://www.youtube.com/watch?v=3uSHsR-dUJM |
| k3s production | Running K3s… in Production for the Edge & Beyond (KubeCon EU 2020) | CNCF | https://www.youtube.com/watch?v=aR12Oij4CYw |
| Talos air-gap | Talos Omni Kubernetes stack, completely air-gapped | Sidero Labs | https://www.youtube.com/watch?v=ExpIWRdrKEQ |

**Thin video coverage (docs > YouTube):** RKE2 CIS/air-gap walkthroughs, k0sctl HA, Platform9 architecture, Bottlerocket node ops — use vendor docs first. Fleet-scale talks remain in [12-fleet-management-youtube.md](12-fleet-management-youtube.md).

---

## Org-scale decision tips

1. **Standardize two production form-factors max** (e.g. RKE2 datacenter + k3s edge, or Talos everywhere, or OCP everywhere). Mixing four distros without a paved road is called out as a hybrid anti-pattern in [08-hybrid-onprem-reality.md](08-hybrid-onprem-reality.md).
2. **Fleet ≠ distro.** 100s of k3s clusters still need GitOps/policy hubs (Rancher Fleet, CAPI+Argo, ACM).
3. **Local-dev should match APIs, not necessarily the distro.** kind is the closest to kubeadm/upstream; k3d matches k3s opinions.
4. **Do not treat OpenShift, NKP, or GKE as “just another flavor”** in this table — they are platforms or managed services.

---

## Thin / unverified areas

| Item | Status |
| --- | --- |
| Numerical max nodes for k3s/k0s/MicroK8s/Talos as a **supported** config | Use current vendor support matrices; this pack does **not** invent them |
| Platform9 fully disconnected / sovereign control plane | **Not verified** from public overview pages used here |
| KubeSphere 4.x feature parity vs 3.x multi-cluster | Confirm in [docs.kubesphere.co](https://docs.kubesphere.co/v4.2.0/) for your version |
| k0rdent vs Rancher/ACM at 1k clusters | Marketing on k0s site; **PoC** — not a published quota in this pack |
| Exact RKE2 default StorageClass | Bundled CNI is Canal; **CSI is bring-your-own** in official networking/install docs |

See also: [15-agentic-ai-confidential-sandboxing.md](15-agentic-ai-confidential-sandboxing.md) (workloads/runtimes on top of any flavor).
