# Feature Specification: Observability (Requirement 4.1)

**Feature Branch**: `006-observability`

**Created**: 2026-11-29

**Status**: Implemented (2026-12-02, maintainer's OK; limits in "Validation")

**Input**: User description: "Spec 006: observability for ShopHub. Scope, keep it minimal (solo
developer, student project): metrics (kube-prometheus-stack: Prometheus + Grafana) of the operator,
ShopHub and shops; logs (Loki + Promtail or Alloy) including Traefik access logs with SafeNaming; 2-3
Grafana dashboards: platform overview, payments (orders waiting/paid/expired, watcher lag), per-shop;
alerts to the existing shophub-discord DiscordChannel: operator down (detected from outside, since
PaymentsWatching can't report it, K-5), watcher lagging, shop not ready; D-3: the operator logs every
Wallet create/delete with Wallet and shop names. Everything deployed through helm-charts + kube-state
like the rest. No tracing."

The request's "No tracing" was withdrawn by the maintainer the same day (Clarifications).

Principle VII was deferred by spec 002 and again by 003, 004 and 005. This feature ends that deferral
in full, with no deviation. It also closes three carried-over items: 004 D-3, the 004
self-review finding #9 (entry point access log and unambiguous names) and 005 K-5.

The only user is the **maintainer**. Shop owners and buyers see nothing new.

## Clarifications

### Session 2026-11-29

- Q: One per-shop dashboard with a selector, or one per shop? → A: one per shop. The operator creates each
  shop's dashboard from one template as an object owned by the Shop, so it is loaded
  automatically and goes with the shop (FR-012).
- Q: Where do alerts about one shop go? → A: to that shop's own channel and to the platform's channel
  (FR-018). Planning must check whether a channel gives a delivery address the alerting can use, and if
  not, say what is needed.
- Q: Tracing? → A: minimal tracing is included: the ShopHub and shop back ends, viewable with the
  dashboards (User Story 4). Not the front ends, not the operator. No deviation from Requirement 4.1
  or Principle VII is needed.
- Q: Memory and retention? → A: at most 2.5 GB of memory for the monitoring (SC-011); metrics, logs
  and traces are kept for 3 days (FR-021; changed to 1 day by the maintainer on 2026-11-30).
- Q: Logs and traces can only be removed by age, not by size (research R13). → A: FR-021 is rewritten to what is
  achievable; no deviation.
- Q: How are the dashboards opened? → A: at their own local HTTPS address if the certificate change is small
  (research R11: it is), else by a local forward.
- Q: Redis calls in traces need a prerelease package. → A: accepted, pinned and recorded (plan).
- Accepted as written: the additions that Requirement 4.1 makes mandatory, the new releases, planning
  checks "SafeNaming", and no watchdog outside the cluster.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Be told when something is broken (Priority: P1)

The maintainer gets a message on the platform's alert channel, and for one shop also on its own, when the operator is down, payments are
no longer being read, or a shop isn't ready, and another message when it is over.

**Why this priority**: today nobody notices an operator outage. Payments stop being recognised and the
platform's own status keeps its last, healthy value (K-5).

**Independent Test**: stop the operator, stop payment reading, and break one shop, each on its own; a
message about exactly that arrives, and a second one after recovery.

**Acceptance Scenarios**:

1. **Given** a healthy platform, **When** the operator stops running, **Then** within 5 minutes a message on
   the platform's alert channel says the operator is down, although the operator can't report it.
2. **Given** the operator runs but can't read the chain, **When** reading is more than 5 minutes behind
   for a shop's address, **Then** within 5 more minutes a message names that shop and says payments are
   not being recognised.
3. **Given** a shop that has been not ready for 10 minutes, **When** 5 more minutes pass, **Then** a
   message naming that shop has arrived on that shop's own channel and on the platform's channel.
4. **Given** any of these alerts, **When** the cause is gone, **Then** within 5 minutes a message says it is
   resolved.
5. **Given** a shop that is being created, changed or deleted, **When** that takes less than 10 minutes,
   **Then** no message is sent.
6. **Given** the operator is down, **When** a shop's copies also fail, **Then** the message about the shop
   still arrives.

---

### User Story 2 - See the state of the platform, the payments and each shop (Priority: P2)

The maintainer opens the platform dashboard (cluster, operator, ShopHub), the payments dashboard (orders
waiting, paid and expired; how far payment reading is behind) or a shop's own dashboard (its resources and
traffic).

**Why this priority**: Requirement 4.1 names these numbers, and an alert only says that something is
wrong, not what.

