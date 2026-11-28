# OpenShift (OCP / ROSA / ARO) + ACM/ACS

**TLDR:** Best when you need a **consistent enterprise platform** across datacenter, edge, and cloud—especially **regulated / air-gapped / ROBO**. **ACM** is a proven multi-cluster manager; Red Hat has published **~3,500 SNO** scale tests and **Multicluster Global Hub** for multi-hub estates. Heavier ops/skills cost than managed GKE/AKS/EKS.

---

## Positioning

OpenShift Container Platform builds an opinionated Kubernetes distribution (RHCOS, Router, Monitoring, OLM/OperatorHub, etc.). Variants:

| Variant | Where |
| --- | --- |
| **Self-managed OCP** | DC / BM / vSphere / Nutanix / cloud VMs |
| **ROSA** | Managed OpenShift on AWS |
| **ARO** | Managed OpenShift on Azure |
| **ACM** | Multi-cluster lifecycle, policy, apps, observability |
| **ACS** | Kubernetes security / vulnerability / runtime |

## Deployment models

| Model | Strength |
| --- | --- |
| On-prem | Excellent |
| Air-gapped | Excellent (official disconnected docs) |
| Edge / SNO / ZTP | Excellent (telco RAN DU patterns) |
| Cloud | ROSA/ARO or self-managed IPI |
| Hybrid fleet | ACM import + cloud OCP |

## Fleet scale evidence

- ACM 2.10 scale testing: manage **3,500+** Single Node OpenShift clusters in disconnected IPv6-like conditions ([RH developer blog](https://developers.redhat.com/blog/2024/06/21/scale-testing-acm-210)).
- Docs emphasize **no universal max**—hub CPU/RAM/disk IOPS, policy count, latency, and workload complexity dominate ([ZTP hub preparation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/edge_computing/ztp-preparing-the-hub-cluster)).
- **Multicluster Global Hub**: hierarchical management when one hub cannot hold the estate ([ACM 2.15 Global Hub](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15/html/multicluster_global_hub/multicluster-global-hub)); managed hub migration/rebalancing discussed in 2026 RH materials.

## Scale guidance

| Target | Approach |
| --- | --- |
| 100 | Single ACM hub |
| 1,000 | Single well-sized hub **or** early regional hubs |
| 10,000 | Global Hub + many regional ACM hubs; ZTP for factory provisioning; cell-based blast radius |

## GitOps / policy / security

- OpenShift GitOps (Argo CD).
- ACM ConfigurationPolicies / ApplicationSets patterns.
- ACS for security posture.
- Strong compliance story for disconnected environments.

## Networking / mesh / obs

- OpenShift SDN/OVN, Router, Service Mesh.
- Built-in monitoring stack; ACM observability dashboards.
- Submariner/multi-cluster networking options depending on design.

## Catalogs

- **OperatorHub** + OLM is a major differentiator.
- Helm supported; certified operators for enterprise ISVs.
- Disconnected operator mirroring is a known (if operationally heavy) path.

## Licensing / ops themes

- Core/socket or cloud consumption pricing.
- Platform Plus-style bundles often include ACM/ACS—confirm BOM.
- Higher baseline platform complexity; lower DIY assembly cost.

## Gaps / validate in PoC

- Hub sizing for *your* policy/app density (don’t copy 3.5k SNO results blindly for large multi-tenant hubs).
- ROSA/ARO vs self-managed cost at target regions.
- Skills pipeline for OCP upgrades.

Architecture / management-plane scale vs other vendors: [10-fleet-management-architecture.md](../10-fleet-management-architecture.md). Fleet CRDs/CRs (OCM ManagedCluster, Hive, Policy, ManifestWork): [13-fleet-management-crds.md](../13-fleet-management-crds.md).
