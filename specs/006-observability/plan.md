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

- **ShopHub logs every request at level Information**, with path and query, health checks included: about 8,700 lines an hour without visitors, 226,033 of about 274,500 lines in Loki (39,470 of the others are Tempo's own, raised by the sweep). Nothing secret is in its
  queries. Found in T028, measured in T029.
- **Lines that arrive more than an hour behind newer ones of the same stream are refused** by Loki (199 at Alloy's first start); the panel counts them as lost.
- **A shop's ordinary request writes no log entry**, so the way from a log entry to its trace is proven for shops by tests only.

Accepted limitations (maintainer): order references in the access log's paths; one address for all visitors behind Docker Desktop; Grafana listens on all interfaces of the PC.

### Self-review of the 006 PRs (T030)

Read again on 2026-12-02: the production code and settings of shop #12 and #13, shophub #18 and #19 and shop-operator #16, the templates changed by helm-charts #16 to #21, and
the values and `bring-up.sh` changes of kube-state #22 to #33. **Not read again**: tests, CI scripts, generated files and CRDs, lock files and the dashboards' JSON.
No finding blocks the close; none is a security hole or a wrong number.

| # | Severity | Where | Finding | Decision |
|---|---|---|---|---|
| R-1 | medium | kube-state `tempo` | No `GOMEMLIMIT`; heavy reading OOM-kills it (seen once) | deferred, above |
| R-2 | medium | helm-charts `rules.yaml` | No rule for OOM kills or restarts | deferred, above |
| R-3 | low | helm-charts `rules.yaml` | `TargetDown` left out shop-operator, ShopHub, shops, Prometheus and Alertmanager: if only the scraping of one broke, its panels went empty without a message | **fixed** (maintainer): helm-charts #23 `fe5447c` (`shophub` 0.6.1), kube-state #35 `c42aeb7`; shown live (tasks.md T030). Prometheus' and Alertmanager's own entries only catch a broken scrape: if Prometheus is down nothing is evaluated, if Alertmanager is down nothing is sent |
| R-4 | low | shop, ShopHub `Tracing.cs` | The operator's `POST /internal/chain` is traced: 13,152 of the 13,172 traces listed for a day without visitors (99.8%). Leaving it out would cut Tempo's load | deferred; also helps R-1 |
| R-5 | low | shophub logging | Request logging at Information, see above | deferred, above |
| R-6 | low | shop-operator `wallet_controller.go` | "Wallet created/deleted" is written after the finalizer's update: a crash in between loses the event (never repeats it) | accepted, in the README |
| R-7 | low | shop-operator `shop_controller.go` | A dashboard or alert route already made stays if the template is removed or the webhook name becomes empty; both go with the Shop | accepted |
| R-8 | low | `LineConsole.cs` (both) and Loki's link | A path or query that contains `trace=` and 32 hex digits is logged by ShopHub and gives a wrong link (Grafana takes the first match). Only misleads a maintainer | deferred, gone with R-5 |
| R-9 | low | `LineConsole.cs` (both) | Only CR and LF are escaped, not other control characters (terminal escapes when reading with `kubectl logs`) | deferred |
| R-10 | low | kube-state `monitoring` | The sidecar loads labelled ConfigMaps and Alertmanager takes AlertmanagerConfigs from every namespace. Only the operator and maintainers can make them | accepted |
| R-11 | nit | READMEs | helm-charts called two charts placeholders, shop-operator its shop image; settings of 0.5.0 missing | fixed by T030's PRs |

Open item (cause unknown):

- **3 requests to the high shop never reached Traefik** (2026-12-01, just before 19:57:42 UTC, in the sweep: `/`, `/api/shop`, `/api/items`): no entry in its access log, the next three arrived normally, and
  the same requests worked 24 s later. Curl's error was hidden (`-s` without `-S`), so it can't be told whether the PC, Docker Desktop's port or Traefik failed.

### Retrospective notes

- **A hidden failure must stop the next step** (standing rule, maintainer, 2026-12-02). At the close, the merge helper's output was piped through `tail`: its refusal (the spec repo has no
  CI checks) was hidden and `spec-006-done` was pushed on the unmerged commit for about two minutes. From now on no command whose success matters is piped through `tail`, `head`, `grep`
  or the like without `set -o pipefail` (bash), or without checking `$LASTEXITCODE` (PowerShell) before the next step.
  In Claude Code's Bash tool a top-level `set -euo pipefail` has no effect (tested: `set -e; false; echo x` prints x), so the steps run inside
  `bash -euo pipefail -c '...'` or a script file, or are chained with `&&`.
- **Audit of the 006 steps that relied on a top-level `set -e` or `set -o pipefail`** (2026-12-02, maintainer's request). Three calls:
  - **Interim (2026-12-01 07:07 UTC) and final (15:31 UTC) window checks**, `python win.py check | tee`, read-only. Their exit codes were never seen (`$?` showed `tee`'s).
    **Not independently verified**: both reports are complete (every section down to the last line, no traceback), but no exit code, cluster state or GitHub state
    confirms them, and the window's data is now past Prometheus' one-day retention. SC-004 and SC-011 rest on these two reports.
  - **Close (2026-12-02 00:59 UTC)**: deleting the misplaced tag, merging PR #7, tagging again. Its guards (the tag's commit, the PR's head) could not have stopped anything.
    Verified afterwards on GitHub: the deleted tag pointed to PR #7's head `a7ffccf`; PR #7 is merged as `fe816f2` with the same tree (`fb96fb7`); `spec-006-done` points to
    `fe816f2`; the branch `006-observability` is gone.
  - `land.sh` sets `set -euo pipefail` inside a script file, where it works (tested), so its merges are not affected. The one hidden failure there came from piping its output (above).
- **Leftover test account** (2026-12-02): `t030-window@example.test`, registered through ShopHub's normal registration for the re-run of the
  24-hour window (007 T001), because `t024-live@example.test`'s password was deleted in 006's cleanup (it is not reset, so that account stays
  too). Its generated password was only in `C:\Git\shophub-workspace\t030-window\` (not in git); that folder was deleted after the
  window shops were deleted. Both accounts remain in ShopHub's database.
- **SC-004 and SC-011 rest on the original window, whose exit code was never observed** (audit above). The re-run meant to replace it
  (007 T001) was started and then **deliberately stopped for time** (maintainer, 2026-12-02), and its final check was not run.
  - It started at **2026-12-02T08:37:56Z** with two shops: `sjw32pmpn6` (high, PostgreSQL) and `sfimfz7p7y` (standard, Redis). Free
    memory at the start was 1.40 GB, below the 1.5 GB gate.
  - It was stopped after **2.22 h** (10:51 UTC). Partial result, report and verdict both exit 0: 0 alerts firing or pending, 0 Discord
    messages, monitoring memory max 1,274 MiB of 2,560, 0 restarts, 0 OOM kills, 266 of 266 samples, no Helm change. The lowest free
    memory logged was 1.69 GB.
  - 2.22 of 24 hours doesn't replace the original window. **Accepted known limitation** (maintainer).
  - The two shops were then deleted through ShopHub. Read back: no Shop, no derived object, no volume left, and ShopHub lists none.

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
