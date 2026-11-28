# Telegram Bots

I wanted to check and operate the homelab from my phone without opening SSH or
exposing anything. The answer was small Telegram bots. They use long polling
(`getUpdates`), so they only make outbound HTTPS connections and need no
inbound ports.

All three are single-file Python scripts using only the standard library, so
they run as-is on Fedora, CachyOS and the Pi Zero's 32-bit Raspberry Pi OS.

| Bot | Runs on | Talks to | Main commands |
| :--- | :--- | :--- | :--- |
| [cluster-bot](../bots/cluster-bot) | Workstation (systemd user unit) | Kubernetes API via `kubectl`, as ServiceAccount `cluster-bot` | `/menu`, `/power`, `/pods [ns]`, `/top`, `/apps`, `/restart`, `/logs`, `/events`, `/nodes` |
| [docker-admin-bot](../bots/docker-admin-bot) | Host running the Compose stack | Docker CLI | `/menu`, `/webapps`, `/stats`, inline start/stop/restart/logs |
| [network-sentinel](../bots/network-sentinel) | Raspberry Pi Zero W (systemd) | `arp-scan` or `/proc/net/arp` | none: it only sends alerts |

A fourth bot, an LLM assistant that runs on the workstation, is a separate
project and not part of this repo.

```mermaid
flowchart LR
    Phone["Telegram on the phone"]
    Phone <-->|HTTPS long polling| TG["Telegram Bot API"]
    TG <--> CB["cluster-bot"] -->|kubectl as SA cluster-bot| K3s["K3s API"]
    TG <--> DB["docker-admin-bot"] -->|docker CLI| Docker["Docker Engine"]
    TG <--> NS["network-sentinel"] -->|arp-scan| LAN["Home LAN"]
```

## cluster-bot

- **`/power`**: scales every Deployment in `homelab` to 0 or 1, or toggles
  single apps (Nextcloud, Paperless, Firefly, Grafana...). This is how the
  server gets "switched off" without shutting down the node.
- **`/pods`**: status icon, ready count and restarts per pod.
- **`/top`**: CPU and memory from metrics-server.
- **`/apps`**: HTTP check of every web app, with LAN and Tailscale links.
- **`/restart`, `/logs`**: rollout restart and last log lines of a Deployment.
- **`/events`**: recent cluster events, warnings first.

Its permissions are defined in
[`k8s-manifests/cluster-bot-rbac.yaml`](../k8s-manifests/cluster-bot-rbac.yaml):
read-only for pods, events, nodes and metrics; in `homelab` it can only scale,
restart and read logs of Deployments. It cannot read Secrets or exec into
pods.

## docker-admin-bot

The same idea for the Docker Compose stack: a menu of containers with
start/stop/restart/logs buttons, links to each web UI, and host RAM, load and
disk (`/stats`). Commands are built as argument lists and run without a shell.
Container names coming back from Telegram buttons are checked against a strict
pattern first.

## network-sentinel

Runs every 60 seconds on the Pi Zero:

1. `arp-scan --localnet`, or `/proc/net/arp` if `arp-scan` is missing.
2. A MAC address that isn't in `known_devices` triggers an alert.
3. A device is reported as gone only after 10 consecutive missed scans.
   Phones drop off Wi-Fi when locked, and without this grace period the bot
   would send a "left / came back" message every few minutes.

## Common security model

- Every update is checked against `allowed_user_ids` before anything runs.
  Rejected attempts are logged.
- Tokens and IDs live in `config.json`, which is git-ignored. Only
  `config.example.json` is committed.
- No webhooks, no inbound ports.
