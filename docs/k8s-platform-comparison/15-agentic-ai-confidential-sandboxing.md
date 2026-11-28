# Agentic AI, Confidential Computing & Sandboxing on Kubernetes

**TLDR:** These are **workload and node capabilities you layer onto a Kubernetes platform**, not a new “AI distro” to replace GKE/EKS/AKS/OCP. **(1) Agentic / LLM / GPU stacks** are operators, CRDs, device plugins, and gateways (Kubeflow, KServe, vLLM, NVIDIA GPU/NIM Operators, Ray/KubeRay, Knative, OpenShift AI, Vertex/GKE, SageMaker HyperPod+EKS, Azure ML+AKS, KAITO, llm-d, Gateway API Inference Extension). **(2) Confidential computing** encrypts data **in use** (SEV-SNP / TDX / Nitro Enclaves / NVIDIA CC) — GKE Confidential Nodes, AKS CVMs & Confidential Containers, EKS+Nitro Enclaves, CNCF Confidential Containers (CoCo). **(3) Sandboxing** isolates untrusted code from the host kernel (gVisor, Kata, Firecracker, Wasm, seccomp/AppArmor/SELinux, user namespaces). **Hype:** “K8s built for AI,” agentic MCP operators, Wasm-as-universal-runtime. **Production-ready (with caveats):** GPU Operator, vLLM/KServe, hyperscaler AI+K8s integrations, GKE Sandbox, AKS Pod Sandboxing, OpenShift sandboxed containers, user namespaces (stable in recent Kubernetes). **Fleet:** GPU SKUs, TEE hardware, and RuntimeClasses **do not roll out uniformly** across 100s of clusters — partition node pools and hubs.

**Research snapshot:** August 2026. Do not treat talk slides as SLAs. Citations: [sources.md](sources.md).

---

## Two distinctions that prevent bad RFPs

| Phrase | What it actually means | Examples |
| --- | --- | --- |
| **AI platform on Kubernetes** | ML/LLM lifecycle **as workloads** on a normal distro/managed K8s | Kubeflow, KServe, NVIDIA NIM Operator, OpenShift AI, Vertex training on GKE, Azure ML extension on AKS |
| **Kubernetes distro built for AI** | Rare. Usually **marketing** for GPU-ready node images, operators, or a scheduler (Run:ai) — still Kubernetes underneath | NVIDIA GPU Operator + Run:ai on **your** cluster; SageMaker HyperPod **worker nodes** attached to **EKS** |

There is **no** widely adopted “agentic Kubernetes distro.” Agents run as Pods, Jobs, or inference Services; isolation is RuntimeClass + policy.

---

## 1. Agentic AI / LLM / GPU / ML on Kubernetes

### How this attaches to Kubernetes

| Mechanism | Used by |
| --- | --- |
| **Device plugin / CDI** | NVIDIA GPUs (`nvidia.com/gpu`), HyperPod/EKS accelerators |
| **Operators + CRDs** | GPU Operator `ClusterPolicy`; NIM `NIMService`/`NIMCache`; KServe `InferenceService` / `LLMInferenceService`; KubeRay `RayCluster`/`RayJob`; KAITO `Workspace`; MCP `MCPServer` (early) |
| **RuntimeClass** | Sandboxed inference (gVisor/Kata) — §3 |
| **Gateway API / Inference Extension** | Model-aware routing; GKE Inference Gateway; llm-d router / EPP |
| **Cluster extensions** | Azure ML Kubernetes extension; GKE Ray add-on |

### Stack map (problem → maturity → fleet)

Maturity labels are **judgement from public docs**, not certifications: **Prod** = widely documented GA/production paths; **Incubating** = CNCF incubating or equivalent; **Early** = alpha/preview/sandbox; **Hype** = name-dropping without a stable K8s product surface.

