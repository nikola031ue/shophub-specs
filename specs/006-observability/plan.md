# Implementation Plan: Observability (Requirement 4.1)

**Branch**: `006-observability` | **Date**: 2026-11-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/006-observability/spec.md`

## Summary

The maintainer is told when the operator, payment reading, a shop or the cluster is in trouble, and sees metrics, logs and traces of
the platform and of every shop. Approach:

- **Upstream charts in kube-state** (R3, R9): only the CRDs before the platform, the stack itself after it (FR-022): kube-prometheus-stack, then Loki and Alloy, then Tempo, one copy
  each, within 2.42 GB of limits.
- **State from outside the operator** (R5): kube-state-metrics reads Shop and Wallet status, so no alert depends on the operator (K-5).
- **Alerts** (R1): Alertmanager posts to Discord itself. The operator adds one AlertmanagerConfig per shop, `shophub-discord` one for the platform.
- **Dashboards** (R11): platform and payments in the shophub chart; one per shop, created by the operator from the chart's template.
- **Exact traffic** (R6) from Traefik's access log; orders by state from the shops (R8); traces from the two back ends (R10).

## Technical Context

**Language/Version**: Go 1.26 (shop-operator), .NET 10 (shop, shophub), YAML/Helm

**Primary Dependencies**: prometheus-operator-crds 33.0.2 and kube-prometheus-stack 94.2.2 (both v0.95.2), Loki chart 21.6.4 (3.7.11), Alloy chart 1.16.0 (1.22.0), Tempo chart 3.2.1 (3.1.1);
prometheus-net 8.2.1; OpenTelemetry .NET 1.21.0, Npgsql.OpenTelemetry 10.0.4, StackExchange.Redis instrumentation 1.21.0-beta.1

**Storage**: local volumes for Prometheus (3 GB, 2 GB size limit), Loki (3 GB), Tempo (2 GB); 1 day

**Testing**: `promtool test rules` and rendering in helm-charts CI; envtest (operator); xUnit + Testcontainers (shop, shophub); kube-state e2e on kind; quickstart live

**Target Platform**: Docker Desktop Kubernetes (about 8 GB)

**Project Type**: existing services plus five upstream releases

**Performance Goals**: alerts within 5, 10 and 15 minutes (SC-001 to SC-003); a new shop's dashboard within 5 minutes

**Constraints**: 2.5 GB memory, 1 day, only Grafana's sign-in page has a route, no secrets outside Secrets

**Scale/Scope**: a handful of shops, 1 node; at most 30 tasks

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | How |
|-----------|--------|-----|
| I. Immutable IaC layout | Pass | 5 new release folders with `helm.yaml` + `values.yaml`; no new chart. ShopHub's monitoring objects go in the subchart `charts/shophub/charts/monitoring/`, because its `templates/` list is fixed |
| II. Repo per service, trunk-based | Pass | PRs with CI in every repository; images and charts by SemVer |
| III. Tested before merge | Pass | rule tests, envtest, Testcontainers; see Testing |
| IV. Sepolia | N/A | chain code unchanged |
| V. Platform in git, shops via API | Pass | Stack, rules and platform dashboards are platform state. Per-shop ConfigMap and AlertmanagerConfig are derived resources, created by the operator and owned by the Shop. Its Role gains exactly these two kinds, in `shops` only. The shophub chart uses the prometheus-stack (3.3) |
| VI. Secrets | Pass | Grafana password in a hand-made Secret; webhook URLs by Secret reference; the sidecar reads ConfigMaps only |
| VII. Per-shop observability | Pass | Metrics, logs, traces, own dashboard with the 4.1 metrics, own alerts, cluster metrics and alerts, maintainers only: the deferral since 002 ends |

Re-check after design: unchanged. FR-021 was rewritten with the maintainer (R13); no deviation.

## Project Structure

### Documentation (this feature)

```text
specs/006-observability/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── monitoring.md    # metrics, alerts, routes, limits
│   └── operator.md      # per-shop objects, D-3 log, flags, network rules
└── tasks.md             # /speckit-tasks
```

### Source Code (affected repositories)

```text
kube-state/clusters/local/{prometheus-crds,monitoring,loki,alloy,tempo}/{helm,values}.yaml   # new
kube-state/clusters/local/{traefik,shop-operator,shophub,shophub-discord}/   # values, versions
kube-state/clusters/local/cluster.yaml, .github/upstream-charts.yaml, README.md

helm-charts/charts/shophub/charts/monitoring/       # dashboards, rules, ServiceMonitor
helm-charts/charts/shophub-discord/templates/       # platform AlertmanagerConfig
helm-charts/charts/shop-operator/templates/         # per-shop template, PodMonitors, RBAC, network rules
helm-charts/.github/                                # promtool rule tests

