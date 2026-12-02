# prometheus-crds: Prometheus Operator CRDs, early

`make install` applies the Prometheus Operator CRDs (`monitoring.coreos.com`: PodMonitor,
ServiceMonitor, PrometheusRule, Probe, ScrapeConfig, Prometheus, Alertmanager, ...) from the
kube-prometheus-stack chart, server-side, and waits until they're Established. Nothing else: no
operator, no Prometheus.

**Why:** Prometheus is deployed by Argo CD (`components/monitoring` in olympians/gitops), which is
installed last. But components installed before it already create monitors: external-secrets'
chart (ServiceMonitor), CloudNativePG's chart (PodMonitor) and the postgresql overlay (PodMonitor,
PrometheusRule). Without the CRDs those installs fail on a fresh cluster. The root `make install`
/ `make helm` run this right after Cilium.

**Shared with the monitoring app.** kube-prometheus-stack applies the same CRDs when Argo CD syncs
it. Both use server-side apply (field managers `prometheus-crds` here and Argo CD's), so they share
the objects without conflict, and a chart upgrade through Argo CD updates them. Keep
`CHART_VERSION` here at `apps/monitoring.yaml`'s `targetRevision`, so a rebuild starts from the
same CRDs. There is no uninstall target: deleting the CRDs would delete every monitor and rule in
the cluster.
