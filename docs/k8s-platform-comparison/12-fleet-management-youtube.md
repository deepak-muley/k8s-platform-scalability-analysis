# Fleet / Multi-Cluster Management — YouTube Reference

**TLDR:** Companion watchlist to [10-fleet-management-architecture.md](10-fleet-management-architecture.md), [02-scale-and-fleet.md](02-scale-and-fleet.md), and [13-fleet-management-crds.md](13-fleet-management-crds.md) (CRD/CR map). **Curation rule:** prefer longer **foundational / how-it-works** material (management-plane topology, membership/agents, policy & GitOps fan-out, app delivery, published or lab scale limits) over Next/Ignite **framing shorts** and marketing teaser clips. Product renames: **Anthos → GKE Enterprise / Fleet / Config Sync**, **D2iQ Kommander / DKP → NKP Ultimate fleet plane**. Video scale anecdotes are **not SLAs**—confirm quotas in [sources.md](sources.md).

**Research snapshot:** August 2026. URLs verified via YouTube oEmbed / watch pages (real `youtube.com` IDs). Counts: **GKE 10 (+3 overflow) · EKS 10 (+1 overflow) · AKS 10 (+3 overflow) · ACM 10 (+3 overflow) · NKP 10 · Rancher 10 (+1 overflow) · bonus 8**. Each vendor has a blunt **Depth** label: `basic intro` · `architecture deep-dive` · `scale`. Primary tables cap at **10**; overflow subsections keep additional verified deep dives without deleting existing entries.

### If you only watch one per vendor (“Start here” = foundations)

