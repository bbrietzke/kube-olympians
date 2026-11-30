include ../common.mk

# Karpenter with the Proxmox provider (karpenter-provider-proxmox): burst Talos workers as VMs on
# pve0-2, on top of the Terraform workers from ../proxmox-talos. Helm only. See README.md.
# Needs external-secrets/ (helm + olympians): the Proxmox token and the Talos worker config come
# from Bitwarden. Volumes come from ceph-external/.
NAMESPACE     := kube-system
CHART         := oci://ghcr.io/sergelogvinov/charts/karpenter-provider-proxmox
CHART_VERSION := 0.7.1

.PHONY: prerequisites helm olympians uninstall-helm

prerequisites: ## Apply the ExternalSecrets (Proxmox API config, Talos base config); waits until synced
	$(call kapply,overlays/prerequisites)
	$(KUBECTL) -n $(NAMESPACE) wait externalsecret/karpenter-provider-proxmox externalsecret/karpenter-talos-values --for=condition=Ready --timeout=$(WAIT_TIMEOUT)

helm: prerequisites ## Install or upgrade the provider and its CRDs (helm/values.yaml)
	$(HELM) upgrade --install karpenter $(CHART) --version $(CHART_VERSION) \
		-n $(NAMESPACE) -f helm/values.yaml --wait

olympians: ## Apply the Talos template, ProxmoxNodeClass and NodePool; waits for the template and NodeClass to be Ready
	$(call wait_accepts,$(KUSTOMIZE) build overlays/olympians)
	$(call kapply,overlays/olympians)
	$(KUBECTL) wait proxmoxtemplate/talos --for=condition=Ready --timeout=15m
	$(KUBECTL) wait proxmoxnodeclass/talos --for=condition=Ready --timeout=$(WAIT_TIMEOUT)

# Delete the NodePool first so Karpenter drains and deletes its VMs while it still runs.
uninstall-helm: ## Remove the NodePool (Karpenter deletes its VMs), NodeClass, template, release and secrets
	-$(KUBECTL) delete nodepool burst --ignore-not-found --wait --timeout=10m
	-$(call kdelete,overlays/olympians)
	-$(HELM) uninstall karpenter -n $(NAMESPACE) --wait
	-$(call kdelete,overlays/prerequisites)