**Independent Test**: create a shop, send it known traffic and place known orders; the dashboards show
the same numbers, without any step for that shop.

**Acceptance Scenarios**:

1. **Given** a new shop, **When** it becomes ready, **Then** within 5 minutes it has its own dashboard, showing its
   data, with no manual step.
2. **Given** a shop running 3 copies with 2 orders waiting, 3 paid and 1 expired, **When** the maintainer
   opens the payments dashboard, **Then** it shows 2, 3 and 1, not multiples of them.
3. **Given** a known set of requests to a shop in the last 24 hours, **When** the maintainer opens its
   dashboard, **Then** it shows the total, the successful (2xx, 3xx) and failed (4xx, 5xx) requests, the
   404s per endpoint, the unique visitors and the traffic in GB, besides CPU, memory, file system and network.
4. **Given** payment reading is behind, **When** the maintainer opens the payments dashboard, **Then** it
   shows by how long, per shop.
5. **Given** a shop owner or a buyer, **When** they try to open a dashboard, **Then** they can't.
6. **Given** a deleted shop, **When** 5 minutes have passed, **Then** its dashboard is gone, it isn't shown as a
   running shop and raises no alert.
7. **Given** two shops, **When** the maintainer opens one's dashboard, **Then** it shows only that shop's data.

---

### User Story 3 - Read what happened from the logs (Priority: P3)

The maintainer searches the logs of the operator, ShopHub, the shops and the entry point in one place,
also those of copies that no longer exist, and can follow each Wallet from creation to deletion.

**Why this priority**: logs disappear with their copies today: spec 005 lost 34 minutes of operator log that
way (K-7), and spec 004 couldn't prove the order of a wallet change (D-2, D-3).

**Independent Test**: change a shop's wallet and restart the operator; the logs still show the new
Wallet's creation before the old one's deletion, with Wallet and shop names.

**Acceptance Scenarios**:

1. **Given** a copy of the operator, ShopHub or a shop that was replaced, **When** the maintainer searches
   its logs within the retention time, **Then** they are there.
2. **Given** a wallet change, **When** the maintainer searches for that shop, **Then** exactly one entry for
   the new Wallet's creation and one for the old Wallet's deletion are found, with both names and times.
3. **Given** a request to a shop or to ShopHub, **When** the maintainer searches the entry point's access log,
   **Then** it shows the time, the shop or ShopHub it went to, method, path, status, size and duration.
4. **Given** two shops, **When** both get requests, **Then** every access log entry names exactly one
   of them, never a name that could mean either.

---

### User Story 4 - Follow one request through a back end (Priority: P4)

The maintainer opens a slow or failed request to a shop or ShopHub and sees its steps with their times: the
request, the database calls and the calls to other services.

**Why this priority**: required by 4.1, but metrics and logs already answer most questions.

**Independent Test**: place an order; its trace is found and shows the request with its database calls.

**Acceptance Scenarios**:

1. **Given** an order just placed in a shop, **When** the maintainer searches that shop's traces, **Then** the
   request is found with its duration, result and database calls, and the shop it belongs to.
2. **Given** ShopHub asks a shop something while answering a request, **When** the maintainer opens that
   trace, **Then** both services' parts are in the same trace.
3. **Given** a log entry written while a back end handled a request, **When** the maintainer looks at it,
   **Then** it carries the trace's identifier, which finds the trace.

---

### Edge Cases

- **Several copies**: ShopHub and the shops run 2 or 3 copies over one database. Counts of orders are
  per shop, never per copy; traffic is the sum of the copies.
- **The operator is down**: its own numbers stop. A missing number counts as a failure, not as healthy, and
  the alerts about the operator and the shops don't depend on it. Dashboards show "no data", not the last value.
- **Alert delivery and the operator**: the alert channel is created by the operator, but delivering an
  alert must work while the operator is down.
- **A shop's own channel is missing or its delivery fails**: the platform's channel still gets the message.
- **A shop is being deleted while its alert fires**: the alert ends; its channel goes with it, and the
  platform's channel gets the "resolved" message.
- **A shop's dashboard is changed or deleted by hand**: the operator restores it.
- **The template changes with a new operator version**: every existing shop's dashboard is updated.
- **The trace store is down**: requests are answered as fast as before; the traces of that time are lost.
- **The cluster or the monitoring itself is down**: no alert can be sent. Known limitation; an outside
  watchdog is out of scope.
- **Discord is unreachable**: the alert is retried and stays visible on the dashboards.
- **Many alerts at once** (for example a cluster restart): grouped, not one message per copy.
- **A shop is created while the operator is down**: it has no copies, so nothing is measured; the
  operator alert covers it.
