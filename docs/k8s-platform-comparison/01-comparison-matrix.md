# Feature Comparison Matrices

**TLDR:** Cloud-managed Kubernetes is strongest on public-cloud integration and on a control plane the cloud operates for you. OpenShift ACM, Rancher, and NKP Ultimate are strongest when you want the same operating model on-prem and in a hybrid fleet. Published membership limits exist for GKE (250 by default) and AKS Fleet (1,000). Rancher publishes sizing tiers up to 500 clusters. OpenShift publishes scale-test evidence of about 3,500 single-node clusters. NKP does not publish a numerical fleet maximum. Short names are defined in the [glossary](glossary.md).

Research snapshot: **August 2026**. Re-check quotas before procurement.

---

## 1. Positioning & licensing (overview)

| Platform | Positioning | Typical licensing theme |
| --- | --- | --- |
| **GKE** | Managed K8s on GCP; Fleet / Config Sync / Policy Controller for enterprise multi-cluster | Cluster/node hours + GKE Enterprise / fleet feature entitlements (see current Google pricing) |
| **EKS** | Managed K8s on AWS; Anywhere for on-prem; Connector for visibility; Capabilities (Argo CD, ACK, kro) for orchestration | Per-cluster hour (EKS) + EC2/Fargate; Anywhere Enterprise Subscription optional |
| **AKS** | Managed K8s on Azure; Fleet Manager; Arc for non-Azure K8s | Control plane free/standard tiers historically; pay for nodes + Fleet/Arc services |
| **OpenShift** | Full platform (K8s + opinionated ops); ROSA/ARO managed; ACM/ACS for fleet/security | Core/socket or cloud consumption (ROSA/ARO); ACM often via OpenShift Platform Plus |
| **NKP** | Nutanix K8s platform; Starter/Pro/Ultimate; Full Stack with NCI | Per physical/vCPU cores on workers (+ mgmt workers); Ultimate for fleet/EKS/AKS attach |
| **Rancher** | Multi-cluster manager over RKE2/K3s/imported/cloud K8s | Open source + **Rancher Prime** subscription for enterprise support/features |
| **Tanzu / TMC-SM** | VCF-aligned K8s (VKS) + self-managed Mission Control | Packaged with VCF subscription (TMC-SM entitlement announced 2025) |
| **Canonical** | Ubuntu Charmed K8s / MicroK8s; Juju ops | Ubuntu Pro / support subscriptions |

Detail: [05-operations-and-cost.md](05-operations-and-cost.md) · Profiles: [06-platform-deep-dives/](06-platform-deep-dives/).

---

## 2. Control plane & cluster lifecycle

| Capability | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Managed control plane (cloud) | Yes | Yes | Yes | ROSA / ARO | No (you run NKP mgmt + workload CPs unless attaching EKS/AKS) | No for typical self-managed Rancher HA (you run upstream); **Prime Hosted** is a separate SaaS option; can manage EKS/AKS/GKE |
| Autopilot / serverless nodes | Autopilot | Fargate / Auto Mode (evolving) | Automatic / node autoprovisioning | Limited vs hyperscalers | N/A (infra-dependent) | N/A |
| On-prem cluster create | GDC / attached | EKS Anywhere (CAPI), Hybrid Nodes | Azure Local / Arc-enabled | Installer / Assisted / ZTP | Native (AHV/vSphere/BM/cloud) | RKE2 / K3s provisioning |
| Declarative cluster API | Partial (fleet + Terraform/Config Connector) | CAPI (Anywhere); ACK for EKS | Fleet/ARM/Bicep/Terraform | Hive / ACM / CAPI patterns | CAPI-based lineage (D2iQ heritage) | Cluster templates; CAPI under RKE2 paths |
| Upgrade orchestration (fleet) | Fleet features / release channels | Per-cluster + Argo/ACK patterns | Fleet multi-cluster updates (AKS-focused) | ACM policies / TALM | Management plane LCM | Rancher UI/API + Fleet GitOps |
| Air-gapped install | Supported paths (GDC / restricted) | Anywhere supports air-gap | Arc / Azure Local patterns | Strong (mirrored registries) | Strong (explicit dark-site story) | Supported |

---

## 3. Multi-cluster / fleet / single pane of glass

| Capability | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Native fleet product | **GKE Fleet** (1 fleet / project) | No single “Fleet Manager”; **EKS Capabilities** + org design; Connector for view | **Azure Kubernetes Fleet Manager** | **ACM** (+ Multicluster Global Hub) | **NKP Ultimate** fleet mgmt | **Rancher** + **Fleet** (GitOps) |
| Attach non-native clusters | Attached clusters / Anthos-heritage paths | EKS Connector (registered clusters; default quota **10**/region, adjustable) | Arc-enabled K8s as Fleet members (check GA/preview status) | Import / Hive / ACM | Attach CNCF + manage EKS/AKS (Ultimate) | Import any conformant K8s |
| Published membership / sizing limit | Default **250** global memberships/fleet; **50** regional (quotas page) | EKS clusters default **100**/region (adjustable); registered **10**/region default | Fleet: **1,000** clusters/instance (FAQ) | No fixed max; ~**3,500** SNO scale-tested; Global Hub for multi-hub | **Not publicly documented** numerical max | Sizing table to **500** clusters / **5,000** nodes; larger via custom eval |
| True global single pane at 10k | No (multi-fleet) | No (multi-account/region) | No (multi-Fleet) | Closest published pattern (Global Hub) | Unverified | No (multi-Rancher recommended for geo latency) |

