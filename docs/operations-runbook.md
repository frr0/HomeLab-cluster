# Operations Runbook

## Starting and stopping

The server is usually off.

```bash
# After boot: bring the apps back (or use /power in the cluster bot)
kubectl scale deploy --all -n homelab --replicas=1

# Before shutdown: stop the apps cleanly
kubectl scale deploy --all -n homelab --replicas=0
```

## Health checks

```bash
kubectl get nodes -o wide
kubectl get pods -n homelab -o wide
kubectl top nodes && kubectl top pods -n homelab
kubectl get events -A --sort-by=.lastTimestamp | tail -20
```

From the phone: `/pods`, `/top`, `/apps`, `/events` in the cluster bot.

## Changing something

1. Edit `k8s-manifests/`, check with `kubectl kustomize k8s-manifests`.
2. Open a PR. CI validates the manifests.
3. Merge. Argo CD syncs.

Don't `kubectl edit` resources that Argo CD manages: self-heal reverts the
change within minutes.

## Upgrading an app

Renovate opens a PR with the new image tag. Before merging:

- **Nextcloud** supports upgrading only one major version at a time and cannot
  be downgraded. Go 33 → 34 → 35, one merge each.
- **Paperless-ngx** and **Firefly III** run database migrations on start. Take
  a backup first (below).
- **MariaDB**: stay on the 10.11 LTS line unless I plan a real upgrade.

## Backups

| Data | How | Where |
| :--- | :--- | :--- |
| Firefly III database | `firefly-db-backup` CronJob: `mariadb-dump --single-transaction`, gzip | `homelab-storage/backups/firefly/`, 14 days |
| Paperless documents | `document_exporter` (manual, before upgrades) | `homelab-storage/paperless/export/` |
| Nextcloud | Files under `nextcloud/html/data` (app in maintenance mode while copying) | |
| Manifests and config | This Git repo | GitHub |

The server is often off at night, so the CronJob runs every 6 hours and keeps
one file per day.

Manual runs:

```bash
# Firefly database dump, right now
kubectl create job -n homelab --from=cronjob/firefly-db-backup firefly-db-backup-manual

# Paperless full export
kubectl exec -n homelab deploy/paperless-web -- document_exporter ../export
```

**Not done yet:** off-site copies. The plan is restic from
`/home/server/homelab-storage/backups` and `paperless/export` to an external
target, with a monthly restore test. Syncthing doesn't count, because it
replicates deletions and corruption as well.

### Restoring the Firefly database

```bash
kubectl scale deploy/firefly-app -n homelab --replicas=0
gunzip -c firefly-YYYY-MM-DD.sql.gz | kubectl exec -i -n homelab deploy/firefly-db -- \
  sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mariadb -u root firefly'
kubectl scale deploy/firefly-app -n homelab --replicas=1
```

## Troubleshooting

### Pod in `CrashLoopBackOff`

```bash
kubectl logs -n homelab deploy/<app> --previous
kubectl describe pod -n homelab -l app=<app>
```

Usual causes: wrong value in `homelab-secrets`, permissions on the `hostPath`
directory, or a memory limit hit during startup (look for `OOMKilled` in the
`describe` output).

### Argo CD shows `OutOfSync` or `Degraded`

Open `https://192.168.1.100:30200`, open the failing resource, read the diff or
events. Fix it in Git, never in the cluster.

### Permission denied on a `hostPath` directory

```bash
ls -ld /home/server/homelab-storage/<app>
sudo chown -R 33:33 /home/server/homelab-storage/nextcloud/html      # www-data
sudo chown -R 65534:65534 /home/server/homelab-storage/monitoring/prometheus_data
sudo chown -R 472:472 /home/server/homelab-storage/monitoring/grafana_data
```
