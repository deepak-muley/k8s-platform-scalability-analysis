# Deployment Models (Cloud / On-Prem / Hybrid / Edge)

**TLDR:** Match the **runtime** to where the cluster lives, and the **fleet plane** to where operators sit. Hyperscaler managed K8s dominate public cloud; OCP, NKP, Rancher, and RKE2/K3s dominate on-prem/edge. Hybrid works best when you deliberately choose **attach** (Arc, Connector, ACM import, NKP attach) vs **same distribution everywhere**.

---

## Model overview

| Model | What it means | Typical platforms |
| --- | --- | --- |
| **Public cloud managed** | Vendor runs control plane | GKE, EKS, AKS, ROSA, ARO |
| **Public cloud self-managed** | You run K8s on VMs | RKE2/K3s on EC2, OCP IPI on cloud, NKP on cloud VMs |
| **On-prem datacenter** | Private cloud / HCI / BM | OCP, NKP, RKE2, TKG/VKS, Charmed K8s |
| **Hybrid** | Mix of above under one ops model | Arc+AKS Fleet, GKE attached/GDC, EKS Anywhere+Connector, ACM, NKP Ultimate, Rancher |
| **Edge / ROBO** | Small footprint, often intermittent WAN | SNO, K3s, MicroK8s, NKP edge, EKS Anywhere on Snow |
| **Air-gapped** | No/limited egress | OCP disconnected, NKP dark-site, Rancher air-gap, EKS Anywhere air-gap |

---

## Cloud-managed footprints

| Platform | Regions / geo notes | Hybrid adjunct |
| --- | --- | --- |
| **GKE** | Broad GCP regions; Autopilot/Standard | Fleet membership for GKE + attached; GDC for Google-distributed |
| **EKS** | Broad AWS regions; Outposts / Local Zones / Wavelength / Hybrid Nodes | EKS Anywhere on-prem; Connector for console visibility |
| **AKS** | Broad Azure regions; Azure Local | Arc-enabled K8s; Fleet Manager membership |
| **ROSA / ARO** | OpenShift API on AWS/Azure | Useful when cloud teams want OCP consistency without self-managing CP |

---

## On-prem / vendor platform footprints

| Platform | Infra targets | Notes |
| --- | --- | --- |
| **OCP** | BM, vSphere, Nutanix, OpenStack, cloud IPI | Strong installer + ZTP for factory/edge |
| **NKP** | AHV (Starter+), vSphere/BM/AWS/Azure/GCP (Pro+) | Best leverage with NCI / Full Stack |
| **Rancher + RKE2** | Any supported Linux infra | RKE2 for datacenter; K3s for edge |
| **Tanzu / VKS** | vSphere / VCF | TMC-SM for fleet under VCF entitlement |
| **Canonical** | MAAS BM, OpenStack, VMware, clouds | Juju for day-2 ops |

---

## Hybrid patterns that work

### A. Cloud-native primary + attach outliers
Use when &gt;80% of clusters are on one hyperscaler.

```
[ GKE/EKS/AKS Fleet or Capabilities ]
        │
        ├── cloud clusters (majority)
        └── attached / Arc / Connector / Anywhere (minority)
```

### B. Platform-primary everywhere
Use when regulated geos and datacenters dominate.

```
[ ACM / NKP Ultimate / Rancher ]
        │
        ├── OCP or RKE2/NKP on-prem per geo
        └── optional managed cloud clusters attached
```

### C. Dual-plane (recommended at global scale)
Lifecycle in-region; policy/Git globally.

```
Git (global) → Regional hubs → Local clusters
                 ▲
         Aggregated compliance (optional global hub)
```

---

## Edge & “every major city” reality

Running **the same microservices in every geo** usually means:

1. **Many medium clusters** (city/region) rather than one mega-cluster worldwide.
2. **Image/cache strategy** per geo (registries, CDN, or offline bundles).
3. **Regional management** to survive WAN loss.
4. **Traffic locality** (local ingress + global DNS), not hairpin through HQ.

| Edge size | Common choice |
| --- | --- |
| Single-node / tiny | OCP SNO, K3s, MicroK8s |
| Small HA (3–6 nodes) | RKE2, NKP, OCP compact |
| Metro datacenter | Full OCP/NKP/RKE2 or cloud region |

---

## Regulated / sovereign geos

| Requirement | Implications |
| --- | --- |
| Data never leaves country | Clusters + logs + backups in-country; management plane may still need local break-glass |
| Disconnected operation | Prefer OCP/NKP/Rancher/Anywhere with documented disconnected installs |
| Gov cloud | GKE/EKS/AKS gov regions; still plan fleet partitioning |
| Staffing | Local platform skills vs remote SRE—drives managed vs self-managed |

Deep dive: [08-hybrid-onprem-reality.md](08-hybrid-onprem-reality.md).

---

## Anti-patterns

- One global Rancher/ACM/Fleet instance for all continents “for simplicity.”
- Using EKS Connector / Arc **only** as the scale fleet solution without GitOps/policy design.
- Mixing five runtimes (GKE+EKS+AKS+OCP+RKE2) without a forced platform standard.
- Assuming marketplace apps work identically in air-gap without a private catalog plan ([04-app-catalogs.md](04-app-catalogs.md)).
