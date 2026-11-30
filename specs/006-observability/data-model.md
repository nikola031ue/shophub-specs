# Data Model: Observability (006)

No new stored data in ShopHub or the shops. New objects and their owners:

| Object | Kind | Namespace | Made by | Lives as long as |
|---|---|---|---|---|
| `<shop>-dashboard` | ConfigMap, label `grafana_dashboard: "1"` | `shops` | operator (owned by the Shop) | the Shop |
| `<shop>-alerts` | AlertmanagerConfig | `shops` | operator (owned by the Shop) | the Shop |
| `platform-alerts` | AlertmanagerConfig | `shop-operator-system` | chart `shophub-discord` | the release |
| `shop-dashboard-template` | ConfigMap (no dashboard label) | `shop-operator-system` | chart `shop-operator` | the release |
| `platform`, `payments` dashboards | ConfigMap | `shophub` | chart `shophub` / `monitoring` | the release |
| rules | PrometheusRule | `shophub` | chart `shophub` / `monitoring` | the release |
| scrape targets | PodMonitor, ServiceMonitor | with their component | its chart | the release |
| `monitoring-grafana` | Secret (keys `admin-user`, `admin-password`) | `monitoring` | **by hand (M1)** | the cluster |

## Per-shop objects

- Both carry the Shop's owner and shop labels and a controller reference. The operator applies them on every reconcile, so hand changes are undone and a new template reaches every shop.
- Dashboard: the template with `__SHOP__` (id) and `__NAME__` (display name, JSON-escaped) replaced; UID = the shop id. Its queries select only that shop.
- AlertmanagerConfig: the Secret name from the DiscordChannel's status (`webhookSecretName`), matcher `shop = <id>`. Created only once that name is known.
- The monitoring CRD or the template missing: that object is skipped, the Shop still becomes Ready (FR-022). Neither object is part of readiness.

## Signals

| Signal | Source | Identified by | Kept |
|---|---|---|---|
| resources, Deployment and custom resource state | cAdvisor, kube-state-metrics, node-exporter | namespace, pod, shop | 1 day |
| orders by state, database size | shop, port 8082 | shop (pod label), same on every copy | 1 day |
| traffic | Traefik access log in Loki | `RequestHost` | 1 day |
| logs | Alloy to Loki | namespace, app, shop (pod label, or in `shops` the id the pod name starts with: databases), container; the pod's name as structured metadata | 1 day |
| traces | shop and ShopHub to Tempo | `service.name`, `shop` | 1 day |

The label `shop` in metrics and logs is the shop id. cAdvisor has only pod names, so it is taken from the pod name's prefix in queries; kube-state-metrics takes it from the object.

## Alert states

`inactive → pending (the rule's "for") → firing → resolved`. A change of the Shop's reason must not restart "pending", so rules aggregate to `max by (shop)`.
A Shop with a deletion timestamp is excluded.

## Wallet event (D-3)

One log line per event, level info: message `Wallet created` or `Wallet deleted`, fields `wallet`, `shop` (empty label: `unknown`), `address`. Written after the finalizer was stored
or removed, so a restart doesn't repeat it. A crash between the write and the log line can lose one entry (accepted).
