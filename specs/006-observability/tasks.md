# Tasks: Observability (Requirement 4.1)

**Input**: Design documents from `specs/006-observability/` (plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md)

**Tests**: included (Principle III): rule tests, envtest, xUnit with Testcontainers, kind e2e.

**Organization**: by the delivery phases the maintainer fixed (plan.md), each demoable without the later ones. `[US]` labels name the user story a task serves;
US2 (dashboards) is delivered over Phases 1 to 4.

**Rules**: merges, tags, releases, GitHub settings and bring-ups need the maintainer's approval each time. Own branches and spec commits are pushed at once; commit at each phase end.
Hand cluster changes only where quickstart.md records them. No secret in chat, in output or in git. Each PR: self-review, CI green, mutation check of new rules and fixes.
Paths are relative to the workspace; repositories are siblings of `shophub-specs`.

## Phase 1: MVP (US1, US2)

**Goal**: the stack runs; the platform dashboard is there; a stopped operator and a cluster problem reach `platform-alerts`.

**Independent test**: quickstart Phase 1.

- [x] T001 **Maintainer (M0, M1, M2)**: PC memory, Grafana Secret, certificate (quickstart.md "Manual steps"); Claude checks read-only: `MemTotal`, free memory and commit, the Secret's keys (names and lengths), the certificate's names
- [x] T002 kube-state releases `prometheus-crds` (before `traefik`) and `monitoring` (last) in `clusters/local/{prometheus-crds,monitoring}/{helm,values}.yaml`: as in contracts/monitoring.md, incl. the NetworkPolicy as an extra manifest, the host's file systems for node-exporter, Ingress `grafana.localhost`, Grafana `/metrics` off, Secret `monitoring-grafana`, no CRDs from the stack; `cluster.yaml` (`releaseOrder`, certificate help), `.github/upstream-charts.yaml`, README; e2e with a throwaway Secret and, without it, the platform still installed (FR-001, FR-004, FR-013, FR-019, FR-020, FR-021, FR-022, SC-009)
- [x] T003 [P] kube-state check `memory` in `.github/scripts/check-memory.sh` (with bats tests): every container of the monitoring releases has a memory limit, also the ones prometheus-operator makes from the `Prometheus` and `Alertmanager` objects and its reloader arguments, and the sum is at most 2,384 MiB (SC-011); ask before making it a required check
- [x] T004 [P] [US2] helm-charts subchart `charts/shophub/charts/monitoring/` (0.1.0): platform dashboard ConfigMap with CPU, memory, file system and network of the cluster, operator up or down, ShopHub, shops ready and not ready, current alerts; `charts/shophub` 0.3.0; objects only where their CRD exists, `install` CI with and without the CRDs (FR-011, FR-013, FR-019, FR-022)
- [x] T005 [US1] Rules in `charts/shophub/charts/monitoring/templates/rules.yaml`: `OperatorDown`, `ShopHubDown`, `NodeNotReady`, `NodeMemoryLow`, `NodeCPUHigh`, `NodeDiskLow`, `TargetDown`; `promtool test rules` job in `helm-charts/.github/` (fires, doesn't fire, clears, absent metric) (FR-014, FR-016)
- [x] T006 [P] [US1] helm-charts `charts/shophub-discord` 0.3.0: `templates/alertmanagerconfig.yaml` for `platform-alerts-discord-webhook` (contracts/monitoring.md "Routes") ; only where the CRD exists (FR-017, FR-020, FR-022)
- [x] T007 [US1] Roll out and check live: merge and bring up `prometheus-crds`, `shophub` 0.3.0, `shophub-discord` 0.3.0 and `monitoring`; the host's file systems are measured; quickstart Phase 1 with the real Discord endpoint; record times and memory (FR-006, FR-019, SC-001, SC-009, SC-011)

  Progress (2026-11-29):
  - T001 open. Checked: no `.wslconfig` in the profile, `MemTotal` still 7.8 GB, WSL up for 16.5 h (not shut down), Firefox and Chrome running;
    1.95 GB free (needs 4), 7.9 GB of commit left (needs 5). T007 waits for it.
  - T004 to T006: helm-charts #16, CI green, not merged. Rules: 27 changed versions, all noticed after two tests were strengthened.
  - T002, T003: kube-state #22, CI green incl. e2e on kind, not merged. Found and fixed on the way: the Grafana chart's role reads every Secret of the
    cluster (own role, ConfigMaps only; kube-state-metrics without secrets too); node-exporter on the host network would escape
    NetworkPolicies; the stack drops the node's network series; `check-images.sh` took a YAML separator for an image (fixed in both
    repositories); the e2e DNS probe lost its output.
  - The chart versions are raised in kube-state in a third PR after #16 is published. `memory` is not a required check (to be decided).

  - T001 checked (2026-11-29): `.wslconfig` as proposed, VM 7,099,596 kB, WSL restarted; Grafana Secret with both keys (password 32 characters,
    no newline); certificate with the three names, key matches, ShopHub answers with it. **Not met: free memory 2.44 GB of 4** after the
    VM gave back its cache (commit left 9.6 GB of 5). T001 stays open and the bring-up waits for the maintainer.
  - Merged: helm-charts #16 (`a54fbca`; charts 0.3.0 published), kube-state #22 (`117a4fc`) and #23 (chart versions, `93d79e9`); `main` CI green. `memory` is a
    required check. Nothing is on the cluster yet.

  - **T007 live (2026-11-29, UTC).** The maintainer lowered the free-memory threshold to 2 GB for Phase 1 only (stop under 0.7 GB for a minute); 4 GB
    stays for Phase 4, after a reboot with only VS Code and Docker open. Started with 2.55 GB; bring-up 16:29:24 to 16:33:38, lowest 0.90 GB: 2 installed, 2 upgraded, 4 unchanged.
    - **SC-001:** operator scaled to 0 at 16:34:24 (hand change, back to 1 at 16:37:29): pending after 33.1 s, firing after 153.3 s, message accepted by
      Discord after **185.0 s**; "resolved" accepted **58.5 s** after scaling back (limits 5 min each). 2 sent, 0 failed, no other alert. The
      messages' appearance in the channel is the maintainer's to confirm.
    - Dashboard loaded; every panel has data except the two tables that are empty without shops and alerts. 11 targets up, 7 rules ok. The host's disk is measured (`/dev/sdd`). It
      is the VM's disk: a full Windows drive C: is not seen by `NodeDiskLow` (known limitation).
    - Access: `https://grafana.localhost` valid certificate; sign-in page 200, search without sign-in 401, `/metrics` 302; no other monitoring route. From `shops`, Prometheus, Alertmanager,
      kube-state-metrics, node-exporter and Grafana are refused; from `monitoring` all answer (control). Grafana and kube-state-metrics can't list Secrets.
    - Memory: monitoring peak 725 MiB (limit for Phase 1 1,408), 0 restarts, about 30,000 series. Windows: free memory was 0.43 GB at 16:39:54, after the bring-up, then back to about
      2.1 GB when WSL dropped its cache (Firefox was running again). Whether it stayed under 0.7 GB for more than a minute is not known; nothing was running that could be stopped.
    - The signed-in dashboard itself was not opened (Claude doesn't use the password).

  - Maintainer's checks (2026-11-29): Discord shows FIRING and RESOLVED OperatorDown, readable; the signed-in dashboard's panels look right. **Phase 1 closed.**
    For Phase 2's live check: at least 2.5 GB free with Firefox closed, else stop and reboot.

**Checkpoint**: MVP demoable. Commit (spec repo).

## Phase 2: Per-shop dashboards and alerts (US1, US2, US3)

**Goal**: every shop gets its dashboard and its own alert route automatically; Wallet events are logged.

**Independent test**: quickstart Phase 2.

- [x] T008 [P] [US2] shop-operator `internal/resources/monitoring.go`: builders for the dashboard ConfigMap and the AlertmanagerConfig (data-model.md `Per-shop objects.Dashboard`, `Per-shop objects.AlertmanagerConfig`); unit tests incl. names that need JSON escaping
- [x] T009 [US2] shop-operator `internal/controller/shop_controller.go`: apply both after the Deployment, kind detection, ConfigMap cache by label, flags (contracts/operator.md); never part of readiness; envtest: created, restored after a hand change, updated with a new template, gone with the Shop, CRD missing, webhook name not known yet (FR-002, FR-012, FR-018, FR-022, SC-005)
- [x] T010 [P] [US3] shop-operator `internal/controller/wallet_controller.go`: D-3 log lines (data-model.md `Wallet event (D-3)`); envtest: once each, after a restart, without the label (FR-010)
- [x] T011 [P] shop-operator `internal/resources/{resources,routing}.go`, `cmd/main.go`: port `metrics` 8082, `METRICS_PORT`, the optional tracing variables, the NetworkPolicy rule for Prometheus, operator metrics on 8080; unit tests (FR-006)
- [x] T012 [US2] helm-charts `charts/shop-operator` 0.6.0: template ConfigMap `shop-dashboard-template` with resources, readiness and payment reading, mounted with a checksum annotation; flags; Role for ConfigMaps and AlertmanagerConfigs in `shops`; PodMonitors for operator and shops; NetworkPolicy for port 8080; all of it only where the CRDs exist, tested with and without (FR-002, FR-012, FR-018, FR-022)
- [x] T013 [US1] Rules `ShopNotReady` (all three sources) and `PaymentsNotRead` in `charts/shophub/charts/monitoring/templates/rules.yaml` with tests for create, change, delete, operator down, payments off, a changed reason; `charts/shophub` 0.3.1 (FR-004, FR-015, SC-002, SC-003)
- [x] T014 Release operator 0.5.0 and the charts; kube-state PR; bring up (ask each time)
- [x] T015 [US1] Live check: quickstart Phase 2 with two throwaway shops; record times; delete them through ShopHub (SC-002, SC-003, SC-005, SC-007)

  Progress (2026-11-29), code and CI only, nothing merged:
  - T008 to T011: shop-operator #16, lint and tests green; 29 behaviours broken on purpose, all noticed (four tests were too weak at first, one was flaky: fixed).
  - T013: helm-charts #17 (`shophub` 0.3.1), green; 25 of 26 mutations noticed, the other is equivalent. kube-state #24 (`shophub_wallet_created`), green, e2e checks the Shop
    and Wallet metrics on real objects. Changed from the contract: one condition instead of two, because two rules of one name would
    resolve each other's alert; "never read" is covered by the Wallet's creation time.
  - T012: helm-charts #18 (chart 0.6.0), draft: everything green except `install`, which needs the released image 0.5.0.
  - Scratch scripts that change the cluster now refuse an import, and a run without LIVE_RUN and a flag.

  - Merged and released (2026-11-29, maintainer's approval): shop-operator #16 (`ac736a5`, tag and image `v0.5.0`), helm-charts #17 (`0c45b63`, `shophub` 0.3.1) and
    #18 (`496aaef`, `shop-operator` 0.6.0, CRDs and RBAC from v0.5.0), kube-state #24 (`3ea95ca`) and #25 (chart versions, `78ffca0`).
    CI of #18 found that the operator doesn't notice monitoring CRDs that appear after its start: the chart now restarts it then.
  - **Not brought up yet (T014 open):** the cluster still runs chart 0.5.2 / operator 0.4.2 and `shophub` 0.3.0. The maintainer reboots with only VS Code and Docker; then
    check memory (at least 2.5 GB free, else stop), bring up, then T015 (approved as written: two throwaway shops, real Discord channels and alerts, database stop, operator at 0
    for about 12 min, wallet change, both deleted through ShopHub; tell the maintainer before it starts). Save the operator's log before the bring-up.

  - **T014/T015 live (2026-11-29, UTC),** after the reboot. Bring-up 22:13:35 to 22:15:07 (started with 3.17 GB free, lowest 2.82): operator 0.5.0 (chart 0.6.0), `shophub` 0.3.1,
    `monitoring` upgraded, 5 unchanged. Two throwaway shops: A `sw3tgebtv3` (PostgreSQL, name with quotes, ć and `<b>`), B `s3knrgird5` (Redis).
    - **SC-005:** each has its own dashboard, loaded by Grafana within 1 s of Ready, every panel with data within 20 s; titles exact; series with a pod or shop name belong to their own
      shop. 0 messages during creation. The signed-in dashboards were not opened by Claude.
    - **SC-003:** B's database stopped at 22:29:41 (hand changes, undone at 22:41:05): ShopNotReady firing after 653 s, its 2 messages (platform and B, not A) accepted by Discord
      after **683 s** (limit 900); resolved 59 s after undoing. First attempt not counted: the script took PaymentsNotRead's messages for ShopNotReady's and undid the stop
      before its message was sent. The operator also noticed the stopped database (condition false within 53 s), so the need for the rule's database source was not shown.
    - **SC-002, K-5:** operator at 0 from 22:42:22 to 22:54:26 (724 s): OperatorDown active after 155 s; PaymentsNotRead active for both shops 390 s after the last read, messages by
      22:47:58, at most 442 s after it (limit 600), each to its own channel and the platform's. Exactly 5 messages, 0 failed, all alerts over 71 s after scaling back.
    - **SC-007, D-3:** all 3 creations and 3 deletions exactly once with both names; w2 created 22:55:54 before w1 deleted 22:56:27 (the order 004 D-2 could not show); a restarted operator
      logged none again.
    - FR-006: operator metrics refused from `shops`, read by Prometheus (control). Deletion through ShopHub: nothing left after 9.6 and 2.3 s, Grafana dropped the dashboards after 9.8
      and 2.5 s, routes gone, 0 messages, 0 operator errors. K-15 seen live: the wallet change's own reply says `preparing`.
    - Sweep over 36 values, incl. the monitoring's logs, resources, APIs and Helm release and the saved logs: 0 secrets. The one match is the chart's own default Alertmanager
      configuration (no URL, no credential). Not swept: the test owner's password, the Discord messages.
    - Memory: monitoring about 850 MiB (Phase 1: 725), 0 restarts. Windows 1.46 GB free at the end.
    - The operator's log was saved before each stop; lines between a save and the pod's end (the restart test) are missing. The test owner `t015-live@example.test` stays (no delete endpoint).
    - Maintainer's check (2026-11-30): all 12 messages in `platform-alerts`, readable. **Phase 2 closed.**
    - **ShopNotReady's extra database check was not shown to be needed live**: with the operator running, it noticed the stopped database itself within 53 s. The check matters only
      while the operator is down (or misses it); that combination is covered by promtool tests, not observed live.

**Checkpoint**: US1 complete. Commit.

## Phase 3: App metrics (US2)

**Goal**: orders by state, database size and HTTP metrics of the apps; the payments dashboard.

**Independent test**: quickstart Phase 3.

- [x] T016 [P] [US2] shop `src/Shop.Api/Observability/Metrics.cs` and both stores: listener on `METRICS_PORT`, `shop_orders`, `shop_database_bytes`, HTTP histogram by route template; tests on PostgreSQL and Redis: exact counts over 3 store instances, port isolation, a failing database gives no value (FR-003, FR-006)
- [x] T017 [P] [US2] shophub `src/ShopHub.Api/Observability/Metrics.cs`: the same listener with HTTP metrics; tests for port isolation; `charts/shophub` 0.4.0: Service port, the existing NetworkPolicy in `templates/ingress.yaml` extended, ServiceMonitor in the subchart (FR-001, FR-006)
- [x] T018 [US2] Payments dashboard in `charts/shophub/charts/monitoring/` and the orders and database panels of the per-shop template in `charts/shop-operator` 0.6.1 (FR-011, FR-012)
  - **T016–T018 (2026-11-30), merged and released:** shop #12, shophub #18, helm-charts #19, kube-state #26.
    - The files are `ShopMetrics.cs` and `HubMetrics.cs`; the package is `prometheus-net` 8.2.1 (the listener and the labels are our own code, so `.AspNetCore` is not needed).
    - Redis: the first version asked `INFO` through the client, which refuses it without admin mode, so light shops would have had no numbers. Found by the contract test; the numbers now come from one script.
    - 9 mutations of shop's counting, isolation, labels, timeout and cache: 9 killed. ShopHub: no mutation run.
    - The dashboards' order queries run in promtool with 3 copies; all 49 panel queries accepted by the live Prometheus (syntax only: no shop reports orders yet).
    - Red until the release were helm-charts `install` (image 0.4.0) and kube-state `charts-exist`, `render`, `e2e`; rerun green on the same heads. Released: shop, ShopHub and chart `shophub` 0.4.0, chart `shop-operator` 0.6.1; kube-state merged. Bring-up (T019) waits for approval.
    - CI dashboard check: the minimum of 2 is for `charts/shophub` only; run on broken copies it fails for either or both dashboards missing, empty, invalid or unlabelled. A renamed one is caught by `install`, a copy by the promtool step.
  - **T019 bring-up (2026-11-30, UTC)** 00:02:22 to 00:03:46: shop-operator 0.6.1 and shophub 0.4.0 upgraded, 6 unchanged; started with 3.00 GB free, lowest 1.25. Both ShopHub copies are
    scraped, `/metrics` is 404 on the public address, the payments dashboard was written for Grafana (not opened signed in), all its queries answer, 0 alerts, 0 operator errors, 22 pods ready.
    - **Finding:** the metric's label `endpoint` collides with the one Prometheus adds to targets, so the route is stored as `exported_endpoint` (contract: route template as label). No panel uses it yet.
    - The 1,307 to 1,351 MiB peak of monitoring (22:10:36) is proven a double count: 18 series instead of at most 9 after the restart; one per container, the 8-hour peak is **865 MiB**.
    - Maintainer, 2026-11-30: thresholds 1.5 GB (research R15), retention 1 day (FR-021); heavy tests in CI.
- [x] T019 Release shop 0.4.0, ShopHub 0.4.0 and the charts; kube-state PRs; bring up (ask each time)
  - **T020 live check (2026-11-30, UTC)** Shop `s2cckenylc` (`high`, PostgreSQL, 3 copies of shop 0.4.0) created 00:21:21, Ready after 28 s, payments read after 29 s, deleted after the check.
    - All 3 copies reported **2 waiting, 3 paid, 1 expired** at 08:04:03, and both dashboards' queries gave the same numbers. The maintainer confirmed both dashboards in Grafana: 2/3/1 (not 6/9/3),
      about 2 min behind, 3 of 3 copies, 0 alerts, 0 restarts, 4 CPU and memory lines, everything readable.
    - Order of events: `H0JH31AJVE` unpaid, seen Expired in the morning (the moment wasn't measured); then paid by the maintainer, 1.00 mUSDT each to C: `FA0VZAASDJ` (block 12242243), `V2Y2GKATMC` (12242252),
      `NQE8YF81TV` (12242275); then the unpaid `88QDPYHT50` and `A3P3834QCK` (08:03:47). Transactions as recorded by the shop, not read again from the chain.
    - The maintainer sent the three references before the third was Paid (PendingPayment at 08:00:27, mined 08:02:00). Nothing was placed until all three were Paid; no effect on the result.
    - Isolation (FR-006): 8082 of the shop and ShopHub and the shop's 8081 refused from pods in `shops` and `default` (network control ok); public `/metrics` 404; Prometheus scrapes them.
    - Alerts: `ShopNotReady` pending for one sample at creation, nothing fired; Discord's counter unchanged (22, 0 failed). Operator errors 0.
    - After deleting (9.7 s): 0 objects of it in all listable kinds, no volume, its dashboard file removed by the sidecar, its series gone from instant queries, URL 404, 22 pods ready.
      Its samples stay until retention; the test owner `t020-live@example.test` stays (no delete endpoint).
    - Sweep over 20 values, incl. the saved logs: 0 secrets; the one match is the chart's default Alertmanager configuration again (as in T015). **Limit:** run after the delete, so it covers neither
      the shop's own secrets (database, admin) nor its pods' logs; T029's sweep must run while a shop exists.
      Eight of its searches also had no positive control (the control text wasn't in that data). **So it's incomplete: T024's sweep replaces it** (maintainer, 2026-11-30).
    - Memory: 1.24 GB free at 07:33 (below the gate, so the payments waited) and 3.5 GB three minutes later without any change by us; lowest reading 0.90 GB at 09:04:13 local, above the stop rule (0.7). Sampled only
      at those times. Free memory jumped by about 2 GB at 08:35:09 and 09:05:09 local; cause not known.
- [x] T020 [US2] Live check: quickstart Phase 3 (the maintainer pays 3 orders with MetaMask)

**Checkpoint**: commit.

## Phase 4: Logs and entry point (US2, US3)

**Goal**: all logs searchable after their copy is gone; exact traffic numbers.

**Independent test**: quickstart Phase 4.

  - **T021 to T023 merged (2026-11-30), not yet on the cluster**: kube-state #28 `223ffbf` (T021, T022), helm-charts #20 `331c4e6` (T023: `shophub` 0.5.0, `shop-operator` 0.6.2, `exported_endpoint` becomes `route`,
    `TargetDown` for Traefik, Loki and Alloy). kube-state #29 `b52f4a9`: chart versions, and a check of the label `route` in CI.
    - CI counts a known set of requests through the real Traefik, Alloy and Loki, and runs every Loki query of the dashboards on a real Loki. Mutation check in CI: 32 of 32 caught, after it had found
      4 survivors: 3 were gaps in the tests, 1 a setting without effect (removed).
    - `bring-up.sh` waited for CRDs of switched-off subcharts, which Loki's chart has; it now asks Helm what it would install.
    - **Known limitation** (accepted by the maintainer: testnet, Grafana sign-in required): the access log's paths contain order references. Plain counts on the platform dashboard include Grafana's own requests.
- [x] T021 [P] [US3] kube-state releases `loki` and `alloy` (`clusters/local/{loki,alloy}/`): retention, intake limits, labels (the shop also for database pods, by name, tested for CNPG and Redis), JSON access log parsing, NetworkPolicies, datasource (FR-007, FR-021)
- [x] T022 [P] [US3] kube-state `clusters/local/traefik/values.yaml`: JSON access log as in contracts/monitoring.md "Access log", `providers.kubernetesCRD.safeNaming: true`, Traefik metrics for Prometheus only (FR-001, FR-008, FR-009)
- [x] T023 [US2] Traffic panels: total, 2xx/3xx, 4xx/5xx, 404s per path, unique visitors, GB, all over 24 h, every query with `__error__=""` and the number of dropped lines shown next to them; per-shop template in `charts/shop-operator` 0.6.2 and platform dashboard in `charts/shophub` 0.5.0 (FR-005)
  - **T024 live check (2026-11-30, UTC)** Bring-up 11:00:33 to 11:04:39 after a reboot: loki and alloy installed, traefik, shop-operator 0.6.2, shophub 0.5.0 and
    monitoring upgraded, 4 unchanged; started at 1.75 GB free, lowest 1.27. `TargetDown` for Loki and Alloy was pending, as expected; nothing fired, 0 Discord messages.
    - Shops `swcvebov3s` (`high`, PostgreSQL) and `sttp4h3amt` (`standard`, Redis). Free memory was 0.08 GB at 11:07:53 when the second started, for at most 29 s; then 2.7 GB.
    - Known set: 60 requests (50 of 2xx/3xx with 10 of 304, 10 of 4xx; 7 of 404 on 3 paths), 28,801 bytes, 2 browsers: **exact** on the dashboard's own queries within 7 s; the other shop's request and 3 plain
      HTTP redirects weren't counted. An access log entry was found after 1.2 s. **Limit:** behind Docker Desktop every client has one address (172.18.0.2), so visitors differ by browser only.
    - Replaced copies of operator, ShopHub and shop: each old log and its last known line found; PostgreSQL's and Redis' logs by shop; no SafeNaming warning; no cookie, authorization or query in the access log.
    - Retention (SC-014 b): Loki 1d, deletion on; Prometheus 1d or 2 GiB in its loaded configuration and at run time (its flag page shows how the process was started, 3d).
    - Loki's peak 104 MiB of 288, Alloy 77 of 160, the whole monitoring 1,062 MiB (40 minutes, light load).
    - The maintainer compared the panels in Grafana: all numbers match, "Log lines not counted" renders two values without an error. Both shops stay and are reused for the 24 h window.
      Before image, taken by the maintainer at 14:01 local time (UTC+1): evidence/t024-lost-panel.png ("Value #A", lost 0, Requests and Traffic red at normal values). After the fix: evidence/t028-lost-panel.png (T028).
      The two show different dashboards (the shop's and the platform's); the panel is the same.
    - **Finding:** Loki refused 199 lines (`too_far_behind`) at Alloy's first start: log files from before, more than an hour older than newer lines of the same stream. None of the live check's. The panel's "lost"
      number showed 0, because `increase()` doesn't see a counter that starts above 0. Fix with a test in Phase 5's charts.
    - **Full secret sweep with both shops running** (replaces T020's): 44 values also as base64, JSON and URL, 192 searches (git, logs, all of Loki, Prometheus labels, APIs, resources, Helm releases, web answers, saved logs),
      none empty, each with a content control and a matcher control: **0 secrets**. The one match is the chart's default Alertmanager configuration (no URL, token or webhook). Not searched: 2 values too short to be secrets
      (a namespace name, a user name).
- [x] T024 [US3] Roll out (ask each time) and check live: quickstart Phase 4; compare a known set of requests exactly, 0 dropped lines (SC-006, SC-008)
  - Before the bring-up the maintainer is told and reboots with only Docker and VS Code open; it also applies the 1-day retention (kube-state #27). Measure Loki's real peak.
  - Retention (maintainer, 2026-11-30; SC-014): mechanism proven in CI (kube-state #30), 24 h window not observed live. (a) CI shows old data deleted and newer kept in Loki, Prometheus and Tempo; (b) the 1-day setting is
    confirmed live in Prometheus and Loki here, and in Tempo in T028, when it is first on the cluster.
  - The maintainer sees the panel "Log lines not counted (24 h)" rendered in Grafana before T024 is ticked.
  - A `TargetDown` message for Loki or Alloy during the bring-up is expected; only noted.
  - **Full secret sweep while the test shop still exists, before it's deleted**: T015's scope plus Loki, with a positive control for every search. It replaces T020's incomplete sweep.

**Checkpoint**: US2 and US3 complete. Commit.

## Phase 5: Traces (US4)

**Goal**: one request can be followed through a back end.

**Independent test**: quickstart Phase 5.

  - **T028 rollout and live check (2026-11-30, UTC)** Merged: shop #13 `54102a2`, ShopHub #19 `7ca7b79` (both released as 0.5.0), helm-charts #21 `47b1e68`,
    kube-state #31 `0aaf4cc` and #32 `7fbe5f0`. Asked for by the maintainer and added to #21: names for both numbers of "Log lines not counted", red only for problems (Grafana's hidden default is red from 80), TargetDown for Tempo.
    - Bring-up 14:42:18 to 14:45:04: tempo installed, shop-operator, shophub and monitoring upgraded, 7 unchanged; 4.22 GB free at the start, lowest 1.77. 0 restarts, 0 alerts, 0 Discord messages.
    - **SC-013: 20 of 20** requests (6 to each shop, 8 to ShopHub) found as traces within 33 s, each with its database calls and shop; ShopHub's two calls to a shop in the same trace. Only listed attributes, 0 events,
      0 health or metrics traces (control: 25 traces).
    - A ShopHub log entry's trace id finds its trace. **Limit:** a shop writes no log entry during an ordinary request, so for the shop this is proven by tests only.
    - Tempo at 0 copies (quickstart; undone after 35 s): a shop's median answer 68.4 ms with and 66.7 ms without it. Those traces are lost, earlier ones are still there after its restart.
    - Retention (SC-014 b): Tempo's running configuration has 24h in both places; intake 1 MB/s, burst 2 MB.
    - "lost" now shows 199 on all three dashboards' own queries.
    - Memory 1,163 MiB of monitoring right after; Tempo 45 of 448, Grafana 365 of 448 after its start.
    - The maintainer looked in Grafana: panel and colours match, unreadable 0 and lost 199, the trace shows ShopHub and the shop with database calls, the link from a log entry works
      (evidence/t028-lost-panel.png, t028-trace.png).
    - Grafana's limit 448 to 512 MiB on the maintainer's order (365 measured), kube-state #33 `d9aa58a`: sum 2,368 of 2,384. Applied 15:22:20 to 15:23:47, only `monitoring` upgraded, lowest 1.89 GB free, Grafana 0 restarts.
    - Found, older than this phase: ShopHub logs each request's address with its query at level Information, health checks too. Nothing secret is in ShopHub's queries; recorded as a follow-up.
  - **T025 to T027 merged (2026-11-30)**: kube-state #31 (Tempo; a flood of 19 MB in 1 s: 14 of 100 requests accepted, 86 rejected; the retention test covers Tempo), shop #13, ShopHub #19, helm-charts #21
    (tracing address; "lost" exact: 199 on the live Prometheus, where the old formula shows 0). Mutation check in CI: shop 26 of 26 (one by the timeout), ShopHub 28 of 28 and Tempo 12 of 12, after it had found 2 and 2 survivors
    (gaps in the tests, closed); the "lost" formula 3 of 3.
    - Only listed attributes leave the apps, without paths (a client can type anything there) and without events (exception texts). A trace id that comes through the entry point is ignored.
    - Limit: pods of one app share a stream, so Loki refuses lines that arrive more than an hour behind newer ones (a collector that was down); the panel counts them as lost.
    - Limit: the traces of a time when Tempo is down are lost (Edge Cases); TargetDown reports it.
- [x] T025 [P] [US4] kube-state release `tempo` (`clusters/local/tempo/`): retention, the intake limit in contracts/monitoring.md proven by a rejected flood, NetworkPolicy for 4318, datasource with links from logs (FR-021, FR-024)
- [x] T026 [P] [US4] shop `src/Shop.Api/Observability/Tracing.cs`: OpenTelemetry as in research R10 (pinned beta for Redis), trace id in logs; tests with an in-memory exporter: database spans on both stores, health and metrics not traced, no query string, cookie, header, body or database value, an unreachable collector doesn't slow a request (FR-023, FR-025)
- [x] T027 [P] [US4] shophub `src/ShopHub.Api/Observability/Tracing.cs`: the same, and a call to a shop continues the trace; tests
- [x] T028 [US4] Release shop 0.5.0 and ShopHub 0.5.0; the tracing address in `charts/shop-operator` 0.6.3 and `charts/shophub` 0.6.0; kube-state PRs; bring up (ask each time); quickstart Phase 5 (SC-013); Tempo's 1-day retention confirmed live (SC-014)

**Checkpoint**: US4 complete. Commit.

## Phase 6: Close

  - SC-004 and SC-011 (maintainer, 2026-11-30): the full 24 hours, no deviation. The window starts only after Phase 5's bring-up, with T024's 2 throwaway shops (not new ones) and the whole stack including Tempo, and runs overnight.
    Nothing is merged or deployed on the cluster during it. Spec 006 closes when it ends (2026-12-01).
  - **24 h window: from 2026-11-30 15:24:17 UTC to 2026-12-01 15:24:17 UTC.** At its start: 35 containers ready, 0 alerts (also none pending), 23 of 23 targets up, 0 Discord messages, monitoring 1,232 MiB,
    PC 2.03 GB free. Baseline of every container's restarts, pod and Helm revision saved; nothing is merged or deployed and no request is sent to the shops until the end.
- [x] T029 Final checks: quickstart Phase 6 (24 hours: SC-004, SC-011; monitoring stopped: SC-012, the maintainer pays; sweep SC-010); every SC recorded with its limits in spec.md "Validation"
  - **SC-004 and SC-011 hold over the full window** (read-only check 2026-12-01 15:31 UTC, for 2026-11-30 15:24:17 to 2026-12-01 15:24:17 UTC; nothing on the cluster was changed by hand, Helm revisions as at the start):
    - SC-004: 0 alerts firing and 0 pending at any evaluation, 0 Discord messages sent, 0 failed.
    - SC-011: monitoring at most 1,320 MiB (2.5 GB is 2,384), 1,137 at the end; no container restarted, was replaced, was not ready at any sample or ran out of memory, in any namespace; 0 targets down.
    - Samples: 2,880 of 2,880 for the memory sum and for kube-state-metrics, none missing for any other target: the PC didn't sleep.
    - Highest per container against its limit: Grafana 402 of 512 MiB (266 at the end), Tempo 288 of 448 (160 at the end, up and down between 105 and 206 in three-hour steps), Prometheus 375, Loki 114, Alloy 86.
    - Limits: no visitors (Traefik counted 0 requests), but not idle: the operator's reports to the shops made about 550 traces an hour and ShopHub logged its health checks (about 8,700 lines an hour); memory is sampled every 30 s, so a shorter peak isn't seen; readings are the working set, not the limits' sum.
  - **SC-010 sweep** (2026-12-01, both shops existing, 50 known values in 4 forms each, 2 controls per search): git histories and files, PR and release texts, logs, Loki, Prometheus, APIs, YAML, Helm, responses, saved logs.
    1 match, the same as in T024: the chart's default Alertmanager config in the Helm manifest (0 credential keys in it); 0 other matches. 2 searches lacked a control and were repeated with it
    (a wrong control of mine; 3 requests that never reached Traefik, cause unknown: curl's error was hidden).
    - Tempo: a first run read 13,471 of 13,526 whole traces (0 matches, control ok); the other 55 gave no answer and were not read. Its tag values weren't read. After that run only the 4 traces of the
      sign-ins and password reveals were read, with control: 0 matches.
    - **My first run OOM-killed Tempo at 19:48:07 UTC** (reading every trace by id; limit 448 MiB, no GOMEMLIMIT), after the window; it restarted by itself in 1 s, no alert fired, 0 Discord messages.
      Reading 4 traces by id raised it from 177 to 282 MiB, and a search over about one minute from 189 to 357. **Follow-up for the maintainer: a heavy reader can crash Tempo.**
    - **Accepted by the maintainer with its limits (2026-12-02).** The two follow-ups (Tempo's memory; no alert on an OOM kill or restart) and the open item (3 requests) are in plan.md "Deferred follow-ups".
    - Limits: Grafana's own database and the images in the repositories weren't searched, nor were secrets of shops deleted earlier; Discord messages only through the alerts they're built from; CI logs weren't searched.
  - **SC-012 (2026-12-01, UTC)**: at 23:14:37 all nine monitoring workloads were stopped (seven scaled to 0, Alloy and node-exporter by a `nodeSelector` without a node; 0 pods left); shop-operator, both database
    operators, Traefik and ShopHub ran on. Shop `stgp6gi2bq` (Redis) created through ShopHub, Ready after 23 s. Order `K3PB6CH1K0` placed 23:19:09, paid by the maintainer with MetaMask (block 12253242, 23:19:24,
    from `0xE3C0…A2Cf`; which of the testers was not said), seen Paid at 23:21:19, with 0 monitoring pods at 23:21:23.
    - Restored 23:21:24 to 23:22:12 from the specs saved outside git before: 9 of 9 specs as saved, Alloy and node-exporter ready on 1 of 1 nodes, 25 of 25 targets up (23 and the new shop's 2).
      In the 15 minutes after: 0 alerts, 0 Discord messages, 0 restarts. No alert fired, so there was none to record as an expected effect.
    - Limits: one shop, one order, the database kind Redis; nothing was recorded by the monitoring from 23:14 to 23:22, so the proof is the shop's and the cluster's own answers. Prometheus' and Alertmanager's
      objects weren't changed (their operator was stopped first), only their StatefulSets.
  - **Cleanup (2026-12-01, UTC)**: `swcvebov3s`, `sttp4h3amt` and `stgp6gi2bq` deleted through ShopHub by name, nothing left after 13.5, 5.9 and 6.1 s (control: 29, 23 and 23 objects before), also no volume.
    18 of 18 targets up, as 5 fewer copies; 15 minutes: 0 alerts in any state, 0 Discord messages, 0 restarts. Sessions and passwords removed from the PC. The owner `t024-live@example.test` stays (no delete endpoint).
  - **T030 (2026-12-02, UTC)**: README PRs merged (maintainer's approval): shop #14 `56e28c6`, shophub #20 `6520012`, shop-operator #17 `eea0c9a`, helm-charts #22 `b85dcbd`, kube-state #34 `2f94d7a`
    (its title lacks the number: the merge was reported "already merged" on a repeated call). Self-review in plan.md; R-4 to R-10 as proposed (maintainer).
    - **R-3 fixed** (maintainer): helm-charts #23 `fe5447c` (`shophub` 0.6.1; promtool: every TargetDown test with the new targets, 11 new tests; 3 of 3 deliberate breaks caught locally) and kube-state #35 `c42aeb7`.
      Bring-up 00:47:45 to 00:48:57, only `shophub` upgraded, lowest 1.49 GB free (the gate was 2.81 at the start).
    - Live: shop-operator at 0 from 00:49:15 (hand change; the rule was loaded only at 00:49:26, after the scale: my check printed "not loaded" and the script didn't stop on it). TargetDown pending for
      `shop-operator` at 00:50:48, **firing at 00:55:46**; back to 1 at 00:55:57. TargetDown resolved 00:56:41, OperatorDown 00:57:13; 4 Discord messages (FIRING and RESOLVED of both), 0 failed, no other alert.
      The messages' text in the channel was not looked at by Claude. The shops' part was not shown live (no shop exists any more): promtool only.
- [x] T030 READMEs (shop, shophub, shop-operator, helm-charts, kube-state) via PRs; self-review of all 006 PRs with a findings table; plan.md "Deferred follow-ups"; status Implemented, PR and tag `spec-006-done` after the maintainer's OK

## Dependencies

- T001 before T007 (T002's CI needs none of it). T002 to T006 in parallel where marked; T005 after T004.
- T007 (CRDs on the cluster) before T014. T008 before T009; T009 to T013 before T014; T014 before T015.
- Phase 3 needs T011 live (network rule). Phase 4 needs T012 (template in the chart). Phase 5 needs T011 (variables) and Phase 4 for the links from logs.
- T029 needs every phase; T030 last.

## Parallel examples

- Phase 1: T003, T004, T006 at once. Phase 2: T008, T010, T011. Phase 3: T016 and T017. Phase 4: T021 and T022. Phase 5: T025, T026, T027.

## Implementation strategy

Phase 1 alone is the MVP (T001 to T007). Stop after any phase: what is rolled out keeps working. If the memory recorded in T007, T024 or T028 exceeds 2.5 GB, stop and show the numbers.
