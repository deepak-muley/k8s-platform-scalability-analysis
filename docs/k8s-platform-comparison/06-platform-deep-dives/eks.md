# EKS (+ Anywhere / Connector / Capabilities)

**TLDR:** Best when **AWS is strategic**. There is **no GKE/AKS-style Fleet Manager product**; scale comes from **Organizations + quotas + EKS Capabilities (Argo CD, ACK, kro)** and optional **EKS Anywhere** on-prem. Connector is for **visibility**, not a 1k/10k fleet control plane (default registered cluster quota is **10**/region).

---

## Positioning

Amazon Elastic Kubernetes Service is AWS’s managed Kubernetes. Adjacent products:

| Product | Role |
| --- | --- |
| **EKS** | Managed control plane in AWS regions / Outposts / hybrid nodes |
| **EKS Anywhere** | Customer-managed clusters on vSphere, bare metal, Nutanix, CloudStack, Snow; CAPI-based; air-gap capable |
| **EKS Connector** | Agent to register external clusters in EKS console |
| **EKS Capabilities** | Managed **Argo CD**, **ACK**, **kro** in AWS control plane for GitOps + AWS resource orchestration |

## Deployment models

| Model | Support |
| --- | --- |
| Cloud managed | EKS (+ Auto Mode / Fargate options evolving) |
| On-prem | EKS Anywhere; EKS Hybrid Nodes |
| Edge | Snow, Local Zones, Wavelength, Anywhere |
| Hybrid visibility | Connector |

## Quotas that matter (defaults; many adjustable)

From [AWS general reference – EKS](https://docs.aws.amazon.com/general/latest/gr/eks.html):

| Quota | Default |
| --- | --- |
| Clusters per region | **100** |
| Registered clusters (Connector) | **10** |
| Managed node groups / cluster | 30 |
| Nodes per managed node group | 450 |
| EKS Anywhere Enterprise Subscriptions | 10 |

Also watch VPC/ENI/EC2 throttling at large node counts ([EKS best practices – quotas](https://aws.github.io/aws-eks-best-practices/scalability/docs/quotas/)).

## Fleet / multi-cluster pattern (recommended)

```
AWS Organizations
  └── Hub account: EKS + Argo CD Capability (+ ACK/kro)
        ├── Spoke EKS accounts/regions (ApplicationSets)
        └── Optional: Anywhere clusters (GitOps + Connector for view)
```

Do **not** equate Connector registration limits with fleet management capacity.

## Scale guidance

| Target | Approach |
| --- | --- |
| 100 | Few accounts; one Argo hub; raise quotas early |
| 1,000 | Multi-account; multiple hubs by region; Automation for cluster create |
| 10,000 | Account vending + many GitOps hubs; Anywhere fleets regionalized; heavy platform engineering |

## GitOps / policy / security

- Managed Argo CD Capability for multi-cluster deploy.
- ACK for AWS resources as K8s objects; kro for composed APIs.
- Security via IAM, Pod Identity, GuardDuty, policy-as-code DIY (no single ACM equivalent).

## Networking / mesh / obs

- ALB/NLB controllers, VPC CNI, optional mesh products.
- CloudWatch / AMP / ADOT common.

## Catalogs

- EKS add-ons, AWS Marketplace, Helm, private ECR.

## Licensing / ops themes

- EKS CP hourly + compute.
- Anywhere: you own CP; optional **Enterprise Subscription** for support/add-ons.
- Capabilities reduce self-managed Argo toil—confirm current pricing/GA terms.

Architecture / management-plane scale vs other vendors: [10-fleet-management-architecture.md](../10-fleet-management-architecture.md). Fleet CRDs/CRs (Capabilities Argo/ACK/kro + CAPI): [13-fleet-management-crds.md](../13-fleet-management-crds.md).

## Gaps / validate in PoC

- No published “N clusters per Argo CD Capability” hard limit found in public docs—test ApplicationSet scale.
- Connector is not a substitute for ACM/Rancher-style lifecycle.
- Anywhere support matrix per infrastructure provider.
