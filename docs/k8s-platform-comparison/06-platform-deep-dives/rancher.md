# SUSE Rancher (+ RKE2 / K3s) Deep Dive

**TLDR:** Rancher is a **multi-cluster manager** (not a hyperscaler-managed control plane). Provision **RKE2** (datacenter) and **K3s** (edge), import/manage EKS/AKS/GKE, and deliver apps with **Fleet** (Continuous Delivery) plus **Apps** (Helm Charts). Published HA sizing goes to **Large = 500 clusters / 5,000 nodes** per upstream install; **Larger** needs custom SUSE evaluation. Fleet’s “million clusters” marketing is **aspirational**—do not equate it with Rancher Manager’s published requirements. For multi-geo latency, SUSE recommends **multiple Rancher installations**.

---

## Positioning

| Layer | Product |
| --- | --- |
| Management UI/API | **SUSE Rancher** / **Rancher Prime** (enterprise support + Prime features) |
| Datacenter Kubernetes | **RKE2** (CIS-oriented, kube-native distribution) |
| Edge / small footprint | **K3s** |
| GitOps / continuous delivery | **Fleet** (bundled Continuous Delivery in Rancher) |
| App catalog | **Apps** (Helm Charts / repositories; formerly Apps & Marketplace) |
| Optional security adjacency | NeuVector and other SUSE/Prime ecosystem options |

Rancher can run its upstream (“local”) cluster on RKE2, K3s, or hosted EKS/AKS/GKE—but **high-scale docs discourage managed K8s for the upstream** and prefer RKE2 with full node/etcd control.

---

## Deployment models

| Model | How |
| --- | --- |
| Public cloud | Provision RKE2/K3s on cloud VMs; **or** register/import EKS, AKS, GKE into Rancher |
| On-prem | RKE2 on bare metal/VMware/HCI; air-gap install paths |
| Hybrid | One Rancher managing cloud-hosted + on-prem downstream clusters |
| Multi-cloud | Strong fit: same Rancher UX across clouds + DC (depth of cloud LCM still shallower than native cloud fleets) |
| Edge / ROBO | K3s downstreams; Fleet for GitOps; watch agent footprint and WAN |

---

## Fleet / single pane of glass

| Capability | Notes |
| --- | --- |
| Cluster lifecycle | Create/upgrade RKE2/K3s; import existing clusters; node pools / templates |
| GitOps | **Fleet** GitRepo / HelmOps bundles → YAML, Helm, Kustomize |
| Apps / Charts | Cluster **Apps** UI: HTTP, Git, and (newer) **OCI** Helm repos via `ClusterRepo` |
| Identity / tenancy | Auth providers; clusters & projects; prefer groups at scale |
| Observability | Monitoring/Logging charts; ship to enterprise backends |
| Networking / mesh | Charts for ingress, Istio, etc.—assemble vs OCP opinionation |
| Policy | CIS hardening guides; Gatekeeper/Kyverno via charts; NeuVector options |
| Break-glass | **Authorized Cluster Endpoint (ACE)** for RKE2/K3s bypasses Rancher API path |

---

## Scale: ~100 / ~1,000 / ~10,000

### Published sizing (Rancher Manager upstream HA)

Official **Installation Requirements** ([latest / v2.14](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html) as of Aug 2026) for RKE2 upstream nodes (**≥3 nodes for production**):

| Size | Max clusters | Max nodes | vCPU / RAM **per upstream node** |
| --- | --- | --- | --- |
| Small | 150 | 1,500 | 4 / 16 GB |
| Medium | 300 | 3,000 | 8 / 32 GB |
| Large (*) | **500** | **5,000** | 16 / 64 GB |
| Larger (†) | Custom | Custom | Contact Rancher for evaluation |

Assumptions called out in docs include: &lt;60k objects per resource type, ≤120 pods/node, ≤200 CRDs upstream / ≤100 downstream, **≤50 Fleet deployments**. SSD/NVMe for etcd; Large needs scale best practices.

**K3s upstream** uses similar cluster/node maxima with additional external DB sizing guidance.

### Band guidance

| Band | Practical pattern |
| --- | --- |
| **~100** | One HA Rancher (Small/Medium); Fleet + Apps |
| **~1,000** | Beyond published Large (500)—plan **custom Larger eval** and/or **≥2 regional Rancher installs**; do not assume one UI |
| **~10,000** | Multiple geo/compliance Rancher domains + hierarchical Git; Fleet per install. **No published single-install 10k guarantee** |

### Unverified / marketing vs published

