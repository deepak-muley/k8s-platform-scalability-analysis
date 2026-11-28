# Fleet Management Architecture & Management-Plane Scale

**TLDR:** Fleet products differ less by “can they manage clusters?” and more by **who hosts the management plane** (vendor SaaS vs customer hub/management cluster) and **how work is fanned out** (pull agents / per-cluster GitOps vs hub-centric controllers). At hundreds–thousands of clusters, every customer-hosted hub hits the same physics: **API server + etcd + controller reconcile + policy/GitOps object multiplication**. Hyperscalers mostly **absorb that plane into SaaS** and publish **membership quotas**; OCP ACM / Rancher / NKP make **you** size and shard the hub. NKP’s published platform-app **CPU/memory minima** (and the explicit Starter→Pro failure when workers are undersized) are the clearest public signal that **management-plane microservice requests** can block scale before any “max clusters” number appears.

Research snapshot: **August 2026**. Quotas and SKUs change—re-validate before RFP. Numerical limits that are not published are marked **unverified**.

**Related (do not duplicate):** scale bands and published quotas live in [02-scale-and-fleet.md](02-scale-and-fleet.md). Fleet **CRD/CR object families** (membership, LCM, policy, app delivery) live in [13-fleet-management-crds.md](13-fleet-management-crds.md). This doc is the **architecture + how the management plane scales** deep dive.

---

## The questions this doc answers

1. How does fleet management **work** across vendors (control-plane topology)?
2. How do they manage **fleet technology** (agents, GitOps, policy, inventory)?
3. How do they **scale the management plane**—and what breaks first?
4. For **NKP** specifically: what do local/official docs say about one management cluster managing many workloads, and about **platform microservice resource requests**?

---

## Taxonomy: management-plane models

| Model | Who runs the fleet control plane? | Typical products | Scale lever |
| --- | --- | --- | --- |
| **A. Managed SaaS fleet plane** | Vendor operates Hub/Fleet API | GKE Fleet; AKS Fleet Manager (+ managed hub); EKS Capabilities (Argo CD/ACK/kro in AWS CP) | Quotas, multi-fleet/multi-account partitioning; customer rarely sizes hub etcd |
| **B. Customer-hosted hub / management cluster** | You run a K8s cluster that holds inventory + controllers | NKP management + Kommander; OCP ACM hub; Rancher upstream; TMC Self-Managed | Vertical size hub, dedicated node pools, multi-hub / hub-of-hubs |
| **C. Hybrid attach** | SaaS or hub + agents on non-native clusters | GKE attached; AKS Arc members; EKS Connector/Anywhere; NKP Attached (Ultimate) | Agent footprint + feature parity matrix; often weaker LCM than native members |

Most large orgs end up with **B or C for on-prem/edge** and **A for cloud-native fleets**, then glue with Git as the global contract.

```
                    ┌──────────────────────────┐
                    │  Org policy + Git (SoT)  │
                    └────────────┬─────────────┘
           ┌─────────────────────┼─────────────────────┐
           ▼                     ▼                     ▼
   SaaS Fleet API          Customer Hub A         Customer Hub B
   (GKE/AKS/EKS Cap)       (ACM/NKP/Rancher)      (region / env)
           │                     │                     │
     pull agents /           klusterlet /           agents /
     Config Sync             tunnel / CAPI          Fleet agent
```

---

## Comparison table: management plane | scale strategy | single-pane limits | failure modes

