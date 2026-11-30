# Research: Observability (006)

Measured 2026-11-29 in a throwaway k3s 1.36.1 in Docker (removed afterwards); the real cluster was only read.
R1 to R4 are the four planning items.

## R1. Discord webhook for Alertmanager (FR-017, FR-018)

- **Decision**: no bridge and no change to DiscordChannel. Alertmanager's own `discordConfigs` takes the webhook URL
  from a Secret key, and every channel already has that Secret: `<name>-discord-webhook`, key `url`.
  - Per shop: the operator creates an `AlertmanagerConfig` in `shops`, owned by the Shop, referencing the Secret that the
    Shop's status names (`status.webhookSecretName`), with the matcher `shop="<id>"`.
  - Platform: the `shophub-discord` chart (namespace `shop-operator-system`) adds one `AlertmanagerConfig` without a matcher.
  - Alertmanager: `alertmanagerConfigSelector: {}`, all namespaces, and `alertmanagerConfigMatcherStrategy: None`. The default
    (`OnNamespace`) would add a namespace matcher, so the platform route would miss alerts about shops.
- **Why it needs the operator per shop**: the Secret must be in the AlertmanagerConfig's own namespace.
- **Measured** (real Alertmanager, a fake Discord server, 2 shops):
  - an alert about shop B reached B's webhook and the platform's, and **not** A's; an alert without a shop only the platform's;
  - the generated routes have `continue: true`, so both receivers get it;
  - with B's Secret deleted, only B's route disappeared; A's and the platform's stayed. The platform channel still gets B's alerts.
- **While the operator is down**: the Secrets and AlertmanagerConfigs stay, so delivery works (FR-017).
- **Note**: prometheus-operator copies webhook URLs into its generated Alertmanager Secret in `monitoring`. They stay in a Secret;
  the sweep covers it.