- **Payments are switched off, or no shop exists**: no "payments not read" alert.
- **Restart of a shop**: counts of orders come from stored orders, so a restart loses nothing. Traffic over 24
  hours survives the restart of a copy.
- **404 scans with random paths**: the list of paths is limited; it must not exhaust the monitoring.
- **The disk fills up**: the oldest metrics go first, the intake of logs and traces is limited, and the disk alert
  fires before it is full; shops keep running.
- **A Wallet without a shop label**: the log entry says that the shop is unknown.
- **The operator restarts**: existing Wallets are not logged as created again.
- **Unique visitors on the local cluster** share one address (172.18.0.2 behind Docker Desktop; measured in T024), so
  visitors there differ by browser only. Known limitation, accepted by the maintainer on 2026-11-30.

## Requirements *(mandatory)*

### Functional Requirements

**Metrics**

- **FR-001**: The platform MUST collect metrics of the operator, ShopHub, every shop, the entry point and the
  cluster (CPU, memory, file system and network of the cluster and of every shop).
- **FR-002**: A new shop MUST be measured, shown and alerted on automatically, and a deleted shop no longer,
  with no manual step (Principle VII).
- **FR-003**: Every shop MUST expose how many of its orders are waiting, paid and expired, counted once per
  shop whatever the number of copies.
- **FR-004**: The platform MUST expose, per Wallet, how far payment reading is behind and why it is failing,
  and per shop whether it is ready.
- **FR-005**: For every shop the platform MUST provide for the last 24 hours: total, successful (2xx, 3xx) and
  failed (4xx, 5xx) requests, 404s per endpoint, unique visitors (by address, browser and day) and
  the traffic in GB.
- **FR-006**: Metrics MUST NOT be reachable from outside the cluster or through a shop's or ShopHub's public address,
  and inside the cluster only from the monitoring. The existing network rules of shops MUST otherwise stay unchanged.

**Logs**

- **FR-007**: The platform MUST collect the logs of the operator, ShopHub, the shops, their databases and the
  entry point, keep them after their copy is gone, and make them searchable by shop and component.
- **FR-008**: The entry point MUST write an access log with time, target (shop or ShopHub), method, path,
  status, size, duration, client address and browser. It MUST NOT contain cookies, authorization headers or bodies.