| Vendor | Start here (basics) | Why |
| --- | --- | --- |
| **GKE Fleet / Enterprise** | [Anthos deep dive: Part one](https://www.youtube.com/watch?v=be_bXETvbuE) (~27m, 2020) | Official foundations for Config Sync + Policy Controller + multi-cluster config plane. **Brand rename:** Anthos → GKE Enterprise / Fleet features. |
| **EKS** | [re:Invent 2025 — EKS Capabilities (CNS378)](https://www.youtube.com/watch?v=Wl12hmjFh5E) (~58m) | Full session on managed Argo CD / ACK / kro as the AWS multi-cluster control plane. |
| **AKS / Arc** | [Episode 481 — AKS Fleet Manager](https://www.youtube.com/watch?v=mpUfpRtqnEE) (~26m, 2023) | Product walkthrough: hub options, members, `az fleet`, open-source KubeFleet lineage—not an upgrade demo alone. |
| **OpenShift + ACM** | [Tech Field Day — Red Hat Advanced Cluster Management](https://www.youtube.com/watch?v=UicMddtyzfA) (~36m, 2021) | Hub/spoke product architecture: lifecycle, policy, apps (still the clearest public ACM overview talk). |
| **NKP** | [Running Kubernetes in Production with NKP](https://www.youtube.com/watch?v=ZIcqkMfOMpA) (~57m, 2024) | Longest official-adjacent NKP production / platform session; pair with Nutanix fleet-ops clip below. Coverage remains thin. |
| **Rancher / Fleet** | [Kubernetes at Scale using Rancher Fleet](https://www.youtube.com/watch?v=ekpYuynQQ1I) (~25m, 2021) | Architecture basics: Fleet vs Flux/Argo, controller + agent model, Continuous Delivery UI / GitRepo targeting. |

---

## 1. GKE Fleet / GKE Enterprise

**Coverage:** Stronger on **Config Sync / ACM (legacy name) / multi-cluster attach** long-form than on current “Fleet quotas” talks. Prefer Anthos-era deep dives where architecture still maps; label the rename. **Removed:** Next 2023 “Fleet tenancy” (~53s) framing clip—does not teach architecture.

| # | Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Anthos deep dive: Part one | Google Cloud Tech | 2020 | 27:19 | https://www.youtube.com/watch?v=be_bXETvbuE | **Start here · basic intro / architecture.** Config Sync, Policy Controller, Config Connector. **Rename:** Anthos Config Management → Config Sync / Policy Controller under GKE Enterprise / Fleet. |
| 2 | Anthos deep dive: Part two | Google Cloud Tech | 2020 | 36:06 | https://www.youtube.com/watch?v=jIkymJYsCR4 | **Architecture deep-dive.** Service mesh / platform components that sit on the same fleet-style multi-cluster story. **Outdated brand.** |
| 3 | Deep Dive Into Anthos Multi Cloud Capabilities | Janakiram MSV | 2020 | 79:34 | https://www.youtube.com/watch?v=odF482gmb7g | **Architecture deep-dive.** Register/attach hybrid + EKS, Config Management sync demos (Connect / Hub-era model). **Outdated brand / older attach UX.** |
| 4 | Modern CI/CD with Anthos | Google Cloud Tech | 2020 | 30:28 | https://www.youtube.com/watch?v=3mSm_HvvgOs | **Architecture · app delivery.** Multi-cluster ACM repo + pipelines across staging/prod. **Outdated brand.** |
| 5 | How Goldman Sachs manages GCP with Anthos Config Management | Google Cloud | 2021 | 19:17 | https://www.youtube.com/watch?v=5ENId064XLo | **Architecture · enterprise patterns.** Config Sync + Config Controller at org scale. |
| 6 | Beyond the Walled Garden… Multi-Vendor Ecosystem w/ GCP | Improving | 2026 | 44:34 | https://www.youtube.com/watch?v=lQhoYvWuDtY | **Architecture · current framing.** Attached EKS/AKS, Connect agent outbound model, Config Sync / Policy Controller across fleets. |
| 7 | Multicluster Ingress Powered by Kubernetes Cluster Registry | CNCF | 2018 | 33:38 | https://www.youtube.com/watch?v=nCON0U2dZ_w | **Architecture deep-dive (KubeCon).** Foundational MCI / cluster-registry design; pair with current Fleet MCI docs. |
| 8 | Workload Identity, Config Connector and Managed Application Delivery in GKE \| Webinar #2 | GDG Cloud Singapore | 2020 | 1:35:05 | https://www.youtube.com/watch?v=xlWX7iNKag8 | **Architecture deep-dive · long webinar.** Config Connector + managed delivery patterns that still map to fleet-style GitOps / Config Sync stacks. |
| 9 | SIG Multi-Cluster Deep Dive | CNCF | 2018 | 41:54 | https://www.youtube.com/watch?v=q27rbaX5Jis | **Architecture deep-dive (KubeCon).** Google SIG Multi-Cluster primitives (registry / multi-cluster APIs) underpinning later Fleet features. |
| 10 | Configuration Management in Multi-Cluster Environments | CloudOps | 2020 | 28:42 | https://www.youtube.com/watch?v=xhC5LZd5Nc4 | **Architecture deep-dive.** Google speakers on multi-cluster config-management patterns (ACM / Config Sync lineage). |

### Additional deep dives (overflow)

| Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- |
| Kubernetes Config Sync: The Game-Changer for Multi-Cluster Configuration Management | George Alonge | 2023 | 28:39 | https://www.youtube.com/watch?v=1NWzWML8hr4 | **Architecture deep-dive.** Hands-on Config Sync multi-cluster framing (community). |
| GitOps Days 2021: Using Source Code Management Patterns to Configure & Secure Kubernetes Clusters | Weaveworks | 2021 | 19:14 | https://www.youtube.com/watch?v=u2rmx-2MwNA | **Architecture · ACM workshop.** Galloro ACM landing-zone / Policy Controller patterns (maps to Config Sync). |
| Google Cloud Platform Anthos for Amazon EKS Clusters Management | Cloud Quick Labs | 2023 | 35:51 | https://www.youtube.com/watch?v=I_fVduq2icA | **Architecture · attach.** Anthos/GKE Enterprise-style management of attached EKS (older brand). |

**Scale notes in videos:** Rarely state current **250 global / 50 regional** membership defaults—use [fleet quotas](https://cloud.google.com/kubernetes-engine/fleet-management/docs/quotas).

---

## 2. EKS (Capabilities, multi-cluster, Anywhere / hybrid)

**Coverage:** Best long-form story is **EKS Capabilities** (managed Argo) plus **EKS Anywhere** management/workload (CAPI) deep dives. No classic “EKS Fleet Manager.” Connector remains **visibility**, not full LCM. Newer re:Invent sessions cover **Hybrid Nodes**, edge/hybrid topologies, and **100s-of-clusters** platform GitOps.

| # | Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Simplify your Kubernetes journey with Amazon EKS Capabilities (CNS378) | AWS Events | 2025 | 58:23 | https://www.youtube.com/watch?v=Wl12hmjFh5E | **Start here · basic intro / architecture.** Managed Argo CD / ACK / kro in the AWS control plane; multi-cluster GitOps intent. |
| 2 | Amazon EKS Anywhere Deep Dive — AWS Online Tech Talk | AWS Developers | 2021 | 42:20 | https://www.youtube.com/watch?v=DPMx7qk9gZg | **Architecture deep-dive.** Standalone vs management/workload topologies, CAPI LCM, Connector context. |
| 3 | Manage More Clusters with Less Hassle — Argo CD ApplicationSets | CNCF | 2021 | 34:58 | https://www.youtube.com/watch?v=GcvHKc2IHi8 | **Architecture · app delivery.** Generators for many clusters/apps (pattern used with Capabilities). |
| 4 | AWS Summit ATL 2022 — Amazon EKS Anywhere (CON202) | AWS Events | 2022 | 39:59 | https://www.youtube.com/watch?v=DyZ31-1VL6o | **Architecture.** On-prem fleet LCM with EKS Distro consistency. |
| 5 | Amazon EKS Anywhere: Manage your Kubernetes clusters on premises | AWS Events | 2021 | 24:22 | https://www.youtube.com/watch?v=IK5hyKHnpDs | **Basic intro.** Anywhere announcement / hybrid fleet context (shorter than #2). |
| 6 | Networking and observability strategies for Kubernetes (CNS417) | AWS Events | 2025 | 57:55 | https://www.youtube.com/watch?v=9HTSa_JsoAQ | **Architecture (platform stack).** Places Capabilities in the broader EKS ops story. |
| 7 | Building production-grade resilient architectures with Amazon EKS (KUB404) | AWS Events | 2024 | 54:12 | https://www.youtube.com/watch?v=g9USwIPr7Xs | **Architecture deep-dive · scale.** Managing tens/hundreds of EKS clusters: GitOps, Argo CD, ACK, governance / platform patterns. |
| 8 | Amazon EKS for edge and hybrid use cases (KUB310) | AWS Events | 2024 | 57:14 | https://www.youtube.com/watch?v=QMzor8haEOM | **Architecture deep-dive.** Outposts vs Anywhere vs Hybrid Nodes as the hybrid fleet menu. |
| 9 | Bring the power of Amazon EKS to your on-premises applications (KUB205-NEW) | AWS Events | 2024 | 55:01 | https://www.youtube.com/watch?v=ZxC7SkemxvU | **Architecture deep-dive.** Hybrid Nodes internals: cloud control plane + on-prem capacity, SSM / IAM Roles Anywhere. |
| 10 | Under the hood: Architecting Amazon EKS for scale and performance (CNS429) | AWS Events | 2025 | 59:49 | https://www.youtube.com/watch?v=eFrSL5efkk0 | **Scale deep-dive.** Control-plane / data-plane scale & performance architecture (pairs with multi-cluster ops). |

### Additional deep dives (overflow)

| Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- |
| How to build scalable platforms with Amazon EKS (KUB301) | AWS Events | 2024 | 52:47 | https://www.youtube.com/watch?v=WkPrmHKZsq4 | **Architecture deep-dive.** Platform-engineering patterns for multi-cluster EKS. |

**Scale notes in videos:** Prefer [EKS quotas](https://docs.aws.amazon.com/general/latest/gr/eks.html) (clusters/region, Connector registered limits) over talk slides.

---

## 3. AKS Fleet Manager / Azure Arc multi-cluster

**Coverage:** Prefer **product walkthroughs and long webinars** over Arc teaser shorts. Hub/member agents, update runs/stages/groups, resource propagation, Arc attach/policy. Longest Arc GitOps education is the **Microsoft Reactor workshop** (~2h+).

| # | Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Episode 481 — AKS Fleet Manager | The Azure Podcast | 2023 | 26:14 | https://www.youtube.com/watch?v=mpUfpRtqnEE | **Start here · basic intro.** Hub with/without hub cluster, members, `az fleet`, KubeFleet OSS lineage. |
| 2 | Azure Kubernetes Fleet Manager — Upgrading your fleet at scale | Azure Kubernetes Service (AKS) | 2024 | 23:07 | https://www.youtube.com/watch?v=owDjoZzs6Fw | **Architecture deep-dive.** Update runs, stages/groups, propagation, multi-cluster services. |
| 3 | Emerging Technology webinar on Azure Kubernetes Fleet Manager | Synergetics | 2024 | 83:24 | https://www.youtube.com/watch?v=MZleVDcC8hQ | **Architecture · long tutorial.** Extended Fleet Manager education session. |
| 4 | How we solved AKS cluster sprawl — Kube & Tell (June 2026) | Azure Kubernetes Service (AKS) | 2026 | 57:29 | https://www.youtube.com/watch?v=3yhudHJp3Vo | **Architecture · ops at scale.** Real sprawl / tenancy trade-offs (not marketing). |
| 5 | Azure Kubernetes Fleet Manager — Multi-cluster Update Strategies | Steven Rodriguez | 2023 | 10:57 | https://www.youtube.com/watch?v=ANc5MWn_uqs | **Basic intro · upgrades.** Focused update-strategy walkthrough. |
| 6 | Govern Azure Arc-enabled K8S Clusters with Azure Policy \| KubeCon NA 2021 | Microsoft Azure | 2021 | 8:38 | https://www.youtube.com/watch?v=l1ve70xD06Y | **Architecture · policy/GitOps.** Governance across Arc-attached multi-cloud clusters (short but KubeCon). |
| 7 | Kubernetes & Azure Arc \| Run AKS clusters on Windows PCs! | Microsoft Mechanics | 2022 | 8:32 | https://www.youtube.com/watch?v=9AjAh2jw3s4 | **Basic intro · hybrid attach.** Arc-enabled AKS / edge companion (skip the ~23s Arc teaser cut). |
| 8 | Implement CI/CD with GitOps using Azure Arc-enabled Kubernetes clusters | Microsoft Reactor | 2022 | 2:18:25 | https://www.youtube.com/watch?v=0KJEeviaoPE | **Architecture deep-dive · long workshop.** End-to-end Arc attach + Flux GitOps CI/CD across environments. |
| 9 | GitOps Days 2022: GitOps in Microsoft Azure with Flux | Weaveworks | 2022 | 25:36 | https://www.youtube.com/watch?v=60jhYD2wLkY | **Architecture deep-dive.** Azure / Arc Flux v2 model from Microsoft speakers. |
| 10 | Don't Start With 500 Clusters: Patterns in Scaling Multi-Cluster Kubernetes | CNCF | 2026 | 31:34 | https://www.youtube.com/watch?v=-0gJNQogilQ | **Scale deep-dive.** Multi-cluster scaling patterns (KubeFleet / fleet-manager era speakers). |

### Additional deep dives (overflow)

| Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- |
| GitOps with Azure Arc Kubernetes | Weaveworks | 2021 | 28:01 | https://www.youtube.com/watch?v=GJ-Tq5w5sgE | **Architecture deep-dive.** Early Arc + Flux multi-cluster GitOps walkthrough. |
| Azure Arc enabled Kubernetes with GitOps \| Azure Friday | Microsoft Azure | 2020 | 19:00 | https://www.youtube.com/watch?v=4fT47TKprFQ | **Architecture.** Official Arc GitOps (Flux) Friday session. |
| Azure Fleet Manager: Orchestrating Multi-Cluster Upgrades (Part 1: Manual Runs) | KloudWithKasun | 2026 | 33:18 | https://www.youtube.com/watch?v=oqMKiw1_-Nw | **Architecture deep-dive.** Hands-on update-run / stage orchestration walkthrough. |

**Scale notes in videos:** Cross-check FAQ **~1,000 clusters per Fleet Manager** ([AKS Fleet FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq)); talks emphasize upgrade orchestration more than hard caps.

---

## 4. OpenShift + ACM (Advanced Cluster Management)

**Coverage:** Best **basics** = Tech Field Day architecture overview. Best **scale** = Ask an OpenShift Admin Ep 119 (lab **~3,500 SNO**) and Ep 142 (Global Hub / hub-of-hubs). Upstream OCM for hub-spoke primitives. Long office-hour episodes fill policy / GitOps / demo depth.

| # | Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Red Hat Advanced Cluster Management | Tech Field Day | 2021 | 35:45 | https://www.youtube.com/watch?v=UicMddtyzfA | **Start here · basic intro / architecture.** Lifecycle, policy, application planes on the hub. |
| 2 | Ask an OpenShift Admin \| Ep 119 \| RHACM | Red Hat | 2023 | 82:35 | https://www.youtube.com/watch?v=o5w-xq3Q0ng | **Scale / capacity.** Capacity planning & performance; lab narrative for **~3,500** SNO with DU profile (pair with ACM scale blog). |
| 3 | Ask an OpenShift Admin \| Ep 142 \| RHACM MultiCluster Global Hub | OpenShift | 2024 | 71:18 | https://www.youtube.com/watch?v=h_JgZbUi1Zg | **Architecture · scale topology.** Hub-of-hubs when a single ACM hub is not enough. |
| 4 | ACM — Cluster Lifecycle w/ Submariner & Storage / DR | OpenShift | 2021 | 65:36 | https://www.youtube.com/watch?v=IuC_IU0FHhA | **Architecture deep-dive.** Cluster LCM + multi-cluster networking/DR. |
| 5 | Managing Many Clusters using Open Cluster Management | AppsCode Inc. | 2023 | 50:06 | https://www.youtube.com/watch?v=5S5n0-xl2yE | **Architecture deep-dive.** Upstream **OCM** inventory/placement (ACM foundation). |
| 6 | Ask an OpenShift Admin \| Ep 132 \| Multicluster Observability | OpenShift | 2024 | 63:26 | https://www.youtube.com/watch?v=wUT1F0Vvlkk | **Architecture.** Hub/spoke metrics (Thanos, collectors, sizing). |
| 7 | The Enterprise Way to GitOps with Red Hat OpenShift GitOps | DevConf | 2025 | 11:53 | https://www.youtube.com/watch?v=NpE8ZD8gEZA | **Basic intro · app plane.** OpenShift GitOps (Argo) alongside ACM. |
| 8 | Managing the Open Hybrid Cloud with Red Hat Advanced Cluster Management | Tech Field Day | 2020 | 27:27 | https://www.youtube.com/watch?v=K-H-XZH5kKI | **Architecture deep-dive (Cloud Field Day 9).** Michael Elder hub/spoke demo across clouds/regions + GitOps / Ansible. |
| 9 | Ask an OpenShift Admin (Ep 36): Red Hat Advanced Cluster Manager | OpenShift | 2021 | 1:12:46 | https://www.youtube.com/watch?v=HlMhybgupyA | **Architecture deep-dive · long office hour.** Deploy/import clusters and apply policies across the fleet. |
| 10 | Proactive Fleet Management with Red Hat Advanced Cluster Management (RHACM) | OpenShift | 2021 | 54:10 | https://www.youtube.com/watch?v=ujAFJ8BwQjw | **Architecture deep-dive.** Fleet-ops narrative: lifecycle, policy, and proactive multi-cluster management. |

### Additional deep dives (overflow)

| Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- |
| Red Hat Advanced Cluster Management Presents: A little bit of everything | OpenShift | 2021 | 1:06:33 | https://www.youtube.com/watch?v=0gJMGNEQfSA | **Architecture deep-dive.** Broad ACM feature tour (LCM, policy, apps, obs). |
| Ask an OpenShift Admin (E88) \| GitOps for Admins | Red Hat | 2022 | 1:23:50 | https://www.youtube.com/watch?v=whZiJBKE9Sk | **Architecture deep-dive.** Admin GitOps patterns that pair with ACM / OpenShift GitOps. |
| Red Hat Kubernetes Multicloud Management | Tech Field Day | 2020 | 43:42 | https://www.youtube.com/watch?v=Xo9FI8RdnBo | **Architecture deep-dive.** Early ACM announcement-era multicloud management demo (Michael Elder). |

**Scale notes:** Prefer [ACM 2.10 scale testing](https://developers.redhat.com/blog/2024/06/21/scale-testing-acm-210) (**3,500+** SNO) and Global Hub docs; Ep 119 is the rare video that actually walks the lab numbers.

---

## 5. NKP / Nutanix Kubernetes Platform (Kommander / fleet)

**Coverage: thin.** Prefer NKP production / fleet-ops sessions and **D2iQ-era** GitOps/CAPI talks that still map to **NKP Ultimate** (management / managed / attached clusters). Avoid one-minute marketing clips. True official **fleet-architecture** long-form remains scarce vs peers.

| # | Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Running Kubernetes in Production with NKP \| Global NUG Webinar | Nutanix University | 2024 | 57:00 | https://www.youtube.com/watch?v=ZIcqkMfOMpA | **Start here · basic intro / architecture.** Longest public NKP production platform session. |
| 2 | How to Manage Kubernetes at Scale: Multi-Cloud, DR & Fleet Ops | Nutanix | 2025 | 12:10 | https://www.youtube.com/watch?v=It4zoQQwBgw | **Basic intro · fleet ops.** Official multi-cloud / DR / fleet narrative (shorter; pair with #1). |
| 3 | How D2iQ leverages Flux for Declarative Cluster & App Lifecycle | Weaveworks | 2021 | 28:14 | https://www.youtube.com/watch?v=ShRjg9uWSaw | **Architecture deep-dive.** **Rename:** D2iQ / Kommander GitOps (Flux) → NKP fleet app delivery lineage. |
| 4 | Nutanix Weekly — Complete and Open Kubernetes Platform | XenTegra | 2026 | 39:37 | https://www.youtube.com/watch?v=2UQaM2oIO2Q | **Basic intro.** D2iQ lineage + CAPI unified fleet LCM positioning. |
| 5 | Consistent Hybrid Multicloud Kubernetes experience… | Nutanix University | 2025 | 8:17 | https://www.youtube.com/watch?v=VKZtB0WUE2A | **Basic intro.** Platform-eng / developer hybrid multicloud story. |
| 6 | Nutanix VP Tobi Knaup on Unified Kubernetes Management… | VMblog | 2025 | 16:33 | https://www.youtube.com/watch?v=ux15xLaEdD4 | **Basic intro.** KubeCon interview on unified management / AI (high-level). |
| 7 | Flow CNI Explained: Unified Networking for Pods & VMs | Nutanix University | 2026 | 8:09 | https://www.youtube.com/watch?v=20OAEDw8es0 | **Architecture (adjacent).** NKP networking integration—not full fleet plane. |
| 8 | Managing Thousands of Clusters and Their Workloads with Flux | CNCF | 2022 | 35:54 | https://www.youtube.com/watch?v=Xei2ZcEg5B0 | **Scale / architecture deep-dive (D2iQ).** Flux at thousands of clusters—maps to NKP Ultimate GitOps lineage. |
| 9 | TechTalkThursday #26 — Deep-Dive Into Nutanix Kubernetes Platform | Nine Internet Solutions AG | 2025 | 23:30 | https://www.youtube.com/watch?v=kxCmeQ-t1SY | **Architecture deep-dive.** Partner technical deep-dive into NKP platform / ops model. |
| 10 | Cluster API and GitOps: the key to Kubernetes lifecycle management | CNCF | 2023 | 1:03:08 | https://www.youtube.com/watch?v=Pe3Z4dgtNuo | **Architecture deep-dive (adjacent lineage).** CAPI + GitOps LCM webinar—same primitives NKP Ultimate uses for fleet LCM. |

**Scale notes:** No solid public YouTube source for numerical NKP max clusters; community/marketing “as many as you like” is **unverified**—see [sources.md](sources.md) and the User Guide / [10-fleet-management-architecture.md](10-fleet-management-architecture.md) for management-plane minima.

---

## 6. Rancher (SUSE Rancher Manager + Fleet)

**Coverage:** Strong on **Fleet architecture tutorials** and one maintainer **scale lessons** talk. Prefer those over Day-2 partner webinars. Official **Kubernetes Master Class** sessions are the longest public Fleet architecture deep dives.

| # | Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Kubernetes at Scale using Rancher Fleet | Kubesimplify | 2021 | 25:28 | https://www.youtube.com/watch?v=ekpYuynQQ1I | **Start here · basic intro / architecture.** Fleet vs Flux/Argo, controller/agent, Continuous Delivery / GitRepo, standalone vs Rancher-bundled. |
| 2 | Rancher Fleet: GitOps Across A Large Number Of Kubernetes Clusters | DevOps & AI Toolkit | 2022 | 39:47 | https://www.youtube.com/watch?v=rIH_2CUXmwM | **Architecture deep-dive.** Hands-on multi-cluster sync, drift expectations, cluster groups. |
| 3 | Lessons learnt from implementing GitOps and Continuous Delivery at scale | ContainerDays | 2024 | 32:18 | https://www.youtube.com/watch?v=1nhYdSy-VTE | **Scale.** Fleet engineer talk; QA ~**1,000** clusters / known ~**3,000** installs (not a support SLA). |
| 4 | Rancher 2.7 deep dive | Kubesimplify | 2022 | 32:17 | https://www.youtube.com/watch?v=UL4H_tP8LVU | **Basic intro · Manager + Fleet.** UX, Continuous Delivery, multi-cluster RBAC in one sitting. |
| 5 | Kubernetes Distros with flavour of fleet | Kubesimplify | 2020 | 142:30 | https://www.youtube.com/watch?v=HB37dgEO-mA | **Architecture · origin story.** Early Fleet + K3s edge multi-cluster motivation (Darren Shepherd era); long-form. |
| 6 | SUSE Rancher on Bare Metal Cloud: Day 2 Kubernetes Operations | PhoenixNAP | 2025 | 21:24 | https://www.youtube.com/watch?v=EhcgxDzLJx4 | **Basic intro · ops.** Manager + Fleet Continuous Delivery in a bare-metal context. |
| 7 | Kubernetes Master Class: Continuous Delivery With Rancher Fleet | Rancher | 2021 | 1:28:52 | https://www.youtube.com/watch?v=lNeX_PxnzLM | **Architecture deep-dive · long master class.** Fleet architecture, labels/cluster groups, downstream + management-cluster CD, Flagger. |
| 8 | Kubernetes Master Class GitOps and Fleet Multi Cluster CD with EKS, GKE and AKS | Rancher | 2021 | 1:05:56 | https://www.youtube.com/watch?v=PDOOoVp_icQ | **Architecture deep-dive.** Fleet targeting multi-cloud downstream fleets (EKS/GKE/AKS) at scale. |
| 9 | Pets No Longer: How Kubernetes Clusters Become Cattle with Rancher Fleet | The Linux Foundation | 2020 | 48:32 | https://www.youtube.com/watch?v=joj6GH6VFlU | **Architecture deep-dive.** Early Fleet “clusters as cattle” webinar—controller/agent model motivation. |
| 10 | GitOps Based Infrastructure as Code with Rancher Fleet and Crossplane | CNCF | 2022 | 27:11 | https://www.youtube.com/watch?v=kD5onzZBXj4 | **Architecture deep-dive (KubeCon).** Fleet + Crossplane for multi-cluster infra/app GitOps. |

### Additional deep dives (overflow)

| Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- |
| Using Fleet to Manage Clusters at Scale | Renjith | 2020 | 32:23 | https://www.youtube.com/watch?v=SZe8mNqfxt0 | **Architecture.** Community walkthrough of Fleet at multi-cluster scale. |

**Scale notes:** Cross-check Manager install sizing (**150 / 300 / 500** clusters) and Fleet bundle×cluster etcd pressure ([SUSE Fleet scaling blog](https://www.suse.com/c/rancher_blog/scaling-kubernetes-gitops-with-fleet-experiment-results-and-lessons-learnt/)).

---

## Bonus (optional) — Tanzu / CNCF Cluster API

Clearly **optional**; not part of the primary vendor shortlist.

| # | Title | Channel | Year | Duration | URL | Depth / notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Managing 100s of Kubernetes Clusters using Cluster API (KubeFM) | KubeFM | 2025 | 33:13 | https://www.youtube.com/watch?v=HYkfpla94eM | **Architecture.** CAPI as multi-cloud LCM plane; contrasts with SaaS fleets. |
| 2 | Simplifying Securing… Image Registry Management using Tanzu Mission Control | VMware Tanzu | 2020 | 4:48 | https://www.youtube.com/watch?v=NJYEIsRNsgc | **Basic intro (short).** TMC workspaces / fleet-wide policy (historical SaaS). |
| 3 | No application left behind… Unified Infrastructure for Containers and VMs | VMware Cloud Foundation | 2026 | 43:14 | https://www.youtube.com/watch?v=9DAKR-Y8py8 | **Architecture.** VCF/VKS multi-cluster management direction (TMC SaaS sunset context). |
| 4 | Weave & Chick-fil-A: Managing Fleets of Kubernetes Clusters w/ GitOps | CNCF | 2018 | 34:05 | https://www.youtube.com/watch?v=ta9jJc-RVvE | **Architecture · classic.** Edge-fleet GitOps at restaurant scale. |
| 5 | Cluster API Intro and Deep Dive | CNCF | 2022 | 38:18 | https://www.youtube.com/watch?v=9H8flXm_lKk | **Architecture deep-dive (KubeCon).** CAPI components / providers as the shared LCM substrate across vendors. |
| 6 | How to Migrate 700 Kubernetes Clusters to Cluster API with Zero Downtime | CNCF | 2022 | 30:34 | https://www.youtube.com/watch?v=KzYV-fJ_wH0 | **Scale deep-dive.** Production migration of **700** clusters onto CAPI. |
| 7 | Part 2: VMware Tanzu Mission Control Deep Dive / Demo | According To Ali | 2022 | 47:44 | https://www.youtube.com/watch?v=JtDEGKCoVqA | **Architecture deep-dive.** Longer TMC walkthrough (historical SaaS fleet plane). |
| 8 | A Multi-Cluster, Multi-Cloud Infrastructure with GitOps at CERN | CNCF | 2021 | 28:39 | https://www.youtube.com/watch?v=h6xDWc6fXao | **Architecture deep-dive.** Large-scale multi-cloud GitOps fleet patterns (Flux/Argo/Crossplane). |

---

## How to use with this pack

1. Watch the **Start here (basics)** video in the TLDR table for shortlisted vendors—these are chosen for **foundations**, not teaser clips.
2. Add one **architecture deep-dive** and, where listed, one **scale** talk from the vendor table (then overflow if you want more).
3. Read the matching deep dive under [06-platform-deep-dives/](06-platform-deep-dives/) and [10-fleet-management-architecture.md](10-fleet-management-architecture.md).
4. Treat video scale anecdotes as **hypotheses**; confirm with [sources.md](sources.md) / [02-scale-and-fleet.md](02-scale-and-fleet.md).

**Thin coverage callout:** **NKP** still has the weakest official YouTube fleet-architecture set (new rows lean on D2iQ/CAPI/GitOps lineage); rely on the NKP User Guide and architecture doc more than video. **GKE** fleet *quotas* remain better in written sources than on YouTube—do not substitute short Next “fleet tenancy” clips for architecture learning.
