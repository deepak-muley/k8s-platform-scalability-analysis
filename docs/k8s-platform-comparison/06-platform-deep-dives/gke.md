# GKE (+ Fleet / GKE Enterprise)

**TLDR:** Best when **GCP is the strategic cloud**. Fleet + Config Sync + Policy Controller is a mature multi-cluster stack. Default **250** global memberships per fleet forces multi-fleet design before ~1k clusters. Multi Cluster Ingress/Gateway features often require **same project + VPC**—plan geography carefully.

---

## Positioning

Google Kubernetes Engine is Google Cloud’s managed Kubernetes. **Fleet management** groups clusters for multi-cluster features historically associated with GKE Enterprise / Anthos-era capabilities (Config Sync, Policy Controller, Cloud Service Mesh, Multi Cluster Ingress, etc.).

## Deployment models

| Model | Support |
| --- | --- |
| Cloud managed | GKE Standard / Autopilot |
| Multi-region | Native regional clusters + fleet grouping |
| Hybrid / on-prem | Attached clusters / Google Distributed Cloud paths |
| Air-gapped | Restricted/private offerings—validate SKU |

## Fleet architecture facts (Aug 2026 docs)

- **One fleet per fleet host project.**
- Cluster in **at most one** fleet.
- All clusters in a project must share that fleet membership choice.
- Default quotas: **250** global memberships / fleet; **50** regional memberships / fleet ([quotas](https://cloud.google.com/kubernetes-engine/fleet-management/docs/quotas)).
- Increases are requestable.
- Planning constraints: VPC private cluster limits, project VM caps, MCI/MCS resource quotas ([plan fleets](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts/plan-fleets)).

## Scale guidance

| Target | Approach |
| --- | --- |
| 100 | One fleet per environment often enough |
| 1,000 | Multiple fleets or quota increase; split by env/geo/BU |
| 10,000 | Many fleet host projects + org-level GitOps/policy aggregation |

## GitOps / policy / security

- **Config Sync** for desired state.
- **Policy Controller** for admission/audit.
- Fleet default feature configs can auto-apply to new members.
- Binary Authorization / security posture integrations available on GKE.

## Networking / mesh / obs

- Multi Cluster Services / Ingress / Gateway—with **project/VPC coupling**.
- Cloud Service Mesh is fleet-aware; check VPC requirements.
- Cloud Logging/Monitoring + optional Prometheus.

## Catalogs

- Cloud Marketplace, Helm, Artifact Registry for private supply chain.

## Licensing / ops themes

- Pay for GKE compute/control + enterprise/fleet feature entitlements per current Google price list.
- Low CP toil; complexity moves to **project/fleet topology** and IAM.

## Gaps / validate in PoC

- Exact obtainable membership quota ceiling (above 250) for your contract.
- Attached non-GKE cluster feature parity per fleet feature.
- Cross-project MCI limitations vs DNS-based global traffic.

Architecture / management-plane scale vs other vendors: [10-fleet-management-architecture.md](../10-fleet-management-architecture.md). Fleet CRDs/CRs (membership → apps): [13-fleet-management-crds.md](../13-fleet-management-crds.md).
