include ../common.mk

# Argo CD (argo-cd chart) at https://argocd.faultycloud.xyz, LAN only, login through Pocket ID.
# Deploys the olympians/gitops repo on Forgejo. Argo CD's own dependencies (cilium, ceph-external,
# external-secrets, cert-manager, traefik, postgresql, brietzke-auth, forgejo) stay on Makefiles.
# See README.md.
NAMESPACE     := argocd
CHART_REPO    := https://argoproj.github.io/argo-helm
CHART_VERSION := 10.20.2

.PHONY: prerequisites helm olympians password uninstall-helm

prerequisites: ## Apply the namespace and the Pocket ID client's ExternalSecret (Bitwarden)
	$(call kapply,base)
	@# The client may not be in Bitwarden yet; Argo CD runs without it (admin login only).
	-$(KUBECTL) -n $(NAMESPACE) wait externalsecret/argocd-oidc --for=condition=Ready --timeout=60s

helm: prerequisites ## Install or upgrade Argo CD (helm/values.yaml); waits for it and its route
	$(HELM) upgrade --install argocd argo-cd --repo $(CHART_REPO) --version $(CHART_VERSION) \
		-n $(NAMESPACE) -f helm/values.yaml --wait --timeout 10m
	$(WAIT_READY) -n $(NAMESPACE)
	$(KUBECTL) -n $(NAMESPACE) wait httproute --all --for=jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}'=True --timeout=$(WAIT_TIMEOUT)

olympians: ## Apply the root Application (app of apps: apps/ in olympians/gitops)
	$(call kapply,overlays/root)

password: ## Print the break-glass admin password (user admin), while admin.enabled is true
	@$(KUBECTL) -n $(NAMESPACE) get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo

# Deleting the root Application first would make Argo CD prune everything it deployed. Remove it
# WITHOUT cascading, so the apps keep running, then the release.
uninstall-helm: ## Remove Argo CD, leaving the workloads it deployed running
	-$(KUBECTL) -n $(NAMESPACE) delete application root --cascade=orphan --ignore-not-found
	-$(KUBECTL) -n $(NAMESPACE) get applications -o name | xargs -r -n1 $(KUBECTL) -n $(NAMESPACE) patch --type=json -p='[{"op":"remove","path":"/metadata/finalizers"}]' 2>/dev/null
	-$(HELM) uninstall argocd -n $(NAMESPACE) --wait
	-$(call kdelete,base)
