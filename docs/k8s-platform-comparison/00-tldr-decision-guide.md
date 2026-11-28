# TLDR Decision Guide

**TLDR:** Pick by topology first (all-cloud, on-prem, or hybrid), then by fleet scale (quotas and how many management hubs you need), then by how complete the platform is (catalog, policy, identity) compared with how deep the cloud integration is. At about 10,000 clusters, every option needs more than one management plane. Product names and other short terms are defined in the [glossary](glossary.md).

---

## Quick pick matrix (scenario → primary / secondary)

| Scenario | Primary lean | Strong secondary | Avoid as sole platform |
| --- | --- | --- | --- |
| Single public cloud, deep cloud services | That cloud’s managed K8s (GKE/EKS/AKS) | — | OCP/NKP/Rancher unless you need their platform layer everywhere |
| Multi-cloud apps, cloud-managed control planes | Per-cloud fleet + shared GitOps; or **Rancher** / **NKP Ultimate** / **ACM** over attached clusters | AKS Fleet + Arc; GKE Fleet for GCP+attached | Assuming one cloud Fleet API covers all clouds equally |
| Majority on-prem / air-gapped | **OCP + ACM**, **NKP**, or **Rancher + RKE2** | EKS Anywhere / Azure Local / GDC | Pure regional managed EKS/GKE/AKS without hybrid story |
| Telco / ROBO / thousands of small sites | **OCP ACM + ZTP/TALM/SNO** (published ~3.5k SNO tests; Global Hub beyond) | Rancher + K3s edge; NKP edge + air-gap | Single AKS Fleet instance as only plane at 10k |
| Regulated (FedRAMP/sovereign/disconnected) | OCP (self-managed/disconnected) or cloud **gov** regions + Arc/ACM | GDC / EKS Anywhere / Azure Local / Rancher air-gap | Consumer-grade SaaS-only control without disconnect story |
| Already standardized on Nutanix HCI | **NKP** (Starter→Ultimate) | OCP on Nutanix | Forcing a second HCI-centric platform |
| Already standardized on VMware/VCF | **Tanzu / VKS + TMC Self-Managed** | Rancher / OCP on vSphere | Ignoring Broadcom licensing/support packaging |
| Want max CNCF upstream flexibility | **Rancher + RKE2** or **CAPI + GitOps** DIY | Canonical Charmed / MicroK8s | Expecting hyperscaler-depth IAM/networking without glue |

---

## Fleet scale fitness (directional)

| Scale | GKE Fleet | EKS | AKS Fleet | OCP ACM | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| ~100 clusters / geo | Excellent | Excellent (account/region design) | Excellent | Excellent | Excellent (Ultimate for fleet UX) | Excellent |
| ~1,000 clusters | Multi-fleet / quota increases; default **250** global members/fleet | Multi-account/region; default **100** clusters/region (adjustable); Capabilities Argo hub pattern—not a “Fleet Manager” product | **1,000** members per Fleet Manager (FAQ, ~Jul 2026) | Single hub often OK depending on policy/app density; Global Hub if needed | Marketing: “as many as you like”—**no public hard max**; validate with Nutanix | Docs size “Large” to **500** clusters / 5k nodes; **Larger** = custom eval; multi-Rancher for geo |
| ~10,000 clusters | Multiple fleet host projects + GitOps fan-out; not one fleet by default | Many accounts/regions + hub Argo/ACK; ops-heavy | Multiple Fleet Managers + Arc; roadmap historically tracked >1k; **not one pane** | **Multicluster Global Hub** + regional hubs (explicit high-scale pattern); ~3.5k SNO per hub class of tests | Partition management clusters; **unpublished** numerical proof—PoC required | Multiple regional Rancher installs; latency-driven split; not one global API |

Sources: [GKE fleet quotas](https://cloud.google.com/kubernetes-engine/fleet-management/docs/quotas), [EKS quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html), [AKS Fleet FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq), [ACM scale testing](https://developers.redhat.com/blog/2024/06/21/scale-testing-acm-210), [ACM Global Hub](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15/html/multicluster_global_hub/multicluster-global-hub), [Rancher requirements (latest / v2.14)](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html).

---

## Capability snapshot (1 = weak / assemble yourself, 5 = strong built-in)

| Capability | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- |
| Managed control plane (cloud) | 5 | 5 | 5 | 4 (ROSA/ARO) / 3 self | 3–4 (self + cloud attach) | 3 (you run Rancher HA; **Rancher Prime Hosted** exists but is not the default fleet path) |
| On-prem / air-gap first-class | 4 (GDC / attached) | 4 (Anywhere/Hybrid/Outposts) | 4 (Arc / Azure Local) | 5 | 5 | 5 |
| Native fleet / multi-cluster UX | 5 | 3–4 (Capabilities + DIY) | 5 | 5 (ACM) | 5 (Ultimate) | 5 |
| Policy / governance at fleet | 5 | 3–4 | 4–5 (Policy + Fleet) | 5 | 4–5 | 4–5 |
| App catalog / marketplace depth | 4 | 4 | 4 | 5 (OperatorHub) | 4 (catalog + partners) | 4 (Apps / Helm / Fleet) |
| Hyperscaler service integration | 5 | 5 | 5 | 3–4 | 3–4 | 3–4 |
| Ops burden (lower score = less burden) | 2–3 | 3–4 | 2–3 | 4–5 | 3–4 | 3–4 |

Scores are comparative judgment for fleet-scale orgs, not vendor SLAs.

---

## Decision tree (compressed)

```
Need identical platform on-prem + cloud + edge?
  YES → OCP+ACM  or  NKP Ultimate (if Nutanix)  or  Rancher+RKE2
  NO  → Mostly one cloud?
          YES → GKE / EKS / AKS matching that cloud
          NO  → Hybrid attach (Arc / Fleet / GDC / Hybrid Nodes / Connector)
                + ACM, NKP, or Rancher if you need one ops UX across runtimes
```

Then ask: **Will we exceed one fleet/hub’s published limit?** If yes, design multi-hub *before* tooling bake-off.

---

## Non-negotiable questions before scoring RFPs

1. Clusters per geo and globally in 3 years? Peak concurrent upgrades?
2. Air-gap / disconnect duration requirements?
3. Single identity plane (Entra / Okta / Google / RH-SSO) and zero-trust networking?
4. Must apps be portable without cloud IAM (IRSA / Workload Identity / Pod Identity)?
5. Is HCI (Nutanix) or VCF already committed CapEx?
6. Who owns the management plane HA/DR—vendor SaaS or you?

Detail: [07-decision-scenarios.md](07-decision-scenarios.md) · Matrix: [01-comparison-matrix.md](01-comparison-matrix.md) · Scale: [02-scale-and-fleet.md](02-scale-and-fleet.md) · Fleet architecture / management-plane scale: [10-fleet-management-architecture.md](10-fleet-management-architecture.md)