| Claim | Status |
| --- | --- |
| Fleet “designed to manage up to a **million** clusters” (Fleet overview) | **Aspirational product vision**—not Rancher Manager HW/sizing proof |
| “Larger” than 500 clusters | Docs: possible with ad-hoc tuning; **requires vendor custom evaluation**—treat as **unverified** until PoC |
| Historical community scale anecdotes | Not a substitute for current requirements tables |

**Fleet-only lab (beyond Manager Large=500):** [SUSE Fleet scale experiment](https://www.suse.com/c/rancher_blog/scaling-kubernetes-gitops-with-fleet-experiment-results-and-lessons-learnt/) — standalone Fleet, ≤50 tiny bundles, virtual k3k downstreams: **500** OK (~90s), **2,000** workable but etcd/API-bound (~100k BundleDeployments), **4,000** broke. Limit is **BundleDeployment count**, not cluster count alone; aligns with [Fleet best practices](https://fleet.rancher.io/tutorials/best-practices).

### At-scale ops (from SUSE tuning docs)

- Prefer **multiple Rancher installs** when clusters span the world (latency).  
- Co-locate upstream nodes; **etcd on SSD**, typically **3 etcd nodes**.  
- External auth + **group** bindings to control `RoleBinding` explosion (~60k/type soft pain).  
- Prefer current **Apps** (`apps.catalog.cattle.io`) over legacy project apps (keeps data downstream).  
- ACE to offload kubectl traffic from Rancher.  
- High-scale: prefer **RKE2 upstream**, not hosted EKS/AKS/GKE for the local cluster.

---

## App catalogs

| Mechanism | Role |
| --- | --- |
| **Apps → Charts** | Deploy Helm charts from repos to a cluster |
| **Repositories (`ClusterRepo`)** | HTTP(S) index.yaml, Git, OCI (v2.9+) |
| Private catalogs | Add private Helm/OCI/Git repos; air-gap mirrors |
| Fleet | Fleet-wide continuous delivery of charts/YAML (scale via GitRepo targets; watch ≤50 Fleet deployments assumption) |
| Artifact Hub | Usable as any Helm source—**governance is yours** |

Governance pattern: private OCI + Fleet promotion + admission policy; don’t treat public Charts as production trust.

---

## Ops & commercial themes

| Theme | Notes |
| --- | --- |
| Licensing | Open-source Rancher + **Rancher Prime** subscription for enterprise support/features |
| Footprint | You run upstream HA + cattle agents on every downstream |
| Skills | Generalist K8s + Rancher; easier hiring than OCP specialists for many orgs |
| vs OCP | More upstream-CNCF flexible; less opinionated PaaS (SCC, OperatorHub depth) |
| vs NKP | Similar “mgmt plane over many distros” story; NKP ties to Nutanix editions; Rancher broader OSS ecosystem |
| vs cloud Fleets | Better multi-cloud UX; weaker native cloud IAM/LB/upgrade depth for imported EKS/AKS/GKE |

---

## Strengths / weaknesses

**Strengths:** Multi-cloud/on-prem single pane; RKE2/K3s continuum; Fleet GitOps; Apps/Charts + OCI; published sizing tiers; ACE; air-gap culture.  
**Weaknesses:** You own management-plane HA; Large stops at **500** published clusters; “million clusters” Fleet claim is not a sizing SLA; imported cloud clusters ≠ full native Fleet Manager depth; RoleBinding/etcd pressure at high tenancy.

**Best fit:** CNCF-aligned hybrid/multi-cloud fleets; edge with K3s; orgs that want one ops UX without OpenShift opinionation or Nutanix lock-in.

Architecture / management-plane scale vs other vendors: [10-fleet-management-architecture.md](../10-fleet-management-architecture.md). Fleet CRDs/CRs (GitRepo/Bundle, provisioning + CAPI): [13-fleet-management-crds.md](../13-fleet-management-crds.md).

---

## Key sources

- [Installation requirements (latest / v2.14)](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html) — Small/Medium/Large tables; Prime Hosted noted separately  
- [Tuning Rancher at scale (latest / v2.14)](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/best-practices/tuning-rancher-at-scale.html) — multi-install latency, etcd, ACE, RoleBindings  
- [Fleet / Continuous Delivery](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/integrations/fleet/fleet.html)  
- [Fleet overview](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/integrations/fleet/overview.html) — includes aspirational scale language  
- [Helm Charts and Apps](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/cluster-admin/helm-charts-in-rancher/helm-charts-in-rancher.html)
