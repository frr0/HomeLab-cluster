# Services and Ports

Versions are the ones pinned in `k8s-manifests/` and `docker/docker-compose.yml`.
Renovate keeps them current.

## Applications

| Service | Where | Image | Access |
| :--- | :--- | :--- | :--- |
| Headlamp | K3s, `kube-system` | `ghcr.io/headlamp-k8s/headlamp:v0.46.0` | `http://192.168.1.100/` (Traefik Ingress) |
| Argo CD | K3s, `argocd` | upstream install manifests | `https://192.168.1.100:30200` |
| Homepage | K3s, `homelab` | `ghcr.io/gethomepage/homepage:v2.8.0` | `:30050` |
| Nextcloud | K3s, `homelab` | `nextcloud:35.0.3-apache` | `:30080` |
| Paperless-ngx | K3s, `homelab` | `ghcr.io/paperless-ngx/paperless-ngx:3.5.1` | `:30082` |
| Redis (Paperless) | K3s, `homelab` | `redis:7.4.12-alpine` | internal |
| Firefly III | K3s, `homelab` | `fireflyiii/core:version-6.7.12` | `:30090` |
| Firefly Data Importer | K3s, `homelab` | `fireflyiii/data-importer:version-2.3.5` | `:30091` |
| MariaDB (Firefly) | K3s, `homelab` | `mariadb:10.11.20` | internal |
| Prometheus | K3s, `homelab` | `prom/prometheus:v3.16.0` | internal (`:30092` in Compose) |
| Grafana | K3s, `homelab` | `grafana/grafana:13.3.2` | `:30030` |
| Node Exporter | K3s, `homelab` (DaemonSet, host network) | `prom/node-exporter:v1.13.1` | `:9100` |
| Pi-hole | Pi Zero, native install | | `http://192.168.1.20/admin` |
| Cockpit | Server, systemd | Fedora package | `https://192.168.1.100:9090` |
| Syncthing | Server, systemd user unit | | `:8384` |
| LocalSend (`localgo`) | Server, systemd | | `:53317` |

All addresses work over Tailscale too (`100.64.0.10` for the server,
`100.64.0.20` for the Pi).

## Port map (server)

| Port | Proto | Service |
| :--- | :--- | :--- |
| 80 / 443 | TCP | Traefik (Headlamp) |
| 6443 | TCP | Kubernetes API |
| 8384 | TCP | Syncthing UI |
| 9090 | TCP | Cockpit |
| 9100 | TCP | Node Exporter |
| 22000 | TCP/UDP | Syncthing sync |
| 30030 | TCP | Grafana |
| 30050 | TCP | Homepage |
| 30080 | TCP | Nextcloud |
| 30082 | TCP | Paperless-ngx |
| 30090 | TCP | Firefly III |
| 30091 | TCP | Firefly Data Importer |
| 30092 | TCP | Prometheus (Docker Compose only) |
| 30200 | TCP | Argo CD (HTTPS) |
| 41641 | UDP | Tailscale |
| 53317 | TCP | LocalSend |