- **FR-009**: Names of routes and targets at the entry point MUST be unambiguous, so that two resources never
  share one name in access logs or metrics (finding #9, "SafeNaming").
- **FR-010** (D-3): The operator MUST log every Wallet's creation and deletion exactly once, with the Wallet's
  and the shop's name; creation when it first handles the Wallet, deletion when it lets the Wallet go.

**Dashboards**

- **FR-011**: There MUST be a platform dashboard (cluster resources, operator up or down, ShopHub, shops
  ready and not ready, current alerts) and a payments dashboard (orders waiting, paid and expired and payment
  reading lag, in total and per shop).
- **FR-012**: Every shop MUST have its own dashboard with FR-001's resources, FR-005's traffic and FR-003's orders of
  that shop only. The operator MUST create it from one template as a derived resource owned by the Shop, keep it up
  to date, and it MUST disappear with the Shop (Principle V).
- **FR-013**: Dashboards MUST be available only to maintainers, after signing in, at their own local HTTPS address. They MUST come from git, so a
  new cluster has them without manual work.

**Alerts**

- **FR-014** (K-5): An alert MUST fire when the operator is down, detected without the operator.
- **FR-015**: An alert MUST fire when payment reading for a Wallet is more than 5 minutes behind or failing for
  that long, and one when a shop has not been ready for 10 minutes. The latter MUST NOT depend on the operator.
- **FR-016**: Alerts about the cluster itself MUST exist: at least node not ready, and CPU, memory or file
  system nearly used up (Requirement 4.1). ShopHub being down and a part of the monitoring not being measured MUST alert too.
- **FR-017**: Alerts MUST be delivered to the platform's existing alert channel, with the affected component
  or shop, and a message when resolved. Related alerts MUST be grouped, and an unresolved one repeated at
  most every 4 hours. Delivery MUST work while the operator is down.
- **FR-018**: An alert about one shop (not ready, or its payments not read) MUST go to that shop's own channel and to the
  platform's channel, and to no other shop's. The delivery to a shop's channel MUST be set up automatically
  with the shop and removed with it; a channel's delivery address is a secret and MUST be used by reference only.

**Traces**

- **FR-023**: The ShopHub and shop back ends MUST record a trace for every request they answer, with its duration, result,
  database calls and calls to other services, and the shop it belongs to. A call from one of these services
  to another MUST continue the same trace. Health and metrics requests are not traced.
- **FR-024**: Traces MUST be searchable by service, shop, duration and failure, in the same place as the dashboards, and
  a log entry written during a request MUST carry that request's trace identifier.
- **FR-025**: Traces MUST NOT contain request or response bodies, cookies, authorization headers, passwords or
  values passed to the database. New shops MUST be traced with no manual step.

**Delivery and safety**

- **FR-019**: Everything MUST be installed by the platform's existing charts and cluster state repositories in
  their fixed layout, from an empty cluster with one command. The only new manual steps MAY be one
  Secret for the dashboards' sign-in and the renewal of the local certificate with the dashboards' host name. ShopHub's chart MUST use the monitoring stack (Requirement 3.3).
- **FR-020**: No secret MUST appear in metrics, logs, traces, dashboards, alert messages or any repository. Client
  addresses and order references in logs and traces MUST be visible only to maintainers.
- **FR-021**: Metrics, logs and traces MUST be kept for 1 day, enough for FR-005's last 24 hours, and older data removed automatically. Metrics MUST also
  have a size limit, at which the oldest go first. The intake of logs and traces MUST be limited, so that a flood is cut off
  instead of filling the disk, and an alert MUST fire when the disk is nearly full (FR-016).
- **FR-022**: Failure or absence of the monitoring MUST NOT affect ShopHub, shops, payments or the operator.
  - *Amended 2026-12-02 (kube-state #40)*: `monitoring-grafana` is now a required Secret, so `bring-up.sh` stops before any release when it is missing instead of failing only the monitoring at the end (maintainer: every hand-made Secret is caught before a bring-up starts); a running monitoring's failure still affects nothing else.

### Key Entities

- **Shop metrics**: one shop's copies, resources, requests, traffic, and orders by state.
- **Payment reading state**: per Wallet, how far behind and the reason when it fails.
- **Shop dashboard**: one per shop, derived from the template, owned by the Shop.
- **Trace**: one request to a back end with its steps and times.
- **Alert**: what is broken, where (component or shop), since when, firing or resolved.
- **Access log entry**: one request at the entry point and the shop or ShopHub it went to.
- **Wallet event**: creation or deletion of a Wallet, with Wallet name, shop name and time.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The message about a stopped operator arrives within 5 minutes, and "resolved" within 5 minutes of
  its return.
- **SC-002**: The message about payments not being read arrives within 10 minutes of the last successful read.
- **SC-003**: The message about a shop that isn't ready arrives on both channels within 15 minutes and on 0 other
  shops' channels; 0 messages about shops that
  are created, changed or deleted normally.
- **SC-004**: In 24 hours of normal operation, 0 alert messages are sent.
- **SC-005**: A new shop's own dashboard shows its data within 5 minutes of ready, with 0 manual steps, and is gone
  within 5 minutes of the shop's deletion.
- **SC-006**: For a known set of requests and orders on a shop with 3 copies, 100% of the shown counts (by status
  class, 404s per endpoint, orders by state) are exact.
- **SC-007**: 100% of Wallet creations and deletions in a test run are found in the logs, each once,
  with both names, also after an operator restart.
- **SC-008**: Logs of a replaced copy are found for 100% of the checked components, and a request's access log
  entry within 1 minute.
- **SC-009**: 0 dashboards and 0 metrics can be opened without a maintainer's sign-in from outside the cluster.
- **SC-010**: 0 known secrets are found in metrics, stored logs, traces, dashboards, alert messages and repositories.
- **SC-011**: With 2 shops running, monitoring (metrics, logs, traces, dashboards, alerting) uses at most 2.5 GB of memory, and ShopHub, shops and the operator
  restart 0 times because of it in 24 hours.
- **SC-012**: With the monitoring stopped, an order can still be placed and paid and a shop created.
- **SC-013**: For 20 known requests to a shop and ShopHub, 100% are found as traces within 1 minute, each with its database
  calls and the right shop or ShopHub.
- **SC-014** (retention, FR-021; added 2026-11-30): in CI, with the deployed versions, each of the three stores deletes data
  older than its retention and keeps newer data, with a retention of a few minutes, and on the cluster all three are configured for 1 day. (Mechanism proven in CI, 24 h window not observed live.)

### Validation

Measured on the local cluster and Sepolia (details: tasks.md T007, T015, T020, T024, T028, T029). Final versions: shop 0.5.0,
ShopHub 0.5.0, operator 0.5.0 (chart 0.6.3), chart `shophub` 0.6.0.

| Criterion | Result | Limit |
|---|---|---|
| SC-001 | message 185.0 s after the stop, "resolved" 58.5 s after the return; seen in Discord | 5 min each |
| SC-002 | messages at most 442 s after the last read, both shops, each on its own channel and the platform's | 10 min |
| SC-003 | 683 s after a shop's database (Redis) stopped, on the platform's and that shop's channel, 0 on the other shop's; 0 messages on normal creation and deletion | 15 min; 0 |
| SC-004 | 0 alerts, also none pending, 0 messages in the full 24 h; **no visitors in that time** | 0 |
| SC-005 | loaded within 1 s of Ready, every panel with data within 20 s; gone 9.8 and 2.5 s after deletion | 5 min |
| SC-006 | 60 of 60 known requests, bytes, 404s per path and 2 browsers exact within 7 s; orders 2/3/1 the same from all 3 copies. **Visitors behind Docker Desktop share one address** | 100% |
| SC-007 | 3 of 3 creations and 3 of 3 deletions once, also after a restart. A crash right after the finalizer is stored would lose one (not observed) | 100% |
| SC-008 | logs of 3 of 3 replaced copies found (operator, ShopHub, shop); database logs found by shop, their copies weren't replaced; access log entry after 1.2 s | 100%; 1 min |
| SC-009 | 0: sign-in required, `/metrics` closed, ports refused from other namespaces (with controls) | 0 |
| SC-010 | 0 secrets. Not searched: 55 of 13,526 traces, Tempo's tag values, Grafana's database, images in the repositories, secrets of deleted shops, CI logs; Discord messages only through their alerts (accepted by the maintainer) | 0 |
| SC-011 | at most 1,320 MiB, 0 restarts in 24 h (2,880 of 2,880 samples). **About 4 h after the window the secret sweep's reads OOM-killed Tempo once** | 2.5 GB; 0 |
| SC-012 | shop Ready in 23 s, order placed, paid and recognised with 0 monitoring pods | – |
| SC-013 | 20 of 20 within 33 s, with database calls and shop | 100%; 1 min |
| SC-014 | deletion proven in CI for all three stores, 1 day confirmed on the cluster in all three. **Not observed live over 24 h** | – |

Not observed live, covered by tests: ShopNotReady's own database check while the operator is down, a shop's log entry that
leads to its trace, TargetDown for a shop (for the operator it was shown live after the self-review, tasks.md T030). SC-001 was run on operator 0.4.2, SC-002, SC-003, SC-005 and SC-007 on operator 0.5.0 with older charts, the orders of
SC-006 on shop 0.4.0. Accepted limitations: order references in the access log, one address for all visitors, Grafana
on all interfaces. Deferred items and the self-review's findings: plan.md "Deferred follow-ups".

## Assumptions

- **Included although the request doesn't list them**: FR-005's traffic numbers, FR-016's cluster alerts and the
  maintainer-only access. Requirement 4.1 and Principle VII make them mandatory, and no deviation was requested.
- **Products**: the maintainer named kube-prometheus-stack, Grafana (shop dashboards as ConfigMaps loaded by its
  sidecar), Loki with Promtail or Alloy, and OpenTelemetry with Tempo; plan.md makes the remaining choices
  (also whether the entry point's version offers "SafeNaming", not checked yet) and pins versions.
- **Orders by state** are the stored totals of a shop. Orders of deleted shops are gone with them.
- **Thresholds**: 5 minutes for payment reading is the platform's existing "stalled" limit; 10 minutes for a
  shop is when the panel already says "needs attention".
- **Local resources**: the cluster has about 8 GB of memory in total, so everything runs as one copy, without
  high availability.
- **Out of scope**: tracing of the front ends, the operator, the entry point and the databases themselves, dashboards for shop owners (optional in 4.1), alerts about order
  events, a watchdog outside the cluster, long-term storage, monitoring of other clusters.

## Dependencies

- Spec 002: the operator and the DiscordChannel resource, whose alert channel and webhook Secret are used.
- Spec 003 and 005: orders, their states and the chain progress; shop and operator releases are needed.
- Spec 004: the entry point, ShopHub and its chart, network rules of shops; deferred item D-3 and finding #9.
- Spec 005: the payment watcher's facts in Wallet status; deferred item K-5.
- Constitution Principles I (layout), V (platform in git; per-shop resources only by the operator), VI
  (secrets) and VII (this feature).