---

## 4. Geo / multi-region / multi-cloud

| Need | Best fits | Notes |
| --- | --- | --- |
| Multi-region **within one cloud** | GKE / EKS / AKS native | Use regional clusters; fleet features often have VPC/project constraints (esp. GKE MCI/MCS) |
| Multi-cloud **same ops UX** | Rancher, NKP Ultimate, ACM (attach), TMC-SM | Expect uneven depth for cloud-native LCM vs cloud provider APIs |
| Data residency per country | All; design **per-geo hubs** | Management plane location matters for regulated geos |
| Edge / ROBO | OCP SNO+ZTP, K3s+Rancher, MicroK8s, NKP edge | Prefer small footprint + GitOps; don’t stretch one hub worldwide |

---

## 5. GitOps / policy / security / compliance

| Capability | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Built-in / managed GitOps | Config Sync | EKS Capability for **Argo CD** | Flux/GitOps via Arc / Fleet patterns | OpenShift GitOps (Argo) + ACM apps | GitOps in Ultimate | **Fleet** (GitOps engine) |
| Policy engine | Policy Controller (OPA/Gatekeeper family) | Policy-as-code DIY + AWS policy services | Azure Policy for AKS / Gatekeeper patterns | ACM policies + ACS | Policy/governance features (edition-dependent) | OPA/Gatekeeper integrations; Prime hardening |
| Security posture product | Security posture / Binary Auth | Inspector / GuardDuty / etc. | Defender for Containers | **ACS** | Insights / AI Navigator (ops+security assist) | CIS hardening guides; NeuVector (SUSE) options |
| Identity | Google / Fleet Workload Identity | IAM / Pod Identity / IRSA | Entra / Workload ID | OAuth / RH-SSO / cloud IdPs | SSO/RBAC | Local + external IdP |

---

## 6. Networking / ingress / service mesh (high level)

| Area | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Cloud LB / Ingress | GCLB, Gateway, Multi Cluster Ingress | ALB/NLB, AWS LB Controller | App Gateway / AGIC / Gateway API | OpenShift Router / Gateway | Ingress + LB services included | Ingress controllers / cloud LBs |
| Multi-cluster traffic | MCS, MCI, Cloud Service Mesh | Cloud Map / Mesh / DIY | Fleet multi-cluster LB features | Service mesh + Submariner patterns | Service mesh (Pro+) | Service mesh apps via catalog |
| Mesh | Cloud Service Mesh (fleet-aware; VPC constraints) | App Mesh / Istio DIY / OSM legacy | Istio/OSM patterns / Ambient evolving | OpenShift Service Mesh | Istio (incl. ambient transition notes in NKP releases) | Istio/Linkerd via apps |

---

## 7. Observability / logging / metrics

| Platform | Typical stack |
| --- | --- |
| GKE | Cloud Logging/Monitoring; fleet dashboards; bring Prometheus/Grafana |
| EKS | CloudWatch; ADOT; Managed Prometheus; Capabilities don’t replace full obs |
| AKS | Azure Monitor / Container Insights; Managed Grafana/Prometheus |
| OCP | Built-in Monitoring stack; Logging operators; ACM observability |
| NKP | Bundled observability (Pro+); centralized obs in Ultimate; Loki/OTel called out in recent releases |
| Rancher | Monitoring/Logging apps; integrate with enterprise obs backends |

---

## 8. Resources / management-plane footprint (public guidance)

| Platform | Public guidance summary |
| --- | --- |
| GKE Fleet | Control plane is Google-managed; Config Sync/Policy Controller agents on members—tune CPU/memory for large repos/policies |
| EKS | Connector/registered cluster quotas; Capabilities run in AWS control plane (not on your workers) for Argo/ACK/kro |
| AKS Fleet | Fleet is regional Azure resource; hub cluster option (workloads **not** for user apps on hub) |
| OCP ACM | Hub sizing docs + performance/scalability chapter; SNO density tests ~3.5k; Global Hub adds Kafka/PostgreSQL components |
| NKP | Management cluster required; license counts worker vCPU/cores **including** management cluster workers |
| Rancher | Published HA node sizes: Small 150c/1500n → Large **500c/5000n** at 16 vCPU / 64 GB **per upstream node**; SSD/NVMe for etcd ([latest requirements](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html)) |

---

## Related

- Scale deep-dive: [02-scale-and-fleet.md](02-scale-and-fleet.md)
- Catalogs: [04-app-catalogs.md](04-app-catalogs.md)
- CNCF complements: [09-cncf-patterns.md](09-cncf-patterns.md)
