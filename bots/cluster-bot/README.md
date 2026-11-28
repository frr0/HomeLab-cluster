# cluster-bot

Telegram bot to check and operate the K3s cluster from the phone. Python
standard library only; it shells out to `kubectl` with argument lists (no
shell).

| Command | What it does |
| :--- | :--- |
| `/menu` | Inline keyboard with everything below |
| `/power` | Scale all `homelab` Deployments to 0 or 1, or toggle single apps |
| `/pods [namespace]` | Pod status, ready count, restarts |
| `/top` | Node and pod CPU/RAM (metrics-server) |
| `/apps` | HTTP check of every web app, with LAN and Tailscale links |
| `/restart [app]` | `kubectl rollout restart` |
| `/logs [app]` | Last log lines of a Deployment |
| `/events` | Recent cluster events, warnings first |
| `/nodes` | Node info and version |

Only Telegram user IDs listed in `allowed_user_ids` get an answer.

## Kubernetes access

The bot doesn't use the admin kubeconfig. It runs as the `cluster-bot`
ServiceAccount from
[`k8s-manifests/cluster-bot-rbac.yaml`](../../k8s-manifests/cluster-bot-rbac.yaml),
which can read pods, events, nodes and metrics, and in `homelab` only scale,
restart and read logs of Deployments.

Build a kubeconfig for it once the manifests are synced:

```bash
SERVER=https://100.64.0.10:6443
TOKEN=$(kubectl -n homelab get secret cluster-bot-token -o jsonpath='{.data.token}' | base64 -d)
kubectl -n homelab get secret cluster-bot-token -o jsonpath='{.data.ca\.crt}' | base64 -d > /tmp/ca.crt

export KUBECONFIG=~/.kube/cluster-bot.kubeconfig
kubectl config set-cluster homelab --server="$SERVER" --certificate-authority=/tmp/ca.crt --embed-certs
kubectl config set-credentials cluster-bot --token="$TOKEN"
kubectl config set-context cluster-bot --cluster=homelab --user=cluster-bot --namespace=homelab
kubectl config use-context cluster-bot
chmod 600 ~/.kube/cluster-bot.kubeconfig && rm /tmp/ca.crt

kubectl auth can-i scale deployments -n homelab   # yes
kubectl auth can-i get secrets -n homelab         # no
```

## Setup

```bash
cp config.example.json config.json   # bot token from @BotFather, your Telegram user ID
chmod 600 config.json

loginctl enable-linger "$USER"
mkdir -p ~/.config/systemd/user
cp cluster-bot.service.example ~/.config/systemd/user/cluster-bot.service
systemctl --user daemon-reload
systemctl --user enable --now cluster-bot.service
journalctl --user -u cluster-bot.service -f
```