| Technology | Problem it solves | Maturity | K8s attachment | Fleet (100s of clusters) |
| --- | --- | --- | --- | --- |
| **NVIDIA GPU Operator** | Drivers, toolkit, device plugin, MIG/time-slicing on nodes | **Prod** | Helm `ClusterPolicy`; NFD | Roll via GitOps **per GPU node pool**; driver/OS SKU drift is the real limit |
| **vLLM** | High-throughput LLM serving | **Prod** (engine) | Deployment/Helm; KServe runtime; NIM backend | Image + GPU class + model cache PVC **per cluster**; not a fleet CRD |
| **KServe** | Unified predictive + generative inference CRDs | **Incubating (CNCF, 2025)** | `InferenceService`; Standard vs Knative; `LLMInferenceService` + llm-d | Operator + Gateway API per cluster; Knative vs Standard **must be consistent** in a paved road |
| **Kubeflow** | Training/pipelines/notebooks platform | **Incubating (CNCF)** | Many operators (Training Operator, notebooks, …) | Heavy; often **regional AI hubs**, not every edge cluster |
| **NVIDIA NIM + NIM Operator** | Packaged inference microservices + cache | **Prod** (NVIDIA docs; needs GPU Operator, NGC auth) | `NIMCache`, `NIMService`; optional KServe | NGC keys, model cache storage, GPU quota — **hard to air-gap uniformly** |
| **Ray / KubeRay** | Distributed Python (train/serve/tune) | **Prod** on K8s via KubeRay | `RayCluster`, `RayJob`; GKE Ray add-on; RHOAI | Head+worker footprint; use **Kueue** for fair-share; not for tiny edge |
| **Knative** | Scale-to-zero / serverless | **Incubating** | Knative Service; KServe serverless mode | Extra mesh/serverless operators; **conflicts** with some Gateway API llm-d paths on OpenShift AI (use KServe RawDeployment there) |
| **OpenShift AI (RHOAI)** | Enterprise ML platform **on OCP** | **Prod** (Red Hat product) | KServe, KubeRay, Kueue, Training Operator | Follows **OCP+ACM** fleet; disconnected docs exist. **AI platform**, not a distro. |
| **GKE + Vertex / Autopilot** | Managed K8s **or** fully managed ML | **Prod** | GPUs/TPUs in manifests; **GKE Inference Gateway**; Ray on GKE; Vertex when you do **not** want to run the platform | GKE Fleet for clusters; Vertex is **out of cluster**. Autopilot: request accelerators in the Pod/ComputeClass |
| **SageMaker HyperPod + EKS** | Resilient large training/inference **nodes** | **Prod** (AWS) | **1:1** EKS control plane ↔ HyperPod workers in a VPC | **Not** “install HyperPod on every cluster”; dedicated AI islands |
| **Azure ML + AKS / Arc** | Train/deploy using K8s compute | **Prod** | Azure ML **cluster extension** + attach workspace; Arc for outside Azure | Extension + identity per cluster; Arc helps hybrid **attach** |
| **NVIDIA Run:ai** | GPU scheduling, quotas, multi-tenant AI ops | **Prod** (NVIDIA AI Enterprise / Run:ai docs) | Control plane (SaaS **or** self-hosted) + cluster agents | Self-hosted can be air-gapped (NVIDIA docs). SaaS plane = connectivity. **Scheduler on K8s**, not a distro. |
| **KAITO** | Declare model + GPU SKU; provision + vLLM | **Early/prod-adjacent** (open-source operator; Karpenter integration) | `Workspace`, InferenceSet; Gateway API Inference Extension | Needs **Karpenter-style** node provisioning — cloud-shaped, not every on-prem fleet |
| **Gateway API Inference Extension** | Model-aware LB, criticality, prefix/KV-aware picking | **Official K8s project** (WG-Serving / SIG-Network); EPP reference is for **conformance** | `InferencePool` + ext-proc; production EPP: **llm-d-router** | Gateway implementation must support ext-proc; **per-cluster** gateways |
| **llm-d** | Distributed inference: prefix routing, prefill/decode split, well-lit paths | **Early-to-emerging prod** (open-source; KServe integration docs 2026) | Router/EPP + vLLM/SGLang; KServe `LLMInferenceService` | Recipe-heavy; pin versions; treat as **AI-hub** capability |
| **MCP on Kubernetes** | Run Model Context Protocol servers as cluster workloads for agents | **Early** | **MCP Lifecycle Operator** (`mcp.x-k8s.io`, **v1alpha1**); ToolHive operator; OpenDataHub `MCPServer` | **Do not** fleet-mandate. Alpha APIs will change. RBAC blast radius of cluster-admin MCP tools is a **security** issue |

