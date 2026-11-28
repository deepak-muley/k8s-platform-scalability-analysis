# AKS (+ Azure Arc / Fleet Manager)

**TLDR:** Best when **Azure / Entra** is strategic. **Azure Kubernetes Fleet Manager** is a first-class multi-cluster product with a published **1,000 clusters per Fleet** limit (FAQ, 2026). Pair with **Arc** for non-Azure Kubernetes. Beyond 1k, plan **multiple Fleet Managers**; multi-cluster update features are richer for AKS than for all Arc types.

---

## Positioning

Azure Kubernetes Service is Azure’s managed Kubernetes. Fleet Manager groups AKS and Arc-enabled clusters for updates, resource propagation, and multi-cluster load balancing. Azure Arc connects non-Azure K8s into Azure control/policy planes.

## Deployment models

| Model | Support |
| --- | --- |
| Cloud managed | AKS / AKS Automatic |
| On-prem | Azure Local (AKS on Azure Local), Arc-enabled distributions |
| Hybrid | Fleet members across subscriptions/regions (same Entra tenant) |
| Edge | Azure Local, Arc edge patterns |

## Fleet Manager facts (Learn FAQ, ~2026)

- Fleet Manager is a **regional** resource; DR/failover for Fleet itself has limitations—read current FAQ.
- Membership: up to **1,000** clusters per Fleet Manager ([FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq)).
- Members: AKS + Arc-enabled Kubernetes (capability maturity varies).
- Hub cluster optional; **user workloads should not run on the Fleet hub**.
- Multi-cluster updates: full for AKS in Azure; partial/unsupported for some Automatic/NAP/Arc/connected variants—check FAQ tables before assuming edge LCM.

GitHub [AKS#5066](https://github.com/Azure/AKS/issues/5066) tracks larger fleets (historically 200→500→1,000 milestones).

## AKS cluster quotas (subscription)

From [AKS quotas](https://learn.microsoft.com/en-us/azure/aks/quotas-skus-regions):

- Max **5,000** AKS clusters per subscription **globally**.
- Per-region defaults depend on offer type (e.g. EA default **100**, self-service up to **1,000**).

AKS on Azure Local has separate scale tables (e.g. up to **32** AKS clusters per Azure Local cluster; autoscaler lowers concurrency ceilings).

## Scale guidance

| Target | Approach |
| --- | --- |
| 100 | Single Fleet per env often fine |
| 1,000 | One Fleet at ceiling **or** split early by geo/env |
| 10,000 | ≥10 Fleet Managers + subscription design; Arc for DC/edge; don’t rely on one regional Fleet |

## GitOps / policy / security

- Fleet resource placement/propagation.
- Arc GitOps (Flux) patterns for attached clusters.
- Azure Policy / Defender for Containers.
- Entra ID integration is a major enterprise advantage.

## Networking / mesh / obs

- Azure CNI, App Gateway/AGIC, Gateway API.
- Fleet multi-cluster LB features for supported topologies.
- Azure Monitor, Managed Prometheus/Grafana.

## Catalogs

- AKS extensions, Azure Marketplace, Helm, ACR private.

## Licensing / ops themes

- Nodes + Monitor + Fleet/Arc services dominate variable cost.
- Strong if enterprise already standardized on Azure governance (management groups, Policy).

## Gaps / validate in PoC

- Exact Arc feature GA status for your Kubernetes distribution.
- Which Fleet features apply to Arc members vs AKS-only.
- Fleet regional DR story for global critical ops.

Architecture / management-plane scale vs other vendors: [10-fleet-management-architecture.md](../10-fleet-management-architecture.md). Fleet CRDs/CRs (MemberCluster, CRP, UpdateRun ARM vs hub): [13-fleet-management-crds.md](../13-fleet-management-crds.md).
