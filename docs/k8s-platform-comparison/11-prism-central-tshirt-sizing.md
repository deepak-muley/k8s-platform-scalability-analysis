# Prism Central (PC) T-Shirt Sizing

**Audience:** platform architects sizing Nutanix Cloud Infrastructure (NCI) management. NCI, t-shirt size, and the other short names are defined in the [glossary](glossary.md).  
**Scope:** how Prism Central **t-shirt sizes** (X-Small / Small / Large / X-Large) work in general—resource footprints, scale drivers, scale-out vs size-up, and why this is **not** NKP management-cluster sizing.  
**Snapshot:** August 2026. Size-class transition (about 5 Prism Elements → about 105) re-checked **28 Nov 2026**; see [Resize / scale-up paths](#resize--scale-up-paths). Exact entity maximums move with PC/AOS release—always re-check **Configuration Maximums** + the Prism Central Guide for your target version on the [Nutanix Support Portal](https://portal.nutanix.com/).

**Local docs note (Aug 9, 2026 re-check):** `/Users/deepak/Documents/Nutanix-Public-Docs` **exists** (`stat` succeeds; directory `nlink=9`, mtime Aug 9 2026) but **listing and reads fail** with macOS TCC (`Operation not permitted` / `PermissionError`) even with sandbox disabled, Finder AppleEvents, and `cp`/`ditto`. No files from that tree could be opened. Authoritative **PC t-shirt footprints / entity max tables** below therefore remain from **public Nutanix / partner / community** sources; portal Configuration Maximums / TN-2128 stay the place to refresh versioned numbers. A **readable** local sibling used for NKP↔PC gates: `~/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf` (NKP 2.17 User Guide).

---

## TLDR — when to pick which size

| Choose… | When… |
| --- | --- |
| **X-Small (XS)** | Tiny NCI footprint: **≤5 clusters, ≤50 hosts, ≤500 VMs, ≤5 concurrent users**; **NCI basics only** (no DR, Flow, NCM Self-Service / Intelligent Ops, Objects/Files, NKE, PC scale-out, etc.). Available from **PC 2024.1**. **Not** for NKP Marketplace deploy (NKP 2.17 UG). |
| **Small** | Modest multi-cluster NCI management without Flow Virtual Networking; base footprint **6 vCPU / 26 GiB / 500 GiB** per PC VM. Scale-out to **3× Small** for HA if needed. |
| **Large** | Higher entity / feature load than Small; base footprint **10 vCPU / 44 GiB / 2500 GiB** per PC VM. Still **not** the size for Flow Virtual Networking. |
| **X-Large (XL)** | Large environments **and/or** features that require XL (notably **Flow Virtual Networking / Advanced Networking**). Base footprint **14 vCPU / 60 GiB / 2500 GiB** per PC VM. Production Flow: prefer **3-node scale-out XL**. |
| **Don’t pick “Medium”** | Current public deploy wizards use **XS / Small / Large / X-Large**—not a Medium class. |

**Also size for features, not only VM count:** enabling NCM (Self-Service / Intelligent Ops), DR, Flow Security, Marketplace, Objects, etc. adds **resource profiles / memory** on top of the base t-shirt. Undersizing surfaces as NCC `pc_vm_resource_resize_check` / “Configured resource for the Prism Central VM is inadequate,” slow UI/API, or unsupported configs if entity limits are exceeded.

**Growing past the size you deployed:** Scale Out PC stays on the same t-shirt. A jump such as 5 Prism Elements to about 105 is a size-class change, and the published path is a Nutanix Support case. Detail and sources: [Resize / scale-up paths](#resize--scale-up-paths).

**NKP:** PC t-shirt size and **NKP management-cluster** CPU/memory requests are **separate planes**. Do not size one from the other.

---

## What Prism Central is (and why sizing matters)

| Plane | Role |
| --- | --- |
| **Prism Element (PE)** | Per-cluster management UI/API (runs with the cluster / CVMs). |
| **Prism Central (PC)** | Optional **multi-cluster** management appliance: inventory, RBAC/IAM, LCM, categories/projects, APIs, and the host for many NCI/NCM/NUS/NDK features. Deployed as **one VM** or a **3-VM scale-out** set. |
| **Nutanix Central** | Separate **cloud** console for multi-domain / global visibility across Prism environments—not a PC t-shirt size. |

PC is a long-lived control-plane VM (or three). Its **vCPU / memory / disk** and **enabled services** determine how many clusters, hosts, VMs, and concurrent operators it can support cleanly. Wrong size → operational pain long before you hit a hard “out of license” wall.

Official product framing: flexible sizes **from x-small to x-large**, plus **single VM** or **three-VM scale-out** for resilience ([Nutanix Prism product page](https://www.nutanix.com/en_gb/products/prism)).

---

## How t-shirt sizing works (in general)

PC sizing is a **discrete profile**, not free-form “give it more RAM.” At deploy time you pick a size; the profile sets baseline **vCPU, memory, and data disk**. Capacity and supportability then depend on several dimensions:

### Scale / inventory dimensions

Documented drivers (names vary slightly by guide / release):

| Dimension | Why it matters |
| --- | --- |
| **Managed clusters (PE registrations)** | Multi-cluster fan-in; sync, alerts, LCM, inventory. |
| **Hosts / nodes** | Host inventory and health. |
| **VMs** (often **powered-on** VMs in older scale-out notes) | Dominant inventory + metrics load. |
| **Storage / other entities** (vDisks, etc.) | Called out in newer release notes as clarified limits (pc.2024.3.x guidance). |
| **Concurrent UI / API users** | Explicit on **X-Small** (5); higher sizes—see portal Configuration Maximums. |
| **Network-controller scale** (VPCs, subnets, NICs) | Relevant when Flow Virtual Networking is enabled (XL). |

### Feature / service dimensions

Optional products **co-reside on PC** (or on MSP on PC) and raise the floor:

| Area | Examples | Sizing impact (publicly stated) |
| --- | --- | --- |
| **NCM** | Self-Service (Calm), Intelligent Operations, Marketplace, Quotas, Reporting | Not on **X-Small**. Intelligent Ops can **dynamically add memory** (2 GiB Small; 4 GiB Large/XL) in recent PC builds. Dedicated **resource profiles** called out for DR, Flow Security, Marketplace, Self-Service. |
| **NCI advanced** | Disaster Recovery, Flow Virtual Networking, Flow Network Security, Foundation Central | Flow VN requires **X-Large** (Small/Large unsupported). Extra resources if Flow Security + NCM features also enabled. |
| **NUS / data** | Objects, Files | Not on **X-Small**; may constrain backup/migrate paths when Objects/MSP enabled. |
| **Kubernetes on NCI era** | NKE / Karbon (legacy relative to NKP) | Not on **X-Small**; historically listed among services that drive PC resource checks. |
| **MSP** | Microservices Platform on PC | Prerequisite for Flow VN / several modern services; has enablement caveats (VIP, unregister rules, etc.). |

**Rule of thumb:** pick the **largest** of (a) size needed for **entity count**, (b) **minimum size required by a feature** (e.g. XL for Flow VN), (c) size after applying **service memory/CPU adders**.

There is **no public “Medium”** t-shirt in current deploy UIs. Older blog/community text sometimes says “Medium”; treat that as outdated naming.

---

## Published size tables

### Base VM footprint (per PC VM)

| Size | vCPU | Memory | Data disk | Notes / sources |
| --- | --- | --- | --- | --- |
| **X-Small** | **4** | **18 GiB** | **100 GiB** | [Nutanix Tech Center — X-Small PC](https://www.nutanix.com/tech-center/blog/introducing-x-small-prism-central-a-low-footprint-option-for-smaller-environments) (PC **2024.1+**) |
| **Small** | **6** | **26 GiB** | **500 GiB** | Deploy wizard / community confirm; [OVHcloud PC expansion](https://docs.ovhcloud.com/en/guides/hosted-private-cloud/nutanix-on-ovhcloud/prism-central-expansion) (mirrors Nutanix profiles) |
| **Large** | **10** | **44 GiB** | **2500 GiB** | Same OVH / industry mirrors of Nutanix profiles |
| **X-Large** | **14** | **60 GiB** | **2500 GiB** | [Nutanix.dev Flow VN guide](https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/) (14 vCPU / 60 GB / 2.5 TB SSD); OVH same numbers |

**Scale-out multiplier:** a **3-VM** PC uses **3×** the per-VM footprint of the chosen t-shirt (e.g. 3× Small = 3 VMs × 6 vCPU / 26 GiB / 500 GiB each), plus a **PC VIP**.

**Feature adders (partial public data):**

| Adder | Public detail | Gap |
| --- | --- | --- |
| Intelligent Operations memory | **+2 GiB** (Small), **+4 GiB** (Large / X-Large) in pc.2024.3.1.2 notes | Exact CPU/disk deltas not in that summary |
| DR / Flow Security / Marketplace / Self-Service | “New resource profiles” in pc.2024.3.1.2 | **Numeric tables** are portal/KB (e.g. planning guidance referenced as KB-16847)—not fully reproduced publicly |
| Historical Calm / microseg / “Prism Ultimate” adders | Third-party write-ups (e.g. older Small +4 GiB Calm, etc.) | **Version-stale**—do not treat as current without portal confirmation |

### Entity / capability limits

#### X-Small (fully published)

From the [X-Small Tech Center post](https://www.nutanix.com/tech-center/blog/introducing-x-small-prism-central-a-low-footprint-option-for-smaller-environments):

| Entity | Up to |
| --- | --- |
| Clusters | **5** |
| Hosts | **50** |
| VMs | **500** |
| Concurrent users | **5** |

**Supported (examples):** multi-cluster management (≤5), VM/host/infra mgmt & health, enterprise auth/RBAC, REST APIs, search, Pulse/Insights, LCM, PC backup/restore, categories/projects, IAMv2, Nutanix Central connectivity, Admin Center.

**Not supported on XS (must size-up):** PC **3-node scale-out**, Nutanix DR, NKE, Flow VN, Flow Network Security, Foundation / Foundation Central, NCM Self-Service / Intelligent Ops / Marketplace / Quotas / Security Dashboard / Reporting, Objects, Files.

**NKP on XS (official User Guide):** **NKP deployment via Nutanix Marketplace is not supported on X-Small Prism Central** (`~/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf` p. 54). Treat XS as NCI-basics-only—not an NKP-on-AHV marketplace path.

Exceeding XS limits ⇒ **unsupported** configuration and possibly unexpected PC behavior (XS Tech Center post).

#### Small / Large / X-Large entity maximums

| Topic | Status |
| --- | --- |
| Per-size cluster / host / VM / concurrent-user tables | **Authoritative tables live in portal Configuration Maximums + Prism Central Guide** for each PC version (guest/login). Not fully mirrored in public HTML. |
| Historical VM examples | Older community notes: single PC ~**12k** VMs vs scale-out ~**25k** powered-on VMs ([scale-out community article](https://next.nutanix.com/how-it-works-22/scaling-out-prism-central-37451)); third-party tables once listed Small **2500** / Large **12500** (scale-out higher). Treat as **illustrative / possibly obsolete**. |
| Flow VN controller maxima (on XL + MSP) | Example tested numbers from [Nutanix.dev](https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/): 500 VPCs, 5k subnets, 50k endpoints, etc.—**feature** limits, not a substitute for PC inventory maximums. |

**pc.2024.3.1.2** community release notes: updated guidance for **x-small → x-large** with clarified **vDisk, VM, and cluster** limits—confirm in that release’s portal PDF / Configuration Maximums, not only the community summary ([community post](https://next.nutanix.com/product-updates/prism-central-pc-2024-3-1-2-44513)).

---

## Resize / scale-up paths

Two different operations. **Scale Out PC** keeps the current t-shirt and turns one PC VM into three (plus a virtual IP): more capacity and n+1 at that same size. A **size-class change** (X-Small or Small → Large or X-Large) moves to a larger resource class and a higher entity ceiling. Scale-out leaves the class unchanged. There is still no public self-serve wizard that changes class (re-checked 28 Nov 2026).

| Path | What it does | Evidence |
| --- | --- | --- |
| **Scale-out PC (1 → 3 VMs)** | Same t-shirt, two more VMs, VIP. Capacity + **n+1**. UI: Prism Central Management → **Scale Out PC**. | [Prism Central Infrastructure Guide, pc.2024.1](https://www.nutanix.com/content/dam/nutanix/documents/certifications/prism-central-infrastructure.pdf) (22 May 2024), “Expanding (Scale Out) Prism Central”. **Unavailable on X-Small** (same guide; [X-Small Tech Center](https://www.nutanix.com/tech-center/blog/introducing-x-small-prism-central-a-low-footprint-option-for-smaller-environments)). One-way: a [May 2026 community thread](https://next.nutanix.com/installation-configuration-23/can-i-scale-in-prism-central-deployment-45602) says 3 → 1 is not a product operation (delete PC and start over, with a support case). |
| **Size-class change** | Larger class (X-Small/Small → Large or X-Large). | Published path is **contact Nutanix Support**. X-Small Tech Center: expand XS “by contacting Nutanix Support”; “a self-serve option will be made available in forthcoming releases”; “not recommended to directly add or remove resources.” Infrastructure Guide, X-Small limitations: past the recommended clusters/hosts/VMs is an **unsupported configuration**; “scale up to small, large, or x-large… contact Nutanix Support.” Same sentence for enabling features XS cannot run. |
| **Manual vCPU/RAM bump** | Can satisfy NCC `pc_vm_resource_resize_check` when the VM is simply short of the profile for features already allowed on that class. | Does **not** change class. July 2025 thread below: CPU/RAM were already raised and the inadequate-resources alert remained, because Intelligent Operations + Self-Service or DRaaS is unsupported on Small. Portal KB `kA00e000000CvAnCAK` (cited, not opened here) is a resource update that stops the PC cluster service; PE keeps managing VMs during that stop. |
| **New PC at the target size, then move registrations** | Field and partner path when Support is not doing an in-place conversion. | See the worked example. The Infrastructure Guide still says unregister is **not a supported workflow**. |

**Practical planning:** if you know you will need **Flow Virtual Networking**, start at **X-Large (preferably 3-node)**. Flow VN requires X-Large, and a later Small→XL move is a Support conversion or a redeploy. Scale-out after that only multiplies the X-Large.

### Worked example: 5 Prism Elements, then about 105

“5 PE managed by one PC, later add 100” is a **size-class** problem. Each new cluster is another Prism Element. The t-shirt that has to change is Prism Central’s. Guest VMs keep running on the Prism Elements while PC is converted; features that live on PC (RBAC as enforced there, Calm / Self-Service, Flow, DR, categories and policies) stop or lose configuration for the duration.

**Where 5 and 105 sit**

| Ceiling | Number | Source | What it means for this example |
| --- | --- | --- | --- |
| X-Small clusters | **5** (also ≤50 hosts, ≤500 VMs, ≤5 concurrent users) | X-Small Tech Center; Infrastructure Guide pc.2024.1, “X-Small Prism Central” (“five or fewer clusters”) | A PC that was sized exactly for 5 clusters is already at the published XS limit. Cluster 6 on that PC is an unsupported configuration. The guide’s remedy is scale up, via Support. |
| Product-wide clusters | **200** on PC **2022.9 and later** (earlier releases: 400). Pre-upgrade check blocks an upgrade above 200. | Infrastructure Guide, “Prism Central Upgrade Limitations”; KB-13272 | About **105** clusters is inside this product cap. |
| Small clusters | **10** single-VM, **20** on 3-VM scale-out (PC 2024.1; same poster says these match PC 2022.6). Also 2,500 / 5,000 guest VMs, 200 / 400 nodes. | [Secondary write-up, 28 Jul 2024](https://liberation-of-se-like-slaves.net/nutanix-maximum-values/), citing portal Configuration Maximums. **Not re-opened on the portal for this note.** Large / X-Large cluster caps are absent there. | If those Small figures hold for your version, 105 clusters does not fit Small even after scale-out. Target class is Large or X-Large. Confirm in Configuration Maximums / TN-2128 before design lock. Hosts, powered-on VMs, and vDisks can force a larger class even when the cluster count fits. |

A PC that is already Small, with only 5 of its clusters registered, can take more clusters by ordinary registration until that size’s cluster / host / VM cap. Scale-out (1 → 3 Small) is the self-serve step that raises capacity **inside Small**. It does not create a Large or X-Large. Past Small’s cap, the same Support conversion applies.

**What admins do**

1. **Open a Nutanix Support case to convert the size class.** That is the procedure named by the X-Small Tech Center post, by the pc.2024.1 Infrastructure Guide, and by the product text a customer quoted on [23 Jul 2025](https://next.nutanix.com/installation-configuration-23/convert-prism-central-size-44650): “Enabling one or more Intelligent Operations features and Self-Service or DRaaS is NOT SUPPORTED on Small Prism Central. If you want to enable this combination, convert to Large Prism Central. Please contact Nutanix support to assist with converting PC to Large instance.” A second portal KB cited in that thread (`kA0VO0000005eXt0AI`) also ends at Support. The Vanguard reply on the thread: Community Edition, delete and reinstall at the right size; production, Support does the conversion.
2. **Scale Out PC only after the new class exists.** On the replacement Large or X-Large, Prism Central Management → **Scale Out PC** is the supported 1 → 3 step. It adds two VMs of that same size. It does not change class, and it does not shrink back to one VM.
3. **If the conversion is a new PC, move registrations with the guide’s warning in force.** A cluster registers to one PC at a time (Infrastructure Guide, “Registering or Unregistering a Cluster”). The same guide’s unregister section:

   > Unregistering a cluster from Prism Central is not a supported workflow. The unregistered cluster might be disallowed for re-registration with a Prism Central instance.

   The UI unregister action is removed. The commands the guide still prints, for people who proceed anyway, are CVM `ncli multicluster remove-from-multicluster`, then `unregistration_cleanup.py` on the PC VM and again on the CVM. Skipping the cleanup script leaves artifacts pointing at entities the cluster no longer manages. Unregister drops PC-owned configuration. The guide’s table (and KBs it names) says: remove Leap / DR config first (KB 12749; do not unregister while AHV synchronous stretch exists); disable Flow Networking first (KB 12449); Calm cleanup needs Support; Prism Self Service changes are lost (KB 4944); do not unregister a cluster that hosts NKE. The marked answer on the July 2025 thread describes the field sequence around that: back up PC, deploy a new PC at the target size, unregister, re-register each PE, rebuild Calm / Flow / DR, then power off the old VM. Treat that sequence as community practice. The guide’s “not a supported workflow” caution is why production conversions go through Support.
4. **Partner-documented destroy-and-redeploy (BYOL).** [OVHcloud’s replacement guide](https://docs.ovhcloud.com/en/guides/hosted-private-cloud/nutanix-on-ovhcloud/prism-central-expansion) (updated 25 Nov 2026) is the public step list for replacing a single Small PC with a 3-VM X-Large, for customers who bring their own license. Order: unregister the PC license on the Nutanix portal; `ncli multicluster remove-from-multicluster`; `acli vm.delete` the old PC VM; deploy X-Large (14 vCPU, 60 GB, 2.5 TB) via the v3 `prism_central` API; re-register the Prism Element; then **Scale Out PC** to three VMs and point the load balancer at the new virtual IP. The Nutanix cluster stays up. Features that require PC are removed for the operation. OVH tells non-BYOL customers to call OVH support instead of following the guide. This is a hoster’s procedure for one license model, not a Nutanix-general in-place resize.

**Registration load after the new PC exists.** On Small, Large, and X-Large, registering a cluster syncs **90 days** of metrics. On X-Small the sync is **2 hours** (Infrastructure Guide, registration notes). Attaching about 100 clusters is that 90-day sync, repeated, on top of the size change. A separate scale limit from pc.2024.3 notes: keep PE↔PC RTT under 150 ms.

**Evidence not used for the cluster caps.** A third-party “Prism Central at Scale” page publishes Small 25 / Large 75 / X-Large 150 clusters. Those figures disagree with the portal-citing Small numbers above (10 / 20) and are not copied into the tables here. Per-size Large and X-Large cluster, host, VM, vDisk, and concurrent-user tables remain portal Configuration Maximums / TN-2128.

---

## HA / scale-out vs t-shirt size

```text
                    ┌─────────────────────────────┐
   T-shirt size ───►│ XS | Small | Large | X-Large │  = per-VM CPU/RAM/disk + feature eligibility
                    └─────────────┬───────────────┘
                                  │
                    ┌─────────────▼───────────────┐
   Topology ────────►│ 1-VM  or  3-VM scale-out   │  = HA (n+1) + more capacity at SAME size
                    └─────────────────────────────┘
```

| Topology | Resilience | Capacity | Who can use it |
| --- | --- | --- | --- |
| **Single PC VM** | VM/host failure = PC outage (unless other HA layers) | Baseline for that t-shirt | All sizes including XS |
| **3-VM scale-out** | Designed for **one** PC VM failure (n+1) | Higher than single VM of same size (historical public examples ~2× VM counts) | Small / Large / X-Large — **not XS**; also not for “unmanaged cluster” cases noted in recent release notes |

T-shirt and topology are **orthogonal**: you can have 1× XL or 3× XL; you cannot “scale-out” an XS to get HA without first sizing up.

Flow VN: XL required; **3-node XL strongly recommended** for production because Advanced Networking availability affects overlay-attached VM operations ([Nutanix.dev](https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/)).

---

## Operational failure modes of undersizing

Publicly described symptoms / risks:

| Symptom / risk | Source theme |
| --- | --- |
| Alert / NCC fail: **“Configured resource for the Prism Central VM is inadequate”**; check `pc_vm_resource_resize_check` (NCC ≥3.10, PC ≥5.17.1) | [Community — resource requirements](https://next.nutanix.com/intelligent-operations-26/resource-requirements-for-prism-central-38237); KB-8932 (portal) |
| UI: **“Prism services have not started yet”** / gateway errors when PC starved of CPU/RAM after feature enablement | Third-party ops write-ups aligning with inadequate-resource path |
| **Unsupported configuration** / unexpected PC behavior if **X-Small** entity limits exceeded | [X-Small Tech Center](https://www.nutanix.com/tech-center/blog/introducing-x-small-prism-central-a-low-footprint-option-for-smaller-environments) |
| Upgrade / enablement blocked until resources match feature profiles | Pre-upgrade resource checks (KB-8932 / planning KBs such as KB-16847 referenced in release notes) |
| Latency PE↔PC | Recent notes: keep RTT **&lt; 150 ms** between PC and PE (deployment note in pc.2024.3.1.2 summary)—not a t-shirt size, but a scale/ops limit |

---

## Relationship to NKP management cluster sizing

**These are different control planes. Do not conflate them.**

| | **Prism Central** | **NKP management cluster** |
| --- | --- | --- |
| **What it is** | NCI multi-cluster **infrastructure** manager (VM appliance) | Kubernetes **fleet / platform** management plane (Kommander / CAPI, etc.) |
| **Sized by** | PC t-shirt + feature adders + 1 vs 3 VM topology | K8s node counts, etcd/API load, platform apps’ **requests/limits**, edition (Starter vs Ultimate) |
| **Manages** | AHV/ESXi Nutanix clusters, VMs, storage, Flow, LCM, … | NKP workload clusters (and Ultimate attach of EKS/AKS/CNCF, etc.) |
| **Dependency** | NKP on AHV typically **needs a healthy PC** (API, images, networks, roles)—but PC size ≠ NKP size | Running NKP does not replace PC for NCI operations |

NKP docs/blogs discuss **management vs workload clusters**, node minimums, and right-sizing Ultimate vs Starter—none of that is expressed as “use PC Large.” Conversely, picking PC X-Large does not size your NKP mgmt workers.

**Official NKP ↔ PC gates** (from local `~/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf`, not from PC t-shirt tables):

| Constraint | Source |
| --- | --- |
| **Marketplace NKP deploy unsupported on PC X-Small** | User Guide p. 54 |
| **NKP cluster deploy unsupported on dual-stack-enabled Prism Central** | User Guide p. 54 |
| PC prep for NKP = credentials, IAM roles/permissions (AHV VM, Category, Cluster, Host, Image, Subnet, …), subnet/IPAM, storage container, OS image—**not** a PC t-shirt calculator | User Guide “Prism Central Requirements for NKP Installation” pp. 802–817 |
| Overlay Subnet / VPC permissions appear when **Flow Networking** is enabled | User Guide p. 815 (implies Flow-capable PC; Flow VN itself still requires **PC X-Large** per Nutanix.dev) |

See also: [NKP deep dive](06-platform-deep-dives/nkp.md) · [fleet management architecture](10-fleet-management-architecture.md).

---

## PE vs PC (quick contrast)

| | Prism Element | Prism Central |
| --- | --- | --- |
| Scope | One cluster | Many clusters |
| Footprint | Part of cluster (CVM resources) | Dedicated PC VM(s) with t-shirt sizes |
| Scale-out | Cluster node scale | Optional **3 PC VMs** |
| When you need it | Always (cluster ops) | Multi-cluster, advanced NCI/NCM features, NKP-on-AHV integrations |

---

## Sources

### Local (requested + readable substitutes)

| Path | Status / use this snapshot |
| --- | --- |
| `/Users/deepak/Documents/Nutanix-Public-Docs` | **Exists but unreadable** (macOS Documents TCC). `stat` OK (`nlink=9`); `ls`/`open`/`cp`/`Python listdir` → `Operation not permitted`. **No filenames from this tree could be cited.** When FDA / copy-out is available, prioritize Prism Central Guide, Configuration Maximums, TN-2128, and any PC sizing / resource-profile PDFs. |
| `/Users/deepak/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf` | **Read** — NKP 2.17 User Guide. Informed **NKP↔PC** gates (marketplace ≠ XS; no dual-stack PC; PC requirements pp. 802–817). Does **not** contain PC vCPU/RAM/disk t-shirt tables. |
| `/Users/deepak/go/src/github.com/deepak-muley/dm-gitops-scale/docs/nkp/` | Secondary extracts of the same User Guide lineage (fleet/mgmt requests)—see [10-fleet-management-architecture.md](10-fleet-management-architecture.md). Informal PC “Small/Large/XL by VM count” rows in `NKP-CAPI-ADVANCED-SCALING-GUIDE.md` are **ops heuristics, not portal maximums**—not copied into the footprint tables above. |

### Official / first-party web

| Resource | URL |
| --- | --- |
| X-Small PC introduction (resources + entity limits + unsupported features) | https://www.nutanix.com/tech-center/blog/introducing-x-small-prism-central-a-low-footprint-option-for-smaller-environments |
| Prism product page (x-small→x-large; 1-VM vs 3-VM) | https://www.nutanix.com/en_gb/products/prism |
| Flow Virtual Networking enablement (XL 14/60/2.5TB; 3-node recommendation) | https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/ |
| Prism Central Infrastructure Guide, pc.2024.1 (22 May 2024) — public PDF. X-Small = ≤5 clusters; scale-out unsupported on XS; scale-up via Support; product cap **200 clusters** from PC 2022.9 (KB-13272); unregister “not a supported workflow”; 90-day vs 2-hour metric sync | https://www.nutanix.com/content/dam/nutanix/documents/certifications/prism-central-infrastructure.pdf |
| Prism Central Guide — install (portal; versioned) | https://portal.nutanix.com/page/documents/details?targetId=Prism-Central-Guide-vpc_2024_3%3Amul-prism-central-install-c.html |
| Configuration Maximums (portal) | https://portal.nutanix.com/ (Documentation → Configuration Maximums) |
| TN-2128 Management Plane Maximums (portal) | https://portal.nutanix.com/page/documents/solutions/details?targetId=TN-2128-Nutanix-Maximums-Management-Plane%3ATN-2128-Nutanix-Maximums-Management-Plane |
| PC resource / NCC check (community → KB-8932) | https://next.nutanix.com/intelligent-operations-26/resource-requirements-for-prism-central-38237 |
| Scale-out overview (community) | https://next.nutanix.com/how-it-works-22/scaling-out-prism-central-37451 |
| Small→Large is not Scale Out; “no documentation”, Support helps (May 2023) | https://next.nutanix.com/intelligent-operations-26/scaling-out-prism-central-from-small-to-large-or-from-small-to-x-large-41905 |
| Convert PC size: no in-product class change; product text says contact Support to convert Small→Large (Jul 2025) | https://next.nutanix.com/installation-configuration-23/convert-prism-central-size-44650 |
| Scale-in 3→1 not possible; delete PC and start over (May 2026) | https://next.nutanix.com/installation-configuration-23/can-i-scale-in-prism-central-deployment-45602 |
| pc.2024.3.1.2 notes (IO memory adders, scale guidance) | https://next.nutanix.com/product-updates/prism-central-pc-2024-3-1-2-44513 |

### Secondary mirrors (useful when portal is gated)

| Resource | URL |
| --- | --- |
| OVHcloud — replace single Small with 3-VM X-Large (BYOL): unregister license, delete PC VM, deploy XL, re-register, then Scale Out. Updated 25 Nov 2026 | https://docs.ovhcloud.com/en/guides/hosted-private-cloud/nutanix-on-ovhcloud/prism-central-expansion |
| Secondary citation of portal Configuration Maximums, PC 2024.1 Small only (10 clusters single-VM, 20 on 3-VM). Not re-verified on the portal. Large/XL caps not in this post | https://liberation-of-se-like-slaves.net/nutanix-maximum-values/ |

### Related docs in this repo

- [NKP deep dive](06-platform-deep-dives/nkp.md) — Kubernetes fleet plane (separate from PC)
- [Fleet management architecture](10-fleet-management-architecture.md) — NKP management-cluster requests/limits
- [Sources index](sources.md)

---

## Explicit gaps (verify before procurement / design lock)

1. **Full Small / Large / X-Large entity tables** (clusters, hosts, powered-on VMs, vDisks, concurrent users) for **your** PC version — portal Configuration Maximums / TN-2128 (**still missing** from local Documents tree due to TCC).
2. **Numeric resource profiles** for DR, Flow Security, Marketplace, Self-Service, Objects, Files on current PC — portal sizing topic / KB-16847 (and successors).
3. **Supported in-place size-class conversion** procedure (Small→Large/XL, XS→larger) — still no public self-serve steps as of the 28 Nov 2026 re-check. The XS blog’s “forthcoming” self-serve was not in the pc.2024.1 Infrastructure Guide, the July 2025 convert thread, or the Nov 2026 OVH replacement guide. Admin path remains a **Support case**. Redeploy-and-reregister is what the OVH BYOL guide and the community thread describe, and the Infrastructure Guide still marks unregister as unsupported (re-registration may be disallowed). Large / X-Large **cluster** caps for “does 105 fit Large?” stay in portal Configuration Maximums.
4. **Local `Nutanix-Public-Docs` inventory** — unblock macOS Full Disk Access (or copy the tree into the workspace / `~/Downloads`) and re-run; expected high-value names: Prism Central Guide, Configuration Maximums, TN-2128, PC install/sizing / resource-profile topics.
5. **Minimum PC t-shirt for non-marketplace NKP install** — User Guide gates marketplace on ≠ XS but does not publish “CLI install requires Large/XL”; confirm against portal PC + NKP prerequisites for your versions.
6. **NKP ↔ PC** co-sizing worksheets — not published as a single coupled calculator; size each plane independently, then validate AHV capacity for **both** PC VMs and NKP node VMs.
