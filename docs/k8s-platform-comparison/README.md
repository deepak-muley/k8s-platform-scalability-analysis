# Kubernetes Platform Comparison (Fleet-Scale, Multi-Geo)

Decision-support documentation for choosing among major Kubernetes platforms when a **global organization** runs many microservices in every major geography on Kubernetes.

**Audience:** platform architecture, SRE, security, and procurement stakeholders.  
**Scope:** fleet-scale multi-geo operations (≈100 / ≈1,000 / ≈10,000 clusters), not single-cluster feature checklists alone.  
**Research snapshot:** sources gathered **August 2026**; product names and quotas change—re-validate before RFPs. See [sources.md](sources.md).

---

## Platforms covered

| Tier | Platforms |
| --- | --- |
| Cloud-managed (primary) | **GKE** (+ Fleet / GKE Enterprise), **EKS** (+ Anywhere / Connector / Capabilities), **AKS** (+ Arc / Fleet Manager) |
| On-prem / hybrid / vendor (primary) | **OpenShift** (OCP / ROSA / ARO), **Nutanix NKP**, **SUSE Rancher** (+ RKE2 / K3s) |
| Brief / optional | **VMware Tanzu / TMC-SM**, **Canonical** (Charmed K8s / MicroK8s), CNCF patterns (**Cluster API**, **Crossplane**) |

---

## Start here

| If you need… | Go to |
| --- | --- |
| Fast executive decision | [00-tldr-decision-guide.md](00-tldr-decision-guide.md) |
| Interactive scenario / scale canvas (Cursor) | `platform-comparison.canvas.tsx` (project canvases) |
| Side-by-side feature matrices | [01-comparison-matrix.md](01-comparison-matrix.md) |
| 100 / 1k / 10k scale & fleet products | [02-scale-and-fleet.md](02-scale-and-fleet.md) |
| Fleet architecture & management-plane scale | [10-fleet-management-architecture.md](10-fleet-management-architecture.md) |
| Cloud / on-prem / hybrid / edge models | [03-deployment-models.md](03-deployment-models.md) |
| Marketplaces & private app catalogs | [04-app-catalogs.md](04-app-catalogs.md) |
| Ops burden, licensing themes, footprints | [05-operations-and-cost.md](05-operations-and-cost.md) |
| Per-platform deep dives (GKE / EKS / AKS / OCP / NKP / Rancher / others) | [06-platform-deep-dives/](06-platform-deep-dives/) |
| Scenario recommendations | [07-decision-scenarios.md](07-decision-scenarios.md) |
| Hybrid / on-prem / regulated reality check | [08-hybrid-onprem-reality.md](08-hybrid-onprem-reality.md) |
| CNCF alternatives (CAPI, Crossplane) | [09-cncf-patterns.md](09-cncf-patterns.md) |
| Prism Central t-shirt sizing (NCI; ≠ NKP mgmt) | [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md) |
| Fleet / multi-cluster YouTube watchlist | [12-fleet-management-youtube.md](12-fleet-management-youtube.md) |
| Fleet CRDs / custom resources (membership, LCM, policy, apps) | [13-fleet-management-crds.md](13-fleet-management-crds.md) |
| Kubernetes flavors / distros (kubeadm, k3s, RKE2, Talos, kind, …) | [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md) |
| Agentic AI, confidential computing, sandboxing on K8s | [15-agentic-ai-confidential-sandboxing.md](15-agentic-ai-confidential-sandboxing.md) |
| Switches, IP plan, and BGP for one 2,000-node cluster | [16-networking-2000-node-cluster.md](16-networking-2000-node-cluster.md) |
| Citations | [sources.md](sources.md) |

---

## One-paragraph TLDR

- **All public cloud, one hyperscaler:** prefer that cloud’s managed Kubernetes (**GKE / EKS / AKS**) and its native fleet layer (GKE Fleet + Config Sync / Policy Controller; AKS Fleet Manager + Arc; EKS Capabilities with managed Argo CD / ACK / kro plus multi-account design).
- **Heavy on-prem / air-gapped / regulated hybrid with one consistent platform:** **OpenShift + ACM/ACS** is the most proven at multi-thousand-cluster edge/ROBO scale; **NKP Ultimate** is strong when Nutanix HCI (or NKP Full Stack) is already strategic; **Rancher Prime** is a strong CNCF-aligned fleet UX with published sizing up to ~500 clusters per install (larger via custom eval / multi-install).
- **True hybrid / multi-cloud with mixed runtimes:** no single product is perfect at 10k clusters—expect **multi-hub / multi-fleet partitioning**, GitOps, and policy planes. Cloud fleets have **hard membership quotas**; NKP markets “as many as you like” but publishes **no numerical fleet max** (treat as a research gap / PoC item).
- **10,000 clusters globally** is an **architecture problem** (hubs, regions, tenancy, policy fan-out), not a checkbox on any vendor’s marketing page.

---

## Document map

```
docs/k8s-platform-comparison/
  README.md                         ← you are here
  00-tldr-decision-guide.md
  01-comparison-matrix.md
  02-scale-and-fleet.md
  03-deployment-models.md
  04-app-catalogs.md
  05-operations-and-cost.md
  06-platform-deep-dives/
    gke.md | eks.md | aks.md | ocp.md | nkp.md | rancher.md | others.md
  07-decision-scenarios.md
  08-hybrid-onprem-reality.md
  09-cncf-patterns.md
  10-fleet-management-architecture.md
  11-prism-central-tshirt-sizing.md   ← NCI Prism Central size classes (not NKP)
  12-fleet-management-youtube.md      ← verified YouTube fleet/architecture talks
  13-fleet-management-crds.md         ← fleet CRDs/CRs per vendor (membership→apps)
  14-kubernetes-flavors-distros.md    ← distros/form-factors (not GKE/EKS/AKS fleet)
  15-agentic-ai-confidential-sandboxing.md  ← AI/LLM/GPU, TEE, RuntimeClass isolation
  16-networking-2000-node-cluster.md    ← leaf-spine, IP plan, BGP for one 2,000-node cluster
  sources.md
```

---

## How to use this pack

1. Read [00-tldr-decision-guide.md](00-tldr-decision-guide.md) with leadership.
2. Confirm 3-year cluster counts per geo and air-gap/sovereignty constraints ([08-hybrid-onprem-reality.md](08-hybrid-onprem-reality.md)).
3. Score shortlist with [01-comparison-matrix.md](01-comparison-matrix.md) + [02-scale-and-fleet.md](02-scale-and-fleet.md).
4. For hub/SaaS topology and management-plane scaling mechanics, read [10-fleet-management-architecture.md](10-fleet-management-architecture.md).
5. For the Kubernetes CR / CRD surface each vendor uses for membership, LCM, policy, and app delivery, read [13-fleet-management-crds.md](13-fleet-management-crds.md).
6. Deep-dive finalists under [06-platform-deep-dives/](06-platform-deep-dives/).
7. Choosing **how** Kubernetes is packaged (k3s vs RKE2 vs Talos vs kubeadm): [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md).
8. AI/GPU platforms, confidential computing, and pod sandboxing: [15-agentic-ai-confidential-sandboxing.md](15-agentic-ai-confidential-sandboxing.md).
9. One cluster of about 2,000 nodes (CIDR blocks, datapath, DNS, and the on-prem Clos): [16-networking-2000-node-cluster.md](16-networking-2000-node-cluster.md).
10. Validate unpublished limits with vendor PoCs before committing CapEx/OpEx.
