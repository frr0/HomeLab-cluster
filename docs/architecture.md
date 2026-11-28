# Architecture and Hardware

A single K3s node does all the work. The other machines are clients, plus one
always-on Raspberry Pi for DNS and network monitoring. Everything talks over a
Tailscale tailnet; nothing is reachable from the Internet.

```mermaid
flowchart TD
    subgraph Phone["Phone (Android)"]
        Tele["Telegram"]
        Browser["Browser"]
    end

    subgraph Tailnet["Tailscale tailnet (WireGuard)"]
        direction TB
        subgraph Server["Server: Fedora Server 45 (100.64.0.10 / 192.168.1.100)"]
            subgraph K3s["K3s"]
                Traefik["Traefik Ingress :80"]
                Argo["Argo CD :30200"]
                Headlamp["Headlamp (kube-system)"]
                Apps["homelab namespace:\nPaperless + Redis, Firefly III + MariaDB,\nNextcloud, Homepage,\nPrometheus, Grafana, Node Exporter"]
                Backup["CronJob: MariaDB dump"]
            end
            Storage["hostPath storage\n/home/server/homelab-storage"]
            Cockpit["Cockpit :9090"]
        end
        subgraph Pi["Raspberry Pi Zero W (100.64.0.20 / 192.168.1.20)"]
            Pihole["Pi-hole (tailnet DNS)"]
            Sentinel["network-sentinel bot"]
        end
        subgraph WS["Workstation: CachyOS (100.64.0.50)"]
            Kubectl["kubectl"]
            Bots["cluster-bot, docker-admin-bot"]
        end
    end

    GitHub["GitHub: this repo"]

    Browser --> Traefik --> Headlamp
    Browser -->|NodePort| Apps
    Kubectl -->|":6443"| K3s
    Bots -->|"kubectl as SA cluster-bot"| K3s
    Tele <-->|"long polling, outbound only"| Bots
    Tele <--> Sentinel
    Argo -->|"pull + sync"| GitHub
    Argo --> Apps
    Apps --> Storage
    Backup --> Storage
    Tailnet -.->|DNS| Pihole
```

## Hardware

| Node | Hardware | OS | Addresses | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Server** (`fedora-server`) | Laptop, Intel i5-4200U (2C/4T), 16 GB DDR3L, 240 GB SSD (LVM, ext4), lid closed | Fedora Server 45 | LAN `192.168.1.100`, Tailscale `100.64.0.10` | K3s, Argo CD, all workloads, Cockpit, Tailscale exit node, storage |
| **Sentinel** (`raspberrypi`) | Raspberry Pi Zero W, ARMv6 single core, 512 MB, 32 GB microSD | Raspberry Pi OS Lite (32-bit) | LAN `192.168.1.20`, Tailscale `100.64.0.20` | Pi-hole, network sentinel bot. Always on, about 1 W |
| **Workstation** (`cachyos-thinkpad`) | ThinkPad, Ryzen 5 PRO 5650U, 16 GB, 512 GB NVMe | CachyOS | Tailscale `100.64.0.50` | Development, `kubectl`, cluster and Docker bots |
| **Phone** | Android | | Tailscale `100.64.0.60` | Telegram bots, browser access |

### Why the Pi Zero is not a cluster node

The Pi Zero W is ARMv6. K3s ships only for armv7, arm64 and amd64, and on ARMv6
it dies with `Illegal instruction`. So the Pi does the jobs that must be always
on and cheap to run (DNS, presence monitoring), and the cluster stays on the
laptop.

## Power usage

The server is off most of the time. When I need an app, I boot it. When I'm
done, the cluster bot's `/power` menu scales the `homelab` namespace to zero, or
I shut the laptop down. Workloads come back with their data because everything
lives on `hostPath`.

## Storage

Every stateful workload mounts a directory under `/home/server/homelab-storage/`:

| Path | Used by |
| :--- | :--- |
| `nextcloud/html` | Nextcloud app and data (owned by `33:33`, www-data) |
| `paperless/{data,media,consume,export}` | Paperless-ngx index, originals, inbox, exports |
| `firefly/db_data`, `firefly/upload` | MariaDB data directory, Firefly attachments |
| `backups/firefly` | Daily `mariadb-dump` output from the backup CronJob |
| `monitoring/prometheus_data`, `monitoring/grafana_data` | Prometheus TSDB, Grafana SQLite |
| `homepage/config` | Homepage YAML configuration |

Because the volumes are plain host directories, single-replica Deployments use
`strategy: Recreate`. The old pod stops before the new one starts, so two
processes never write to the same data directory.