### Cloud “AI + K8s” — what to remember

- **Vertex AI** vs **GKE**: Google documents Vertex as fully managed MLOps; GKE when you need control, portability, custom kernels, large-scale inference (including **GKE Inference Gateway**). Autopilot still **is GKE**, not Vertex.
- **SageMaker** vs **EKS**: HyperPod can be Slurm **or** EKS-orchestrated. EKS path = you keep kubectl; HyperPod supplies resilient GPU/Trainium workers.
- **Azure ML** vs **AKS**: Attach AKS or **Arc-enabled** clusters; the ML **extension** (including inference router `azureml-fe`) is the glue — not a different Kubernetes API.

### Agentic AI (honest scope)

“Agentic” systems are **applications** (planners, tools, memory) that **call** models. On Kubernetes that usually means:

1. Inference (KServe/vLLM/NIM) + GPU nodes  
2. Tool servers (often MCP) with **tight RBAC**  
3. Sandboxing (§3) for untrusted tool execution  
4. Optional confidential GPUs (§2) for model IP  

**kubernetes-sigs/mcp-lifecycle-operator** is a **real** SIG-adjacent operator (alpha). **ToolHive** is a **real** project with an `MCPServer` CRD used on OpenShift. Neither is a fleet standard in 2026.

---

## 2. Confidential computing on Kubernetes

**Problem:** Protect data **in use** (and often attest the TCB) so host admins, hypervisors, or other tenants cannot read plaintext memory. Complements encryption at rest/in transit.

**Not the same as sandboxing:** Confidential computing uses **hardware TEEs**. Kata without a TEE is VM isolation, not memory encryption.

### Building blocks

| Layer | What | K8s attachment |
| --- | --- | --- |
| **CPU TEE** | AMD **SEV-SNP**, Intel **TDX**, IBM Secure Execution | Node SKU / Confidential VM; or CoCo RuntimeClass (`kata-qemu-snp`, `kata-qemu-tdx`) |
| **NVIDIA CC** | GPU in CC mode; Hopper **PPCIE** for multi-GPU; attestation | GPU Operator **cc-manager**, Kata GPU RuntimeClasses, `nvidia.com/pgpu` |
| **CoCo (CNCF)** | Pod in confidential VM + **Trustee** attestation/KBS | Helm chart (operator **deprecated**); RuntimeClass per TEE |
| **Nitro Enclaves** | Isolated enclave **inside** an EC2 parent (no persistent disk/network by default) | **Device plugin** DaemonSet; `aws.ec2.nitro/nitro_enclaves` (+ hugepages) — **app split**, not drop-in Pod encryption |

### Hyperscaler / platform offerings

