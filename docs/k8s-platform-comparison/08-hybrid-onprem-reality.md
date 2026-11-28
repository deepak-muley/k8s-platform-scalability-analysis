# Hybrid & On-Prem Reality Check

**TLDR:** For a global org with offices (and often data residency) in every major city, **regional autonomy beats a heroic global control plane**. Air-gap, regulated, and edge sites fail first on **supply chain**, **identity**, and **WAN assumptions**—not on kube-apiserver features.

---

## What “run microservices in each geo” really implies

1. **Many clusters** (isolation, blast radius, residency)—not one global cluster.
2. **Local ingress + data services** near users.
3. **Image and config locality** (registries, secrets, policy bundles).
4. **Failure domains** that survive HQ or cloud-region loss.

---

## Datacenter realities

| Topic | Practical note |
| --- | --- |
| HCI lock-in | Nutanix → NKP leverage; VMware → Tanzu/VKS; mixed → Rancher/OCP/CAPI |
| Bare metal | OCP, RKE2, Charmed+MAAS, NKP BM—budget for firmware/PXE/ZTP |
| Shared services | DNS, IdP, PKI, vault, registry must be geo-local or highly cached |
| Capacity planning | Platform agents (mesh, obs, policy) eat edge CPU—measure on smallest nodes |

---

## Edge realities

| Constraint | Design response |
| --- | --- |
| Intermittent WAN | Pull-based GitOps with long retry; local break-glass kubeconfig |
| Tiny hardware | SNO / K3s / MicroK8s; strip mesh if needed. Distro chooser: [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md) |
| Physical access risk | Disk encryption, secure boot, remote attestation where available |
| Heterogeneous ISPs | Don’t require east-west mesh across cities unless product needs it |

---

## Regulated / sovereign geos

| Requirement | Platform implications |
| --- | --- |
| Data residency | Clusters + logs + backups in-country; careful with SaaS fleet UIs |
| Disconnected audits | Prefer OCP/NKP/Rancher/Anywhere with **documented** disconnected installs |
| Fed/gov clouds | Use hyperscaler gov regions; still partition fleets |
| Staff nationality / clearance | Local operators; management plane location is a procurement issue |

**Reality:** A US-hosted Rancher/ACM/Fleet controlling EU air-gapped clusters may be **legally or politically impossible**—even if it works technically.

---

## Hybrid anti-patterns (seen in failed rollouts)

1. **HQ hairpin management** for all continents.
2. **One identity tenant** with no offline auth story.
3. **Public Helm dependencies** in “air-gapped” clusters.
4. **Marketplace-only** app delivery across 100+ sites.
5. **Connector/Arc as the only** multi-cluster strategy (visibility ≠ lifecycle).
6. **Mixing 4+ distributions** without a paved road (every exception becomes permanent).

---

## Recommended hybrid reference architecture

```
                     ┌──────────────┐
                     │ Global Git + │
                     │ Policy repo  │
                     │ (signed)     │
                     └──────┬───────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
 ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
 │ Hub: AMER   │     │ Hub: EMEA   │     │ Hub: APAC   │
 │ Fleet/ACM/  │     │ Fleet/ACM/  │     │ Fleet/ACM/  │
 │ Rancher/NKP │     │ Rancher/NKP │     │ Rancher/NKP │
 └──────┬──────┘     └──────┬──────┘     └──────┬──────┘
        │                   │                   │
   city/DC clusters    city/DC clusters    city/DC clusters
   + local registry    + local registry    + local registry
```

Optional: **read-only global compliance view** (ACM Global Hub style)—not the only write plane.

---

## Platform fit for hybrid (summary)

| Need | Strong options |
| --- | --- |
| Max compliance + edge evidence | OCP + ACM |
| Nutanix DC footprint | NKP |
| CNCF flexibility + edge K3s | Rancher |
| Azure-centric hybrid | AKS + Arc + Fleet |
| AWS-centric hybrid | EKS + Anywhere + Capabilities |
| GCP-centric hybrid | GKE Fleet + attached/GDC |

Details: [03-deployment-models.md](03-deployment-models.md) · [02-scale-and-fleet.md](02-scale-and-fleet.md) · flavors (k3s / RKE2 / Talos): [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md) · TEE / sandboxing: [15-agentic-ai-confidential-sandboxing.md](15-agentic-ai-confidential-sandboxing.md)
