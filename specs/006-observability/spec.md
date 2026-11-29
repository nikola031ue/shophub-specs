# Feature Specification: Observability (Requirement 4.1)

**Feature Branch**: `006-observability`

**Created**: 2026-11-29

**Status**: Draft

**Input**: User description: "Spec 006: observability for ShopHub. Scope, keep it minimal (solo
developer, student project): metrics (kube-prometheus-stack: Prometheus + Grafana) of the operator,
ShopHub and shops; logs (Loki + Promtail or Alloy) including Traefik access logs with SafeNaming; 2-3
Grafana dashboards: platform overview, payments (orders waiting/paid/expired, watcher lag), per-shop;
alerts to the existing shophub-discord DiscordChannel: operator down (detected from outside, since
PaymentsWatching can't report it, K-5), watcher lagging, shop not ready; D-3: the operator logs every
Wallet create/delete with Wallet and shop names. Everything deployed through helm-charts + kube-state
like the rest. No tracing."

Principle VII was deferred by spec 002 and again by 003, 004 and 005. This feature ends that deferral,
except for what "Deviations" lists. It also closes three carried-over items: 004 D-3, the 004
self-review finding #9 (entry point access log and unambiguous names) and 005 K-5.

The only user is the **maintainer**. Shop owners and buyers see nothing new.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Be told when something is broken (Priority: P1)

The maintainer gets a message on the platform's alert channel when the operator is down, payments are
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
   message naming that shop has arrived.
4. **Given** any of these alerts, **When** the cause is gone, **Then** within 5 minutes a message says it is
   resolved.
5. **Given** a shop that is being created, changed or deleted, **When** that takes less than 10 minutes,
   **Then** no message is sent.
6. **Given** the operator is down, **When** a shop's copies also fail, **Then** the message about the shop
   still arrives.

---

### User Story 2 - See the state of the platform, the payments and each shop (Priority: P2)

The maintainer opens three dashboards: the platform (cluster, operator, ShopHub), the payments (orders
waiting, paid and expired; how far payment reading is behind) and a shop (its resources and traffic).

**Why this priority**: Requirement 4.1 names these numbers, and an alert only says that something is
wrong, not what.

**Independent Test**: create a shop, send it known traffic and place known orders; the dashboards show
the same numbers, without any step for that shop.

**Acceptance Scenarios**:

1. **Given** a new shop, **When** it becomes ready, **Then** within 5 minutes its data is on the dashboards
   with no manual step.
2. **Given** a shop running 3 copies with 2 orders waiting, 3 paid and 1 expired, **When** the maintainer
   opens the payments dashboard, **Then** it shows 2, 3 and 1, not multiples of them.
3. **Given** a known set of requests to a shop in the last 24 hours, **When** the maintainer opens its
   dashboard, **Then** it shows the total, the successful (2xx, 3xx) and failed (4xx, 5xx) requests, the
   404s per endpoint, the unique visitors and the traffic in GB, besides CPU, memory, file system and network.
4. **Given** payment reading is behind, **When** the maintainer opens the payments dashboard, **Then** it
   shows by how long, per shop.
5. **Given** a shop owner or a buyer, **When** they try to open a dashboard, **Then** they can't.
6. **Given** a deleted shop, **When** the maintainer opens the dashboards, **Then** it isn't shown as a
   running shop and raises no alert.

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

### Edge Cases

- **Several copies**: ShopHub and the shops run 2 or 3 copies over one database. Counts of orders are
  per shop, never per copy; traffic is the sum of the copies.
- **The operator is down**: its own numbers stop. A missing number counts as a failure, not as healthy, and
  the alerts about the operator and the shops don't depend on it. Dashboards show "no data", not the last value.
- **Alert delivery and the operator**: the alert channel is created by the operator, but delivering an
  alert must work while the operator is down.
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
- **The disk for metrics or logs fills up**: the oldest data goes first; shops keep running.
- **A Wallet without a shop label**: the log entry says that the shop is unknown.
- **The operator restarts**: existing Wallets are not logged as created again.
- **Unique visitors on the local cluster** may all share one address, because of the local network.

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
- **FR-012**: There MUST be a per-shop dashboard with FR-001's resources, FR-005's traffic and FR-003's orders of that
  shop. [NEEDS CLARIFICATION: Q1 - one per-shop dashboard with a shop selector, or a separate dashboard
  for every shop, created and removed with it?]
- **FR-013**: Dashboards MUST be available only to maintainers, after signing in. They MUST come from git, so a
  new cluster has them without manual work.

**Alerts**

- **FR-014** (K-5): An alert MUST fire when the operator is down, detected without the operator.
- **FR-015**: An alert MUST fire when payment reading for a Wallet is more than 5 minutes behind or failing for
  that long, and one when a shop has not been ready for 10 minutes. The latter MUST NOT depend on the operator.
- **FR-016**: Alerts about the cluster itself MUST exist: at least node not ready, and CPU, memory or file
  system nearly used up (Requirement 4.1).
- **FR-017**: Alerts MUST be delivered to the platform's existing alert channel, with the affected component
  or shop, and a message when resolved. Related alerts MUST be grouped, and an unresolved one repeated at
  most every 4 hours. Delivery MUST work while the operator is down.
- **FR-018**: [NEEDS CLARIFICATION: Q2 - do alerts about one shop go only to the platform's alert channel, or also
  to that shop's own channel?]

**Delivery and safety**

- **FR-019**: Everything MUST be installed by the platform's existing charts and cluster state repositories in
  their fixed layout, from an empty cluster with one command. The only new manual step MAY be one
  Secret for the dashboards' sign-in. ShopHub's chart MUST use the monitoring stack (Requirement 3.3).
- **FR-020**: No secret MUST appear in metrics, logs, dashboards, alert messages or any repository. Client
  addresses and order references in logs MUST be visible only to maintainers.
- **FR-021**: Metrics and logs MUST be kept for 7 days within a fixed disk size; reaching it removes the oldest.
- **FR-022**: Failure or absence of the monitoring MUST NOT affect ShopHub, shops, payments or the operator.

### Key Entities

- **Shop metrics**: one shop's copies, resources, requests, traffic, and orders by state.
- **Payment reading state**: per Wallet, how far behind and the reason when it fails.
- **Alert**: what is broken, where (component or shop), since when, firing or resolved.
- **Access log entry**: one request at the entry point and the shop or ShopHub it went to.
- **Wallet event**: creation or deletion of a Wallet, with Wallet name, shop name and time.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The message about a stopped operator arrives within 5 minutes, and "resolved" within 5 minutes of
  its return.
- **SC-002**: The message about payments not being read arrives within 10 minutes of the last successful read.
- **SC-003**: The message about a shop that isn't ready arrives within 15 minutes; 0 messages about shops that
  are created, changed or deleted normally.
- **SC-004**: In 24 hours of normal operation, 0 alert messages are sent.
- **SC-005**: A new shop's data is visible within 5 minutes of ready, with 0 manual steps.
- **SC-006**: For a known set of requests and orders on a shop with 3 copies, 100% of the shown counts (by status
  class, 404s per endpoint, orders by state) are exact.
- **SC-007**: 100% of Wallet creations and deletions in a test run are found in the logs, each once,
  with both names, also after an operator restart.
- **SC-008**: Logs of a replaced copy are found for 100% of the checked components, and a request's access log
  entry within 1 minute.
- **SC-009**: 0 dashboards and 0 metrics can be opened without a maintainer's sign-in from outside the cluster.
- **SC-010**: 0 known secrets are found in metrics, stored logs, dashboards, alert messages and repositories.
- **SC-011**: With 2 shops running, monitoring uses at most 2 GB of memory, and ShopHub, shops and the operator
  restart 0 times because of it in 24 hours.
- **SC-012**: With the monitoring stopped, an order can still be placed and paid and a shop created.

## Deviations

- **DEV-1 (maintainer, 2026-11-29): no tracing.** Requirement 4.1 and Principle VII both demand traces for every
  shop. The maintainer left them out to keep the project small, so this part is **not met**. The constitution
  allows this only as a project-wide "Recorded deviation", so it MUST be amended (a PR, the
  maintainer's approval) before this feature is implemented.

## Assumptions

- **Included although the request doesn't list them**: FR-005's traffic numbers, FR-016's cluster alerts and the
  maintainer-only access. Requirement 4.1 and Principle VII make them mandatory, and no deviation was requested.
- **Products**: the request names kube-prometheus-stack, Grafana, Loki and Promtail or Alloy; plan.md makes the choice
  (also whether the entry point's version offers "SafeNaming", not checked yet) and pins versions.
- **Orders by state** are the stored totals of a shop. Orders of deleted shops are gone with them.
- **Thresholds**: 5 minutes for payment reading is the platform's existing "stalled" limit; 10 minutes for a
  shop is when the panel already says "needs attention".
- **Local resources**: the cluster has about 8 GB of memory in total, so everything runs as one copy, without
  high availability.
- **Out of scope**: tracing (DEV-1), dashboards for shop owners (optional in 4.1), alerts about order
  events, a watchdog outside the cluster, long-term storage, monitoring of other clusters.

## Dependencies

- Spec 002: the operator and the DiscordChannel resource, whose alert channel and webhook Secret are used.
- Spec 003 and 005: orders, their states and the chain progress; shop and operator releases are needed.
- Spec 004: the entry point, ShopHub and its chart, network rules of shops; deferred item D-3 and finding #9.
- Spec 005: the payment watcher's facts in Wallet status; deferred item K-5.
- Constitution Principles I (layout), V (platform in git; per-shop resources only by the operator), VI
  (secrets) and VII (this feature).
