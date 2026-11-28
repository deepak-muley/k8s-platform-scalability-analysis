# App Catalogs, Marketplaces & Multi-Cluster Delivery

**TLDR:** Every platform can run Helm; differentiation is **curated catalogs**, **operators**, **air-gap mirroring**, and **fleet-wide delivery**. OpenShift OperatorHub is the deepest opinionated catalog. Cloud marketplaces excel at commercial ISV billing. NKP Ultimate and Rancher emphasize platform catalogs + GitOps. At fleet scale, **GitOps + private registries** beat clicking marketplace UIs.

---

## Comparison matrix

| Capability | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Primary catalog UX | Google Cloud Marketplace / Bitnami-style charts | AWS Marketplace add-ons / EKS add-ons | Azure Marketplace / AKS extensions | **OperatorHub** + Helm | Application catalog (Ultimate) | Apps / Partner charts / Helm |
| Helm | First-class | First-class | First-class | First-class | First-class | First-class |
| Operators | Optional (marketplace / DIY) | Optional | Optional | **Core culture** (OLM) | Supported | Supported |
| Cluster templates | Fleet/config defaults; Terraform | eksctl / CAPI Anywhere / ACK+kro | Cluster templates / Fleet updates | InstallConfig / ClusterInstance / Hive | Cluster templates via mgmt plane | RKE2/K3s templates |
| Multi-cluster app delivery | Config Sync; Multi Cluster Ingress for traffic | EKS Argo CD Capability; App Mesh patterns | Fleet resource propagation; Arc GitOps | ACM apps + OpenShift GitOps | GitOps (Ultimate) | **Fleet** GitOps |
| Air-gapped catalogs | Private Artifact Registry + restricted clusters | Private ECR + mirrored charts; Anywhere air-gap | Private ACR + Arc disconnected patterns | **Well-documented** mirrored OperatorHub | Explicit dark-site / image distribution features | Private registries + air-gap docs |
| OSS vs vendor apps | Mix; GCP-centric ISVs | Mix; AWS-centric ISVs | Mix; Azure-centric ISVs | Strong RH + certified operators | Nutanix + partner + OSS | Broad OSS; SUSE/partner |

---

## Ease of deploying catalogs

| Rating | Platforms | Why |
| --- | --- | --- |
| Easiest opinionated path | **OCP** | OperatorHub + OLM lifecycle, certified operators |
| Easiest cloud-native add-ons | **EKS / AKS / GKE** | Managed add-on APIs and marketplace metering |
| Easiest multi-cluster fan-out | **Rancher Fleet**, **ACM**, **Config Sync**, **Argo CD Capability** | Git as interface |
| Strong when buying Nutanix stack | **NKP Ultimate** | Catalog + fleet + cost/multitenancy features bundled |

---

## Open-source vs vendor apps

- **OSS Helm/operators:** portable; you own support and CVE process.
- **Vendor marketplace:** faster procurement/billing; risk of cloud lock-in and egress assumptions.
- **Certified catalogs (OCP, some cloud partner programs):** better compatibility signals—not a substitute for your own soak tests.

Recommendation for a global org: maintain an **internal approved catalog** (OCI registry + signed artifacts) and treat vendor marketplaces as **upstream feeds**, not runtime dependencies.

---

## Air-gapped / private registry support

Minimum viable private supply chain:

1. OCI registry per geo (or geo-replicated).
2. Signature/admission policy (cosign + policy engine).
3. Mirrored operator indexes / chart museums.
4. Documented disconnect install bundles (prefer vendors with official disconnected docs: OCP, NKP, Rancher, EKS Anywhere).

| Gap to probe in PoCs |
| --- |
| Does “catalog” work offline or only UI deep-links to public charts? |
| Are operator dependencies transitive-mirrored automatically? |
| Image pull-through vs full mirror disk cost at 1k clusters? |

---

## Multi-cluster app delivery patterns

### Pattern 1: Hub GitOps (recommended default)
One Argo/Fleet/Config Sync control per region deploys to many clusters via ApplicationSets / cluster generators.

### Pattern 2: Pull-based per cluster
Each cluster reconciles the same Git path (RootSync / Fleet bundle). Simpler blast radius; more agents.

### Pattern 3: Marketplace click-ops
Fine for &lt;20 clusters; **fails** at 100+ without automation.

### Pattern 4: Cluster templates + app baselines
Templates bake platform agents (mesh, obs, policy); apps stay in GitOps. Separates **platform** and **product** delivery.

---

## Practical recommendation for geo-scale microservices

1. Standardize on **OCI + Helm/Kustomize** as the portable unit.
2. Use platform catalogs for **platform services** (ingress, certs, backup).
3. Deliver **business microservices** only via GitOps with progressive rollouts per geo.
4. Keep a **global app definition**, **regional values** (endpoints, replicas, residency).
5. Budget registry and GitOps hub capacity as first-class—often forgotten in platform RFPs.

Related: [01-comparison-matrix.md](01-comparison-matrix.md) · [02-scale-and-fleet.md](02-scale-and-fleet.md)
