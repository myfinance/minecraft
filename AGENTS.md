# `minecraft` — Agent Guide

## Overview
Standalone GitOps Helm chart repository (branch `dev`) for the PaperMC Minecraft Java Edition server running on Raspberry Pi 5 k3s (namespace `minecraft`), automatically synced by ArgoCD (registered in `../infrastructure/roles/argocd/defaults/main.yml`).

## Key Structure & Values Hierarchy
Follows the same 3-layer Helm values convention as `mfdeployment`:
- `minecraft/Chart.yaml` — Helm chart metadata (`minecraft` v1.0.0, PaperMC).
- `minecraft/values.yaml` — Default server settings (`type: PAPER`, `version: LATEST`, `memory: 4G`, `difficulty`, `mode`, `pvp`, `maxPlayers`, `ops`, `whitelist`, `LoadBalancer` on port `25565`, `20Gi` PVC on `longhorn-ssd`).
- `minecraft/env/values_cluster_a.yaml` — Cluster A overrides (`master_ip: 192.168.100.81`, `replicaCount: 1`).
- `minecraft/env/values_cluster_b.yaml` — Cluster B DR standby overrides (`master_ip: 192.168.100.85`, `replicaCount: 0`, static `volumeName: dr-minecraft-data-pvc`).
- `minecraft/versions/versions_cluster_a.yaml` & `versions_cluster_b.yaml` — Container image tag (`docker.io/itzg/minecraft-server:java25`).
- `minecraft/templates/` — `deployment.yaml`, `service.yaml` (MetalLB LoadBalancer at `192.168.100.33:25565`), `pvc.yaml` (`minecraft-data-pvc`).

## Guardrails
- Always use `--kubeconfig ~/.kube/config-k3s` for read-only `kubectl` checks; never run `kubectl apply` directly.
- World data and player inventories live on the `longhorn-ssd` PVC (`minecraft-data-pvc`) — avoid destructive PVC changes.

## Validation & Testing
- Currently **no CI/CD pipeline or automated tests** in this repo.
- `helm` is **not installed locally** on the MacBook — run it via Docker on OrbStack (`alpine/helm`) before pushing to `dev`:
  ```bash
  docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm lint minecraft \
    -f minecraft/values.yaml -f minecraft/env/values_cluster_a.yaml -f minecraft/versions/versions_cluster_a.yaml
  docker run --rm -v "$(pwd):/apps" -w /apps alpine/helm template minecraft minecraft \
    -f minecraft/values.yaml -f minecraft/env/values_cluster_a.yaml -f minecraft/versions/versions_cluster_a.yaml > /dev/null
  ```

## Specs & Maintenance
- **Living Specifications:** See [specs/README.md](./specs/README.md) and [specs/server-deployment.md](./specs/server-deployment.md).
- Update `specs/*.md`, this `AGENTS.md`, and `README.md` whenever server settings, cluster values, image versions, or networking/storage configuration change.
