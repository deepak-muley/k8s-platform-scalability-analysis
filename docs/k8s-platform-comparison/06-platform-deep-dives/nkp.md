# Nutanix Kubernetes Platform (NKP)

**TLDR:** Best when **Nutanix HCI / NCI** is (or will be) strategic, or you want a **single management plane** that can span AHV, vSphere, bare metal, public cloud, and attached **EKS/AKS** (Ultimate). Air-gap and full-stack (NKP FS) stories are strong. **No public numerical fleet maximum**—treat 1k/10k claims as **PoC-gated**.

---

## Positioning

NKP (evolution of Nutanix’s Kubernetes portfolio; formerly associated with Karbon-era offerings) is Nutanix’s enterprise Kubernetes platform for lifecycle, security, observability, and fleet operations. Editions ([datasheet](https://www.nutanix.com/library/datasheets/nkp)):

| Edition | Focus |
| --- | --- |
| **Starter** | K8s on **AHV**; included with NCI Pro/Ultimate; air-gap; Nutanix CSI; RBAC/SSO; ingress/LB; Rocky Linux |
| **Pro** | Production platform services; **runs anywhere** (Nutanix, VMware, BM, AWS, Azure, GCP); obs; backup/DR; GPU; service mesh; AI Navigator |
| **Ultimate** | **Fleet management**, GitOps, multitenancy, NaaS, cost mgmt, app catalog, Insights; **manage/extend EKS & AKS**; attach CNCF clusters |

**NKP Full Stack** bundles NCI + NKP + NDK (+ NUS/NDB entitlements). **NKP Cloud Kubernetes** Ultimate SKU targets EKS/AKS-only management.

Recent platform versions (e.g. NKP 2.16–2.18 community notes) emphasize air-gap image distribution improvements, FIPS, AI Navigator, OTel/Loki, Istio ambient transitions—verify against your target release notes.

## Deployment models

| Model | Support |
| --- | --- |
| Nutanix AHV | Strongest (Starter+) |
| vSphere / bare metal / cloud VMs | Pro+ |
| Attach EKS/AKS / CNCF | Ultimate (or Cloud Kubernetes SKU) |
| Air-gapped | First-class marketing + features |
| Edge | Supported in platform positioning |

## Fleet / scale

- Community Q&A: manage **as many clusters as you’d like**; license edition doesn’t gate cluster *count* ([Nutanix community](https://next.nutanix.com/community-blog-154/nutanix-kubernetes-platform-answers-to-the-most-asked-customer-questions-44505)).
- **Not publicly documented:** hard max clusters per management plane, tested 1k/10k configurations, or etcd/API SLOs at extreme scale. Configuration maxima live on the **Nutanix Support Portal** (account required)—see NKP 2.17 User Guide.
- Official architecture (User Guide): **Management** (self-managed) vs **Managed** (CAPI LCM) vs **Attached** (Ultimate, apps); **Kommander** = fleet plane; **Flux** GitOps on Ultimate. Platform apps publish **CPU/memory minima**; Starter with 2 workers **fails to deploy Pro/Ultimate features** when undersized—see [10-fleet-management-architecture.md](../10-fleet-management-architecture.md).
- Practical recommendation: **regional management clusters**; Ultimate for hybrid attach; PoC with soak tests before committing global single-plane designs.

## Licensing constraints (datasheet)

- Priced on **physical cores** (BM) or **vCPUs** (VMs/cloud) for worker nodes **including management cluster workers**.
- Mixing editions on one management cluster **unsupported**.
- Same management cluster managing NKP **and** EKS/AKS ⇒ **Ultimate** required.
- FS licenses cover full cluster core capacity; portable across hardware; term licenses 12–60 months.

## GitOps / policy / security / obs

- GitOps continuous deployment (Ultimate).
- Centralized observability (Ultimate); Pro includes obs stack.
- Insights anomaly detection; AI Navigator assist.
- Policy/governance called out in platform messaging—confirm controls vs OCP ACM depth in PoC.

## Catalogs

- Application catalog in Ultimate.
- Pair with private OCI registries for air-gap.

## Networking / mesh

- Load balancing and ingress in Starter+.
- Service mesh in Pro+ (Istio family; check release for ambient mode notes).

## Gaps / validate in PoC

1. **Numerical fleet scale** and UI/API performance at your target (Support Portal Configuration Maximums + soak PoC).
2. Depth of EKS/AKS *lifecycle* vs *extend/attach* features.
3. Comparison vs ACM policy model for compliance-as-code.
4. Management cluster HA/DR and version skew policy.
5. Actual `kommander-flux` / platform-app request totals vs worker allocatable at your edition (see [10-fleet-management-architecture.md](../10-fleet-management-architecture.md)).

## Related: Prism Central sizing (separate plane)

On AHV, NKP depends on a healthy **Prism Central**, but **PC t-shirt size ≠ NKP management-cluster sizing**. Official UG note: **NKP Marketplace deploy is not supported on PC X-Small**; dual-stack PC unsupported for NKP cluster deploy (`~/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf` p. 54). See [11-prism-central-tshirt-sizing.md](../11-prism-central-tshirt-sizing.md), [10-fleet-management-architecture.md](../10-fleet-management-architecture.md), and fleet CRDs (`KommanderCluster`, CAPI, `AppDeployment`, Flux) in [13-fleet-management-crds.md](../13-fleet-management-crds.md).

**Local docs pointer:** intended tree `/Users/deepak/Documents/Nutanix-Public-Docs` is still TCC-blocked for agents; readable UG is `/Users/deepak/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf`; secondary extracts live under `/Users/deepak/go/src/github.com/deepak-muley/dm-gitops-scale/docs/nkp/`.