| Platform | Management-plane model | How they scale the plane | Published single-pane / membership limits | Dominant failure modes at high cluster count |
| --- | --- | --- | --- | --- |
| **GKE Fleet / Enterprise** | **SaaS** Fleet (Hub) service in Google Cloud; Config Sync / Policy Controller agents on members | Multi-fleet / multi-project; request quota increases; **per-cluster** Config Sync reconcilers (not one monolithic hub reconciler) | Default **250** global / **50** regional memberships per fleet ([quotas](https://cloud.google.com/kubernetes-engine/fleet-management/docs/quotas)); one fleet per host project | Hard membership quotas; VPC/project coupling for MCI/MCS; agent/reconciler footprint on members |
| **EKS** | **No classic Fleet Manager**; **Organizations + quotas**; optional **managed Argo CD Capability** (AWS CP) + ACK/kro | Multi-account/region; multiple Argo hubs; raise cluster quotas; Connector is visibility-only | Default **100** clusters/account/region; Connector registered default **10**/region ([EKS quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html)); Argo Capability hard app SLA **not publicly documented** | Account sprawl; DIY policy plane; Connector quota misconception; GitOps hub saturation if self-hosted |
| **AKS Fleet Manager** | Azure **regional** Fleet resource + optional **Microsoft-managed AKS hub** (`hub`); member agents **pull** desired state | Multiple Fleet Managers; Arc for non-Azure; do **not** put user workloads on hub | **1,000** members per Fleet Manager ([FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq)); AKS **5,000**/subscription global | Regional Fleet DR limits; Arc feature parity gaps; subscription/region AKS quotas |
| **OCP ACM** | Customer **hub** cluster; **klusterlet** on managed clusters (pull prescriptions); optional **Multicluster Global Hub** | Size hub; reduce policy×cluster product; Global Hub + regional hubs; managed-cluster migration/rebalance | No single fixed max; **3,500+ SNO** scale-tested (ACM 2.10 blog); Global Hub when one hub insufficient | Hub API/etcd; search DB; policy fan-out; WAN latency to edge |
| **NKP** | Customer **management cluster** (self-managed) + **Kommander** fleet UX; **Konvoy/CAPI** for managed LCM; **Flux** GitOps (Ultimate); **Attached** clusters (Ultimate) | Enlarge management workers; separate obs/controller pools (**unverified** beyond minima); **multiple management clusters** by geo/BU; config maxima on Support Portal only | **No public numerical fleet max**; community “as many as you’d like”; Support Portal **Configuration Maximums** (account required) | Platform-app **request sum** vs worker capacity; CAPI/controller load; obs stack; unpublished ceiling → PoC risk |
| **Rancher** | Customer **Rancher Manager** on upstream K8s; downstream **cattle-cluster-agent**; **Fleet** GitOps (pull deploy) | Published Small/Med/Large sizing; etcd/SSD; ACE bypass; multi-Rancher for geo; Fleet **sharding** / worker tuning | Docs Large = **500** clusters / **5k** nodes; Larger = custom eval ([requirements](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html)) | Upstream etcd/`RoleBinding` growth; UI payload; Fleet BundleDeployment × clusters; latency |

---

## Cross-cutting strategies for “hub / management-plane scale”

These are the patterns vendors (and mature platform teams) use when a single management plane saturates. Map them to the comparison table above.

| Strategy | What it does | Who documents / embodies it |
| --- | --- | --- |
| **Partitioned fleets / multi-hub** | Cap blast radius and object count per plane | GKE multi-fleet; AKS multi-Fleet Manager; Rancher multi-install; NKP multiple management clusters; ACM regional hubs |
| **Hub-of-hubs** | Aggregate inventory/compliance above regional hubs | **ACM Multicluster Global Hub** (clearest productized pattern) |
| **Managed SaaS control plane** | Vendor runs Hub API, scaling, upgrades | GKE Fleet; AKS Fleet hub; EKS Capabilities |
| **Dedicated node pools / larger hubs** | Isolate controllers, etcd, observability from each other | Rancher etcd-dedicated guidance; ACM hub sizing; NKP Pro/Ultimate worker minima; Fleet controller node selectors |
| **Agent-light / pull-based fan-out** | Hub writes desired state; agents pull/reconcile locally → less hub → spoke API fan-in | OCM/ACM klusterlet; AKS `fleet-member-agent` pull; Rancher/Fleet pull deploy; GKE Config Sync on members |
| **Sharding controllers + rate limits + watch caches** | Split reconcile load; protect API server | Fleet static sharding; CAPI concurrency/QPS tuning (ops practice); Rancher `CATTLE_SYNC_ONLY_CHANGED_OBJECTS` |
| **Move heavy policy/app delivery off the hub** | Per-cluster GitOps / root reconcilers; ACE/direct kube API | GKE Config Sync architecture; EKS Argo Capability; Rancher ACE; app-of-apps per region |
| **Quota increase vs architectural split** | Raise cloud membership/cluster quotas **or** design multi-plane early | GKE/EKS/AKS quota tickets vs multi-fleet design in [02-scale-and-fleet.md](02-scale-and-fleet.md) |

**Rule of thumb:** if the limit is a **cloud quota**, prefer **multi-fleet + quota request**. If the limit is **hub etcd/API**, prefer **multi-hub / hub-of-hubs** and reduce **policy × cluster** and **Application × cluster** products—those usually break before raw cluster count.

---

## Platform deep dives (architecture + plane scaling)

### 1. NKP (Nutanix Kubernetes Platform)

#### How fleet management works

From the **NKP 2.17 User Guide** (local PDF: `~/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf`; Concepts pp. 19–20, Ultimate pp. 31–33):

| Concept | Role |
| --- | --- |
| **Konvoy** | Cluster lifecycle (Cluster API, CNI, CSI, autoscaler, cert-manager) |
| **Kommander** | Fleet management: centralized observability, governance, UI, platform/catalog apps |
| **Management cluster** | Where NKP is installed; **self-managed**; in multi-cluster mode it manages other clusters. Docs encourage **not** running customer workloads here except single-cluster setups |
| **Managed cluster** | Created by NKP; management cluster owns **infra + lifecycle + apps** |
| **Attached cluster** (Ultimate) | Created outside NKP; connected so NKP can manage **applications** (lifecycle not fully owned) |
| **GitOps** (Ultimate) | FluxCD-based continuous deployment; agents reconcile Git vs cluster |
| **Workspaces** | Grouping for platform apps and attached/managed clusters |

Ultimate positioning (User Guide): a management cluster that “manages **many** attached or managed Kubernetes clusters through a centralized management dashboard.” Network-restricted attach is supported (tunnel path; `kubetunnel` appears as a management platform app).

```
┌──────────────────────────────────────────────┐
│           NKP MANAGEMENT CLUSTER             │
│  Konvoy (CAPI) + Kommander + Flux + UI/Obs   │
│  Platform apps with published CPU/mem minima │
└─────────────────────┬────────────────────────┘
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     Managed      Managed     Attached
     (CAPI LCM)   (CAPI LCM)  (apps/GitOps; Ultimate)
```

#### How they manage fleet technology

- **Inventory / LCM:** CAPI objects on the management cluster for NKP-managed clusters; `KommanderCluster` attach flow for attached clusters.
- **App / config delivery:** Flux (`kommander-flux`) as foundational app; workspace platform apps deployed on attach/create.
- **Policy:** Gatekeeper among default workspace apps (and other platform apps by edition).
- **Observability:** Centralized Grafana / Thanos / OpenCost paths on Ultimate management plane (see management-app table below).

#### Management-plane scale & resource requests (official)

**Node minima (User Guide tables 65–68, PDF pp. 790–792):**

| Edition | Management CP | Management workers | Notes |
| --- | --- | --- | --- |
| **Starter** | 3× (2 vCPU, 8 GiB) | **2×** (4 vCPU, 8 GiB) | AHV only |
| **Pro / Ultimate** | 3× (4 vCPU, 16 GiB) | **4×** (8 vCPU, 32 GiB) | Default create matches this |

**Explicit scaling failure mode (Starter table note, PDF p. 790):**

> If you have **two worker nodes** in your Starter NKP management and managed clusters and you apply for a **Pro or Ultimate** license, the **additional Pro or Ultimate features fail** because your environment does **not have enough cluster resources** to deploy them.

That is the clearest **official** statement that **platform microservice footprint** (requests/scheduling capacity)—not a marketing cluster-count—gates management-plane capability.

**Management-cluster application minima (User Guide “Management Cluster Application Requirements”, PDF pp. 793–794).** Values below are from PDF text extraction of the official table; treat **kommander-flux memory** carefully (see note).

| Application ID | Deployed by default | Minimum resources (as extracted) | PriorityClass |
| --- | --- | --- | --- |
| centralized-grafana* | Yes | cpu: 200m, memory: 100Mi | NKP Critical |
| centralized-OpenCost* | Yes | cpu: 1200m, memory: 4151Mi (+ 32Gi PV) | NKP High |
| dex | Yes | cpu: 100m, memory: 50Mi | NKP Critical |
| dex-k8s-authenticator | Yes | cpu: 100m, memory: 128Mi | NKP High |
| karma* | Yes | N/A | NKP Critical |
| kommander | Yes | cpu: 1100m, memory: 896Mi | NKP Critical |
| kommander-appmanagement | Yes | cpu: 300m, memory: 256Mi | NKP Critical |
| **kommander-flux** | Yes | cpu: **500m**, memory: **250Gi** † | NKP Critical |
| kommander-ui | Yes | cpu: 100m, memory: 256Mi | NKP Critical |
| kubefed | Yes | cpu: 300m, memory: 192Mi | NKP Critical |
| kubetunnel | Yes | cpu: 200m, memory: 148Mi | NKP Critical |
| thanos* | Yes | N/A | NKP Critical |
| traefik-forward-auth-mgmt | Yes | cpu: 100m, memory: 128Mi | NKP Critical |

\* Ultimate-only auto-deploy.  
† **Extraction caveat:** PDF column wrapping produced `cpu: 500m / memory: 250Gi` for `kommander-flux`. A **250Gi memory request** is not a credible Flux minimum; an independent local extract of the same User Guide recorded `5000m / 5Gi`. **Verify the visual table in the portal/PDF before using either number in an RFP.** What *is* reliable: Flux is a **required foundational** management app, and management apps collectively consume **material** CPU/memory beyond empty-cluster CAPI.

**Workspace platform apps** (Gatekeeper, Istio, Velero, Loki, etc.) add further requests on **attached/managed** clusters; docs warn they need **more resources than solely deploying or attaching** (PDF p. 795).

**Configuration maximums:** User Guide directs readers to **Nutanix Support Portal → NKP Configuration Maximums** (account required). **No public numerical “max managed clusters per management cluster”** appears in the User Guide extract used for this pack—aligned with [sources.md](sources.md) gap table.

#### What breaks when one management cluster tries to run “100s” of clusters

Documented or strongly implied by official + operational physics:

1. **Scheduler / capacity:** Sum of platform-app requests vs worker allocatable (Starter→Pro failure is the canonical symptom).
2. **CAPI + Kommander controllers:** More `Cluster`/`Machine`/`KommanderCluster` objects → API server & etcd pressure (standard CAPI hub problem; NKP does not publish a public concurrency cookbook in the User Guide).
3. **GitOps / Flux:** Foundational on management *and* applicable to managed clusters—object churn scales with apps × clusters.
4. **Centralized observability / cost (Ultimate):** OpenCost alone documents **~1.2 CPU + ~4 GiB** minimum plus PV—central metrics paths grow with fleet cardinality.
5. **Unpublished config maxima:** Without Support Portal numbers, **PoC soak tests** are mandatory before assuming a single global management cluster.

**How NKP expects you to scale (documented direction):** enlarge management cluster to edition minima (and beyond for workload); prefer workloads on managed/attached clusters; for very large estates, **multiple management planes** (by region/BU)—there is **no productized hub-of-hubs** equivalent to ACM Global Hub in the public User Guide.

**Local research note (re-checked Aug 9, 2026):** `/Users/deepak/Documents/Nutanix-Public-Docs` **exists** (`stat` OK, `nlink=9`) but remains **unreadable** (macOS Documents TCC: `ls`/`cp`/`listdir` → Operation not permitted). Fleet/mgmt evidence above is from the official **NKP 2.17 User Guide PDF** at `/Users/deepak/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf`, cross-checked against extracts under `/Users/deepak/go/src/github.com/deepak-muley/dm-gitops-scale/docs/nkp/` (`NKP-OFFICIAL-LIMITS.md` records `kommander-flux` as **5000m / 5Gi**—prefer that over the wrapped `250Gi` PDF text extract). For PC t-shirt / entity maxes (separate plane), see [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md). When Documents is unlocked, diff any NKP HTML/PDF mirrors there against the Downloads User Guide.

---

### 2. GKE Fleet / GKE Enterprise

#### How it works

- **Fleet** = logical grouping in a **fleet host project** (one fleet per project). Clusters are members of at most one fleet; all clusters in a project share the same membership choice ([plan fleets](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts/plan-fleets)).
- **Fleet service (Hub)** is **Google-operated SaaS**—customers do not size a fleet etcd.
- **Config Sync:** Fleet enables components on members; **Reconciler Manager** creates a **root reconciler per `RootSync`** and **namespace reconciler per `RepoSync`**—intentionally **not** one monolithic reconciler ([architecture](https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/concepts/architecture)). Sync runs **on the member** (pull from Git/OCI/Helm).
- **Policy Controller:** admission/audit agents on members; fleet-default feature configs can auto-apply to new members.

#### How the management plane scales

| Lever | Detail |
| --- | --- |
| Quotas | Default **250** global / **50** regional memberships; **requestable** higher |
| Partition | Multiple fleet host projects by env/geo/BU (Google: minimize fleets *subject to* limits) |
| Offload | Heavy GitOps/policy CPU lives on **members**, not Hub |
| Footprint | Published Config Sync Deployment requests (e.g. reconciler-manager 20m/150Mi; per-reconciler containers documented)—scale with number of RootSync/RepoSync objects |

**Failure modes:** membership quota; VPC ≤75 private clusters; MCI/MCS project/VPC coupling; member reconciler resource pressure on small nodes.

---

### 3. EKS (Capabilities, Organizations, Connector / Anywhere)

#### How it works

EKS has **no AKS/GKE-style Fleet Manager product**. Multi-cluster operations are assembled from:

| Piece | Role |
| --- | --- |
| **AWS Organizations / multi-account** | Blast-radius and quota domains |
| **EKS Capabilities** | **Managed** Argo CD, ACK, kro running in **AWS control plane** (not on your workers) ([Capabilities](https://docs.aws.amazon.com/eks/latest/userguide/capabilities.html)) |
| **Hub-and-spoke Argo** | Capability on a hub EKS; register spokes via Access Entries + cluster secrets ([blog](https://aws.amazon.com/blogs/containers/deep-dive-streamlining-gitops-with-amazon-eks-capability-for-argo-cd/)) |
| **EKS Connector** | Register external clusters for **console visibility**—not a 1k fleet control plane |
| **EKS Anywhere** | Customer-managed clusters (CAPI) for on-prem; pair with GitOps for fleet ops |

#### How the management plane scales

- **SaaS-like for GitOps controllers:** Argo CD Capability removes self-hosted Argo CPU/etcd from workers—AWS scales that plane.
- **Still your problem:** account/region **cluster quotas**, IAM/Access Entry sprawl, and **how many hubs** you create.
- **Per-cluster GitOps** remains a valid alternative when hubs must be isolated.

**Failure modes:** treating Connector defaults (10 registered/region) as fleet capacity; single self-hosted Argo hub etcd meltdown; policy plane DIY.

---

### 4. AKS Fleet Manager (+ Arc)

#### How it works

- **Fleet Manager** = Azure **regional** resource grouping AKS and Arc-enabled members ([concepts](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-fleet)).
- Optional **hub cluster**: Microsoft-managed AKS named `hub`; **fleet-hub-agent** reconciles CRs; **fleet-member-agent** on members **pulls** desired state and reconciles locally ([hub overview](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-lifecycle)).
- Hub restrictions: no user workloads scheduled on hub node; Entra auth; deny assignments lock hub RG.
- **Arc members:** install Fleet Arc extension; published member overhead **≥210 MB memory + 2% of one CPU**, 3 pods in `fleet-system` ([member types](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-member-cluster-types)).

#### How the management plane scales

| Lever | Detail |
| --- | --- |
| Membership cap | **1,000** clusters per Fleet Manager |
| Vendor-operated hub | Microsoft patches/upgrades hub Kubernetes/node image |
| Partition | Multiple Fleet Managers by region/env before hitting 1k |
| Hybrid | Arc for non-Azure (feature matrix is **not** full parity with AKS members) |

**Failure modes:** regional Fleet DR story still limited; Arc capability gaps; AKS subscription/global quotas independent of Fleet membership.

---

### 5. OpenShift ACM (+ Multicluster Global Hub)

#### How it works

- **Hub** cluster runs ACM controllers; each managed cluster runs a **klusterlet** (Open Cluster Management pattern): hub persists prescriptions; agent **pulls** and executes—deliberately reducing hub→spoke API fan-in ([OCM architecture](https://open-cluster-management.io/docs/concepts/architecture/)).
- Inventory: `ManagedCluster` (and related) objects on the hub.
- **Multicluster Global Hub:** when one hub cannot hold the estate, run **regional ACM hubs** under a **global hub** (manager + Grafana + Kafka + PostgreSQL; agent on managed hubs) ([ACM 2.15 Global Hub](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15/html/multicluster_global_hub/multicluster-global-hub)).
- **Managed cluster migration** (2026 materials): rebalance clusters across hubs without treating hubs as static forever.

#### How the management plane scales

| Lever | Detail |
| --- | --- |
| Evidence | **3,500+ SNO** managed in ACM 2.10 scale testing on a compact 3-node hub class of lab |
| Sizing | Follow RH “Sizing your ACM cluster”; capacity drivers are **apps × policies × clusters** more than node count of spokes ([capacity-planning model](https://github.com/stolostron/capacity-planning)) |
| Hierarchy | Global Hub = productized **hub-of-hubs** |
| Ops | Fast disks for etcd; tune search; reduce unique policies |

**Failure modes:** hub API latency, search DB, policy thrash, WAN to ROBO—addressed by more hubs + Global Hub, not infinite vertical scale.

---

### 6. Rancher (Manager HA + Fleet)

#### How it works

- **Rancher Manager** on an upstream (“local”) cluster stores multi-cluster state; downstream clusters run agents.
- **Fleet** (Continuous Delivery): manager applies Git→Bundle→BundleDeployment; **agents pull** deploy intent. Registration can be agent-initiated (preferred at large scale) or manager-initiated ([Fleet best practices](https://fleet.rancher.io/tutorials/best-practices)).
- **ACE (Authorized Cluster Endpoint):** kubeconfig context that **bypasses Rancher** for RKE2/K3s API—reduces hairpin load ([tuning](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/best-practices/tuning-rancher-at-scale.html)).

#### How the management plane scales

| Lever | Detail |
| --- | --- |
| Published sizing | Small 150 / Medium 300 / Large **500** clusters (1.5k / 3k / **5k** nodes) with per-node vCPU/RAM |
| etcd | SSD/NVMe; prefer **3** etcd nodes co-located; RoleBinding growth (~60k objects) called out |
| Multi-install | Explicit guidance when **geo latency** hurts |
| Fleet | Controller on dedicated nodes; **static sharding**; raise reconciler workers; avoid huge BundleDeployment counts; multiple Fleets for 5k–10k class experiments |
| Hosted option | Rancher Prime Hosted exists but is not the default self-managed sizing path |

**Lab evidence (standalone Fleet, not full Rancher Manager):** SUSE’s [scaling GitOps with Fleet](https://www.suse.com/c/rancher_blog/scaling-kubernetes-gitops-with-fleet-experiment-results-and-lessons-learnt/) experiment (50 bundles × clusters) ran **500** clusters (~25k BundleDeployments) comfortably, **2,000** (~100k) with high API/etcd pressure, and **4,000** (~200k) as “too large.” Primary limit = **clusters × bundles** (Helm ≈ ×2 secrets); see also [Fleet best practices](https://fleet.rancher.io/tutorials/best-practices) (~100k BundleDeployment guidance).

**Failure modes:** upstream etcd and handler storms (mitigate with `CATTLE_SYNC_ONLY_CHANGED_OBJECTS`); UI browser payload; assuming Fleet “million clusters” marketing equals Manager capacity.

---

## Side-by-side: solving the “management microservices eat the hub” problem

NKP’s official tables make the problem visible: **dozens of platform services with non-trivial requests** must schedule on management workers before you even count CAPI load. Other vendors attack the same class of problem differently:

| Approach | NKP | GKE | EKS | AKS Fleet | ACM | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Vendor runs hub microservices | Partial (you run Kommander stack) | **Yes** (Fleet SaaS) | **Yes** for Capabilities | **Yes** (managed hub) | No | Optional Hosted; usually no |
| Publish hub app CPU/mem table | **Yes** (mgmt + workspace apps) | Config Sync component requests | Not as a customer hub table | Arc agent floor (210MB/2% CPU) | Hub sizing guides / lab evidence | Upstream node sizing table |
| Pull agents reduce hub fan-in | Tunnel/attach + Flux agents | Config Sync on members | Argo manages spokes (push API) / per-cluster option | **Member agent pull** | **Klusterlet pull** | Fleet agent pull |
| Productized hub-of-hubs | **No** (multi-mgmt by design) | Multi-fleet (peer) | Multi-account hubs (peer) | Multi-Fleet Manager (peer) | **Global Hub** | Multi-Rancher (peer) |
| Explicit “undersized workers → features fail” | **Yes** (Starter→Pro) | N/A (SaaS) | N/A | Quota/policy blocks | Hub performance degradation | Docs: performance degrades; tune/split |

---

## Decision guidance (architecture, not feature checkbox)

1. If you want **minimal management-plane ops**, prefer **SaaS fleet planes** (GKE Fleet, AKS Fleet, EKS Capabilities) and accept **quota partitioning**.
2. If you need **one ops UX on-prem/air-gap**, you will run a **customer hub** (ACM, NKP, Rancher)—budget **people + disks + multi-hub** from day one past a few hundred clusters.
3. If your pain is **NKP-like platform-app request pressure**, mitigations are: right-size management workers to edition + observed usage; disable unused platform apps; dedicated pools for obs/controllers; **split management clusters** before etcd is terminal; move app delivery to **per-cluster GitOps** where possible.
4. If you need **hierarchical global visibility**, ACM **Global Hub** is the clearest documented pattern; others require DIY aggregation on top of peer hubs/fleets.
5. Never equate **marketing “unlimited clusters”** with **published configuration maxima**—for NKP, pull Support Portal maxima and run a PoC.

---

## Sources

### NKP (local / official)

- `/Users/deepak/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf` — NKP **2.17 User Guide** (primary for this doc): Concepts (management/managed/attached), Ultimate fleet description, Tables 65–69, Management Cluster Application Requirements, Configuration Maximums pointer, Starter→Pro resource failure note; also PC Marketplace≠XS / dual-stack gates (p. 54) and PC prep (pp. 802–817).
- `/Users/deepak/Documents/Nutanix-Public-Docs` — **intended** NKP/NCI public-docs mirror; **still inaccessible** (macOS Documents TCC) as of Aug 9 2026 re-check. Expected value once readable: portal HTML/PDF mirrors for Configuration Maximums and any management-plane scale notes not in the Downloads UG.
- Secondary extracts (same User Guide lineage): `/Users/deepak/go/src/github.com/deepak-muley/dm-gitops-scale/docs/nkp/NKP-OFFICIAL-LIMITS.md`, `NKP-Sizing-Scale-Guide.md`, `NKP-Platform-Applications-Guide.md`, `NKP-CAPI-ADVANCED-SCALING-GUIDE.md` (PC size-by-VM-count rows there are ops heuristics—not UG maximums).
- Related PC plane (not fleet hub sizing): [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md).
- Public: [NKP datasheet](https://www.nutanix.com/library/datasheets/nkp), [community Q&A](https://next.nutanix.com/community-blog-154/nutanix-kubernetes-platform-answers-to-the-most-asked-customer-questions-44505).

### Other vendors (web)

- GKE: [Plan fleets](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts/plan-fleets), [Fleet quotas](https://cloud.google.com/kubernetes-engine/fleet-management/docs/quotas), [Config Sync architecture](https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/concepts/architecture)
- EKS: [Service quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html), [Capabilities](https://docs.aws.amazon.com/eks/latest/userguide/capabilities.html), [Argo CD Capability deep dive](https://aws.amazon.com/blogs/containers/deep-dive-streamlining-gitops-with-amazon-eks-capability-for-argo-cd/)
- AKS: [Fleet FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq), [Hub lifecycle](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-lifecycle), [Arc member types](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-member-cluster-types)
- ACM: [Global Hub 2.15](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15/html/multicluster_global_hub/multicluster-global-hub), [ACM 2.10 scale testing](https://developers.redhat.com/blog/2024/06/21/scale-testing-acm-210), [OCM architecture](https://open-cluster-management.io/docs/concepts/architecture/), [Rebalance hubs](https://developers.redhat.com/articles/2026/03/19/rebalance-hub-workloads-managed-cluster-migration)
- Rancher: [Requirements](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html), [Tuning at scale](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/best-practices/tuning-rancher-at-scale.html), [Fleet best practices](https://fleet.rancher.io/tutorials/best-practices), [Fleet scale experiment (SUSE blog)](https://www.suse.com/c/rancher_blog/scaling-kubernetes-gitops-with-fleet-experiment-results-and-lessons-learnt/)

Also: pack-level [sources.md](sources.md) · [02-scale-and-fleet.md](02-scale-and-fleet.md) · [12-fleet-management-youtube.md](12-fleet-management-youtube.md) (video watchlist) · [13-fleet-management-crds.md](13-fleet-management-crds.md) (fleet CRDs/CRs) · platform deep dives under [06-platform-deep-dives/](06-platform-deep-dives/).