| Offering | Problem | Maturity | Attachment | Fleet |
| --- | --- | --- | --- | --- |
| **Confidential GKE Nodes** | Node memory encryption via Confidential VM (SEV / SEV-SNP / TDX per [GKE docs](https://cloud.google.com/kubernetes-engine/docs/how-to/confidential-gke-nodes)) | **GA** (feature set varies by machine series) | Cluster-wide, node pool, or **ComputeClass** (workload-level). Autopilot: **cluster-level only** | Enable per fleet cluster; hardware availability **per region** |
| **AKS Confidential VMs** | Whole node CVM (e.g. DCasv5) | **GA** (SKU/OS limits) | Node pool `--node-vm-size` CVM. **Incompatible** with FIPS, ARM64, Trusted Launch, **Pod Sandboxing**, Windows | Separate node pools; cannot convert in place |
| **AKS Confidential Containers** | Pod-level SEV-SNP (preview docs) | **Preview** (treat as such until your SKU says GA) | Kata + Azure Linux + CVM sizes; distinct from Pod Sandboxing | Preview ≠ 100-cluster mandate |
| **EKS + Nitro Enclaves** | Isolate secrets/crypto from the parent instance | **Prod** (AWS) | Enclave-enabled nodes + [device plugin](https://docs.aws.amazon.com/enclaves/latest/user/kubernetes.html) | DaemonSet easy; **application architecture** is not. CoCo-on-AWS **cloud-api-adaptor: under development** per CoCo overview |
| **EKS “confidential nodes” like GKE** | Drop-in SNP/TDX node type | **Not a native EKS product name** in AWS K8s docs reviewed | EC2 SNP/TDX exist at VM layer — wire yourself; don’t assume GKE-like checkbox | — |
| **OpenShift sandboxed + CoCo patterns** | Kata + optional TEE/peer-pods | Product + validated patterns | `KataConfig`; `runtimeClassName: kata` or peer-pod `kata-remote` | ACM can fan out Operators; **TEE hardware still local** |
| **NVIDIA Confidential Containers RA** | GPU-accelerated AI inside TEE | Documented RA; GPU Operator support **limited** (containerd; install-time caveats in GPU Operator CC page) | `kata-qemu-nvidia-gpu-snp` / `-tdx`; node label `nvidia.com/cc.mode=on\|off\|ppcie` | Dedicated CC GPU clusters, not mixed with vanilla GPU on same node (NVIDIA: all GPUs on host same CC mode) |

CoCo hardware (bare metal, from [confidentialcontainers.org](https://confidentialcontainers.org/docs/overview/)): Intel TDX, AMD SEV-SNP, IBM SE — with attestation. Cloud table includes Azure SNP/TDX, GCP SNP, others **under development** (AWS, GCP TDX). **Do not invent extra cloud names.**

---

## 3. Sandboxing / isolation

**Problem:** Shared-kernel containers are a thin boundary. Sandboxing adds a **userspace kernel**, **microVM**, or **Wasm** boundary. Linux **seccomp / AppArmor / SELinux** and **user namespaces** are cheaper first layers.

### RuntimeClass (the K8s API)

Pods select a handler: `spec.runtimeClassName: gvisor | kata | kata-vm-isolation | …`  
Official: [RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/).

### Comparison

| Technology | Problem | Maturity | Attachment | Fleet |
| --- | --- | --- | --- | --- |
| **seccomp / AppArmor / SELinux** | Restrict syscalls / MAC | **Prod** (kernel + K8s `securityContext`) | `seccompProfile`, `appArmorProfile`, `seLinuxOptions` | Policy-as-code (PSA/Kyverno) **does** fan out to 100s of clusters |
| **User namespaces** | Map container root ≠ host root | **Stable** in Kubernetes **v1.36** docs (`hostUsers: false`; default on). Needs containerd 2.0+ or CRI-O 1.25+ | Pod spec, not RuntimeClass | Easy GitOps; **node runtime versions** must match |
| **gVisor (`runsc`)** | Userspace Linux ABI; shrink host syscall surface | **Prod** at Google (GKE Sandbox, Cloud Run gen1). Syscall gaps exist | RuntimeClass `gvisor`; GKE: Autopilot per-pod, Standard node pool sandbox | GKE: checkbox. Elsewhere: node install of runsc — **image/OS channel** |
| **GKE Sandbox** | Managed gVisor | **Prod** | `runtimeClassName: gvisor`; GPU/TPU paths documented | Per cluster/node pool; keep a non-sandbox pool for system pods (Standard) |
| **Kata Containers** | Each pod ≈ lightweight VM + own kernel | **Prod** (OpenInfra) | RuntimeClass; QEMU / Cloud Hypervisor / Firecracker VMM | Needs nested virt or bare metal KVM; **not** every VM SKU |
| **AKS Pod Sandboxing** | Managed Kata on Azure Linux + Hyper-V | **Prod** (K8s ≥1.27; AzureLinux; nested virt VM size) | `runtimeClassName: **kata-vm-isolation**`; `--workload-runtime KataVmIsolation` | **Cannot combine** with CVM node pools (AKS CVM limitations) |
| **OpenShift sandboxed containers** | Supported Kata on OCP | **Prod** (Operator + `KataConfig`) | `runtimeClassName: **kata**` | OperatorHub + ACM; RHCOS extensions |
| **Firecracker / firecracker-containerd** | Minimal microVMs (Lambda/Fargate lineage) | **Prod** as VMM; **K8s is DIY** (Kata can use Firecracker as VMM) | Not a core K8s feature; containerd integration is extra | Poor default for heterogeneous enterprise fleets |
| **SpinKube** | Spin/Wasm apps as K8s workloads | **CNCF Sandbox** (accepted Jan 2025) | Spin Operator CRDs + containerd shim + Runtime Class Manager; **AKS docs exist** | Shim install on **labeled nodes**; Wasm ≠ lift-and-shift containers |
| **wasmCloud** | Distributed Wasm actors; optional K8s operator | **CNCF project**; operator donated | Operator/CRDs to run wasmCloud **on** K8s | Complementary platform — don’t assume it replaces Deployments |
| **Krustlet** | Wasm kubelet (`wasm32-wasi`) | **Archived (CNCF, 2024)**; GitHub: **not maintained** | Historical only | **Do not deploy** |

**Defense in depth (typical paved road):** PSA Restricted + `RuntimeDefault` seccomp + user namespaces where compatible → add **gVisor or Kata** for untrusted/multi-tenant/agent tool runners → add **TEE/CoCo** only where the threat model includes **infrastructure admin / hypervisor**.

---

## Hype vs production-ready (blunt)

| Claim | Reality |
| --- | --- |
| “We need an AI Kubernetes distro” | You need **GPU Operator + serving stack + quota (Kueue/Run:ai)** on a distro you already operate ([14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md)) |
| “MCP on every cluster” | Alpha operators; treat as **lab** until APIs stabilize |
| “Wasm replaces containers for agents” | SpinKube/wasmCloud are **real but sandbox-maturity**; most agents still OCI |
| “Confidential = sandboxing” | Different threat models; AKS even **forbids combining** CVM pools with Pod Sandboxing |
| “CoCo on all three clouds, GA, identical” | **False.** GKE nodes GA; AKS confidential **containers** preview; AWS CoCo adaptor **under development**; Nitro Enclaves ≠ SNP nodes |
| “Inference Gateway is one Google product” | **GKE Inference Gateway** is Google’s implementation; **Gateway API Inference Extension** is the upstream project; **llm-d-router** is a production-oriented EPP |
| “User namespaces need RuntimeClass” | **No** — `hostUsers: false` is independent |

---

## Fleet implications (100s of clusters)

1. **Hardware partitioning:** GPU, TDX/SNP, nested virt, and NVIDIA CC **SKUs are regional and scarce**. Design **AI hubs** and **TEE islands**, not “every ROBO site.”
2. **Operators are cluster-local:** GPU Operator, KServe, NIM, KubeRay — GitOps them like any addon; **watch CRD count and version skew** (Rancher even documents CRD pressure in scale docs).
3. **RuntimeClass names differ:** `gvisor` (GKE), `kata-vm-isolation` (AKS), `kata` (OpenShift), `kata-qemu-tdx` (CoCo). Policy must be **platform-aware**.
4. **Secrets and NGC/HF tokens** in air-gap: NIM/vLLM model pulls fail first — same lesson as [08-hybrid-onprem-reality.md](08-hybrid-onprem-reality.md).
5. **Knative vs Gateway API:** OpenShift AI documents KServe Serverless **incompatible** with Gateway API used for llm-d distributed inference — pick one paved road.
6. **HyperPod / Vertex / Azure ML** optimize **one cloud’s AI island**, not a 10k-cluster CNCF fleet.

---

## Learning path

### Official docs (by track)

**AI / GPU**

- [KServe](https://kserve.github.io/website/docs/intro) · [CNCF incubating announcement](https://www.cncf.io/blog/2025/11/11/kserve-becomes-a-cncf-incubating-project/)
- [vLLM on Kubernetes](https://docs.vllm.ai/en/stable/deployment/k8s/) · [vLLM + KServe](https://docs.vllm.ai/en/latest/deployment/integrations/kserve/)
- [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html) · [NIM Operator](https://docs.nvidia.com/nim-operator/latest/install.html)
- [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/) · [llm-d](https://llm-d.ai/) · [llm-d-router](https://github.com/llm-d/llm-d-router)
- [KAITO](https://kaito-project.github.io/kaito/docs/)
- [GKE AI/ML](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning) · [Autopilot](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-overview)
- [SageMaker HyperPod + EKS](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-eks.html)
- [Azure ML Kubernetes compute](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-attach-kubernetes-anywhere?view=azureml-api-2)
- [OpenShift AI distributed workloads](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.4/html-single/working_with_distributed_workloads/working_with_distributed_workloads)
- [NVIDIA Run:ai](https://docs.nvidia.com/run-ai/index.html)
- MCP (early): [MCP Lifecycle Operator](https://mcp-lifecycle-operator.sigs.k8s.io/guides/quickstart/) (alpha)

**Confidential**

- [Confidential GKE Nodes](https://cloud.google.com/kubernetes-engine/docs/how-to/confidential-gke-nodes)
- [AKS Confidential VMs](https://learn.microsoft.com/en-us/azure/aks/use-cvm) · [Confidential Containers on AKS (preview)](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-containers-on-aks-preview)
- [Nitro Enclaves + EKS](https://docs.aws.amazon.com/enclaves/latest/user/kubernetes.html)
- [Confidential Containers overview](https://confidentialcontainers.org/docs/overview/)
- [NVIDIA Confidential Containers RA](https://docs.nvidia.com/datacenter/cloud-native/confidential-containers/latest/overview.html)

**Sandboxing**

- [GKE Sandbox](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/sandbox-pods) · [how-to](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/sandbox-pods)
- [AKS Pod Sandboxing](https://learn.microsoft.com/en-us/azure/aks/use-pod-sandboxing)
- [OpenShift sandboxed containers](https://docs.redhat.com/en/documentation/openshift_container_platform/4.11/html-single/sandboxed_containers_support_for_openshift/index) (pin your OCP version)
- [User namespaces](https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/) · [security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [gVisor Kubernetes](https://github.com/google/gvisor/blob/master/g3doc/user_guide/quick_start/kubernetes.md)
- [SpinKube](https://www.spinkube.dev/docs/overview/) · [SpinKube on AKS](https://learn.microsoft.com/en-us/azure/aks/deploy-spinkube)
- Krustlet: [CNCF archived](https://www.cncf.io/projects/krustlet/)

### Verified videos (YouTube oEmbed, Aug 2026)

| Track | Title | Channel | URL |
| --- | --- | --- | --- |
| KServe / GenAI | Project Lightning Talk: Evolving KServe… | CNCF | https://www.youtube.com/watch?v=kE6lNBA56vM |
| KServe | KServe Next: Advancing Generative AI Model Serving | CNCF | https://www.youtube.com/watch?v=vbRpeUDN4TQ |
| Confidential + GPU | Hands-On with Confidential VMs, Containers, and GPUs | FINOS (Red Hat speakers) | https://www.youtube.com/watch?v=oZsJypz-H_Q |

**Thin video coverage:** NIM Operator day-2, KAITO, mcp-lifecycle-operator, GKE Inference Gateway internals, Nitro Enclaves on EKS — **prefer official docs**. Older Anthos/gVisor talks exist but brand-rename; use current GKE Sandbox docs.

---

## Thin / unverified areas

| Item | Status |
| --- | --- |
| llm-d **CNCF** project level | Cite [llm-d.ai](https://llm-d.ai/) and KServe integration articles; **do not assume graduation** |
| AKS Confidential Containers **GA date** | Public Learn page used here is **preview**-framed — re-check before rollout |
| CoCo Helm vs operator | Charts repo: operator **deprecated**; use current CoCo Helm |
| NVIDIA CC + GPU Operator **upgrade** of existing clusters | GPU Operator CC page: support **limited to initial install** in the version reviewed — verify latest |
| “EKS Confidential GKE-equivalent nodes” | **Not documented** as a named EKS feature in sources used |
| MCP operators in production at fleet scale | **Alpha / community** — no pack recommendation |
| Numerical GPU/TEE overhead % | **Not invented** — benchmark your models |

Distro chooser: [14-kubernetes-flavors-distros.md](14-kubernetes-flavors-distros.md). Fleet architecture: [10-fleet-management-architecture.md](10-fleet-management-architecture.md).
