# Sources & References

**TLDR:** Primary evidence is **vendor documentation** retrieved **August 2026**. Quotas and product names change—re-verify before procurement. Where public numbers were missing, docs state **“not publicly documented.”**

---

## Google / GKE

- [Plan fleet resources](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts/plan-fleets) — fleet constraints; default **250** clusters/fleet (also in quotas).
- [Fleet quotas and limits](https://cloud.google.com/kubernetes-engine/fleet-management/docs/quotas) — **250** global / **50** regional memberships default.
- [How fleets work](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts)
- [Plan fleet features](https://cloud.google.com/kubernetes-engine/fleet-management/docs/fleet-concepts/fleet-features) — feature/VPC/project requirements.
- [GKE quotas](https://docs.cloud.google.com/kubernetes-engine/quotas) — per-cluster node/pod limits.
- [Multi Cluster Ingress](https://cloud.google.com/kubernetes-engine/docs/concepts/multi-cluster-ingress) — MCI/MCS quotas.

## AWS / EKS

- [EKS service quotas (general reference)](https://docs.aws.amazon.com/general/latest/gr/eks.html) — clusters/region, registered clusters, etc.
- [EKS service quotas userguide](https://docs.aws.amazon.com/eks/latest/userguide/service-quotas.html)
- [EKS scalability – known quotas](https://aws.github.io/aws-eks-best-practices/scalability/docs/quotas/)
- [EKS Anywhere FAQs](https://aws.amazon.com/eks/eks-anywhere/faqs/) — Anywhere vs EKS; Connector role.
- [EKS Capabilities](https://docs.aws.amazon.com/eks/latest/userguide/capabilities.html) — Argo CD, ACK, kro.
- [Announcing EKS Capabilities](https://aws.amazon.com/blogs/aws/announcing-amazon-eks-capabilities-for-workload-orchestration-and-cloud-resource-management/)
- [Deep dive: EKS Capability for Argo CD](https://aws.amazon.com/blogs/containers/deep-dive-streamlining-gitops-with-amazon-eks-capability-for-argo-cd/)

## Azure / AKS / Arc / Fleet

- [Azure Kubernetes Fleet Manager FAQ](https://learn.microsoft.com/en-us/azure/kubernetes-fleet/faq) — **1,000** clusters per Fleet Manager; hub/workload notes; update support matrix.
- [AKS quotas, regions, SKUs](https://learn.microsoft.com/en-us/azure/aks/quotas-skus-regions) — subscription/global/regional cluster limits.
- [Azure subscription limits (AKS section)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [AKS on Azure Local scale requirements](https://learn.microsoft.com/en-us/azure/aks/aksarc/scale-requirements)
- [GitHub AKS#5066 – larger fleets](https://github.com/Azure/AKS/issues/5066) — roadmap milestones (200/500/1000+).

## Red Hat OpenShift / ACM

- [Scale testing ACM 2.10](https://developers.redhat.com/blog/2024/06/21/scale-testing-acm-210) — **3,500+** SNO evidence.
- [Multicluster Global Hub (ACM 2.15)](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15/html/multicluster_global_hub/multicluster-global-hub)
- [ACM Install – performance & scalability](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.15/html-single/install/index)
- [ZTP – preparing the hub cluster (OCP 4.21)](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/edge_computing/ztp-preparing-the-hub-cluster) — qualitative scaling factors.
- [Managed cluster migration / Global Hub rebalance](https://developers.redhat.com/articles/2026/03/19/rebalance-hub-workloads-managed-cluster-migration) — Mar 2026.

## Nutanix NKP

- **Local User Guide (primary for management-plane resource tables):** `/Users/deepak/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf` — Concepts (management/managed/attached), Ultimate fleet description, Tables 65–69, Management Cluster Application Requirements, Configuration Maximums → Support Portal, Starter→Pro undersized-worker failure note; PC Marketplace≠XS + dual-stack gates (p. 54); PC prep (pp. 802–817). Used heavily in [10-fleet-management-architecture.md](10-fleet-management-architecture.md) and [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md).
- **Local extracts (same UG lineage):** `/Users/deepak/go/src/github.com/deepak-muley/dm-gitops-scale/docs/nkp/NKP-OFFICIAL-LIMITS.md`, `NKP-Sizing-Scale-Guide.md`, `NKP-Platform-Applications-Guide.md`, `NKP-CAPI-ADVANCED-SCALING-GUIDE.md`.
- `/Users/deepak/Documents/Nutanix-Public-Docs` — intended public-docs mirror; **exists** (`stat` OK, `nlink=9`) but **TCC-blocked** for list/read (Aug 9 2026 re-check)—copy into workspace/`~/Downloads` or grant Full Disk Access before re-index.
- [NKP product page](https://www.nutanix.com/products/kubernetes-management-platform)
- [NKP datasheet (editions/licensing)](https://www.nutanix.com/library/datasheets/nkp)
- [NKP customer Q&A (community)](https://next.nutanix.com/community-blog-154/nutanix-kubernetes-platform-answers-to-the-most-asked-customer-questions-44505) — “as many clusters as you’d like.”
- [NKP 2.18 release notes (community)](https://next.nutanix.com/product-updates/nutanix-kubernetes-platform-nkp-2-18-45718)
- [NKP 2.16 tech center blog](https://www.nutanix.com/tech-center/blog/nutanix-kubernetes-platform-216-is-here)
- Nutanix Support Portal — **NKP Configuration Maximums** (login required; version-select)

## Nutanix Prism Central (t-shirt sizing)

Primary write-up in this pack: [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md).

- [X-Small Prism Central (Tech Center)](https://www.nutanix.com/tech-center/blog/introducing-x-small-prism-central-a-low-footprint-option-for-smaller-environments) — 4 vCPU / 18 GiB / 100 GiB; ≤5 clusters; upsize by contacting Support; direct resource add/remove not recommended.
- [Prism Central Infrastructure Guide, pc.2024.1 (public PDF, 22 May 2024)](https://www.nutanix.com/content/dam/nutanix/documents/certifications/prism-central-infrastructure.pdf) — XS ≤5 clusters and no scale-out; scale-up via Support; **200-cluster** cap from PC 2022.9 (KB-13272); unregister is not a supported workflow; 90-day (Small/Large/XL) vs 2-hour (XS) metric sync on register. Used for the 5 PE → ~105 PE transition in [11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md).
- [Nutanix Prism product page](https://www.nutanix.com/en_gb/products/prism) — x-small→x-large; 1-VM vs 3-VM scale-out.
- [Flow Virtual Networking on AHV (Nutanix.dev)](https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/) — XL 14 vCPU / 60 GB / 2.5 TB; 3-node recommendation.
- [pc.2024.3.1.2 community notes](https://next.nutanix.com/product-updates/prism-central-pc-2024-3-1-2-44513) — IO memory adders; clarified scale guidance.
- [PC resource requirements / NCC check (community → KB-8932)](https://next.nutanix.com/intelligent-operations-26/resource-requirements-for-prism-central-38237)
- [Scale-out Prism Central (community)](https://next.nutanix.com/how-it-works-22/scaling-out-prism-central-37451)
- [Small→Large is not Scale Out (community, May 2023)](https://next.nutanix.com/intelligent-operations-26/scaling-out-prism-central-from-small-to-large-or-from-small-to-x-large-41905) — accepted answer: Support; no public doc for a class change.
- [Convert Prism Central size (community, Jul 2025)](https://next.nutanix.com/installation-configuration-23/convert-prism-central-size-44650) — no in-product class change; product text quoted there says contact Support to convert Small→Large for Intelligent Operations + Self-Service or DRaaS.
- [Scale-in 3→1 (community, May 2026)](https://next.nutanix.com/installation-configuration-23/can-i-scale-in-prism-central-deployment-45602) — not possible; delete PC and redeploy, with a support case.
- Portal (login): [Prism Central Guide](https://portal.nutanix.com/page/documents/details?targetId=Prism-Central-Guide-vpc_2024_3%3Amul-prism-central-install-c.html), Configuration Maximums, [TN-2128 Management Plane Maximums](https://portal.nutanix.com/page/documents/solutions/details?targetId=TN-2128-Nutanix-Maximums-Management-Plane%3ATN-2128-Nutanix-Maximums-Management-Plane)
- Partner procedure: [OVHcloud — replace Small with 3-VM X-Large](https://docs.ovhcloud.com/en/guides/hosted-private-cloud/nutanix-on-ovhcloud/prism-central-expansion) (updated 25 Nov 2026; BYOL). Also the public Small/Large/XL per-VM footprints.
- Secondary, **not re-verified on the portal:** [PC 2024.1 Small maximums](https://liberation-of-se-like-slaves.net/nutanix-maximum-values/) — 10 clusters single-VM, 20 on 3-VM. Large/XL cluster caps are not in this post. Do not treat as Configuration Maximums.
- **Local readable (NKP↔PC gates only):** `/Users/deepak/Downloads/Nutanix-Kubernetes-Platform-v2_17.pdf` pp. 54, 802–817 — Marketplace ≠ XS PC; no dual-stack PC; credentials/roles/resource prep. **No PC t-shirt CPU/RAM/disk tables in this PDF.**
- **Local intended for PC maximums (unread):** `/Users/deepak/Documents/Nutanix-Public-Docs` — TCC-blocked; when readable search Prism Central Guide / Configuration Maximums / TN-2128 / PC resource profiles.

## SUSE Rancher

- [Rancher Manager installation requirements (latest / v2.14)](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/requirements/requirements.html) — Small/Medium/Large **150/300/500** cluster sizing table; notes **Rancher Prime Hosted** separately from self-managed upstream sizing.
- [Tuning Rancher at scale (latest / v2.14)](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/installation-and-upgrade/best-practices/tuning-rancher-at-scale.html) — multi-install for geo latency; ACE; RoleBinding pressure.
- [Fleet overview](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/integrations/fleet/overview.html) — includes aspirational “million clusters” language (**not** Rancher Manager capacity proof).
- [Scaling Kubernetes GitOps with Fleet: experiment results](https://www.suse.com/c/rancher_blog/scaling-kubernetes-gitops-with-fleet-experiment-results-and-lessons-learnt/) — standalone Fleet lab: 50 bundles × 500/2k/4k clusters; BundleDeployment×clusters bottleneck; worker/sharding/multi-Fleet practices.
- [Fleet best practices](https://fleet.rancher.io/tutorials/best-practices) — clusters × bundles primary limit; ~100k BundleDeployment guidance; multi-Fleet for 5k–10k class.
- [Historical scaling targets discussion](https://github.com/rancher/rancher/issues/23013) — aspirational; **not** current support guarantees.

## VMware / Broadcom Tanzu

- [Kubernetes multi-cluster management in VCF (blog, 2025)](https://blogs.vmware.com/cloud-foundation/2025/08/12/kubernetes-multi-cluster-management-in-vcf/) — TMC-SM with VCF; TMC SaaS EoL direction.
- [TMC Self-Managed 1.4 release notes](https://techdocs.broadcom.com/us/en/vmware-tanzu/standalone-components/tanzu-mission-control-self-managed/1-4/tmc-self-managed-documentation/release-notes/tanzu-mission-control-self-managed-14-release-notes.html)
- [Preparing cluster for TMC-SM (stack sizes 200/500)](https://techdocs.broadcom.com/us/en/vmware-tanzu/standalone-components/tanzu-mission-control-self-managed/1-4/tmc-self-managed-documentation/install-and-run-tmc-self-managed/preparing-your-cluster-to-host-self-managed/preparing-your-cluster-to-host-self-manage-5.html)

## Canonical

- [Charmed Kubernetes](https://ubuntu.com/kubernetes/charmed-k8s)
- [MicroK8s Cluster API](https://canonical.com/microk8s/docs/clusterapi)
- [MicroCloud Cluster Manager announcement](https://canonical.com/blog/introducing-microcloud-cluster-manager)

## CNCF / upstream

- Cluster API – [https://cluster-api.sigs.k8s.io/](https://cluster-api.sigs.k8s.io/)
- Crossplane – [https://www.crossplane.io/](https://www.crossplane.io/)
- Argo CD – [https://argo-cd.readthedocs.io/](https://argo-cd.readthedocs.io/)
- Open Cluster Management APIs – [https://github.com/open-cluster-management-io/api](https://github.com/open-cluster-management-io/api)
- Rancher Fleet CRDs – [https://fleet.rancher.io/reference/ref-crd-schema](https://fleet.rancher.io/reference/ref-crd-schema)
- KubeFleet (AKS Fleet OSS lineage) – [https://kubefleet.dev/](https://kubefleet.dev/)

Pack CRD map: [13-fleet-management-crds.md](13-fleet-management-crds.md).

---

## Kubernetes flavors / distros

Primary write-up: [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md).

- kubeadm – [create cluster](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/), [HA](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/), [HA topology](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/), [learning environment](https://kubernetes.io/docs/setup/learning-environment/)
- Cluster API – [https://cluster-api.sigs.k8s.io/introduction.html](https://cluster-api.sigs.k8s.io/introduction.html)
- k3s – [https://docs.k3s.io/](https://docs.k3s.io/), [HA embedded etcd](https://docs.k3s.io/datastore/ha-embedded), [HA external DB](https://docs.k3s.io/datastore/ha), [requirements](https://docs.k3s.io/installation/requirements), [air-gap](https://docs.k3s.io/installation/airgap)
- MicroK8s – [HA](https://canonical.com/microk8s/docs/high-availability), [clustering](https://canonical.com/microk8s/docs/clustering), [CNI](https://canonical.com/microk8s/docs/configure-cni), [offline](https://canonical.com/microk8s/docs/install-offline)
- k0s – [https://docs.k0sproject.io/](https://docs.k0sproject.io/), [HA](https://docs.k0sproject.io/head/high-availability/), [CPLB](https://docs.k0sproject.io/main/cplb/), [air-gap](https://docs.k0sproject.io/head/airgap-install/)
- RKE2 – [https://docs.rke2.io/](https://docs.rke2.io/), [HA](https://docs.rke2.io/install/ha), [CNI](https://docs.rke2.io/networking/basic_network_options), [air-gap](https://docs.rke2.io/install/airgap)
- Talos – [getting started](https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started), [prod notes](https://docs.siderolabs.com/talos/v1.13/getting-started/prodnotes), [air-gapped](https://docs.siderolabs.com/talos/v1.13/platform-specific-installations/air-gapped), [Flannel](https://docs.siderolabs.com/kubernetes-guides/cni/flannel)
- kind – [https://kind.sigs.k8s.io/](https://kind.sigs.k8s.io/)
- k3d – [https://k3d.io/stable/](https://k3d.io/stable/)
- minikube – [https://minikube.sigs.k8s.io/docs/](https://minikube.sigs.k8s.io/docs/)
- KubeSphere – [https://www.kubesphere.io/](https://www.kubesphere.io/), [docs v4.2](https://docs.kubesphere.co/v4.2.0/), [KubeKey](https://github.com/kubesphere/kubekey/)
- Platform9 PMK – [https://docs.platform9.com/managed-kubernetes](https://docs.platform9.com/managed-kubernetes)
- Bottlerocket – [EKS AMI](https://docs.aws.amazon.com/eks/latest/userguide/eks-optimized-ami-bottlerocket.html), [product](https://aws.amazon.com/bottlerocket/)
- Flatcar – [https://www.flatcar.org/](https://www.flatcar.org/)

## Agentic AI / confidential computing / sandboxing

Primary write-up: [15-agentic-ai-confidential-sandboxing.md](15-agentic-ai-confidential-sandboxing.md).

- KServe – [intro](https://kserve.github.io/website/docs/intro), [Standard mode install](https://kserve.github.io/website/docs/admin-guide/kubernetes-deployment), [CNCF incubating](https://www.cncf.io/blog/2025/11/11/kserve-becomes-a-cncf-incubating-project/)
- vLLM – [Kubernetes](https://docs.vllm.ai/en/stable/deployment/k8s/), [KServe integration](https://docs.vllm.ai/en/latest/deployment/integrations/kserve/)
- NVIDIA – [GPU Operator + CoCo/Kata](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-confidential-containers.html), [NIM Operator install](https://docs.nvidia.com/nim-operator/latest/install.html), [NIM on K8s](https://docs.nvidia.com/nim/large-language-models/latest/deployment/kubernetes-deployment/nim-operator-deployment.html), [Confidential Containers RA](https://docs.nvidia.com/datacenter/cloud-native/confidential-containers/latest/overview.html), [CC mode](https://docs.nvidia.com/datacenter/cloud-native/confidential-containers/latest/configure-cc-mode.html), [Run:ai](https://docs.nvidia.com/run-ai/index.html)
- Gateway API Inference Extension – [https://gateway-api-inference-extension.sigs.k8s.io/](https://gateway-api-inference-extension.sigs.k8s.io/)
- llm-d – [https://llm-d.ai/](https://llm-d.ai/), [llm-d-router](https://github.com/llm-d/llm-d-router)
- KAITO – [https://kaito-project.github.io/kaito/docs/](https://kaito-project.github.io/kaito/docs/)
- GKE – [AI/ML](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning), [Autopilot](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-overview), [Confidential Nodes](https://cloud.google.com/kubernetes-engine/docs/how-to/confidential-gke-nodes), [GKE Sandbox](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/sandbox-pods)
- SageMaker HyperPod + EKS – [https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-eks.html](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-eks.html)
- Azure ML Kubernetes – [attach](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-attach-kubernetes-anywhere?view=azureml-api-2)
- OpenShift AI – [distributed workloads 3.4](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.4/html-single/working_with_distributed_workloads/working_with_distributed_workloads)
- MCP Lifecycle Operator (alpha) – [https://mcp-lifecycle-operator.sigs.k8s.io/guides/quickstart/](https://mcp-lifecycle-operator.sigs.k8s.io/guides/quickstart/)
- AKS – [Confidential VMs](https://learn.microsoft.com/en-us/azure/aks/use-cvm), [Confidential Containers preview](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-containers-on-aks-preview), [Pod Sandboxing](https://learn.microsoft.com/en-us/azure/aks/use-pod-sandboxing)
- Nitro Enclaves + EKS – [https://docs.aws.amazon.com/enclaves/latest/user/kubernetes.html](https://docs.aws.amazon.com/enclaves/latest/user/kubernetes.html)
- Confidential Containers – [overview](https://confidentialcontainers.org/docs/overview/), [Helm charts](https://github.com/confidential-containers/charts/)
- OpenShift sandboxed containers – [OCP 4.11 guide](https://docs.redhat.com/en/documentation/openshift_container_platform/4.11/html-single/sandboxed_containers_support_for_openshift/index)
- User namespaces / securityContext – [user namespaces](https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/), [security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- gVisor – [Kubernetes quick start](https://github.com/google/gvisor/blob/master/g3doc/user_guide/quick_start/kubernetes.md)
- SpinKube – [overview](https://www.spinkube.dev/docs/overview/), [CNCF](https://www.cncf.io/projects/spinkube/), [AKS](https://learn.microsoft.com/en-us/azure/aks/deploy-spinkube)
- Krustlet – [CNCF archived](https://www.cncf.io/projects/krustlet/), [GitHub unmaintained](https://github.com/deislabs/krustlet/)

---

## Explicit gaps (could not verify from public sources)

| Claim / question | Status |
| --- | --- |
| NKP max clusters per management plane | **Not publicly documented** in User Guide; Support Portal Configuration Maximums may list version-specific maxima (account required) — vendor PoC still required for 1k/10k |
| Exact `kommander-flux` minimum memory in NKP 2.17 PDF table | **Verify visually** — PDF text extraction disagreed (`250Gi` wrap vs `dm-gitops-scale` extract `5Gi` / `5000m`) |
| Full PC Small/Large/XL entity max tables (clusters/hosts/VMs/users) for current PC | **Portal Configuration Maximums / TN-2128** (login); not fully public HTML; local `/Users/deepak/Documents/Nutanix-Public-Docs` still TCC-blocked |
| PC feature resource-profile numerics (DR/Flow Security/Self-Service/…) | Partially described in release notes; **full tables portal/KB** |
| Coupled PC t-shirt ↔ NKP mgmt cluster sizing worksheet | **Not published** — size planes independently ([11-prism-central-tshirt-sizing.md](11-prism-central-tshirt-sizing.md)); UG only gates Marketplace≠XS + dual-stack |
| Hard max apps/clusters for EKS Argo CD Capability | **Not publicly documented** as a single SLA number |
| Guaranteed 10,000-cluster single pane for any vendor | **No public guarantee found** |
| Exact GKE membership quota ceiling after increase | **Request-dependent** — not a fixed public max |
| Rancher “10k clusters” as supported config | Historical aspiration only; **published table tops at 500** (+ custom) |
| Full feature parity of AKS Fleet for all Arc distributions | **Varies** — see Fleet FAQ support tables |
| Current list prices / SKU quotes | Out of scope — use vendor quotes |
| Platform9 PMK fully disconnected / sovereign control plane | **Not verified** from public overview pages (SaaS management plane is the documented model) |
| Named “Confidential EKS Nodes” equivalent to Confidential GKE Nodes | **Not found** as an EKS product name; Nitro Enclaves + EC2 TEE SKUs are the documented paths |
| AKS Confidential Containers GA vs preview | Learn page used Aug 2026 is **preview**-framed — re-check |
| llm-d CNCF graduation / SLA | Cite llm-d.ai; **no pack SLA numbers** |
| k3s/k0s/MicroK8s/Talos hard max nodes as vendor-supported | Use current support matrices — **not invented here** |

---

## Large-cluster networking (one 2,000-node cluster)

Full write-up: [networking/](networking/README.md). Concepts are in [01-data-center-concepts.md](networking/01-data-center-concepts.md). The bare-metal design and the primary citations are in [02-bare-metal-2000-nodes.md](networking/02-bare-metal-2000-nodes.md). Virtual machines are in [03-virtual-nodes.md](networking/03-virtual-nodes.md). The Cluster API manifest for Nutanix is in [04-capx-2000-nodes.md](networking/04-capx-2000-nodes.md). The CAREN topology Cluster is in [05-caren-2000-nodes.md](networking/05-caren-2000-nodes.md). Management-cluster reconcile limits are in [06-capi-scale-2000-nodes.md](networking/06-capi-scale-2000-nodes.md). Snapshot **November 2026**.

- [Considerations for large clusters](https://kubernetes.io/docs/setup/best-practices/cluster-large/) — v1.37 envelope: 5,000 nodes, 110 pods/node, 150,000 pods, 300,000 containers.
- [SIG-Scalability thresholds](https://github.com/kubernetes/community/blob/main/sig-scalability/configs-and-limits/thresholds.md) — 10,000 Services and 250 endpoints/Service at the large-cluster envelope.
- [Virtual IPs and service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/) — iptables still default in v1.37; nftables successor; IPVS deprecated (off by default in v1.40, removed in v1.43).
- [GKE alias IPs](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/alias-ips) — per-node block holds 2 × max pods, rounded up to a power of two (`/24` at the default of 110).
- [How we increased Kubernetes node capacity from 64 to 2,000+](https://medium.com/@boruah.rajen/how-we-increased-kubernetes-node-capacity-from-64-nodes-to-2000-23399e4cdde4) — field report of one cluster growing from 64 to 2,000 nodes.
- [Cluster Networking 101](https://collabnix.github.io/kubelabs/ClusterNetworking101/) — Kubelabs walkthrough of the Kubernetes networking model and CNI IP ranges.
- [Cilium routing](https://docs.cilium.io/en/stable/network/concepts/routing/) and [AWS ENI IPAM](https://docs.cilium.io/en/stable/network/concepts/ipam/eni/) — tunnel versus native routing when the 2,000 nodes are VMs.
- [Nutanix Flow Virtual Networking](https://www.nutanix.dev/enabling-nutanix-flow-virtual-networking-on-ahv/) — AHV overlay (Geneve) under those VMs. The VLAN-backed alternative is also covered in the networking doc.
- [CAPX v1.10 getting started](https://opendocs.nutanix.com/capx/v1.10.x/getting_started/) and [cluster-api-provider-nutanix v1.10.4](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix) — `NutanixMachine.spec.subnet` is the NIC list (`maxItems: 32` in the CRD). A 2,000-node AHV cluster uses one failure domain per VLAN.
- [cluster-api-runtime-extensions-nutanix v0.41.10](https://github.com/nutanix-cloud-native/cluster-api-runtime-extensions-nutanix) — NKP's topology `Cluster`. Worker count is the sum of `spec.topology.workers.machineDeployments[].replicas`. `machineDetails.subnets` is capped at 16.
- [Cluster API v1.13.1](https://github.com/kubernetes-sigs/cluster-api/blob/v1.13.1/main.go) and [v1.10.4](https://github.com/kubernetes-sigs/cluster-api/blob/v1.10.4/main.go) controller flags — concurrency and client QPS differ between the release CAPX v1.10.4 is built against and the release CAREN v0.41.10 is built against. Write-up: [06-capi-scale-2000-nodes.md](networking/06-capi-scale-2000-nodes.md).
- [CAPX v1.10.4 `main.go`](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix/blob/v1.10.4/main.go) — `--max-concurrent-reconciles` defaults to 10 and is applied. `--rate-limiter-qps` is parsed and not passed to the controllers. The running limiter is 10 QPS and a bucket of 100.
- [MachinePool](https://cluster-api.sigs.k8s.io/tasks/experimental-features/machine-pools), [controller tuning](https://cluster-api.sigs.k8s.io/developer/core/tuning.html), [healthchecking](https://cluster-api.sigs.k8s.io/tasks/automated-machine-management/healthchecking), [autoscaling](https://cluster-api.sigs.k8s.io/tasks/automated-machine-management/autoscaling) — Cluster API book pages used for pool support, when to change flags, MachineHealthCheck, and the autoscaler annotations.
- [kube-vip architecture](https://kube-vip.io/docs/about/architecture/) and [flags](https://kube-vip.io/docs/installation/flags/) — `lb_enable` builds an IPVS service for the control-plane VIP. The default `lb_fwdmethod` is `local`, which only backends an address present on the leader. [BGP health check](https://kube-vip.io/docs/usage/bgp-health-check/) covers ECMP when every control-plane node advertises the VIP.

---

## YouTube / video references

Verified fleet / multi-cluster architecture watchlist (1–10 videos per primary vendor): [12-fleet-management-youtube.md](12-fleet-management-youtube.md). Prefer that doc over ad-hoc search; scale numbers still come from the written sources above.

Distro / flavor videos (oEmbed-verified, not fleet): [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md) (CAPI, k3s, Talos, MicroK8s). AI / confidential / sandboxing videos: [15-agentic-ai-confidential-sandboxing.md](15-agentic-ai-confidential-sandboxing.md) (KServe, confidential GPU).

Fleet **Custom Resource / CRD** map (membership, lifecycle, policy/config, app delivery per vendor): [13-fleet-management-crds.md](13-fleet-management-crds.md). Use official API refs linked there; do not invent CRD names from marketing.

---

## Document maintenance

- **Snapshot date:** August 2026  
- **Owner suggestion:** platform architecture team  
- **Refresh triggers:** major fleet quota announcements; ACM/Rancher/NKP major releases; cloud marketplace licensing changes; Kubernetes distro defaults (CNI/HA); kube-proxy default mode and the IPVS removal timeline; KServe/llm-d/CoCo/GPU Operator major releases
