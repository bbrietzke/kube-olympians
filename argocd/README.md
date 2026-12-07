# Argo CD: GitOps for olympians

[Argo CD](https://argo-cd.readthedocs.io) v3.6.3 (argo-cd chart 10.20.2) at **https://argocd.faultycloud.xyz**, LAN only. It deploys the **[olympians/gitops](https://git.faultycloud.xyz/olympians/gitops)** repo on Forgejo. That repo's README has the conventions and the list of what has moved there.

| Task | Command (from `argocd/`) |
| --- | --- |
| Install / upgrade | `make helm` (runs `prerequisites`: namespace and the Pocket ID client's ExternalSecret) |
| Root Application | `make olympians` |
| Remove | `make uninstall-helm`. The workloads Argo CD deployed **keep running** |

## Where things live
- **This repo (Makefiles):** Argo CD and everything it needs in order to run: Cilium, ceph-external, external-snapshotter, external-secrets, cert-manager, Traefik, CloudNativePG (cluster00), Pocket ID and **Forgejo**. Argo CD reads its repo from Forgejo, so Forgejo can't be managed by Argo CD without a circular dependency.
- **olympians/gitops (Argo CD):** everything else, moved one component at a time. A component lives in exactly one of the two repos. Moved so far: **opencost** (2026-12-01), **cost-centers**, **brietzke-website**, **brietzke-video** and **karpenter**, **monitoring**, **cloudflared**, **harbor** and **brietzke-photos** (2026-12-02).
- **The root Application** (`overlays/root/root-application.yaml`) is the only Argo CD object defined here. It deploys every manifest in `apps/` of the gitops repo, with automated sync, prune and self-heal. The repo is public on the LAN, so Argo CD needs no credentials to read it. Argo CD reads it at Forgejo's in-cluster address, `http://forgejo-http.forgejo.svc:3000/olympians/gitops.git`, as every Application in `apps/` does, so syncing doesn't depend on LAN DNS, the Gateway or Forgejo's public hostname.

## Design

| Part | Choice |
| --- | --- |
| Components | Server, repo-server, application controller, ApplicationSet controller and Redis. **No Dex** (OIDC goes straight to Pocket ID) and **no notifications**. All run under Pod Security `restricted`. |
| Resources | The chart sets no requests. Here: about 0.36 CPU and 770Mi of requests in total. The repo-server, which renders Helm and kustomize, has a 1Gi limit for its spikes. Added on 2026-12-01, when the base workers were at 33% CPU and 37% memory requested, so it fits without burst nodes. |
| Exposure | The chart's HTTPRoute on `traefik-gateway`, LAN only. It can change everything in the cluster, so it isn't published through the tunnel. TLS ends at Traefik (`server.insecure`). |
| Login | **Pocket ID** through Argo CD's built-in OIDC (`oidc.config`). Everyone who logs in gets `role:readonly`; members of the Pocket ID group **`argocd-admins`** get `role:admin`. The client ID and secret come from Bitwarden (`argocd/argocd-oidc/{clientID,clientSecret}`) into Secret `argocd-oidc`, which `oidc.config` references as `$argocd-oidc:…`. |
| Break-glass | There is **no local `admin` account** (`admin.enabled: false` since 2026-12-02; `argocd-initial-admin-secret` deleted). If Pocket ID is down, use kubectl: edit or sync Applications directly, or `argocd --core` with a kubeconfig, which bypasses the API server and its login. |
| CLI | `argocd login --sso` **doesn't work**: it needs an `http://localhost` callback, and Pocket ID allows only `https://` callbacks. Use the web UI, or the CLI with `--core` and a kubeconfig. |
| Monitoring | Not in this chart's values, on purpose: Argo CD is installed before the Prometheus CRDs exist. The separate gitops app **argocd-monitoring** (`components/argocd-monitoring` in olympians/gitops) adds a PodMonitor for every component's `metrics` port, alerts, and the Grafana dashboard **Argo CD (olympians)**. It retries until monitoring's CRDs exist. |

## Pocket ID client (one-time)
In Pocket ID: create a confidential client **"Argo CD"** with callback `https://argocd.faultycloud.xyz/auth/callback`, and a group **`argocd-admins`** with yourself in it. Put the client ID and secret in Bitwarden as `argocd/argocd-oidc/clientID` and `argocd/argocd-oidc/clientSecret`. Then run `make prerequisites` and `kubectl -n argocd rollout restart deploy/argocd-server` so the server reads the client (a Secret created after the server started isn't picked up until restart).

## Moving a component to the gitops repo
Tested with opencost on 2026-12-01:
1. Copy the component into `components/<name>/` there, and add `apps/<name>.yaml` **without** `automated` sync.
2. Check that Argo CD would change nothing. Compare each object's predicted state with the live one (the API's `managed-resources`, or the UI's diff). Ignore Argo CD's tracking annotation and Helm's release annotations. For opencost, all 12 objects were identical.
3. Sync once. Nothing restarts when the content is identical.
4. For a Helm-installed component, delete Helm's release records: `kubectl -n <ns> delete secret -l owner=helm,name=<release>`. Otherwise a later `helm uninstall` would delete what Argo CD now manages.
5. Turn on `automated` (prune, self-heal), commit, then delete the component from this repo and update the references to it.
