# Scale & Fleet Management Deep-Dive

**TLDR:** At **~100** clusters, any mature fleet product works. At **~1,000**, design around **published quotas** (GKE 250 default/fleet, AKS Fleet 1,000/instance, Rancher sizing to 500, EKS multi-account). At **~10,000**, you need **partitioned management planes** (multi-fleet / multi-hub / multi-Rancher)—OpenShift’s Multicluster Global Hub is the clearest *documented* hierarchical pattern; no vendor offers a carefree single global pane at that scale.

For **how** each vendor’s fleet control plane is built (SaaS vs hub vs agents) and **how they scale that plane** (including NKP platform-app resource requests), see [10-fleet-management-architecture.md](10-fleet-management-architecture.md). For the **Kubernetes CR/CRD families** used for membership, LCM, policy, and app delivery, see [13-fleet-management-crds.md](13-fleet-management-crds.md).

Research snapshot: **August 2026**.

---

## The question this doc answers

> If I want **100 / 1,000 / 10,000** clusters in a geo (or globally), can I manage them as a fleet from a single pane of glass? What breaks? What architecture is recommended?

---

## Published numbers (verify before RFP)

| Product | Published limit / evidence | Notes |
| --- | --- | --- |
| **GKE Fleet** | Default **250** clusters with *global* memberships per fleet; **50** with *regional* memberships ([fleet quotas](https://cloud.google.com/kubernetes-engine/fleet-management/docs/quotas)) | Higher limits **requestable**. One fleet per fleet host project. |
| **GKE project/VPC constraints** | e.g. VPC ≤ **75** private clusters; project VM caps apply ([plan fleets](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts/plan-fleets)) | Fleet features like MCI/MCS often need same project/VPC |
| **EKS** | Default **100** clusters per account per region (adjustable); **Registered clusters** (Connector) default **10**/region (adjustable) ([service quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html)) | No first-class “Fleet Manager” with a single membership SLA |
| **AKS** | Up to **5,000** clusters/subscription **globally**; per-region defaults (e.g. EA **100**, self-service up to **1,000**) ([Azure limits](https://learn.microsoft.com/en-us/azure/aks/quotas-skus-regions)) | Cluster count ≠ Fleet membership |
| **AKS Fleet Manager** | Up to **1,000** Kubernetes clusters per Fleet Manager ([FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq)); roadmap tracked larger ([AKS#5066](https://github.com/Azure/AKS/issues/5066)) | Regional resource; mix AKS + Arc members (feature maturity varies by capability) |
| **OCP ACM** | Scale-tested **3,500+** SNO managed clusters (ACM 2.10 blog, 2024); no single fixed ceiling—depends on hub resources, policies, latency ([ZTP hub prep](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/edge_computing/ztp-preparing-the-hub-cluster)) | Use **Multicluster Global Hub** when one hub is insufficient |
| **NKP** | Community/marketing: manage “as many as you’d like”; editions don’t change cluster count entitlement | **No public numerical fleet maximum**—PoC with Nutanix |
| **Rancher** | Sizing: Small 150 / Medium 300 / Large **500** clusters (1.5k / 3k / **5k** nodes) with HA CPU/RAM guidance; Larger = custom ([requirements latest / v2.14](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html)) | Docs advise **multiple Rancher installs** when global latency hurts. Standalone **Fleet** lab: 50 bundles × **500** OK / **2k** stressed / **4k** failed ([SUSE experiment](https://www.suse.com/c/rancher_blog/scaling-kubernetes-gitops-with-fleet-experiment-results-and-lessons-learnt/)) — limit is **BundleDeployments**, not Manager UI capacity. |
| **TMC Self-Managed** | Stack size Small **200** / Medium **500** workload clusters ([TMC-SM prep docs](https://techdocs.broadcom.com/us/en/vmware-tanzu/standalone-components/tanzu-mission-control-self-managed/1-4/tmc-self-managed-documentation/install-and-run-tmc-self-managed/preparing-your-cluster-to-host-self-managed/preparing-your-cluster-to-host-self-manage-5.html)) | Tied to VCF/private-cloud strategy; TMC SaaS EoL path to self-managed |

---

## Scenario: ~100 clusters (per geo or global)

### Can one pane work?
**Yes** for all primary platforms.

### Recommended architectures

| Platform | Pattern |
| --- | --- |
| GKE | One fleet host project per env (dev/stage/prod) or per major BU |
| EKS | One or few accounts per env; optional hub cluster with **EKS Capability for Argo CD** |
| AKS | One Fleet Manager per env/region as needed |
| OCP | Single ACM hub |
| NKP | One management cluster (Ultimate if multi-cloud attach) |
| Rancher | One HA Rancher (Small/Medium sizing) |

### What breaks?
Usually nothing fundamental. Watch: policy count × cluster count, GitOps app fan-out, and UI list latency—not membership quotas.

---

## Scenario: ~1,000 clusters

### Can one pane work?

| Platform | Verdict |
| --- | --- |
| GKE | **Not with default quota** (250). Request increase **or** split into multiple fleets/projects (Google’s own guidance: minimize fleets but respect limits). |
| EKS | **Yes operationally**, but via **multi-account/region** + GitOps hub—not one Fleet API. Raise cluster quotas early. Connector alone is not a 1k fleet console (default registered quota is low). |
| AKS Fleet | **Yes** against published **1,000**/Fleet Manager limit—size to the limit carefully; split before you hit it. |
| OCP ACM | **Likely yes** on a properly sized hub if clusters are small/uniform; validate policy/search load. Global Hub optional. |
| NKP | **Vendor-claim yes**; **verify** with PoC (unpublished max). |
| Rancher | **Borderline for one install**—published Large = 500. Plan **tuned Large+** with SUSE or **two installs** (e.g. by region/env). |

### What breaks first?

1. **Hard quotas** (GKE memberships, AKS Fleet membership, EKS regional cluster quotas).
2. **Hub API / etcd pressure** (Rancher, ACM, NKP management clusters).
3. **Policy & GitOps fan-out** (thousands of Application/Policy objects).
4. **Network latency** from a single central UI to worldwide agents.
5. **Feature constraints** that force co-location (GKE MCI/MCS same VPC/project).

### Recommended architecture (1k)

```
                    ┌─────────────────────┐
                    │  Org policy + Git   │
                    │  (single source)    │
                    └─────────┬───────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   Fleet/Hub A           Fleet/Hub B           Fleet/Hub C
   (≤ vendor limit)      (≤ vendor limit)      (≤ vendor limit)
   geo or env slice      geo or env slice      geo or env slice
```

Prefer **partition by environment + geography**, not by random project sprawl.

---

## Scenario: ~10,000 clusters

### Can one pane work?
**No vendor publicly documents a single management instance at 10k clusters with full policy/GitOps/UI.** Treat “single pane” as **hierarchical**: global visibility layer + regional control planes.

### Platform-specific notes

| Platform | 10k approach |
| --- | --- |
| **GKE** | Dozens of fleet host projects (250 default each ⇒ ≥40 fleets at default; fewer if quotas raised). Aggregate with org-level tooling, Config Sync roots, and BI—not one Fleet UI. |
| **EKS** | Multi-account Organizations + StackSets/Control Tower patterns; multiple Argo CD Capability hubs; Automation for cluster create (ACK/kro). Connector not the scale path. |
| **AKS** | Multiple Fleet Managers (1k each ⇒ ≥10 Fleets) + Arc for non-Azure; subscription/region quota planning (5k clusters/subscription global cap). |
| **OCP** | **Multicluster Global Hub** over many regional ACM hubs; SNO/ZTP for edge density; hub rebalancing/migration features (2026 Red Hat materials). Closest to a documented 10k-class *pattern*. |
| **NKP** | Multiple management planes by geo; **must PoC**—no public 10k proof. |
| **Rancher** | Multiple regional Rancher HA installs (latency + etcd); optional higher-level CMDB/portal; Fleet per Rancher. Historical aspirational targets ≠ current published sizing. |

### What breaks at 10k?

| Failure mode | Symptom | Mitigation |
| --- | --- | --- |
| Hub overload | API latency, agent flaps, slow UI | More hubs; reduce reconcile rate; ACE/direct kube API where available |
| etcd / search DB | Timeouts, memory pressure | Dedicated fast disks; tune retention; scale search components (ACM) |
| Policy explosion | Gatekeeper/ACM policy thrash | Hierarchical policy; fewer unique policies; progressive rollout |
| GitOps fan-out | Argo/Fleet queue backup | App-of-apps sharding; hub-per-region; rate limits |
| Network | Agents unreachable, multi-minute lag | Regional hubs; don’t hairpin worldwide management |
| Identity/secrets | Token blast radius | Per-hub IdP apps; short-lived creds; break-glass design |
| Human process | Change windows impossible | Progressive delivery; automated compliance evidence |

---

## Per-geo vs global fleet topology

For a company with offices in every major city and **microservices that must run in each geo**:

| Pattern | When to use |
| --- | --- |
| **Regional hubs, global Git** | Default. Each geo (or continent) has a management plane; Git is the global contract. |
| **Global hub + regional hubs** | When you need aggregated compliance dashboards (ACM Global Hub style). |
| **Per-cloud fleets + thin overlay** | When each hyperscaler must stay native (GKE/EKS/AKS) and overlay is Rancher/ACM/NKP for UX only. |
| **Cell architecture** | When failure domains must be tiny (fintech/telco): cells of N clusters with hard blast-radius caps. |

---

## Bottleneck cheat sheet

| Layer | Bottleneck | Platforms most exposed |
| --- | --- | --- |
| Cloud quota | Membership / clusters / VPC | GKE, EKS, AKS |
| Management K8s | etcd, API server, controllers | Rancher, ACM, NKP, TMC-SM |
| Agents | CPU/mem on small edge nodes | All (worse on SNO/K3s) |
| GitOps | Application/Revision churn | Argo, Fleet, Config Sync |
| Policy | Admission latency | Gatekeeper/Policy Controller/ACM |
| Humans | Upgrade + CVE capacity | All at 10k |

---

## Decision rules

1. If **published limit &lt; target**, architecture must be multi-plane **before** bake-off.
2. If **limit not published** (NKP fleet max), treat as **risk** → contractual PoC with scale test plan.
3. Prefer **many boring hubs** over one heroic hub.
4. Separate **lifecycle plane** (create/upgrade clusters) from **config plane** (apps/policy) if either saturates.
5. Measure **policy × cluster** and **Application × cluster** products—these dominate before raw cluster count.

See also: [10-fleet-management-architecture.md](10-fleet-management-architecture.md) · [13-fleet-management-crds.md](13-fleet-management-crds.md) · [07-decision-scenarios.md](07-decision-scenarios.md) · [08-hybrid-onprem-reality.md](08-hybrid-onprem-reality.md) · [sources.md](sources.md)
