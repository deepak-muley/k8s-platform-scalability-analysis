# Other Platforms (Brief): Tanzu, Canonical & Notes

**TLDR:** Consider **Tanzu / TMC Self-Managed** if **VMware Cloud Foundation** is already the private-cloud standard. Consider **Canonical Charmed Kubernetes / MicroK8s** for Ubuntu-centric ops and edge. Neither displaces GKE/EKS/AKS/OCP/NKP/Rancher for most greenfield global fleet RFPs unless infra lock-in already exists.

---

## VMware Tanzu / TKG / VKS + Tanzu Mission Control Self-Managed

### Positioning
Broadcom/VMware’s Kubernetes offerings center on **vSphere Kubernetes Service (VKS)** (formerly TKG Service) inside VCF/vSphere, plus standalone **TKG** lineages. **Tanzu Mission Control Self-Managed (TMC-SM)** provides fleet management locally.

### Why it matters for geo-scale
- If every datacenter already runs VCF, TMC-SM can be the path of least resistance.
- As of 2025 messaging, **TMC-SM is entitled with active VCF subscription**; **TMC SaaS** moved toward EoL (Nov 2025 announcement window)—plan on self-managed.

### Published scale (TMC-SM)
Stack sizes ([prep docs](https://techdocs.broadcom.com/us/en/vmware-tanzu/standalone-components/tanzu-mission-control-self-managed/1-4/tmc-self-managed-documentation/install-and-run-tmc-self-managed/preparing-your-cluster-to-host-self-managed/preparing-your-cluster-to-host-self-manage-5.html)):

| Stack | Workload clusters |
| --- | --- |
| Small | up to **200** |
| Medium | up to **500** |

→ For 1k/10k, expect **multiple TMC-SM deployments** (similar to Rancher multi-install).

### Decision tip
Shortlist Tanzu when VCF is mandatory; otherwise compare against Rancher/OCP/NKP on openness and multi-cloud attach.

---

## Canonical Kubernetes (Charmed K8s / MicroK8s)

### Positioning
- **Charmed Kubernetes:** full datacenter K8s operated with **Juju** charms (day-2 automation).
- **MicroK8s:** lightweight, snap-based; strong for workstations/edge; **Cluster API** providers available. Distro comparison (k3s / k0s / kind vs MicroK8s): [14-kubernetes-flavors-distros.md](../14-kubernetes-flavors-distros.md).
- **MicroCloud Cluster Manager** (newer): unified visibility across MicroClouds—not a full ACM-class policy fleet (early/beta trajectory as of Canonical blogs).

### Fleet angle
Canonical’s multi-cluster story is **Juju models + CAPI**, not a single dominant commercial “Fleet Manager” brand competing with ACM/Rancher in most enterprise bake-offs.

### Decision tip
Shortlist when Ubuntu Pro + MAAS bare metal is already standard, or for constrained edge footprints. For 1k–10k enterprise fleets, expect to assemble more of the policy/GitOps layer yourself (or pair with Rancher/CAPI+Argo).

---

## When to include these in an RFP

| Include Tanzu if… | Include Canonical if… |
| --- | --- |
| VCF/vSphere is the DC standard | Ubuntu/MAAS is the DC standard |
| TMC-SM entitlement is already paid | MicroK8s edge is already in production |
| ISV stack certified on Tanzu | Charm ecosystem operators are valued |

Otherwise keep them as **brief alternatives** and spend bake-off budget on the primary six (GKE/EKS/AKS/OCP/NKP/Rancher).

---

## See also

- CNCF building blocks: [09-cncf-patterns.md](../09-cncf-patterns.md)
- Hybrid reality: [08-hybrid-onprem-reality.md](../08-hybrid-onprem-reality.md)
- Fleet CRDs (incl. Tanzu/CAPI appendix): [13-fleet-management-crds.md](../13-fleet-management-crds.md)
- Kubernetes flavors / distros (MicroK8s, kubeadm, CAPI): [14-kubernetes-flavors-distros.md](../14-kubernetes-flavors-distros.md)
