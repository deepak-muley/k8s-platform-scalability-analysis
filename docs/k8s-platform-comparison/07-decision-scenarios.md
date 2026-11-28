# Decision Scenarios

**TLDR:** Match the platform to constraints you cannot change (cloud commit, HCI install base, air-gap, cluster count trajectory). Use secondary tools for gaps; do not expect one product to be best at cloud depth *and* on-prem edge *and* 10k single-pane.

---

## Scenario A — All public cloud, single hyperscaler

**Context:** All geos on one cloud; little on-prem.

| Cloud | Recommendation |
| --- | --- |
| Google | **GKE** + Fleet / Config Sync / Policy Controller |
| AWS | **EKS** + Capabilities (Argo CD, ACK, kro) + Organizations |
| Azure | **AKS** + Fleet Manager + Azure Policy |

**Avoid as primary:** OCP / NKP / **Rancher** unless you need their multi-cluster platform layer enough to pay for it on top of managed K8s (or ROSA/ARO as OpenShift-on-cloud). Rancher importing EKS/AKS/GKE is optional overlay UX, not a substitute for native cloud fleets.

---

## Scenario B — All on-prem / air-gapped

| If… | Prefer |
| --- | --- |
| Need full PaaS + certified operators + strong disconnected story | **OCP + ACM** |
| Nutanix HCI already deployed | **NKP** (Pro/Ultimate; Full Stack if storage/DB platform unified) |
| CNCF upstream flexibility + multi-distro mgmt | **Rancher Prime + RKE2** (K3s at edge) |
| AWS-aligned but must own CP offline | **EKS Anywhere** |
| Azure-aligned HCI | **AKS on Azure Local** + Arc |
| Google-aligned | **GDC software-only** |

---

## Scenario C — Hybrid (cloud + DC), one ops team

| Priority | Lean |
| --- | --- |
| Microsoft identity + Arc already | **AKS + Arc + Fleet** |
| AWS, reliable WAN to Region | **EKS Hybrid Nodes** for unified CP; Anywhere for disconnect sites |
| Consistent security/dev UX everywhere | **OCP** (on-prem + ROSA/ARO) + ACM |
| Nutanix DC + some EKS/AKS | **NKP Ultimate** |
| Multi-cloud + DC with one CNCF ops UX | **Rancher** (import cloud clusters + RKE2 on-prem) |
| GCP primary | **GKE Fleet** + GDC for DC |

---

## Scenario D — Multi-cloud active

**Reality:** Pick a **workload portability** standard (Helm/Kustomize, no cloud LB annotations in app charts) and a **management** standard separately.

| Approach | When |
| --- | --- |
| Per-cloud managed K8s + shared GitOps/policy repo | Max cloud service integration |
| OCP on each cloud + ACM | Max platform consistency |
| **Rancher** over EKS/AKS/GKE + RKE2 | Strong multi-cloud UX; accept thinner native cloud LCM |
| NKP Ultimate over EKS/AKS + on-prem | Single vendor fleet narrative with mixed runtimes (Nutanix-centric) |
| ACM managing mixed distributions | Strong governance over heterogeneous K8s |

---

## Scenario E — Regulated / sovereign / Fed-style

| Need | Lean |
| --- | --- |
| Disconnected audits, long lifecycle, SCCs | **OCP** (+ ACS) |
| Cloud gov regions only | Matching cloud **Gov** GKE/EKS/AKS + their compliance guides |
| HCI in-country | **NKP Full Stack** or OCP on local hardware |
| Air-gap CNCF stack + CIS hardening | **Rancher + RKE2** (Prime support; validate compliance attestations) |
| Continuous Azure Policy evidence | **AKS + Arc** with Defender/Policy |

---

## Scenario F — Telco / ROBO / ~thousands of small sites

**Primary recommendation:** **OpenShift ACM + ZTP/TALM + SNO/compact**, with Multicluster Global Hub as you approach multi-hub capacity.

**Alternatives:** **Rancher + K3s** (edge footprint; plan multi-Rancher before 500/install and for geo latency); NKP edge/air-gap (validate scale); GDC/EKS Anywhere/Arc for smaller footprints.

**Weak fit as sole system:** single AKS Fleet, single GKE Fleet, or single Rancher Large (500) without partitioning.

---

## Scenario G — AI/ML heavy (GPUs) + general microservices

| Need | Notes |
| --- | --- |
| Cloud GPUs + managed K8s | GKE/EKS/AKS with cloud AI adjacency |
| On-prem GPU + HCI | NKP Pro+ GPU Operator; OCP AI |
| On-prem GPU + CNCF | RKE2 + GPU operator charts via Rancher Apps/Fleet |
| Platform for MLOps | OpenShift AI vs cloud-native Vertex/SageMaker/Azure AI—often **both** |

Do not pick the whole fleet platform solely for Jupyter; isolate ML pools.

---

## Scenario H — Trajectory to ~10,000 clusters globally

**Architecture first:**

1. Partition by geo and compliance domain.  
2. Cap each Fleet/ACM hub/NKP/Rancher domain below published/tested limits.  
3. Global Git + policy; regional execution.  
4. Require vendor scale test affidavits.

| Platform | 10k posture |
| --- | --- |
| OCP ACM | Clearest hub-of-hubs product story |
| GKE | Multi-fleet projects + quota strategy |
| AKS | Multi-Fleet Managers (≤1k each) |
| EKS | Multi-account + multi-Argo mgmt |
| **Rancher** | Multiple regional installs (published Large = **500**/install; Larger = custom/unverified); ignore Fleet “million clusters” marketing as capacity proof |
| NKP | Custom—PoC mandatory |

---

## Scoring worksheet (copy for RFP)

Weight each 1–5, multiply by platform score 1–5:

| Criterion | Weight | GKE | EKS | AKS | OCP | NKP | Rancher |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fits primary topology | | | | | | | |
| Fleet scale evidence | | | | | | | |
| Security/compliance | | | | | | | |
| Catalog/governance | | | | | | | |
| Skills availability | | | | | | | |
| 3-year TCO | | | | | | | |
| Vendor roadmap confidence | | | | | | | |
| **Total** | | | | | | | |

---

## Suggested decision timeline

1. Week 1–2: constraints workshop (use [00-tldr-decision-guide.md](00-tldr-decision-guide.md) questions).  
2. Week 3–4: shortlist 2 platforms; paper architecture at 1k and 10k.  
3. Week 5–8: PoC—cluster factory, policy fan-out, progressive upgrade, disconnect test, private catalog.  
4. Week 9+: commercial + skill plan; re-read [sources.md](sources.md) for quota changes.
