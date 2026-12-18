# Spec: PaperMC Minecraft Server Deployment

## Scope
Single-instance PaperMC Java Edition server deployed to namespace `minecraft` on Cluster A (`192.168.100.81`) via ArgoCD, with Longhorn DR standby volume protection on Cluster B (`192.168.100.85`).

## Requirements

### REQ-MC-01: Runtime & Persistence (`templates/deployment.yaml`, `templates/pvc.yaml`)
- Runs `docker.io/itzg/minecraft-server:java25` (`versions/versions_cluster_a.yaml` & `versions_cluster_b.yaml`) with `replicaCount: 1` on Cluster A (`0` on Cluster B standby), `strategy: Recreate`, requests `500m` CPU / `2Gi` RAM, limits `3000m` CPU / `6Gi` RAM, JVM `MEMORY=4G`.
- Mounts `minecraft-data-pvc` (`20Gi`, `ReadWriteOnce`, `longhorn-ssd`) at `/data` to preserve worlds, inventories, and configs across restarts.
- TCP probes on port `25565`: liveness (`90s` initial / `20s` period / `5` failures) and readiness (`45s` / `15s` / `3`).

### REQ-MC-02: Server Defaults & Networking (`values.yaml`, `templates/service.yaml`)
- Defaults: `EULA=TRUE`, `TYPE=PAPER`, `VERSION=LATEST`, `DIFFICULTY=normal`, `MODE=survival`, `PVP=true`, `VIEW_DISTANCE=10`, `ONLINE_MODE=true`, `MAX_PLAYERS=10`, `ENABLE_RCON=false`.
- Exposes TCP `25565` via `Service` type `LoadBalancer` (currently assigned `192.168.100.33` from MetalLB `default-pool` on Cluster A, referenced by `mfdeployment/wireguard/env/values_cluster_a.yaml`).

### REQ-MC-03: Cluster B Longhorn DR Standby (`env/values_cluster_b.yaml`)
- Cluster B runs `replicaCount: 0` with `persistence.volumeName: dr-minecraft-data-pvc` (`20Gi` static Longhorn DR PV/PVC) to replicate and preserve world data across failover and failback without requiring WireGuard routing on Cluster B.

## Known Gaps
- `templates/service.yaml` does not pin `metallb.io/loadBalancerIPs: 192.168.100.33`; if the Service is recreated, MetalLB could assign a different IP from `.31–.39` and break the WireGuard `allowedTargets.minecraftIp` rule.
