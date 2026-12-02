# Contract: monitoring

## Releases (namespace `monitoring`)

| Release | Chart | Phase | Memory limits (MiB) |
|---|---|---|---|
| `prometheus-crds` | prometheus-operator-crds 33.0.2 | 1 | none (CRDs only) |
| `monitoring` | kube-prometheus-stack 94.2.2 | 1 | Prometheus 512, Grafana 448, dashboard sidecar 112, kube-state-metrics 96, prometheus-operator 64, Alertmanager 64, reloaders 2 × 32, node-exporter 48 |
| `loki`, `alloy` | 21.6.4, 1.16.0 | 4 | 288, 160 |
| `tempo` | 3.2.1 | 5 | 448 |

Sum 2,304 MiB. `releaseOrder`: cnpg, redis-operator, **prometheus-crds**, traefik, shop-operator, shophub, shophub-discord, **monitoring**, **loki**, **alloy**, **tempo**. The stack comes after the platform, so
its failure can't block it (FR-022). Every monitoring object in our charts is rendered only where its CRD exists. Off: the stack's own CRDs, admission webhooks, etcd, scheduler,
controller-manager, proxy and Windows targets, default rules and dashboards, the datasource sidecar, usage reporting. CI checks that every container has a memory limit and that the sum stays
under 2,384 MiB, including the containers that prometheus-operator makes at run time from the `Prometheus` and `Alertmanager` objects and its reloader arguments.

## Metrics (names other parts depend on)

| Metric | Type | From |
|---|---|---|
| `shophub_shop_condition{shop,type,reason}` | 1 true, 0 false | kube-state-metrics |
| `shophub_shop_deletion_timestamp{shop}` | Unix seconds, 0 | kube-state-metrics |
| `shophub_wallet_condition{shop,wallet,type,reason}` | 1, 0 | kube-state-metrics |
| `shophub_wallet_scanned_through_time{shop,wallet}` | Unix seconds | kube-state-metrics |
| `shophub_wallet_created{shop,wallet}` | Unix seconds | kube-state-metrics |
| `shop_orders{state="waiting"\|"paid"\|"expired"}` | gauge | shop, port 8082 `/metrics` |
| `shop_database_bytes` | gauge | shop |
| `http_request_duration_seconds` | histogram, route template as label `route` (the app's `endpoint`, renamed when scraped; never the raw path) | shop, ShopHub |
| controller-runtime metrics | – | operator, port 8080 |

## Alerts (all with `severity`; per-shop ones with `shop`)

| Alert | Condition | For | Message within |
|---|---|---|---|
| `OperatorDown` | no available operator copy, or that metric absent | 2 m | 5 min (SC-001) |
| `PaymentsNotRead` | the chain was last read for a Wallet more than 5 min ago, or never and it is older than that; not while payments are off (`TokenNotConfigured`), not for a shop being deleted | 1 m | 10 min (SC-002) |
| `ShopNotReady` | Ready false, or fewer available copies than wanted, or no ready copy of its database (`<id>-redis` or `<id>-db-*`); not being deleted | 10 m | 15 min (SC-003) |
| `ShopHubDown` | no available ShopHub copy | 2 m | 5 min |
| `NodeNotReady` | node condition Ready false or unknown | 2 m | – |
| `NodeMemoryLow` / `NodeCPUHigh` / `NodeDiskLow` | memory or disk available < 10%; CPU > 90% | 10 m / 15 m / 10 m | – |
| `TargetDown` | an expected scrape target (also Traefik, Loki, Alloy, Tempo, the operator, ShopHub, Prometheus, Alertmanager) is gone or doesn't answer; a shop when none of its copies answers, with its `shop` label | 5 m | – |

Routes: `groupBy [alertname, shop]`, `groupWait 30s`, `groupInterval 1m`, `repeatInterval 4h`, `sendResolved: true`. The platform's has no matcher; a shop's has
`shop = <id>`. Titles name the alert and the shop only, not every label.

## Access log (Phase 4)

JSON, HTTPS only (the redirect from plain HTTP is internal and never logged): time, `RequestHost`, method, path without query, status, bytes, duration, client address, `User-Agent`. All other fields and headers dropped. In Loki: `{namespace="traefik", log="access"}`. Counted are only lines that match the whole JSON shape; the others are shown as not counted.

## Access

Grafana: `https://grafana.localhost` (Ingress in `monitoring`, default certificate), sign-in with Secret `monitoring-grafana`. No anonymous access, no sign-up, its own `/metrics` off. No other
monitoring Service has a route. Fallback: `kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80`. NetworkPolicy `monitoring`: ingress only from within the namespace, Grafana's
port also from Traefik's pods, and TCP 4318 (Tempo) from `shops` and `shophub`. It is an extra manifest in the `monitoring` release's values.

## Retention and intake

1 day everywhere (`retention: 1d`, `retention_period: 24h`, `retention: 24h`). Prometheus `retentionSize: 2GB`. Loki `ingestion_rate_mb: 1`, burst 2. Tempo `overrides.defaults.ingestion`: `rate_limit_bytes: 1000000`, `burst_size_bytes: 2000000`
(to be proven by a rejected flood in T025).