- **Not measured**: the real Discord endpoint (Phase 1 does it).
- **Alternatives**: a webhook bridge (one more service); one receiver list in the chart (can't know the shops).

## R2. SafeNaming (FR-009)

- **Finding**: Traefik 3.7.17 has `safeNaming` **only for the Kubernetes CRD provider** (`--providers.kubernetescrd.safenaming`, default false;
  checked with the image's `--help` and chart 42.3.1, value `providers.kubernetesCRD.safeNaming`). Unset, it logs the warning
  that was 004 finding #9. Our routes are Ingress objects, which that option doesn't cover; the cluster has no IngressRoute,
  Middleware or TraefikService.
- **Decision**: set `safeNaming: true` (ends the warning, safe for future CRD routes; nothing depends on old names). Identify the target
  of an access log entry by **`RequestHost`**, not by the generated service name: a shop's host is `<id>.shops.localhost`, ids match
  `s[a-z2-7]{9}` and are unique, so no two targets share it. This meets FR-009 for logs, and no metric uses Traefik's names.
- **Sources**: [Traefik CRD provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-crd/).

## R3. Memory budget (SC-011): 2.5 GB fits

Real charts and images, one copy each. Load: 20 requests per second, each a 6-span trace and a log line; about 75,000 series
(10,000 of them synthetic, the API server's own included); every 40 s four 24-hour log queries. Two shops exist only as objects.

| Component | Peak, run 1 (22 min, higher limits) | Peak, run 2 (24 min) | Limit in run 2 | **Limit in the plan** |
|---|---|---|---|---|
| Prometheus | 296 | 277 | 576 | **512** |
| Grafana | 299 | 328 | 448 | **448** |
| Grafana dashboard sidecar | 78 | 78 | 112 | **112** |
| Tempo | 297 (growing) | **333** | 352 | **448** |
| Loki | 114 | 132 | 288 | **288** |
| Alloy | 62 | 63 | 160 | **160** |
| kube-state-metrics | 45 | 35 | 96 | **96** |
| prometheus-operator | 30 | 22 | 64 | **64** |
| Alertmanager | 23 | 22 | 64 | **64** |
| two config reloaders | 31 | 32 | 64 | **64** |
| node-exporter | 14 | 12 | 48 | **48** |
| Grafana datasource sidecar | 77 | off | off | **off** |
| **Total (MiB)** | **1,328** (peak sum) | **1,283** (peak sum) | 2,272 | **2,304 = 2.42 GB** |

- **Decision**: the limits in the last column. Their sum is under 2.5 GB (2,384 MiB), so the limit holds even if every container were full.
  Every container has a limit (checked). Run 2: 0 restarts, 0 out-of-memory kills, 0 failed trace uploads.
- Tempo was too close to its limit in run 2 (333 of 352), so it gets 448 and Prometheus 512. **That last shift was not run**; both only
  move away from or stay far above their peaks. Tempo levelled off and fell during run 2 (148, 261, 221 MiB at 15, 5 and 0 minutes before its end), at about
  100 times the expected load.
- **Caveats**: 24 minutes, not 3 days; no real shops; the real cluster's series count is unknown. The 24-hour check of SC-011 (Phase 6) decides. The sampling
  of run 2 was stopped by the system for low memory on the host; the numbers come from the Prometheus that kept running.
- **The host is the tighter limit**: the cluster's VM has 7.8 GB, 5.7 GB available without shops, but Windows had only 0.5 to 2.0 GB of 15.7 GB free
  during the runs. Other programs should be closed for the live checks.
- **Disk**: 74 MB after 24 minutes at this load.

## R4. Rollout order

- **Decision**: CRDs before anything that uses them, the consumer's reader before its data, and nothing that needs a later phase.

| Step | What | Why here |
|---|---|---|
| 1 | `prometheus-crds` before `traefik`; `monitoring` **last** in `releaseOrder` | every chart finds the CRDs; a broken stack can't block the platform, because `bring-up.sh` stops at the first failed release (FR-022). CRD upgrades go through Helm |
| 2 | `shophub-discord` 0.3.0 (platform AlertmanagerConfig), `shophub` 0.3.0 (dashboard, rules) | Phase 1 |
| 3 | operator 0.5.0, chart 0.6.0 | Phase 2; one operator release for the whole spec: dashboard, AlertmanagerConfig, D-3, metrics port and tracing settings (off until set) |
| 4 | shop 0.4.0, ShopHub 0.4.0 (metrics), charts `shophub` 0.4.0, `shop-operator` 0.6.1 | Phase 3; the network rule for the metrics port exists since step 3 |
| 5 | `loki`, `alloy`, Traefik values, charts `shophub` 0.5.0 (panels), `shop-operator` 0.6.2 (template only) | Phase 4; no app release |
| 6 | `tempo`, shop 0.5.0, ShopHub 0.5.0, charts `shophub` 0.6.0, `shop-operator` 0.6.3 (tracing address) | Phase 5; last |

- Operator 0.5.0 without the monitoring CRDs must still work (it skips them, as with missing database kinds), so every step can be rolled
  back alone. ShopHub and the operator have no new dependency on each other. The 005 rule (`pairing`) stays satisfied.

## R5. Operator, shop and payment state without the operator (FR-004, FR-014, FR-015, K-5)

- **Decision**: kube-state-metrics' custom resource state exposes Shop and Wallet status: `shophub_shop_condition`, `shophub_wallet_condition`,
  `shophub_wallet_scanned_through_time` (an RFC 3339 time becomes Unix seconds). **Measured**: works with our CRDs.
- **Shop not ready needs a third source**: the shops' readiness probe only checks the port and the operator doesn't watch the database's StatefulSet, so a shop whose
  database is down can stay Ready and available. The rule also looks at the database's copies.
- Operator down: its Deployment has no available copy, or that metric is absent. Payment reading: `time() - scanned_through_time` grows by
  itself while the operator is down, which closes K-5. Shop not ready: the condition **or** fewer available copies than wanted (the condition is stale while the
  operator is down).
- **Alternative**: metrics from the operator for the same facts. Rejected: they vanish with it.

## R6. Traffic numbers (FR-005, SC-006)

- **Decision**: from the entry point's access log in Loki, not from Prometheus. `increase()` extrapolates, so it isn't exact; log counts are. Total, 2xx/3xx, 4xx/5xx,
  404s per path, bytes, and visitors as distinct (address, browser) per day. `max_query_series` 5,000. **Measured**: all four queries ran; the count of visitors was right (1,400).
- **Found**: one unparsable line makes the whole LogQL query fail (run 2, a line cut in the middle). Every query on access logs therefore ends with
  `| __error__=""`, and because that filter would hide a lost line, the dashboard shows the number of dropped lines next to the counts; it must be 0 in Phase 4's check.
- **Found in T023**: `__error__=""` isn't enough. Loki's extraction of single JSON fields accepts a cut or damaged line and counted it. The queries therefore first match the whole line's JSON shape.
- Only the HTTPS entry point is counted, so a redirect from HTTP isn't counted twice.
- **Limit**: ShopHub's own calls to shops don't pass the entry point and aren't counted.

## R7. CPU, memory, file system, network per shop (FR-001)

- cAdvisor on the real node reports CPU, memory and network per pod (48, 48 and 16 series), and file system reads and writes (33), but **no file system usage
  per pod** (0 series), and the kubelet reports no volume statistics for `rancher.io/local-path`.
- node-exporter ran without the host's file systems in the measurement; they are needed for `NodeDiskLow`. The real node's mount propagation is `shared`, so the mount is switched on and checked in T007.
- **Decision**: per shop, reads and writes from cAdvisor plus `shop_database_bytes` reported by the shop (Phase 3). For the cluster, node-exporter's file systems.

## R8. App metrics (FR-003)

- **Decision**: `prometheus-net` 8.2.1 (stable; the core package is enough) on its own port 8082, not on the public or internal port. The OpenTelemetry Prometheus exporter was not chosen: it has
  long been prerelease. Orders by state are read from the database at scrape time (cached 10 s) and are the same on every copy, so queries use `max by (shop)`.
- Redis: waiting = size of `shop:waiting`; paid = recorded minus unmatched payments; expired = all − waiting − paid. PostgreSQL: one `GROUP BY`.

## R9. Logs (FR-007)

- **Decision**: Alloy as a DaemonSet (Promtail has reached end of life) and Loki as one monolithic copy on disk. Labels: namespace, app, shop, container. The shop is the pod's label or, in `shops`, the pod name's id: database pods don't carry the label (checked on CNPG). Traefik's
  access log is JSON on stdout.
- **Charts**: the community charts for Loki and Tempo; Grafana's Tempo chart is marked deprecated (checked).
- **Limit** (measured in CI): Alloy looks for new pods every 5 s, so a pod deleted before that isn't collected. A discovered pod's last line, written during its deletion, is kept.
- The pod's name is structured metadata, not a label. A restarted Alloy continues where it stopped (position file on the node): about 130 entries sent instead of 3,700.

## R10. Traces (FR-023 to FR-025)

- **Decision**: OpenTelemetry .NET 1.21.0 with ASP.NET Core and HTTP instrumentation, `Npgsql.OpenTelemetry` 10.0.4 (matches Npgsql 10.0.4), all requests sampled, OTLP over HTTP to
  Tempo. `OTEL_EXPORTER_OTLP_ENDPOINT` unset turns it off. Health and metrics requests are filtered.
- Redis: `OpenTelemetry.Instrumentation.StackExchangeRedis` exists only as beta (1.21.0-beta.1). Pinned; see plan Complexity Tracking. Its
  verbose statements stay off, so keys and values aren't recorded. Npgsql records the parameterised statement, never values.
- Log entries carry the trace id through the logger's activity tracking.

## R11. Dashboards and Grafana (FR-011 to FR-013)

- **Decision**: ConfigMaps with label `grafana_dashboard: "1"` in any namespace; the sidecar may read ConfigMaps only, never Secrets. **Measured**: two per-shop dashboards from `shops` were loaded.
- The per-shop template is a ConfigMap in the shop-operator chart, mounted into the operator, so a panel change needs a chart release, not an operator release.
- **Access**: `https://grafana.localhost` through Traefik. **The certificate change is small**: one more name in the `mkcert` command, the Secret
  `shophub-tls` recreated by hand (M2), two lines of help text; the current one has `shophub.localhost` and `*.shops.localhost`. No code and no chart change. `grafana.shops.localhost`
  would need no new certificate, but would share its parent domain with the shops' pages (cookies), so it was rejected. `kubectl port-forward` stays as the fallback.
- Grafana serves its own `/metrics` without sign-in on the same port, so it would become public with the route: metrics are switched off there (`GF_METRICS_ENABLED=false`, FR-006). No
  anonymous access, no sign-up, and Grafana's lockout after failed sign-ins stays on. The admin password is a hand-made Secret.
- Port 443 listens on every interface of this PC (`0.0.0.0:443`, checked), so the sign-in page can be reached from the local network, as ShopHub's already can.

## R12. Network rules (FR-006)

- Shops: the operator's NetworkPolicy also admits TCP 8082 from Prometheus' pods only. The operator and ShopHub get the same for their metrics ports.
- `monitoring`: ingress only from within the namespace, plus 4318 (Tempo) from `shops` and `shophub`.

## R13. Retention (FR-021)

- Prometheus deletes by age and by size. **Loki (on disk) and Tempo can only delete by age**, and the local-path volumes don't enforce their size.
- **Changed** (maintainer, 2026-11-30): 1 day for all three. A block or chunk is removed only when all of it is older, so the last 24 hours stay complete (SC-014: mechanism proven in CI, 24 h window not observed live).
- **Loki** refuses a retention under 24 h (checked in CI), so its test uses the real 24 h and back-dated lines: 26 h old deleted, 22 h old kept. Prometheus and Tempo run with a few minutes.
- **Decision** (maintainer, 2026-11-29): FR-021 was rewritten to this: 3 days for all three; `retentionSize` 2 GB for Prometheus; Loki at most 1 MB/s
  (burst 2 MB), Tempo at most 1 MB/s (burst 2 MB), above which data is rejected; `NodeDiskLow`. 74 MB in 24 minutes at about 100 times the expected load.

## R14. Rule tests

- `promtool test rules` in helm-charts CI covers every alert: fires, doesn't fire while creating, changing or deleting, and clears.

## R15. Memory of this PC (checked 2026-11-29)

- There is no `.wslconfig`, so the VM gets WSL's default, half of 15.7 GB: **7.8 GB** (measured `MemTotal` 7,984,336 kB), swap 2 GB. Docker's settings store no memory value.
- In use now without shops: about 2.0 GB of the VM (node working set 1.4 GB). Windows' programs use about 10.9 GB (Firefox, Claude, VS Code, Chrome and others).
  The commit charge is 27.9 of 31.7 GB, so about 3.8 GB can still be allocated before Windows has to enlarge the page file (automatic, now 16 GB; 136 GB free on C:).

| Part | Typical | At the limits |
|---|---|---|
| VM and cluster today, no shops | 2.0 GB | 2.0 GB |
| 2 shops (1 standard, 1 high; estimate from ShopHub's 95 MiB per copy and its database's 92 MiB) | 0.7 GB | 1.6 GB |
| Monitoring (measured peak / sum of limits) | 1.4 GB | 2.4 GB |
| **Sum** | **4.1 GB** | **6.0 GB** |

- **Proposal** (the maintainer's file, not changed): `[wsl2] memory=7GB, swap=2GB` and `[experimental] autoMemoryReclaim=dropCache`. 7 GB holds the worst case with 1 GB for
  the page cache, and keeps 0.8 GB more for Windows than the default. Not lower than 6.5 GB.
- **Thresholds changed** (maintainer, 2026-11-30): at least 1.5 GB free before a bring-up or live check (stop under 0.7 GB for more than a minute); a reboot before Phase 4 only if under 1.5 GB.
- **Windows is the bottleneck**: from today's 2.6 GB the VM grows by about 1.5 GB typically and 3.4 GB at the limits (plus cache). Before Phase 1: at least **4 GB free** and **5 GB of commit** left
  with the cluster running. Closing the browsers and VS Code frees about 3 GB. Test runs with containers and the live checks shouldn't overlap.
