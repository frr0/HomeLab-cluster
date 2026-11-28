# Bootstrap

One-time steps that sit outside GitOps. After these, every change goes through
`k8s-manifests/` and a `git push`.

```bash
# 1. K3s (single node). The Tailscale IP is added as a TLS SAN so kubectl
#    works over the mesh without certificate warnings.
curl -sfL https://get.k3s.io | sh -s - --tls-san 100.64.0.10

# 2. Argo CD, exposed on NodePort 30200
kubectl create namespace argocd
kubectl apply -n argocd --server-side \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# strategic merge: ports are matched by "port", so only the HTTPS entry changes
kubectl patch svc argocd-server -n argocd -p \
  '{"spec":{"type":"NodePort","ports":[{"port":443,"nodePort":30200}]}}'

# 3. Secrets (never committed, see secrets.example.yaml)
kubectl create namespace homelab
cp bootstrap/secrets.example.yaml bootstrap/secrets.yaml   # edit values
kubectl apply -f bootstrap/secrets.yaml

# 4. Hand the rest over to Argo CD
kubectl apply -f bootstrap/argocd-application.yaml
```

Initial Argo CD admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
```

## Why secrets are applied by hand

It keeps the repo public without leaking anything, at the cost of one manual
step on a rebuild. The planned replacement is Sealed Secrets or SOPS + age, so
encrypted secrets can live in Git and be synced like everything else.

## Migrating a cluster that used the old layout

Before this layout, `k8s-manifests/` also contained the secret template, the
`argocd` namespace and the `Application` itself, so Argo CD managed them. They
are no longer in the synced path, and with `prune: true` Argo CD would delete
them on the next sync. Deleting the `Application` (it has the resources
finalizer) would also delete every workload.

Before merging the change, mark the three objects as "never prune":

```bash
kubectl annotate application homelab-stack -n argocd argocd.argoproj.io/sync-options=Prune=false --overwrite
kubectl annotate namespace argocd                    argocd.argoproj.io/sync-options=Prune=false --overwrite
kubectl annotate secret homelab-secrets -n homelab   argocd.argoproj.io/sync-options=Prune=false --overwrite
```

Then merge, check the diff in the Argo CD UI (the only resources it should want
to prune are the old `headlamp-admin` ServiceAccount and ClusterRoleBinding),
and re-apply the Application so it points at the kustomization:

```bash
kubectl apply -f bootstrap/argocd-application.yaml
```

After the sync, sign in to Headlamp with a `headlamp-viewer` token
(`kubectl create token headlamp-viewer -n kube-system`): the old
`headlamp-admin` token stops working.
