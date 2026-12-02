# Rebuilding olympians from scratch

The order of operations to recreate the whole cluster: new VMs, the platform from this repo's
Makefiles, then Argo CD, which deploys everything else from the olympians/gitops repo. Each step
names the document with the details. Written 2026-12-02; not yet rehearsed end to end.

| Layer | Lives in | Installed by |
| --- | --- | --- |
| VMs, Talos, Kubernetes | `../proxmox-talos` (Terraform) | `make apply` |
| Platform: Cilium, CRDs, storage, ingress, certificates, secrets, PostgreSQL, Pocket ID, Forgejo, Argo CD | this repo | `make` targets, in order |
| Everything else: monitoring, Harbor, cloudflared, Karpenter, OpenCost, cost-centers, the brietzke.me site and MiroTalk, Argo CD's own monitoring | `olympians/gitops` | Argo CD's root Application |

## What survives a rebuild, and what doesn't
**Outside the cluster, kept:**
- Proxmox and its Ceph cluster (pools `pool-ssd`, `pool-hdd`, the cephx users ceph-external uses), VM template **9999**, and Karpenter's templates (VMs 1000–1002).
- Bitwarden Secrets Manager: every secret the cluster uses, including Pocket ID's `ENCRYPTION_KEY`, Harbor's internal secrets and the Argo CD OIDC client.
- Cloudflare: DNS, the `olympians` tunnel and its routes, and the DNS-01 API token.
- Backblaze B2: cluster00's base backups and WAL archive (`s3://bbrietzke-backups/kube-olympians/postgresql/<serverName>/`).
- GitHub copies of `olympians/gitops`, `proxmox-talos` and this repo (once set up; see "Before you start").

**On the old cluster's volumes, lost** (PVCs aren't reattached to a new cluster):
- **Forgejo's git repositories**, including `olympians/gitops` and `brietzke-me/website`. Only Forgejo's *database* is backed up (in cluster00).
- **Harbor's image layers**, including the brietzke.me site image. Harbor's database is in cluster00.
- Prometheus history and Alertmanager silences; Grafana's local state (dashboards come back from git).
- cluster00 itself, unless restored from B2 (step 4).

## Before you start
- **Tools:** terraform, talosctl, kubectl, helm, kustomize, jq, python3, git.
- **`../proxmox-talos/values.tfvars`** with the Proxmox API token (from `values.tfvars.example`). For a fresh build set `worker_count = 2`, `retired_workers = []`, `node_host_overrides = {}`.
- **`external-secrets/base/bitwarden.env`** with the Bitwarden machine-account token (git-ignored; `external-secrets/README.md`).
- **A copy of `olympians/gitops`** outside Forgejo: the GitHub repo, or a local clone (`../olympians-gitops`). Argo CD reads it from Forgejo, and the new Forgejo starts without it (step 6). Same for `brietzke-me/website` if you want the site back.
- **Decide on cluster00:** restore from B2 (recommended), or start empty. See step 4.
- **LAN DNS** (OpenWRT): `harbor.faultycloud.xyz` → `192.168.3.200`, `git-ssh.faultycloud.xyz` → `192.168.3.201`, and the `*.faultycloud.xyz` names → `192.168.3.200`. These IPs are pinned, so the records don't change.

## 1. VMs and Talos (`../proxmox-talos`)
```sh
cd ../proxmox-talos
make destroy                   # only if the old VMs still exist (always prompts)
make init && make plan && make apply
make kubeconfig-merge          # context admin@olympians, which every target here uses
kubectl --context admin@olympians get nodes   # NotReady until Cilium: expected
```
Details: `../proxmox-talos/README.md`. The Terraform state is new after a destroy, so the new
cluster has new Talos PKI and join tokens.

## 2. Platform (`make helm`)
```sh
make helm          # or: make install (kustomize where possible)
make worker-roles
```
In order: Cilium (CNI, LB IP pool, L2) → **prometheus-crds** (so the components below can ship
monitors before Prometheus exists) → external-snapshotter → ceph-external operator → Traefik
(HTTP only) → cert-manager → external-secrets (+ the Bitwarden store) → ceph-external
StorageClasses → the DNS-01 ClusterIssuer → the CloudNativePG operator and Barman Cloud plugin.
Every target waits for what it created. Details and per-component waits: `COMPONENTS.md`,
"Order".

## 3. HTTPS on the LAN Gateway
```sh
make -C traefik postCertManager
```
Switches `traefik-gateway` to HTTPS for `faultycloud.xyz` / `*.faultycloud.xyz` (Let's Encrypt
DNS-01) and adds the `traefik-public` Gateway for `brietzke.me`, reached only through the tunnel.

## 4. cluster00 (`postgresql/`)
Forgejo, Harbor and Pocket ID keep their data here, so this decides how much comes back.

