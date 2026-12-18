# `minecraft` Living Specifications

Desired-state contract for the PaperMC Minecraft server Helm chart (`dev` branch, ArgoCD-managed).

| Spec | Scope | Verification (via OrbStack Docker) |
| :--- | :--- | :--- |
| [server-deployment.md](./server-deployment.md) | PaperMC deployment, `longhorn-ssd` PVC, MetalLB LoadBalancer & probes | `alpine/helm lint minecraft` + `template` |
