# Fleet / Multi-Cluster Management — Custom Resources (CRDs / CRs)

**TLDR:** Fleet products expose different **object surfaces**. Hyperscalers often keep **membership + cluster LCM in a cloud control plane** (ARM / `gkehub` / EKS APIs) and put **only policy/config/app delivery** on Kubernetes CRDs—sometimes on **member** clusters (GKE Config Sync) or on a **managed hub** (AKS Fleet hub CRs; EKS Capabilities CRs on the capability cluster). Customer-hosted hubs (**ACM, NKP, Rancher**) store **inventory, LCM, policy, and delivery CRs on the management cluster**, with agents/`klusterlet`/Fleet agents applying work on members. Upstream building blocks appear repeatedly: **Cluster API** (`cluster.x-k8s.io`), **Flux**, **Argo CD**, **OCM** (`*.open-cluster-management.io`), **KubeFleet** (`*.kubernetes-fleet.io`), **Rancher Fleet** (`fleet.cattle.io`).

**Related:** architecture & management-plane scale → [10-fleet-management-architecture.md](10-fleet-management-architecture.md); quotas/bands → [02-scale-and-fleet.md](02-scale-and-fleet.md); videos → [12-fleet-management-youtube.md](12-fleet-management-youtube.md); citations → [sources.md](sources.md).

**Research snapshot:** August 2026. API groups and versions move across releases—**re-check `kubectl api-resources` / vendor release notes** before baking CR names into automation. Entries marked **(version-specific)** or **(uncertain)** were not treated as stable contracts.

**Scope:** fleet membership, cluster lifecycle, policy/config fan-out, and app delivery only—not every CRD a platform ships.

---

## Comparison table (primary CR families)

| Vendor | Membership CRs | Lifecycle CRs | Policy / config CRs | App delivery CRs | Hub vs SaaS |
| --- | --- | --- | --- | --- | --- |
| **GKE Fleet / Enterprise** | Cloud: `gkehub` **Membership**; member exclusivity CR `Membership` (`hub.gke.io`) | **Not CRD-based** for GKE LCM (Container API); attached via Hub/Connect | **Config Sync** `RootSync`/`RepoSync` (`configsync.gke.io`); **Policy Controller** Gatekeeper `ConstraintTemplate` + constraints | Config Sync (same); optional Config Connector (infra-as-CR, adjacent) | **SaaS Fleet** + agents/reconcilers on **members** |
| **EKS** | **No classic Fleet Membership CR**; cluster register = EKS/Connector APIs; Argo remote clusters via Secrets/ARN | **ACK** EKS/infra CRs (`*.services.k8s.aws`); **Anywhere** = CAPI on customer mgmt; **kro** `ResourceGraphDefinition` | DIY (Kyverno/Gatekeeper) or GitOps-managed policies—**no first-party fleet Policy CR family** | **Argo CD** `Application` / `ApplicationSet` / `AppProject` (`argoproj.io`) via **EKS Capabilities** | **SaaS Capabilities CP** + CRs on capability cluster; multi-account DIY |
| **AKS Fleet Manager** | Azure **Fleet/Member** ARM; hub `MemberCluster` (`cluster.kubernetes-fleet.io`) when hub enabled | Azure **UpdateRun** / update strategies (**ARM**, not hub CR); AKS LCM = Azure APIs | Hub placements + optional **Arc GitOps** (Flux) on members | Hub `ClusterResourcePlacement` / `ResourcePlacement` (`placement.kubernetes-fleet.io`); Arc Flux `GitRepository`/`Kustomization`/`HelmRelease` | **Azure SaaS Fleet** + optional **Microsoft-managed hub** |
| **OCP ACM** | Hub `ManagedCluster`, `ManagedClusterSet`, `ManagedClusterSetBinding` (`cluster.open-cluster-management.io`) | **Hive** `ClusterDeployment` (`hive.openshift.io`); MCE/Hive pools; import path uses OCM registration | `Policy`, `PlacementBinding`, `PolicySet` (`policy.open-cluster-management.io`) + `Placement` | Prefer **OpenShift GitOps / Argo** `Application`/`ApplicationSet`; legacy `Subscription`/`Channel` (`apps.open-cluster-management.io`); work API `ManifestWork` (`work.open-cluster-management.io`) | **Customer hub** (+ optional Global Hub) |
| **NKP** | Hub `KommanderCluster` (`kommander.mesosphere.io`); tenancy `Workspace` (`workspaces.kommander.mesosphere.io`) | **CAPI** `Cluster`/`Machine*`/`ClusterClass` (`cluster.x-k8s.io`) + provider infra CRs; attached via `KommanderCluster` | Platform **Gatekeeper** (workspace apps)—policy as Gatekeeper CRs on targets; no ACM-style hub Policy family | **AppDeployment** / `App` / `ClusterApp` (`apps.kommander.d2iq.io`); **Flux** `GitRepository`/`Kustomization`/`HelmRelease` | **Customer management cluster** (Kommander) |
| **Rancher** | Fleet `Cluster` / `ClusterGroup` (`fleet.cattle.io`); Rancher `provisioning.cattle.io/Cluster`, `management.cattle.io` inventory | **provisioning** / **CAPI** (Turtles) `cluster.x-k8s.io`; RKE2/K3s via provisioning | Fleet `Policy` (GitRepo/Bundle tenancy—**not** OPA fleet policy); Gatekeeper/Kubewarden optional | Fleet `GitRepo` → `Bundle` → `BundleDeployment` (`fleet.cattle.io`); optional HelmOp | **Customer Rancher Manager** (+ optional Hosted) |

