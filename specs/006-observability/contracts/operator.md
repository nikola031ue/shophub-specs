# Contract: shop-operator 0.5.0

## New per-shop objects

See [data-model.md](../data-model.md). Applied after the Deployment. An error is logged and retried; it doesn't change the Shop's readiness. The kind
`AlertmanagerConfig` is detected at start, like the database kinds; installing the CRD later needs an operator restart.

## Flags

| Flag | Chart value | Default | Meaning |
|---|---|---|---|
| `--dashboard-template` | set by the chart | `/etc/shop-operator/dashboard.json` | per-shop template; missing: no dashboards |
| `--monitoring-namespace` | `monitoring.namespace` | `monitoring` | admitted to the metrics ports |
| `--otlp-endpoint` | `monitoring.otlpEndpoint` | `""` | passed to shops; empty: no traces |
| `--metrics-bind-address` | set by the chart | `:8080` | operator metrics |

## Shop pods

- Port `metrics` 8082 and env `METRICS_PORT=8082`. Shops before 0.4.0 ignore it.
- With an endpoint: `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME=shop`, `OTEL_RESOURCE_ATTRIBUTES=shop=<id>`.
- The NetworkPolicy gains one rule: TCP 8082 from Prometheus' pods in the monitoring namespace. The Service and Ingress don't expose 8082.

## Rights (namespace `shops` only)

Added: `configmaps` and `monitoring.coreos.com/alertmanagerconfigs`: get, list, watch, create, update, patch, delete. Only ConfigMaps with the operator's managed-by label are cached.

## Log (D-3)

`Wallet created` / `Wallet deleted` with `wallet`, `shop`, `address` (data-model.md "Wallet event").

# Contract: shop 0.4.0 / 0.5.0 and ShopHub 0.4.0 / 0.5.0

- 0.4.0: `/metrics` only on its own listener (`METRICS_PORT`; unset: none); the public and internal ports answer 404. A failing database query makes the order gauges absent, never 0.
- 0.5.0: traces when `OTEL_EXPORTER_OTLP_ENDPOINT` is set; not for `/healthz` and `/metrics`. Never bodies, cookies, authorization, query strings or database values. An unreachable
  collector must not slow a request. Log lines carry the trace id.
