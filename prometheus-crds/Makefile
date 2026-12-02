include ../common.mk

# The Prometheus Operator CRDs (PodMonitor, ServiceMonitor, PrometheusRule, ...), installed early
# so the components here can ship monitors from their first install: external-secrets' chart
# (ServiceMonitor), CloudNativePG's chart (PodMonitor) and postgresql's overlay (PodMonitor,
# PrometheusRule). Prometheus itself comes later, from Argo CD (components/monitoring in
# olympians/gitops), whose kube-prometheus-stack chart applies the same CRDs again; both apply
# server-side, so they share the objects and the chart's newer version wins on upgrades.
# Keep CHART_VERSION at apps/monitoring.yaml's targetRevision. See README.md.
CHART_REPO    := https://prometheus-community.github.io/helm-charts
CHART_VERSION := 93.11.0

.PHONY: install

install: ## Apply the Prometheus Operator CRDs from kube-prometheus-stack's chart; waits until Established
	$(HELM) show crds kube-prometheus-stack --repo $(CHART_REPO) --version $(CHART_VERSION) \
		| $(KUBECTL) apply --server-side --force-conflicts --field-manager=prometheus-crds -f - >/dev/null
	$(KUBECTL) wait crd --for=condition=Established --timeout=$(WAIT_TIMEOUT) \
		servicemonitors.monitoring.coreos.com podmonitors.monitoring.coreos.com prometheusrules.monitoring.coreos.com
