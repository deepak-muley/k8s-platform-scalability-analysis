# Scalability Analysis

Repository for scalability and platform decision-support materials.

## Kubernetes platform comparison (fleet-scale)

Start at [`docs/k8s-platform-comparison/README.md`](docs/k8s-platform-comparison/README.md).

Terms used in these notes (rack unit, out-of-band, CIDR, and the platform names) are defined in [`docs/k8s-platform-comparison/glossary.md`](docs/k8s-platform-comparison/glossary.md).

Interactive summary canvas (open beside chat in Cursor):  
[`platform-comparison.canvas.tsx`](/Users/deepak/.cursor/projects/Users-deepak-go-src-github-com-deepak-muley-scalability-analysis/canvases/platform-comparison.canvas.tsx)

## One 2,000-node cluster: switches and IP

VLAN, VXLAN, leaf-spine, and BGP, then the reference fabric for 2,000 bare-metal servers, and the same node count as VMs (AHV, KVM, or EC2) with Cilium:  
[`docs/k8s-platform-comparison/networking/README.md`](docs/k8s-platform-comparison/networking/README.md)

Picture view of that design:  
[`networking-2000-node-cluster.canvas.tsx`](/Users/deepak/.cursor/projects/Users-deepak-go-src-github-com-deepak-muley-scalability-analysis/canvases/networking-2000-node-cluster.canvas.tsx)
