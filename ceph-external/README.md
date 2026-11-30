# ceph-external: volumes on the Proxmox Ceph cluster

The Proxmox hosts (pve0–pve2: 192.168.3.11, .13, .17) run Ceph (fsid `e9207d8d-…-019f01ab33a2`). This cluster consumes it through **Rook in external mode**: Rook v1.21.3 runs the operator and ceph-csi, but no mons, mgrs or OSDs. This replaces `rook/` (in-cluster Ceph); never install both.

| Task | Command (from `ceph-external/`) |
| --- | --- |
| Install the operator and ceph-csi | `make install` (runs `prerequisites`) |
| Connect to Ceph, create the StorageClasses | `make olympians`. Needs `external-secrets/` (helm + olympians) first |
| Remove | `make uninstall` (delete the PVCs first; nothing on Proxmox is touched) |

## StorageClasses
| StorageClass | Ceph pool | cephx users |
| --- | --- | --- |
| `ceph-rbd-hdd` | `pool-hdd` | `client.csi-rbd-{node,provisioner}-olympians-pool-hdd` |
| `ceph-rbd-ssd` | `pool-ssd` | `client.csi-rbd-{node,provisioner}-olympians-pool-ssd` |

Both are RBD (`ReadWriteOnce`, ext4, `layering`), `Delete` reclaim and volume expansion on. Expansion completes when a pod mounts the volume. `ceph-rbd-hdd` is the **default** StorageClass. Each pool also has a VolumeSnapshotClass (`ceph-rbd-{hdd,ssd}-snapclass`, in `external-snapshotter/`), because a pool's snapshots need that pool's provisioner key; the hdd one is the default.

Each pool has its own users, created with `--restricted-auth-permission`: their osd caps cover only their own pool. A StorageClass for a new pool therefore needs new users, not just a new `pool:`.

## Where the connection comes from
| Object | Source |
| --- | --- |
| `CephCluster/rook-ceph-external` (ns `rook-ceph`) | `base/cephcluster.yaml`. The namespace is the CSI `clusterID`, so the StorageClasses say `clusterID: rook-ceph` |
| `ConfigMap/rook-ceph-mon-endpoints` | `base/mon-endpoints.yaml` (not secret). Rook adds its own keys to it |
| `Secret/rook-ceph-mon` | ExternalSecret. `client.healthchecker`'s key from Bitwarden; fsid, user name and Rook's `admin-secret`/`mon-secret` placeholders are templated |
| `Secret/rook-csi-rbd-{node,provisioner}-olympians-pool-{hdd,ssd}` | ExternalSecrets. `userKey` from Bitwarden, `userID` templated. Type `kubernetes.io/rook` |

Bitwarden secrets (project "olympians", naming `<namespace>/<secret>/<key>`):
- `rook-ceph/rook-ceph-mon/ceph-secret`
- `rook-ceph/rook-csi-rbd-node-olympians-pool-hdd/userKey`
- `rook-ceph/rook-csi-rbd-provisioner-olympians-pool-hdd/userKey`
- `rook-ceph/rook-csi-rbd-node-olympians-pool-ssd/userKey`
- `rook-ceph/rook-csi-rbd-provisioner-olympians-pool-ssd/userKey`

Pushed 2026-11-30 from the Secrets that `import-external-cluster.sh` (hdd) and hand-made `kubectl` (ssd) had created. ESO then adopted those Secrets with unchanged values. To prove the Bitwarden copies are right, all five Secrets were deleted and rebuilt from Bitwarden alone; every checksum matched, and volumes on both classes provisioned and mounted afterwards.

## Adding a pool
1. On a Proxmox node: `ceph osd pool application enable <pool> rbd`, then
   `python3 create-external-cluster-resources.py --k8s-cluster-name olympians --namespace rook-ceph --restricted-auth-permission true --rbd-data-pool-name <pool> --format bash`
2. Put `CSI_RBD_NODE_SECRET` and `CSI_RBD_PROVISIONER_SECRET` from its output in Bitwarden as `rook-ceph/rook-csi-rbd-{node,provisioner}-olympians-<pool>/userKey`.
3. Add the two ExternalSecrets and a StorageClass to `base/`, copying the `pool-ssd` ones, then `make olympians`.
4. Add a VolumeSnapshotClass for it in `external-snapshotter/base/volume-snapshot-class.yaml`.

Don't run `import-external-cluster.sh` against this cluster again. It creates Secrets and a StorageClass outside git, and with its default env it uses its own StorageClass name.