- **Restore from B2 (recommended).** Before the first `make -C postgresql olympians`, add a
  `bootstrap.recovery` from the B2 archive and an `externalClusters` entry to
  `postgresql/base/cluster00.yaml`, and give the archive a **new `serverName`** in
  `postgresql/overlays/olympians/kustomization.yaml` (read from the old one, write to the new one:
  Barman refuses to archive into a folder holding another cluster's WAL). Procedure:
  `postgresql/README.md`, "Restoring from B2" and "Replacing cluster00". Pocket ID's users,
  passkeys and OIDC clients come back with it, and so do Forgejo's and Harbor's metadata.
- **Start empty.** Still change `serverName` (or, after confirming, delete the old folder in
  B2): with the old cluster's WAL in `cluster00/`, archiving fails with "Expected empty archive".

```sh
make -C postgresql olympians   # waits for Ready, WAL archiving, and takes the first B2 base backup
```
Then commit the `serverName` change. The **`app` password is new** either way (CNPG generates it).

## 5. Pocket ID (`brietzke-auth/`)
```sh
make -C brietzke-auth olympians
```
- **Restored cluster00:** also `make -C brietzke-auth publish` now. Users, passkeys and clients
  are back; `ENCRYPTION_KEY` from Bitwarden lets it read its signing keys.
- **Empty cluster00:** run `publish` only in step 7, once the tunnel is up and you're at the
  keyboard: until the admin is claimed, **anyone** reaching `https://auth.brietzke.me/setup` can
  claim it. `brietzke-auth/README.md`, "First-time setup".

## 6. Forgejo, and the gitops repo back into it (`forgejo/`)
```sh
make -C forgejo helm runners
```
The repositories are gone even if the database was restored:
- **Restored database:** Forgejo still lists `olympians/gitops` and `brietzke-me/website`, but
  their git data is missing. Delete them in Site Administration → Repositories, then recreate.
- Recreate `olympians/gitops` (organization `olympians`, **public**: Argo CD reads it without
  credentials) and push the copy:
  ```sh
  cd ../olympians-gitops
  git push https://git.faultycloud.xyz/olympians/gitops.git main
  ```
  Or migrate it from GitHub in the UI (+ → New Migration). Same for `brietzke-me/website`.
- Forgejo's admin login comes from Bitwarden (`forgejo/README.md`).

## 7. Argo CD (`argocd/`), which deploys the rest
```sh
make -C argocd helm olympians
```
- **Pocket ID client:** with a restored cluster00 the "Argo CD" client still exists and matches
  Bitwarden. With an empty one, claim the Pocket ID admin first (step 5), recreate the client and
  the `argocd-admins` group, and update `argocd/argocd-oidc/{clientID,clientSecret}` in Bitwarden,
  then `make -C argocd prerequisites` and restart `argocd-server` (`argocd/README.md`). Until
  then there's no UI login (no local admin); Argo CD syncs without anyone logged in.
- The root Application applies everything in `apps/`. Expect a few minutes of churn:
  - **monitoring** brings up Prometheus, Grafana and Alertmanager.
  - **cloudflared** connects the tunnel; brietzke.me and auth.brietzke.me become reachable.
  - **harbor** starts with its internal secrets from Bitwarden; with a restored database its
    projects and users are back, but **image layers are gone**.
  - **brietzke-website** pulls its image from Harbor and fails (`ImagePullBackOff`) until step 8.
  - **argocd-monitoring** retries until its CRDs exist (they already do, from prometheus-crds).
- Watch: `kubectl -n argocd get applications`. A sync that failed on a transient error (a webhook
  not ready yet) isn't retried automatically for the same commit; sync it once by hand (UI, or
  `kubectl -n argocd patch application <name> --type merge -p '{"operation":{"sync":{}}}'`).

## 8. After Argo CD
- **The site image:** re-run the `brietzke-me/website` build in Forgejo Actions (or push a commit).
  It pushes `harbor.faultycloud.xyz/brietzke-me/website:<sha12>`. If the sha differs from
  `components/brietzke-website/overlays/olympians` in gitops, `make deploy TAG=<sha12>` there.
- **Karpenter's base config:** regenerate `baseConfig` from the new cluster's worker config and
  put it in Bitwarden, or burst VMs try to join the old cluster
  (gitops `components/karpenter/README.md`, "After a cluster rebuild"). Then force the
  `karpenter-talos-values` ExternalSecret to sync.
- **Pocket ID clients for apps** (empty cluster00 only): recreate MiroTalk's client
  (`components/brietzke-video/README.md`) and update Bitwarden.
- **Grafana admin, Harbor admin:** from Bitwarden (each component's README).
- **Check:**
  ```sh
  kubectl get nodes
  kubectl get pods -A | grep -v -E 'Running|Completed'
  kubectl -n argocd get applications        # all Synced / Healthy
  kubectl -n db get cluster cluster00       # Cluster in healthy state, 2 instances
  curl -sI https://brietzke.me | head -1
  ```
  Grafana → "Argo CD (olympians)" and "Capacity / Nodes (olympians)".

## Not covered here
- **Pixelfed** (`brietzke-photos/`) lives only on the `pixelfed` branch of this repo; reinstall it
  from there if it's still wanted.
- Proxmox and Ceph themselves, Bitwarden, Cloudflare and B2: set up by hand, documented in
  `ceph-external/README.md`, `external-secrets/README.md`, gitops
  `components/cloudflared/README.md` and `postgresql/README.md`.