shop-operator/internal/resources/monitoring.go      # dashboard ConfigMap, AlertmanagerConfig
shop-operator/internal/controller/                  # apply them; D-3 log lines
shop/src/Shop.Api/Observability/                    # metrics port 8082, tracing
shophub/src/ShopHub.Api/Observability/              # the same
```

**Structure Decision**: no new repository and no new top-level chart; every object lives with the component that owns its data.

## Phases (commit at the end of each; merges, tags and releases need approval)

| Phase | Content | Demo at its end | Releases | Tasks (about) |
|-------|---------|-----------------|----------|---|
| **1 MVP** | **M0** PC memory, **M1** Grafana Secret, **M2** certificate with `grafana.localhost` (manual); `monitoring` release; platform dashboard; operator-down and cluster alerts to the platform channel; rule tests; live check | stop the operator: a Discord message arrives; the platform dashboard | charts `shophub` 0.3.0, `shophub-discord` 0.3.0 | 7 |
| **2 Per shop** | per-shop dashboard and AlertmanagerConfig from the operator; shop-not-ready and payments-behind alerts; D-3; network rules and metrics port; live check | create a shop: its dashboard appears; break it: both channels | operator 0.5.0, chart 0.6.0, `shophub` chart 0.3.1 | 8 |
| **3 App metrics** | orders by state and database size, HTTP metrics of shop and ShopHub, operator metrics; payments dashboard; live check | 2 waiting, 3 paid, 1 expired are shown as such | shop 0.4.0, ShopHub 0.4.0, charts `shophub` 0.4.0, `shop-operator` 0.6.1 | 5 |
| **4 Logs + Traefik** | Loki, Alloy; access log and SafeNaming; traffic panels; live check with a known set of requests | 404s per endpoint, visitors, GB; a replaced copy's log | charts `shophub` 0.5.0, `shop-operator` 0.6.2 | 4 |
| **5 Traces** | Tempo; OpenTelemetry in both back ends; trace id in logs; live check | an order's trace with its database calls | shop 0.5.0, ShopHub 0.5.0, charts `shophub` 0.6.0, `shop-operator` 0.6.3 | 4 |
| **6 Close** | 24-hour check (SC-004, SC-011), monitoring stopped (SC-012), secret sweep, READMEs, self-review | – | – | 2 |

About 30 tasks. Each phase works without the later ones. Rollout order: research R4.

## Deferred follow-ups

- **Tempo's memory** (maintainer, 2026-12-02): set `GOMEMLIMIT` or raise the 448 MiB limit. Reading all traces by id OOM-killed it once (2026-12-01 19:48:07 UTC); a search over about one minute took it from
  189 to 357 MiB, 4 reads by id from 177 to 282 (other load in the same time not excluded). 16 MiB are left of the limits budget (2,368 of 2,384).
- **No alert on an OOM kill or a pod restart** (maintainer, 2026-12-02): Tempo's OOM kill and restart fired none. No rule looks at restarts or OOM kills; TargetDown needs a target to stay down.

Open item (cause unknown):

- **3 requests to the high shop never reached Traefik** (2026-12-01, just before 19:57:42 UTC, in the sweep: `/`, `/api/shop`, `/api/items`): no entry in its access log, the next three arrived normally, and
  the same requests worked 24 s later. Curl's error was hidden (`-s` without `-S`), so it can't be told whether the PC, Docker Desktop's port or Traefik failed.

## Complexity Tracking

| Item | Why Needed | Simpler Alternative Rejected Because |
|------|------------|-------------------------------------|
| **Manual M1: Grafana admin Secret** | The password must not be in git (Principle VI); once per cluster. Not in `requiredSecrets`: without it only the last part, the monitoring, fails (FR-022) | A generated password would change with each render |
| **Manual M2: certificate renewed with `grafana.localhost`** | The dashboards get their own HTTPS address | `grafana.shops.localhost` needs none but shares its parent domain with the shops; `port-forward` stays the fallback |
| **Manual M0: `.wslconfig`** | The VM and the 2.4 GB stack must fit this PC (R15) | – |
| Loki, Alloy and Tempo (a log and trace back end, which the technology list leaves open) | Requirement 4.1 | – |
| prometheus-operator, kube-state-metrics and Prometheus have cluster-wide read rights, including Secrets for prometheus-operator | They resolve webhook Secrets and read all kinds | Rights per namespace would need upstream chart changes; the restriction of Principle V binds ShopHub and the shop-operator, whose rights stay narrow |
| Beta package for Redis traces (1.21.0-beta.1, pinned) | No stable version exists; `light` shops must be traced with their database calls | Hand-written spans around every Redis call |
| Live checks by hand: operator scaled to 0, a shop's database stopped, monitoring stopped | FR-014, FR-015 and SC-012 need outages | No other way on a real cluster; on throwaway shops only, recorded, undone at once |
| shophub subchart `monitoring` | Requirement 3.3, and `templates/` has a fixed file list | Extra files in `templates/` break the layout check |
