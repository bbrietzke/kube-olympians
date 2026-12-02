# kube-olympians

Cluster platform for **olympians**, a Talos Linux cluster of Proxmox VMs (one control plane, two workers, plus Karpenter burst nodes) using the Proxmox Ceph cluster for storage. It began as a port of `kube-demigods` and follows the same layout and practices.

The VMs and Talos (machine configs, pod and service CIDRs, the disabled flannel and kube-proxy) are built by Terraform in **`../proxmox-talos`**. This repo starts once its `make apply` has finished and the nodes are up without a CNI. It installs the platform and Argo CD; Argo CD deploys everything else from the **olympians/gitops** repo on Forgejo.

**Rebuilding the cluster from scratch:** follow **[REBUILD.md](REBUILD.md)**.

```sh
make install          # or: make helm   (every component, in dependency order)
make -C <component>   # list that component's targets
```

Then, in order, run `make -C traefik postCertManager`, `make -C postgresql olympians`, `make -C brietzke-auth olympians publish` (Pocket ID, which Argo CD logs in through) and `make -C forgejo helm runners`, then `make -C argocd helm olympians`: Argo CD deploys everything else from the olympians/gitops repo (Harbor, monitoring, cloudflared, Karpenter, OpenCost and the brietzke apps).

Every target runs against the `admin@olympians` kube context, whatever the current context is (see `KUBE_CONTEXT` in `common.mk`).

**Secrets come from Bitwarden Secrets Manager** through External Secrets (`external-secrets/`): every credential the cluster uses (the Cloudflare DNS-01 token, the Backblaze B2 key, database passwords, OIDC clients, ...). Install it right after cert-manager, before `make -C certificateManager olympians`. Its one bootstrap secret is the machine account token in the git-ignored `external-secrets/base/bitwarden.env`. See `external-secrets/README.md`.

See **[COMPONENTS.md](COMPONENTS.md)** for the components and versions, nodes and disks, storage classes, install order, waits, local patches to upstream and what uninstalling removes. Day-two operations are in `postgresql/README.md`, `forgejo/README.md` and `argocd/README.md`; Harbor's are in `components/harbor/README.md` of olympians/gitops.
