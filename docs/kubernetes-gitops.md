# Kubernetes and GitOps

## K3s

- Single node, K3s v1.37 with the default embedded SQLite datastore, Traefik and
  the local metrics-server.
- The TLS certificate includes the Tailscale IP as a SAN
  (`--tls-san 100.64.0.10`), so `kubectl` works from anywhere on the tailnet.
- Fedora uses the nftables backend of iptables by default. I had unreliable
  flannel rules with it and switched K3s to `iptables-legacy` through
  `alternatives`.
- Pod CIDR `10.42.0.0/16`, service CIDR `10.43.0.0/16`, NodePort range
  `30000-32767` open in firewalld.

## Repository flow

```text
bootstrap/                 applied once by hand
  argocd-application.yaml  points Argo CD at k8s-manifests/ on main
  secrets.example.yaml     template for the homelab-secrets Secret
k8s-manifests/             synced by Argo CD
  kustomization.yaml       the list of what is synced + generated ConfigMaps
  config/                  prometheus.yml, Grafana datasource
  *.yaml                   one file per app
```

Argo CD renders `kustomization.yaml`, so a file in `k8s-manifests/` that isn't
listed there is not deployed. The secret template and the `Application` itself
are kept out of the synced path on purpose:

- If Argo CD synced the secret template, `selfHeal` would keep overwriting the
  real Secret with placeholder values.
- If Argo CD managed the `argocd` namespace, deleting the `Application` (which
  has the resources finalizer) would delete Argo CD along with it.

Change workflow:

1. Edit a manifest, run `kubectl kustomize k8s-manifests` locally if in doubt.
2. Push to a branch. CI renders the kustomization and validates it with
   kubeconform, then lints YAML, Python and shell.
3. Merge to `main`. Argo CD syncs within its polling interval (about 3 minutes),
   or right away with "Refresh" in the UI.

Image versions are pinned in the manifests. Renovate opens a PR when a new
version is out, so upgrades go through the same review and CI.

## Headlamp

Headlamp runs in `kube-system` behind the default Traefik Ingress on `/`. Its
own ServiceAccount has no RBAC, because Headlamp asks each user for a token.
For everyday browsing I use the read-only `headlamp-viewer` account (built-in
`view` ClusterRole, which cannot read Secrets):

```bash
kubectl create token headlamp-viewer -n kube-system --duration=8h
```

For write actions I paste an admin token for that session only.

## Argo CD

Installed from the upstream manifests in the `argocd` namespace, with the
`argocd-server` Service switched to NodePort `30200` (see
[bootstrap/README.md](../bootstrap/README.md)). UI at `https://192.168.1.100:30200`.

## Workload conventions

Every Deployment in `k8s-manifests/` follows the same rules:

- Image pinned to an exact version, never `latest`.
- Memory requests and limits, plus CPU requests. There are no CPU limits, to
  avoid throttling on a 2-core machine where requests already shape scheduling.
- Readiness and liveness probes. Apps that check the `Host` header (Django,
  Homepage) get TCP probes. Slow first starts (Nextcloud, Paperless migrations)
  get a `startupProbe` with a 10-minute budget.
- `strategy: Recreate` for anything with a `hostPath` volume.
- `automountServiceAccountToken: false` unless the pod talks to the API.
- Non-root and `drop: [ALL]` capabilities where the image supports it
  (Prometheus, Grafana, Node Exporter, Headlamp).

## Cheatsheet: Docker Compose vs kubectl

| Task | Docker Compose | kubectl |
| :--- | :--- | :--- |
| List workloads | `docker compose ps` | `kubectl get pods -n homelab` |
| Follow logs | `docker compose logs -f <svc>` | `kubectl logs -n homelab deploy/<svc> -f` |
| Restart | `docker compose restart <svc>` | `kubectl rollout restart deploy/<svc> -n homelab` |
| Stop | `docker compose stop <svc>` | `kubectl scale deploy/<svc> -n homelab --replicas=0` |
| Start | `docker compose up -d <svc>` | `kubectl scale deploy/<svc> -n homelab --replicas=1` |
| Shell | `docker exec -it <ctr> sh` | `kubectl exec -n homelab -it deploy/<svc> -- sh` |
| Resource usage | `docker stats` | `kubectl top pods -n homelab` |
| Why did it fail? | `docker inspect <ctr>` | `kubectl describe pod -n homelab -l app=<svc>` |