---

## 1. GKE Fleet / GKE Enterprise

**Where objects live:** Fleet inventory and feature enablement are primarily **Google Cloud APIs** (`gkehub.googleapis.com` Membership / Features). Member clusters hold **exclusivity** and **Config Sync / Policy Controller** CRs. There is **no customer-hosted fleet hub etcd** for membership.

| Concern | Kind(s) | API group (typical) | Where |
| --- | --- | --- | --- |
| Membership (cloud SoT) | Membership | `gkehub.googleapis.com` (**not** a K8s CR) | Google Cloud control plane |
| Membership exclusivity | `Membership` | `hub.gke.io` (singleton on member) | **Member** cluster |
| Config / GitOps | `RootSync`, `RepoSync`, `ResourceGroup`; Fleet may manage `ConfigSync` | `configsync.gke.io` | **Member** (`config-management-system` / namespaces) |
| Policy | `ConstraintTemplate`; constraint kinds under Gatekeeper | `templates.gatekeeper.sh`, `constraints.gatekeeper.sh` | **Member** |
| Cluster LCM | GKE / Distributed Cloud APIs | Cloud APIs | Cloud CP — **not CRD fleet LCM** |

**Notes:** Config Sync architecture documents Fleet-managed `RootSync` named `root-sync` with managed vs unmanaged fields. Legacy `ConfigManagement` operator CR still appears in older Anthos docs—prefer current Config Sync Fleet docs. Multi Cluster Ingress/Services are fleet features but are not the primary “fleet membership” CR surface.

