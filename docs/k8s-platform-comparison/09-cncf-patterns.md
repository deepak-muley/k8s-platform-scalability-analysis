# CNCF / Upstream Patterns (Cluster API, Crossplane, GitOps)

**TLDR:** **Cluster API (CAPI)**, **Crossplane**, and **GitOps (Argo CD / Flux)** are complements—and sometimes alternatives—to vendor fleet products. They maximize portability and avoid license lock-in, but **you** own scale testing, UX, and support. Many commercial platforms (EKS Anywhere, Rancher/RKE2 paths, NKP lineage, Tanzu) **embed** CAPI rather than replace it.

---

## When upstream patterns win

| Choose DIY CNCF stack when… | Prefer vendor fleet when… |
| --- | --- |
| Strong platform engineering team | Need supported UI + policy pack quickly |
| Hard multi-cloud portability mandate | Compliance wants a vendor SSDF/support chain |
| Existing Argo/Flux/CAPI investment | Edge ZTP / OperatorHub / HCI integration matters |
| Avoiding per-core platform subscriptions | Executive wants one accountable vendor |

---

## Cluster API (CAPI)

**What it is:** Declarative Kubernetes APIs to provision and lifecycle clusters across infra providers (AWS, Azure, GCP, vSphere, bare metal, etc.).

**Role in fleets:**
- Management cluster(s) hold `Cluster` / `MachineDeployment` objects.
- Scales via **multiple management clusters** (same multi-hub lesson as ACM/Rancher).
- Used under the hood by **EKS Anywhere** and others.

**Limits:** No universal public “N clusters per management cluster” guarantee—depends on provider, churn, and etcd. Design regional management clusters for geo-scale.

How CAPI relates to **kubeadm, k3s, RKE2, MicroK8s, Talos** as install form-factors: [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md).

---

## Crossplane (and similar)

**What it is:** Kubernetes-based control plane for cloud resources (extend K8s to manage RDS, IAM, GKE/EKS/AKS objects, etc.).

**Role:**
- Complements CAPI: CAPI for clusters, Crossplane for cloud services.
- Overlaps conceptually with **ACK** (EKS Capabilities) and cloud Config Connectors.

**At scale:** Composition sprawl and provider CRD counts become operational concerns—govern with platform APIs (analogous to kro compositions).

---

## GitOps engines

| Engine | Common pairing |
| --- | --- |
| **Argo CD** | EKS Capability; OpenShift GitOps; DIY hubs |
| **Flux** | Azure Arc GitOps; DIY |
| **Config Sync** | GKE Fleet |
| **Fleet (Rancher)** | Rancher-managed bundles |

At 1k–10k clusters, **shard hubs** and use generators/ApplicationSets carefully; hub CPU and repo size dominate.

---

## Reference DIY architecture (geo-scale)

```
Git monorepo / multi-repo
        │
        ▼
Regional mgmt clusters (CAPI + Argo/Flux + policy)
        │
        ├── workload clusters (per city/env)
        └── Crossplane/ACK for cloud dependencies
```

Add a thin portal/CMDB if executives need a “single pane” over multiple management clusters.

---

## How vendors relate

| Vendor product | Upstream relationship |
| --- | --- |
| EKS Anywhere | CAPI-based |
| EKS Capabilities | Managed Argo + ACK + kro |
| GKE Config Sync / Policy Controller | GitOps + OPA family |
| Rancher | Fleet GitOps; RKE2; CAPI options |
| NKP | Fleet/GitOps product layer on K8s management |
| OCP ACM | Includes GitOps/policy; Hive/CAPI patterns in ecosystem |
| Tanzu | CAPI heritage in TKG lineages |

---

## Decision rule

Use **CNCF tools inside** whatever platform you buy. Only choose **pure DIY** if staffing and support model explicitly fund it for 3+ years—otherwise you rebuild ACM/Rancher poorly.

Related CNCF / SIG surfaces (not fleet products): KServe, Confidential Containers, Gateway API Inference Extension, SpinKube — [15-agentic-ai-confidential-sandboxing.md](15-agentic-ai-confidential-sandboxing.md).
