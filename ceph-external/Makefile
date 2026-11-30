include ../common.mk

# Rook in external mode: Kubernetes volumes on the Proxmox Ceph cluster (pve0-2), which Rook does
# not run. Rook v1.21.3 provides the operator and ceph-csi; base/ holds the connection to Ceph,
# the cephx keys (ExternalSecrets, from Bitwarden) and the ceph-rbd-hdd / ceph-rbd-ssd
# StorageClasses. Replaces rook/ (in-cluster Ceph) on this cluster; never install both.
# See README.md.
NAMESPACE := rook-ceph

.PHONY: prerequisites install olympians uninstall

prerequisites: ## Install the Rook CRDs, common RBAC (namespace labeled PSA privileged) and the ceph-csi operator
	$(call kinstall,overlays/prerequisites)

install: prerequisites ## Install the Rook operator (no in-cluster Ceph); waits for it
	$(call kinstall,overlays/install)

olympians: ## Connect to the Proxmox Ceph cluster: keys from Bitwarden, mon endpoints, CephCluster, StorageClasses; waits until Connected
	$(call wait_accepts,$(KUSTOMIZE) build overlays/olympians)
	$(call kapply,overlays/olympians)
	$(KUBECTL) -n $(NAMESPACE) wait externalsecret --all --for=condition=Ready --timeout=$(WAIT_TIMEOUT)
	$(KUBECTL) -n $(NAMESPACE) wait cephcluster/rook-ceph-external --for=jsonpath='{.status.phase}'=Connected --timeout=$(WAIT_TIMEOUT)
	$(KUBECTL) wait --for=create csidriver/rook-ceph.rbd.csi.ceph.com --timeout=$(WAIT_TIMEOUT)
	$(WAIT_READY) -n $(NAMESPACE)

# Delete every PVC on these StorageClasses first. Deleting the CephCluster never touches data on
# the Proxmox side: an external cluster has nothing for Rook to clean up.
uninstall: ## Remove the StorageClasses, connection, operator and CRDs
	-$(call kdelete,overlays/olympians)
	-$(call kdelete,overlays/install)
	-$(call kdelete,overlays/prerequisites)