**Sources:** [How fleets work](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts), [Config Sync architecture](https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/concepts/architecture), [RootSync/RepoSync fields](https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/reference/rootsync-reposync-fields), [Policy Controller constraints](https://cloud.google.com/kubernetes-engine/enterprise/policy-controller/docs/how-to/creating-policy-controller-constraints), Hub Membership exclusivity / `hub.gke.io` examples in [Binary Authorization on-prem setup](https://docs.cloud.google.com/binary-authorization/docs/setting-up-on-prem).

---

## 2. EKS (Capabilities / Argo / ACK / kro)

**Where objects live:** There is **no EKS “Fleet Manager” Membership CRD**. Multi-cluster GitOps/infra composition uses **EKS Capabilities** (controllers in the **AWS control plane**; you create CRs on the **cluster that hosts the capability**). Cluster create/attach remain **EKS / Connector / Organizations** APIs. **EKS Anywhere** LCM uses **Cluster API** on a customer management cluster.

| Concern | Kind(s) | API group (typical) | Where |
| --- | --- | --- | --- |
| Membership / inventory | EKS cluster + optional Connector registration; Argo cluster Secrets (ARN-based for Capability) | Cloud APIs / core Secrets | Cloud CP + capability cluster |
| Lifecycle (cloud infra-as-CR) | ACK service CRs (e.g. EKS `Cluster`, VPC, IAM, …) | `*.services.k8s.aws` (service-specific) | Capability / management cluster |
| Lifecycle composition | `ResourceGraphDefinition` + generated custom kinds | `kro.run` | Capability cluster |
| Lifecycle (Anywhere / hybrid DIY) | CAPI `Cluster`, `Machine`, … | `cluster.x-k8s.io` (+ providers) | Customer mgmt cluster |
| App delivery | `Application`, `ApplicationSet`, `AppProject` | `argoproj.io` | Capability cluster (AWS-managed Argo) |
| Policy / config fan-out | **No first-party fleet Policy CR**—use GitOps to push Kyverno/Gatekeeper/etc. | Varies | Per design |

**Published Capability limits (docs):** up to **3,000** `Application`s and **100** remote clusters per Argo CD capability instance ([Capability Kubernetes resources](https://docs.aws.amazon.com/eks/latest/userguide/capability-kubernetes-resources.html)).

**Sources:** [EKS Capabilities](https://docs.aws.amazon.com/eks/latest/userguide/capabilities.html), [Capability Kubernetes resources](https://docs.aws.amazon.com/eks/latest/userguide/capability-kubernetes-resources.html), [Argo CD capability](https://docs.aws.amazon.com/eks/latest/userguide/argocd.html), [ACK + kro + Argo multi-cluster pattern](https://aws.amazon.com/blogs/containers/simplify-kubernetes-cluster-management-using-ack-kro-and-amazon-eks/).

---

## 3. AKS Fleet Manager (+ Arc)

**Where objects live:** **Fleet** and **Fleet member** are **Azure Resource Manager** resources. With a **hub cluster** enabled, KubeFleet-style CRs appear on the **hub**. Member agents **pull** desired state. **AKS version / node-image update orchestration** uses Azure **UpdateRun** APIs (`az fleet updaterun`)—**ARM**, distinct from hub `ClusterStagedUpdateRun` (which stages **resource placement** rollouts). **Arc-enabled** members may also run **Flux GitOps** extension CRs on the member.

| Concern | Kind(s) | API group (typical) | Where |
| --- | --- | --- | --- |
| Membership (cloud SoT) | Fleet, FleetMember | Azure ARM (`Microsoft.ContainerService`) | Azure CP |
| Membership (hub mirror) | `MemberCluster` (+ internal member objects) | `cluster.kubernetes-fleet.io` | **Hub** (when hub mode) |
| Config / workload fan-out | `ClusterResourcePlacement`, `ResourcePlacement`; snapshots/bindings (internal) | `placement.kubernetes-fleet.io` | **Hub** |
| Placement rollout staging | `ClusterStagedUpdateStrategy` / `ClusterStagedUpdateRun`; ns-scoped `StagedUpdate*` | `placement.kubernetes-fleet.io` | **Hub** |
| Platform upgrade orchestration | UpdateRun, update strategies, auto-upgrade profiles | Azure ARM | Azure CP |
| App / GitOps (Arc) | Flux `GitRepository`, `Kustomization`, `HelmRelease` (**upstream Flux**) | `source.toolkit.fluxcd.io`, `kustomize.toolkit.fluxcd.io`, `helm.toolkit.fluxcd.io` | **Member** (GitOps extension) |

**Notes:** Do not edit `MemberCluster` labels directly for Azure-managed labels—use `az fleet member update` / REST ([concepts-fleet](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-fleet)). `ResourcePlacement` / some CRP fields may be **preview / v1beta1**—mark automation accordingly.

**Sources:** [Fleet + MemberCluster](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-fleet), [ClusterResourcePlacement](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-resource-placement), [Staged update runs](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/howto-staged-update-run), [Update orchestration](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-update-orchestration), [KubeFleet MemberCluster API](https://kubefleet.dev/docs/api-reference/cluster.kubernetes-fleet.io/v1/).

---

## 4. OpenShift ACM (Advanced Cluster Management)

**Where objects live:** Almost all fleet objects are on the **customer hub** (ACM + multicluster engine). Managed clusters run **klusterlet** / addons; `AppliedManifestWork` appears on members. Optional **Multicluster Global Hub** aggregates regional hubs.

| Concern | Kind(s) | API group (typical) | Where |
| --- | --- | --- | --- |
| Hub install | `MultiClusterHub` | `operator.open-cluster-management.io` | Hub |
| Membership / inventory | `ManagedCluster`, `ManagedClusterSet`, `ManagedClusterSetBinding`; `Placement`, `PlacementDecision` | `cluster.open-cluster-management.io` | Hub |
| Lifecycle (provision) | `ClusterDeployment`, `ClusterPool`, `ClusterImageSet`, … | `hive.openshift.io` | Hub (Hive / MCE) |
| Work dispatch | `ManifestWork`, `ManifestWorkReplicaSet`; member `AppliedManifestWork` | `work.open-cluster-management.io` | Hub → member |
| Policy / config | `Policy`, `PolicySet`, `PlacementBinding` (+ Gatekeeper via policy templates) | `policy.open-cluster-management.io` | Hub (status from members) |
| App delivery (recommended) | Argo CD `Application` / `ApplicationSet` via **OpenShift GitOps** | `argoproj.io` | Hub and/or members (push/pull models) |
| App delivery (legacy) | `Subscription`, `Channel`, `PlacementRule` (deprecated vs `Placement`) | `apps.open-cluster-management.io` | Hub |

**Notes:** Red Hat documents **prefer GitOps Operator / ApplicationSet** over Channel/Subscription. `PlacementRule` remains in older samples—new work should use `cluster.open-cluster-management.io` `Placement`.

**Sources:** [OCM API overview](https://github.com/open-cluster-management-io/api), [Placement](https://open-cluster-management.io/docs/concepts/content-placement/placement/), [Policy deployment (ACM)](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.16/html/governance/policy-deployment), [Hive ClusterDeployment](https://github.com/openshift/hive/blob/master/docs/using-hive.md), [ACM Applications / GitOps guidance](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.11/html/applications/managing-applications).

---

## 5. NKP (Kommander / CAPI / Flux)

**Where objects live:** **Management cluster** holds Kommander inventory, CAPI objects for **managed** clusters, workspace/app CRs, and Flux sources. **Attached** clusters (Ultimate) are represented by `KommanderCluster` without full CAPI LCM. Flux (`kommander-flux`) reconciles platform/catalog apps onto managed/attached clusters. API group names still carry **D2iQ / Mesosphere** heritage (`*.d2iq.io`, `*.mesosphere.io`)—**version-specific**; confirm on your NKP release with `kubectl api-resources`.

| Concern | Kind(s) | API group (typical) | Where |
| --- | --- | --- | --- |
| Tenancy / grouping | `Workspace`, `Project`, related roles | `workspaces.kommander.mesosphere.io` | Management |
| Membership / attach | `KommanderCluster` (refs CAPI cluster and/or kubeconfig) | `kommander.mesosphere.io` | Management |
| Lifecycle (managed) | `Cluster`, `Machine`, `MachineDeployment`, `ClusterClass`, … | `cluster.x-k8s.io` (+ `bootstrap` / `controlplane` / `infrastructure.cluster.x-k8s.io`, e.g. `NutanixCluster`) | Management |
| Catalog / platform apps | `AppDeployment`, `App`, `ClusterApp` | `apps.kommander.d2iq.io` | Management (workspace ns) → delivered to targets |
| GitOps | `GitRepository`, `Kustomization`, `HelmRelease`, `OCIRepository`, … | Flux toolkit groups (`source.toolkit.fluxcd.io`, `kustomize.toolkit.fluxcd.io`, `helm.toolkit.fluxcd.io`) | Management and/or workload (`kommander-flux`) |
| Policy | Gatekeeper (and similar) as **workspace platform apps**—not a single NKP “Policy” hub CR family like ACM | Gatekeeper groups on targets | Targets |

**Evidence notes:** `KommanderCluster` / `AppDeployment` / Flux / CAPI kinds verified via D2iQ/NKP docs and a public NKP management-cluster `api-resources` listing; NKP **2.17 User Guide** (`~/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf`) describes management/managed/attached + Kommander/Flux conceptually but is not an API reference. `/Users/deepak/Documents/Nutanix-Public-Docs` may be TCC-blocked—prefer Downloads UG + Support Portal for version pins.

**Sources:** [Attach / KommanderCluster](https://docs.d2iq.com/dkp/2.8/manually-attach-cli-created-cluster), [AppDeployment](https://docs.d2iq.com/dkp/2.8/deployment-of-applications-in-workspaces), [Nutanix.dev custom apps (AppDeployment)](https://www.nutanix.dev/2026/01/21/creating-custom-applications-for-nkp-part-3/), [CAPI](https://cluster-api.sigs.k8s.io/), local UG + [10-fleet-management-architecture.md](10-fleet-management-architecture.md).

---

## 6. Rancher (Manager + Fleet)

**Where objects live:** **Rancher Manager** (upstream cluster) holds Rancher provisioning/management objects and the Fleet control plane. Downstream clusters run **cattle-cluster-agent** / Fleet agent. With **Rancher Turtles / Cluster API**, CAPI `Cluster` is often the LCM source of truth; Fleet `Cluster` is generated for targeting.

| Concern | Kind(s) | API group (typical) | Where |
| --- | --- | --- | --- |
| Membership / inventory | Fleet `Cluster`, `ClusterGroup`; Rancher `Cluster` | `fleet.cattle.io`; `provisioning.cattle.io`; `management.cattle.io` (v3 inventory—**legacy surface**) | Manager / Fleet namespaces (`fleet-default`, …) |
| Lifecycle | `provisioning.cattle.io` `Cluster` (RKE2/K3s/imported); optional CAPI `Cluster`/`ClusterClass` | `provisioning.cattle.io`, `cluster.x-k8s.io` | Manager |
| App / config delivery | `GitRepo` → `Bundle` → `BundleDeployment`; optional `HelmOp` | `fleet.cattle.io` | Manager; agent applies on downstream |
| Multi-tenancy for GitOps | Fleet `Policy` (restricts GitRepo/Bundle actions in a namespace) | `fleet.cattle.io` | Manager — **not** OPA/Gatekeeper fleet policy |

**Notes:** Prefer targeting via labels / `ClusterGroup` rather than hand-editing Fleet `Cluster` when CAAPF/Turtles manages the mapping ([cluster resource mapping](https://documentation.suse.com/cloudnative/cluster-api/latest/en/user/cluster-resource-mapping.html)).

**Sources:** [Fleet CRD schema](https://fleet.rancher.io/reference/ref-crd-schema), [GitRepo](https://fleet.rancher.io/reference/ref-gitrepo), [ClusterGroup](https://fleet.rancher.io/how-tos-for-operators/cluster-group), [SUSE Fleet overview](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/integrations/fleet/overview.html).

---

## Appendix A — Shared upstream building blocks

| Building block | Key kinds / groups | Used by (in this pack) |
| --- | --- | --- |
| **Cluster API** | `Cluster`, `Machine*`, `ClusterClass` — `cluster.x-k8s.io` | NKP managed LCM; Rancher Turtles; EKS Anywhere; many DIY fleets |
| **Flux** | `GitRepository`, `Kustomization`, `HelmRelease`, … | NKP (`kommander-flux`); AKS Arc GitOps; DIY |
| **Argo CD** | `Application`, `ApplicationSet`, `AppProject` — `argoproj.io` | EKS Capabilities; ACM + OpenShift GitOps |
| **OCM** | `ManagedCluster`, `ManifestWork`, `Placement`, Policy APIs | ACM (productized); standalone OCM |
| **KubeFleet** | `MemberCluster`, `ClusterResourcePlacement`, … | AKS Fleet hub (OSS lineage) |
| **Gatekeeper** | `ConstraintTemplate`, constraint CRs | GKE Policy Controller; ACM policies; NKP/Rancher optional apps |

---

## Appendix B — Tanzu / CAPI (optional one-liner)

**VMware Tanzu Mission Control (Self-Managed)** historically exposed a **customer-hosted or SaaS** fleet plane with its own cluster/workspace policy objects; current VCF direction emphasizes **TMC-SM + CAPI-style LCM**. Treat Tanzu fleet CR names as **version/SKU-specific**—confirm against Broadcom TMC-SM docs for your release rather than copying ACM/Rancher kinds. Pure **Cluster API** fleets use the shared `cluster.x-k8s.io` surface in Appendix A (see [09-cncf-patterns.md](09-cncf-patterns.md), [others.md](06-platform-deep-dives/others.md)).

---

## How to use this in an RFP / PoC

1. Ask vendors for a **`kubectl api-resources` dump** (or equivalent) from a reference hub **and** one member—map to the table above.
2. Separate **cloud ARM/RPC membership** from **hub CRDs**—quotas often apply to the former.
3. Count **fan-out objects** (`Policy×Placement`, `BundleDeployment`, `Application`, `ManifestWork`)—these usually saturate hubs before raw cluster count ([10-fleet-management-architecture.md](10-fleet-management-architecture.md)).
4. Do not invent CRD names from marketing slides; prefer official API refs linked in [sources.md](sources.md).

---

## Sources (pack + official)

See [sources.md](sources.md) for quota/scale citations. CR-focused links are inline per vendor section above; also:

- GKE Hub Membership Service / exclusivity manifests — [gkehub RPC](https://cloud.google.com/kubernetes-engine/fleet-management/docs/reference/rpc/google.cloud.gkehub.v1beta1)
- EKS — [Capability Kubernetes resources](https://docs.aws.amazon.com/eks/latest/userguide/capability-kubernetes-resources.html)
- AKS — [Fleet FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq), [placement concepts](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/concepts-resource-placement)
- ACM/OCM — [open-cluster-management-io/api](https://github.com/open-cluster-management-io/api), Red Hat Governance / Applications docs
- NKP — User Guide PDF `~/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf`; D2iQ KommanderCluster / AppDeployment docs; Flux + CAPI upstream
- Rancher Fleet — [fleet.rancher.io reference](https://fleet.rancher.io/reference/ref-crd-schema)
