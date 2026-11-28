# Operations Model, Cost Drivers & Resource Footprints

**TLDR:** Managed cloud K8s minimize control-plane toil but multiply **account/fleet sprawl cost**. Self-managed platforms (OCP, NKP, Rancher) shift spend to **subscriptions + people + management-cluster HA**. At 1k–10k clusters, **people and blast-radius design** dominate license line items—model both.

Pricing changes frequently; treat figures below as **cost-structure guidance**, not quotes.

---

## Ops burden comparison (qualitative)

| Dimension | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Control plane patching | Vendor | Vendor | Vendor | You (self) / vendor (ROSA/ARO) | You | You (Rancher + downstream) |
| Node OS / kubelet | Vendor assists (Autopilot highest) | Shared | Shared | Strong opinionated RHCOS path | You + NKP LCM | You + RKE2/K3s LCM |
| Fleet plane ownership | Google SaaS | AWS SaaS pieces + your hub design | Azure SaaS Fleet | You run ACM hubs | You run mgmt clusters | You run Rancher HA |
| Day-2 depth out of box | High on GCP | High on AWS; more DIY multi-cluster | High on Azure | Very high platform | High if Ultimate/Full Stack | High multi-cluster UX |
| Skills scarcity risk | GCP+K8s | AWS+K8s | Azure+K8s | OCP specialists | Nutanix+K8s | Rancher/K8s generalists |

---

## Cost model themes (not prices)

| Platform | Primary meters | Hidden / easy-to-miss |
| --- | --- | --- |
| **GKE** | Cluster/node/Autopilot resources; Enterprise/fleet features | Multi-fleet projects; egress; MCI; observability ingest |
| **EKS** | EKS control plane hours + compute; Anywhere Enterprise sub | Many accounts; Private Link; Connector not free of ops; Capabilities pricing (verify current) |
| **AKS** | Nodes + Azure services; Fleet/Arc billing | Multi-subscription; Monitor ingestion; Arc agents |
| **OCP** | Cores/sockets or cloud consumption | ACM/ACS entitlements; registry mirrors; hub cluster sizing |
| **NKP** | Physical cores (BM) or vCPU (VMs) for **workers including mgmt cluster workers**; FS per physical core | Ultimate required to mix NKP+EKS/AKS on one mgmt plane; Cloud Kubernetes SKU for EKS/AKS-only |
| **Rancher** | Prime subscription; infra for upstream cluster | Multiple regional installs; etcd storage performance |

NKP licensing notes (from [NKP datasheet](https://www.nutanix.com/library/datasheets/nkp), ©2025 materials): Starter included with NCI Pro/Ultimate; Pro adds prod platform services; Ultimate adds fleet/GitOps/catalog/multitenancy/EKS/AKS attach; mixing editions on one management cluster unsupported.

---

## Management plane resource guidance (public)

| Platform | Public starting point |
| --- | --- |
| **Rancher** (RKE2 upstream, HA ≥3 nodes) | Small: 4 vCPU/16 GB for ≤150 clusters; Medium: 8/32 ≤300; Large: 16/64 ≤500 clusters / 5k nodes ([docs latest / v2.14](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html)); SSD/NVMe for etcd |
| **AKS Fleet** | Regional Azure resource; optional hub cluster **not** for user workloads ([FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq)) |
| **GKE Fleet** | No customer-run fleet control plane; agent overhead on members for Config Sync/Policy Controller—tune for large repos |
| **EKS Capabilities** | Argo CD / ACK / kro managed in AWS control plane (reduces worker overhead vs self-hosting Argo) |
| **ACM** | Follow RH hub sizing + performance docs; Global Hub adds manager, Grafana, Kafka, PostgreSQL components |
| **TMC-SM** | Small≤200 / Medium≤500 workload clusters with published node counts for host cluster |
| **NKP** | Pro/Ultimate management minima **3×(4 vCPU/16 GiB) CP + 4×(8 vCPU/32 GiB) workers**; management platform apps publish CPU/mem minima (Kommander, Flux, OpenCost, …); Starter 2-worker upgrades to Pro/Ultimate **fail** if undersized — see [10-fleet-management-architecture.md](10-fleet-management-architecture.md). **License** includes management worker cores |

Exact ACM CPU tables vary by version—pull current vendor sizing guides during PoC. NKP management-app table: NKP 2.17 User Guide pp. 793–794.

---

## Managed vs self-managed decision

| Choose more managed when… | Choose more self-managed when… |
| --- | --- |
| One hyperscaler is strategic | Many DCs / air-gap / sovereign |
| App teams need cloud IAM/events/data services | You need identical platform binaries everywhere |
| Platform team is small | You already run OCP/Nutanix/VMware at scale |
| Cluster count moderate per region | Edge/ROBO density is the problem |

---

## TCO model checklist (use in RFP)

1. Cluster count × regions × envs (3-year).
2. Management planes count (from [02-scale-and-fleet.md](02-scale-and-fleet.md)).
3. Subscription/core meters vs node hours.
4. Observability ingest (often #1 variable cloud cost).
5. Private registry storage/egress.
6. Platform SRE headcount per 100 clusters (baseline assumption to debate).
7. Training / support tier (Mission Critical vs Production).
8. Air-gap mirror operations.

---

## Rough ops staffing heuristic (directional only)

| Clusters | Platform SRE (central) | Notes |
| --- | --- | --- |
| 100 | Small team (few FTEs) | One hub |
| 1,000 | Multiple squads + automation first | On-call by region |
| 10,000 | Productized internal platform | Hub ownership, progressive delivery, strong SRE+SEC partnership |

These are planning heuristics, **not** benchmarks from vendors.
