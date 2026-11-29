# Tasks: Crypto Payments (Requirement 2.4)

**Input**: `specs/005-crypto-payments/` — plan.md, spec.md, research.md (R1–R14), data-model.md,
contracts/ (shop-api, shop-internal-api, operator, musdt), quickstart.md (M1–M4, Scenarios 1–10)

**Tests**: required by constitution Principle III, so each implementation task includes its unit
and integration tests (Testcontainers in shop; envtest + Anvil in shop-operator; k3s in shophub).
CI never contacts Sepolia (Principle IV).

**Organization**: phases follow the maintainer's delivery order (one component release per
phase); every task carries the user story it serves. **Commit at the end of each phase.** Every
merge, tag, release, chart publish and kube-state PR **asks the maintainer first**.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different files or repos, no dependency on an open task)
- **[Story]**: US1 pay · US2 expiry · US3 payment paths and D-1/D-4/D-5/D-6 · US4 admin view
- **[MANUAL]**: done by the maintainer by hand; the agent only checks the result (never sees or
  prints a key or URL)

## Path Conventions

Repos are siblings of `shophub-specs`: `../shop`, `../shop-operator`, `../shophub`,
`../helm-charts`, `../kube-state`. Paths below are relative to the named repo.

---

## Phase 0: Manual steps + token (Setup)

**Purpose**: everything the code needs from outside, and the token every later test uses.

- [X] T001 [MANUAL] **M1 provider account**: maintainer creates a free Sepolia endpoint at Infura
  or Alchemy (quickstart M1). Done when the maintainer confirms an HTTPS endpoint URL with key
  exists; nothing is recorded anywhere.
- [X] T002 [MANUAL] **M2 RPC Secret**: maintainer runs
  `kubectl create secret generic shop-operator-rpc -n shop-operator-system --from-literal=url="$SEPOLIA_RPC_URL"`
  on docker-desktop (quickstart M2; data-model.md "Platform settings and Secrets"
  `payments.rpcSecretName`). Agent checks only that key `url` is non-empty (prints its length).

  Done (maintainer, 2026-11-27). Checked on docker-desktop without printing it: Secret
  `shop-operator-rpc` has only key `url`, 58 characters, starts with `https://`, no surrounding
  whitespace. M1 is done by implication (the endpoint exists).
- [X] T003 Token source and tests in shop-operator (contracts/musdt.md, research R8):
  `contracts/MockUSDT.sol` (OpenZeppelin ERC20 pinned, 6 decimals, `mint` capped at 1,000 mUSDT,
  `MintTooLarge()`); compiled `contracts/build/MockUSDT.{abi,bin}` with a pinned `solc`;
  `contracts/README.md` (compiler version, optimizer settings, Remix steps, deployed address
  placeholder); CI step in `.github/workflows/ci.yaml` that recompiles and fails on a diff and a
  step that fails if any workflow or test setting names a Sepolia/provider host (only
  shop-operator reads the chain; shop and shophub have no chain access, so SC-008's "0 CI runs
  contact Sepolia" is checked there); Go test
  `internal/chain/token_test.go` that starts Anvil (testcontainers-go, new dependency), deploys
  the committed bytecode and checks mint cap, `transfer`, and the `Transfer` event topic. Branch
  `005-token`, PR, **ask before merge**.

  Progress (2026-11-27):
  - **shop-operator PR #9** (branch `005-token`), CI green.
  - **Token:** `contracts/MockUSDT.sol` (OpenZeppelin 5.1.0 pinned in `package.json`/lockfile;
    `MAX_MINT`, `MintTooLarge(requested, max)`); `contracts/build.sh` with `ethereum/solc:0.8.28`,
    optimizer 200, EVM cancun; committed `build/MockUSDT.{abi,bin}`. The CI rebuild on Linux is
    byte-identical to the build committed from Windows.
  - **Tests:** `internal/chain/{anvil,token}_test.go` on Anvil `ghcr.io/foundry-rs/foundry:v1.0.0`
    via testcontainers-go v0.37.0 (Anvil default accounts). They cover metadata, the mint cap,
    `transfer` and the `Transfer` log, plus the hard-coded selectors and topic.
  - **CI checks:** `hack/check-no-chain-hosts.sh` matches host names, provider domains and the
    chain id, not the word "Sepolia" (CRD descriptions use it). A planted provider URL is caught.
  - **Mutation:** cap raised to 2,000 → the cap test fails.
  - **Lint:** `golangci-lint` 0 issues (run in the Linux dev container; the local `make` and lint
    binaries are Linux-only). The other operator test packages pass.
  - **Fix on the way:** the first CI run failed with "receipt: not found". Anvil's receipt can lag
    the send on a slow runner, so the helper now waits for it (30 s, 100 ms steps).
  - Merged as shop-operator `f54cecf` (approved, 2026-11-27).
- [X] T004 [MANUAL] **M3 Remix deploy** (only after T003 is merged, so the deployed source is the
  reviewed, tested one): maintainer deploys `contracts/MockUSDT.sol` from `main` on Sepolia
  from their own MetaMask with the settings in `contracts/README.md`, and verifies the source on
  the explorer (quickstart M3). Agent records the address in `contracts/README.md` (PR, ask before
  merge) and in this file; it goes into kube-state in T024.
  Bytecode check (maintainer, 2026-11-27): Remix's output may differ only in the trailing CBOR
  metadata (it hashes source paths); compare with that stripped (the last 2 bytes give its length),
  and only the code before it must match `contracts/build/MockUSDT.bin`.
  - Compare script first proven both ways: a one-byte change in the code gives DIFFERENT; a
    one-byte change inside the metadata only gives MATCH.
  - Remix compile (before deploy, 2026-11-27): code before the metadata **matches** the
    committed build byte for byte (2,373 bytes); only the 51-byte CBOR metadata differs, as
    expected. Its trailer says solc 0.8.28.
  - **Deployed** (maintainer, 2026-11-27): **`0xdF8d5dEb736EBC79f7e99C4c90975d4b8f8d80E2`** on
    Sepolia (EIP-55 checksum valid).
  - **Checked read-only** through a public keyless endpoint (the RPC Secret wasn't used):
    - chain id `0xaa36a7`;
    - the runtime code, with the metadata stripped, is the runtime part of the committed build;
    - name "Mock USDT", symbol mUSDT, 6 decimals, `MAX_MINT` 1,000,000,000, total supply 0;
    - Sourcify: exact match for creation and runtime (verified 10:54:46 UTC).
  - **README:** address recorded in `contracts/README.md` in shop-operator PR #10 (waiting for
    merge approval). It goes into kube-state in T024.
- [X] T005 [MANUAL] **M4 tester wallets**: maintainer prepares MetaMask accounts A and B with
  Sepolia ETH from a public faucet (quickstart M4). Needed by Phase 4 only.

  Progress: A = `0xE3C0…A2Cf`, B = `0x7294…2285` (maintainer, 2026-11-27); B is being funded with
  Sepolia ETH.

**Checkpoint**: token on Anvil in CI; address known; Secret present. Commit (spec repo).
Phase 0 reached 2026-11-27: T001–T004 done. T005: accounts A and B named, B still being funded
(needed in Phase 4 only).

---

## Phase 1: Shop app 0.3.0 (US1, US2, US4) — repo `shop`

**Goal**: orders carry a paying account and deadline; the shop receives transfers on its internal
port, matches or records them, expires orders behind the chain, and shows payment in the
storefront and admin.
**Independent test**: with the operator replaced by test calls to `/internal/chain`, an exact
transfer marks an order Paid once, every wrong one is recorded with its reason, expiry returns
stock once (quickstart Scenario 1, shop part).

- [X] T006 [US1] Settings and schema: `src/Shop.Api/Settings.cs` reads `TOKEN_ADDRESS`, `CHAIN_ID`,
  `EXPLORER_TX_URL`, `ORDER_PAYMENT_MINUTES` (default 30), `INTERNAL_TOKEN` (all optional; missing
  token address → payments unavailable, missing internal token → port 8081 not opened);
  `src/Shop.Api/Storage/Postgres/Scripts/004_payments.sql` and the Redis layout per data-model.md
  `Order.paying_account`, `Order.total_base_units`, `Order.deadline`, `Order.status`,
  `Order.paid_tx`/`paid_log_index`/`paid_block`/`paid_at`; `Payment.tx_hash` + `Payment.log_index`
  (primary key), `Payment.block`, `Payment.block_time`, `Payment.from_account`,
  `Payment.to_address`, `Payment.value_base_units`, `Payment.order_reference`,
  `Payment.unmatched_reason`, `Payment.received_at`; `Chain progress.address`,
  `Chain progress.seen_through_block`, `Chain progress.seen_through_time`; existing orders migrated
  as data-model.md says.
  Tests: migration on an 0.2.0 database, settings validation.
- [X] T007 [US1] Checkout and order lookup (contracts/shop-api.md "Public"): `POST /api/orders`
  takes `payingAccount` (EIP-55, data-model.md `Order.paying_account`), stores
  `total_base_units = cents × 10^4` and `deadline`; the one-waiting-order rule (data-model.md
  "Uniqueness (FR-005a)": PostgreSQL partial unique index, Redis NX key in
  `src/Shop.Api/Storage/Redis/Scripts/place_order.lua`) answering 409 `waitingOrder` with the
  reference; 409 `paymentsUnavailable`; `GET /api/orders/{reference}`; `GET /api/shop` `payments`
  block. Files: `src/Shop.Api/Endpoints/Public.cs`, `src/Shop.Api/Storage/IShopStore.cs`, both
  stores. Tests on both stores, including two concurrent checkouts with one account (one wins).
- [X] T008 [US1] Internal endpoint (contracts/shop-internal-api.md): second Kestrel endpoint on
  8081 in `src/Shop.Api/Program.cs`, `src/Shop.Api/Endpoints/Internal.cs` with constant-time bearer
  check against `INTERNAL_TOKEN`; `/internal/*` answers 404 on 8080. Tests: 401 without/with wrong
  token, 404 on the public port, 400 for a foreign address.
- [X] T009 [US1] Matching (research R6; contracts/shop-internal-api.md "POST /internal/chain"):
  `src/Shop.Api/Payments/Matching.cs`; PostgreSQL in one transaction per transfer, Redis
  `src/Shop.Api/Storage/Redis/Scripts/record_transfer.lua`; idempotent on (`tx`, `logIndex`);
  sets data-model.md `Payment.order_reference` on a match, otherwise `Payment.unmatched_reason`
  (`amount`, `account`, `late`, `duplicate`, `unknown`); clears the waiting key on Paid; `chain_progress` only moves forward
  (data-model.md `Chain progress.seen_through_block`/`seen_through_time`); 204 only when all is
  stored. Tests on both stores: each reason, redelivery of the same range, two shop copies
  receiving the same transfer at once (Paid once).
- [X] T010 [US2] Expiry and waiting count (research R5; data-model.md "State transitions"):
  `src/Shop.Api/Payments/ExpiryJob.cs` (hosted, every 15 s) expiring only when
  `deadline < now` and `deadline < seen_through_time` of the order's address, returning stock in
  the same step (PostgreSQL conditional update; Redis
  `src/Shop.Api/Storage/Redis/Scripts/expire_order.lua`), clearing the waiting key;
  `GET /internal/wallets/{address}/waiting`. Tests: 3 concurrent jobs expire once and return stock
  once; no expiry while `seen_through_time` is behind the deadline; a deleted item gets nothing
  back; restart mid-way.
- [X] T011 [P] [US1] Storefront (contracts/shop-api.md "Angular"): `src/Shop.Web/src/app/checkout/`
  connect MetaMask and send `payingAccount`, link to the waiting order on 409;
  `src/Shop.Web/src/app/order/` order page with total, address, time left, status polling every
  5 s, "Pay with MetaMask" (switch chain, same-account check, mUSDT and ETH balance checks,
  `transfer`), "payment sent, confirming" from `localStorage`, "Get test mUSDT" (`mint`);
  `src/Shop.Web/src/app/shared/eip1193.ts` with the three selectors. Tests with a fake EIP-1193
  provider for each scenario of US1 (spec acceptance 1–6).
- [X] T012 [P] [US4] Admin view (contracts/shop-api.md "Admin"): order status, deadline and
  payment link in `GET /api/admin/orders`; `GET /api/admin/payments?matched=false`; Angular admin
  orders page status column and "Payments not matched" list in `src/Shop.Web/src/app/admin/`.
  Tests: API and component.
- [X] T013 [US1] Release shop: PR(s) with CI green → **ask before merge** → **ask before tag**
  `v0.3.0` → image `ghcr.io/nikola031ue/shop:0.3.0`; record tag-to-image time here.

  Progress T006–T012 (2026-11-27):
  - **shop PR #9** (branch `005-payments`): one PR for T006–T012, CI green.
  - **Store:** PostgreSQL script `004_payments.sql`; Redis schema 2 (an order's JSON is never
    rewritten, its payment state is a hash `shop:order-state:{ref}`, so totals are never
    re-encoded by Lua).
  - **Rules:**
    - one waiting order per account: partial unique index or NX key; the concurrent-checkout
      race is turned into `waitingOrder`;
    - matching in `PaymentMatching.Decide` (C#) and `record_transfer.lua`, both held to the
      same contract tests;
    - expiry only behind chain progress, stock back in the same step.
  - **Internal API:** Kestrel listener on `INTERNAL_PORT` (8081) only with `INTERNAL_TOKEN`. Its
    connections are marked, so a forged `Host` header doesn't help; constant-time bearer check;
    the listener serves only `/internal`; `/internal/*` is 404 on the public port.
  - **Settings:** all optional, so 0.3.0 also starts under operator 0.3.1 (payments unavailable).
  - **Angular:**
    - EIP-1193 without a library (`shared/eip1193.ts`, `store/wallet.ts`);
    - checkout "Connect MetaMask";
    - new `store/order-page.ts` (replaces `order-placed.ts`);
    - admin "Payments not matched".
  - **Tests:** 281 .NET (both stores; real Kestrel ports for the internal API; upgrade from
    0.2.0 on both stores; settings; EIP-55) and 35 Angular. `dotnet format` and `ng lint` are
    clean.
  - **Mutation checks**, each caught by a failing test:
    - no chain-progress guard (both stores);
    - no Redis idempotence;
    - no unique index;
    - internal filter without the connection mark;
    - no listener scope.
  - **Contract change:** status values stay spec 003's PascalCase (`PendingPayment`, `Paid`,
    `Expired`), as now written in contracts/shop-api.md.
  - **Test-only fixes on the way:** a reference-collision test now uses another account (the
    waiting check answers first); `/api/orders/../../etc` never reaches the endpoint (HttpClient
    normalises it), so a reference with a character outside the alphabet replaced it.
  - **Image:** the shop listens on 80 (not 8080); the image now also declares `EXPOSE 8081`.
  - Merged as shop `4ea761e` (approved, 2026-11-27); main CI green.
  - **T013 release:** `v0.3.0` tagged on `4ea761e` (approved). Tag pushed 11:42:01 UTC; the
    `release` job finished 11:44:36, so **2 min 35 s** to `ghcr.io/nikola031ue/shop:0.3.0`; the
    image can be pulled anonymously (HTTP 200).

**Checkpoint**: shop 0.3.0 image published (reached 2026-11-27). It is not rolled out before T024 (together with
operator 0.4.0): under operator 0.3.1 it would refuse every checkout (`paymentsUnavailable`) and
open no port 8081. Commit (spec repo).

---

## Phase 2: Operator 0.4.0 + chart `shop-operator` 0.5.0 (US1, US3) — repos `shop-operator`, `helm-charts`

**Goal**: one watcher delivers each shop's confirmed transfers; shops get their internal token,
port and settings; Ready means no old copies; old Wallets wait for their orders; the chart ships
the delete guard and the egress policy.
**Independent test**: envtest + Anvil with a fake shop server: transfers delivered once per range
after 6 blocks, catch-up pages ≤10 blocks, cursor advances only on 204; Wallet deletion held until
waiting = 0; readiness false while old pods run (quickstart Scenario 1, operator part).

- [X] T014 [P] [US3] D-5 readiness (contracts/operator.md "Shop readiness", research R10) in
  `internal/controller/shop_controller.go` `availableReplicas`: rollout in progress unless
  `replicas == updatedReplicas` and no terminating replicas besides the existing checks. Test:
  envtest with a Deployment status showing an extra old replica → not Ready (reproduces 004 T025 E3).
- [X] T015 [US1] Shop wiring (contracts/operator.md "Shop app wiring"; data-model.md "Derived
  Secret" `<shop>-internal.token`): generate the Secret once in `internal/resources/secrets.go`;
  env `TOKEN_ADDRESS`, `CHAIN_ID`, `EXPLORER_TX_URL`, `ORDER_PAYMENT_MINUTES`, `INTERNAL_TOKEN`
  in `internal/resources/resources.go`; Service port `internal` 8081 and NetworkPolicy ingress
  TCP 8081 from the operator's pods in `internal/resources/routing.go`; flags for `payments.*`
  (data-model.md "Platform settings and Secrets") in `internal/controller/config.go` and
  `cmd/main.go`. Tests: resources and envtest (Secret never regenerated, env present, Ingress
  still on `http`).
- [X] T016 [US1] Watcher (research R1–R3; contracts/operator.md "Chain watcher"):
  `internal/chain/watcher.go` leader-elected Runnable every `pollSeconds`; confirmed head =
  head − `confirmations`; one `eth_getLogs` per ≤ `logsBlockRange` range with the Wallet topic
  OR-filter; Wallet status `payments.scannedThroughBlock`/`scannedThroughTime` (data-model.md
  "Wallet status") initialised at the confirmed head; condition `PaymentsWatching` with reasons
  `RPCCredentialsMissing`, `TokenNotConfigured`, `ProviderError`; RPC URL read from the Secret,
  only its host ever logged. Add the status fields to `api/v1alpha1/wallet_types.go` and
  regenerate the CRD. Tests on Anvil: confirmations respected, 1 h catch-up in ≤10-block pages,
  no Secret/no token address → idle with the right reason.
- [X] T017 [US1] Delivery (contracts/shop-internal-api.md; contracts/operator.md):
  `internal/chain/deliver.go` posts per Wallet (label `shophub.io/shop`) with the bearer token,
  heartbeat when no transfers, 5 s timeout, cursor patched only after 204, `ShopUnreachable`
  without blocking other shops, backoff 12 s → 2 min on provider errors. Tests with a fake shop
  server: failure holds only that Wallet's cursor; redelivery after recovery; no transfer lost or
  delivered to the wrong shop.
- [X] T018 [US3] D-1 Wallet release (research R9; contracts/operator.md "Wallet deletion") in
  `internal/controller/wallet_controller.go`: finalizer `shophub.io/in-use-protection` removed
  only when no Shop references it and (owning Shop gone or being deleted with
  `shophub.io/delete-requested`, or fully rolled out per T014 and `/internal/wallets/{address}/waiting`
  = 0); otherwise `Ready=False` `WaitingForOrders`, requeue 60 s. Tests: envtest + fake shop
  (held while waiting = 2, released at 0; released at once when the Shop is deleted through
  ShopHub; held while an old pod runs).
- [X] T019 [US1] Release operator: PR(s) with CI green → **ask before merge** → **ask before tag**
  `v0.4.0` → image; `hack/sync-chart.sh` output for the chart.
- [X] T020 [US3] Chart `shop-operator` 0.5.0 in helm-charts (contracts/operator.md "Shop deletion
  guard", "Chart"): `charts/shop-operator/values.yaml` `payments.*` and `shopDeleteGuard.enabled`;
  `payments.rpcSecretName` as optional `secretKeyRef` in `templates/deployment.yaml`; new
  `templates/admission-policy.yaml` (ValidatingAdmissionPolicy + Binding, research R11) and
  `templates/networkpolicy.yaml` (egress, research R13); synced CRDs; appVersion `0.4.0`, shop app
  image default `0.3.0`; pin the kind node image in `.github/workflows/charts.yaml`. The policy
  carries the `matchConditions` exemption for the namespace controller, the garbage collector and
  `system:kube-controller-manager` (contracts/operator.md). The `install` job asserts: a Shop
  `DELETE` without the annotation is denied; with it, allowed; and deleting a namespace that
  still holds an unannotated Shop finishes within 60 s (namespace and Shop gone). PR → **ask
  before merge** → published.

Progress T014–T018 (2026-11-27):
  - **shop-operator PR #11** (branch `005-operator`): one PR for T014–T018, CI green.
  - **T014 D-5:** `RolloutInProgress` (also `replicas == updatedReplicas`, no terminating
    replicas). Unit table test; envtest: Progressing while an extra old copy runs, then Ready.
  - **T015 wiring:**
    - `<shop>-internal` (32-byte token, created once, owned by the Shop);
    - the payment env, with `INTERNAL_TOKEN` as a `secretKeyRef`;
    - port `internal` 8081 on the container and Service;
    - a NetworkPolicy rule for 8081 from the operator's pods only (`--operator-pod-selector`).
  - **T016–T017 watcher:** `internal/chain/watcher.go` with delivery through
    `internal/shopapi` (its own package, to avoid an import cycle with the Wallet controller).
    Anvil tests:
    - delivered once, only after the confirmations;
    - catch-up in ≤ N-block ranges;
    - the cursor held while the shop fails;
    - missing credentials reported;
    - the URL's key never in status.
  - **T018 D-1:** the Wallet finalizer is held (`WaitingForOrders`, with the reason) while the
    shop rolls out or the shop reports waiting orders; released at once when the shop is
    deleted.
  - **Stall visibility (maintainer, 2026-11-27):**
    - the watcher writes only `status.payments` (cursor, `lastError`);
    - the Wallet controller derives `PaymentsWatching` every minute and reports `Stalled` when
      the read position is older than `--payments-stall-after` (5 m);
    - a watcher loop that stopped is visible, because the condition doesn't depend on it writing.
  - **Checks:**
    - envtest 87 specs and the Go unit tests pass; `golangci-lint` 0 issues;
      `check-no-chain-hosts` clean (it caught Sepolia values in a new resource test, now
      neutral);
    - mutation checks, each caught: no confirmations; cursor advanced on a shop failure; no
      paging; D-1 without the rollout check; D-1 ignoring the waiting count; no `Stalled`.
  - **Test-only change:** `markDeploymentAvailable` lost its count parameter (always 2; lint).

  - Merged as shop-operator `4eeb4bc` (approved, 2026-11-27); main CI green.
  - **T019 release:** `v0.4.0` tagged on `4eeb4bc` (approved). Tag pushed 12:31:23 UTC; the
    `release` job finished 12:35:24, so **4 min 01 s** to `ghcr.io/nikola031ue/shop-operator:0.4.0`;
    the image can be pulled anonymously.
  - **T020:** helm-charts PR #11 (branch `shop-operator-0.5.0`), CI green, waiting for merge
    approval.
    - Chart 0.5.0 (appVersion 0.4.0): `payments.*` values as flags, `--operator-pod-selector`
      from the chart's selector labels, `templates/admission-policy.yaml` (the guard, with the
      controller exemption), `templates/networkpolicy.yaml` (egress), synced CRDs/RBAC,
      `shopImage` default shop 0.3.0.
    - CI pins kind `kindest/node:v1.32.2`. The `install` log shows: egress policy present; an
      unannotated delete "denied request: Shops are deleted through ShopHub…"; annotated
      delete ok; `namespace "shops" deleted` with an unannotated Shop still in it.
    - Merged as helm-charts `10a2375` (approved, 2026-11-27); `publish` and `verify-public`
      green, so chart 0.5.0 is public.

**Checkpoint**: operator 0.4.0 and chart 0.5.0 published. Commit (spec repo).

---

## Phase 3: ShopHub 0.3.0 (US3) — repos `shophub`, `helm-charts`

**Goal**: ShopHub never shows a stale Ready, and its deletes carry the annotation the guard needs.
**Independent test**: k3s with the guard applied: ShopHub's delete passes, a bare delete is
denied; a status with an older `observedGeneration` maps to "being prepared".

- [X] T021 [US3] D-6 and D-4 in `src/ShopHub.Api/Shops/KubeGateway.cs` (research R11, R12;
  data-model.md "ShopHub"): `GetShopStatusAsync` not ready (reason text "Applying your change." in
  `src/ShopHub.Api/Shops/ReasonTexts.cs`) while `status.observedGeneration < metadata.generation`;
  `DeleteShopAsync` patches `shophub.io/delete-requested: "true"` on the Shop, then deletes it.
  Tests: unit for the stale status (API PATCH answer shows "being prepared"); k3s
  `tests/ShopHub.Api.Tests/Integration/K3s/` applying the guard manifest: ShopHub's delete works,
  a delete without the annotation is denied, request recording still shows only by-name calls.
  The guard is applied with the same binding as production (whole shops namespace), so the
  existing direct delete of a stray Shop in `ReconcilerTests.cs` (line 249) first patches
  `shophub.io/delete-requested: "true"` onto it.
  Progress (2026-11-27):
  - **shophub PR #16** (branch `005-shophub`), CI green.
  - **D-4:** `DeleteShopAsync` merge-patches `shophub.io/delete-requested` by name, then deletes.
  - **D-6:** `GetShopStatusAsync` gives reason `ChangePending` ("Applying your change.") while
    the status or Ready condition `observedGeneration` is behind `metadata.generation`; a status
    without `observedGeneration` is taken as is.
  - **k3s tests:** the cluster runs the production guard
    (`tests/.../K3s/Manifests/shop-delete-guard.yaml`, rendered from chart 0.5.0, whole `shops`
    namespace); startup waits until a dry-run bare delete is refused.
    - New tests: a bare delete refused; ShopHub's delete = one PATCH then DELETE; a stale status
      not ready.
    - The stray-Shop test now deletes via `DeleteShopAsAdminAsync` (annotate, then delete).
    - The delete-pass test now expects that one PATCH.
  - **Checks:** 323 .NET tests and 58 Angular tests pass; `dotnet format` and `ng lint` are
    clean.
  - **Mutation checks:** no annotation fails 2 tests; no stale check fails 1.
  - Merged as shophub `5d6caf7` (approved, 2026-11-27); main CI green.
- [X] T022 [US3] Release ShopHub: PR with CI green → **ask before merge** → **ask before tag**
  `v0.3.0` → image; chart `shophub` 0.2.2 (appVersion `0.3.0`) PR → **ask before merge** →
  published.

  Progress T022 (2026-11-27):
  - **Release:** `v0.3.0` tagged on `5d6caf7` (approved). Tag pushed 14:29:30 UTC; `release`
    finished 14:33:04, so **3 min 34 s** to `ghcr.io/nikola031ue/shophub:0.3.0`; anonymous pull
    200.
  - **RBAC confirmed:** the chart's Role in `shops` grants `patch` on `shops` (the annotation
    needs it). `check-shophub-rbac.sh` run locally: "the chart renders exactly the tested Role
    and RoleBinding". The k3s tests run ShopHub under that same Role (`shophub-rbac.yaml`, kept
    equal by `rbac-drift`), so the annotate-then-delete path was tested with the real RBAC
    against the production guard.
  - **Chart:** helm-charts PR #12, chart `shophub` 0.2.2 (appVersion 0.3.0), all checks green,
    merged as `0f4c548` (approved); `publish` and `verify-public` green.

**Checkpoint**: ShopHub 0.3.0 and chart 0.2.2 published (reached 2026-11-27). Commit (spec repo).

---

## Phase 4: Rollout + live Sepolia check — repo `kube-state`, docker-desktop

**Goal**: the platform runs 005 and the quickstart passes on Sepolia.

- [X] T023 kube-state PR A: `clusters/local/shophub/{helm.yaml,values.yaml}` chart 0.2.2, image
  `0.3.0` → **ask before merge** → `./bring-up.sh` (ShopHub first, plan "Rollout order"); check
  panel delete still works with the old operator.

  Progress (2026-11-27):
  - **kube-state PR #15:** only `clusters/local/shophub/{helm.yaml,values.yaml}` (chart 0.2.2,
    image 0.3.0); all checks green incl. `e2e`; merged as `8324cd3` (approved).
  - **`./bring-up.sh`:** only `shophub` upgraded, 5 unchanged, 65 s. 2/2 pods on
    `shophub:0.3.0`, 0 restarts, `/healthz` ok. The operator is still chart 0.4.0
    (`shop-operator:0.3.1`) and there is no ValidatingAdmissionPolicy yet.
  - **Panel delete check (API as test owner `t023-delete@example.test`):**
    - shop `s4vhzqypv5` (standard, Redis) Ready in about 15 s;
    - DELETE with its exact name answered 202 at 14:44:10 UTC, and the record was 404 about 3 s
      later;
    - no Shop, Wallet, DiscordChannel or other object of it left in `shops`; no errors in the
      ShopHub logs;
    - so the annotation is harmless before the guard exists. Test password and cookie jar
      deleted afterwards.
- [X] T024 kube-state PR B: `clusters/local/shop-operator/{helm.yaml,values.yaml}` chart 0.5.0,
  `payments.tokenAddress` from T004, shop app image `0.3.0` → **ask before merge** →
  `./bring-up.sh`; quickstart Scenario 2 (Wallets `PaymentsWatching=True`, cursors follow head − 6,
  logs show the provider host only).

  **Hard rule (maintainer, 2026-11-27):** kube-state must not move the operator chart to 0.5.0
  until ShopHub 0.3.0 is running. Chart 0.5.0's delete guard refuses a Shop delete without
  `shophub.io/delete-requested`, which older ShopHub doesn't write, so panel deletes would fail.
  Enforced twice in this task:
  - a **kube-state CI check** (validate workflow, with a bats test): fail when
    `clusters/local/shop-operator/helm.yaml` pins chart ≥ 0.5.0 while
    `clusters/local/shophub/values.yaml` has `image.tag` < 0.3.0;
  - a **live check before `./bring-up.sh`**: the running ShopHub Deployment's image is
    `ghcr.io/nikola031ue/shophub:0.3.0` and its rollout is complete; otherwise stop.

  Done (2026-11-27):
  - **kube-state PR #16** squash-merged as `57062da` (approved); all 8 checks green incl. `e2e`.
    It changes:
    - operator chart 0.5.0, `shopImage.tag` 0.3.0, `payments.tokenAddress`;
    - new `pairing` check + 7 bats tests. Flipping ShopHub back to 0.2.0 gives exit 1 with
      "Roll out ShopHub 0.3.0 first";
    - `scan-secrets` flagged `tokenAddress` (key contains "token"). It now lets a key ending in
      `address` hold exactly a `0x` + 40-hex value; a 64-hex private key or any other value is
      still flagged (+4 bats tests);
    - README "Payments" and the pairing rule.
  - **Live check before bring-up:** `shophub:0.3.0`, rollout complete; Secret
    `shop-operator-rpc` present (name only); no shops.
  - **`./bring-up.sh`:** only `shop-operator` upgraded, 5 unchanged, 54 s.
  - **After bring-up:**
    - pod on `shop-operator:0.4.0`, 0 restarts;
    - the chart has its CRDs in `templates/`, so `helm upgrade` applied them: the live Wallet CRD
      has `status.payments` with `scannedThroughBlock`, `scannedThroughTime`, `lastError`,
      `lastErrorMessage`, `lastErrorTime`;
    - policy and binding `shop-operator-shop-delete-guard` and NetworkPolicy
      `shop-operator-egress` exist;
    - "Payment watcher started" logs the token, 6 confirmations and range 10. At that
      moment no provider host was logged (the watcher connects only once a Wallet exists).
      Corrected 2026-11-28: the logs were not read again after the test shop was created, when
      the host line (`eth-mainnet…`) would have shown the wrong chain.
  - **Test shop** through the ShopHub API (test owner `t024-check@example.test`, password
    generated and never shown): `s2ln27qpad` (standard, light), Wallet
    `0x5aAe…eAed` (public EIP-55 example address).
    - `PaymentsWatching=True/Watching` 8 s after the create;
    - shop Ready at 16:54:26 UTC on `shop:0.3.0`;
    - **cursor = head − 6 exactly** in 5 samples over 55 s, from head 26507865 to 26507870; head
      read through the RPC Secret, URL never printed.
  - **Bare `kubectl -n shops delete shop s2ln27qpad`** was refused with "Shops are deleted
    through ShopHub; this Shop has no shophub.io/delete-requested annotation."; the Shop stayed
    unchanged (no deletionTimestamp, no annotation).
  - **Delete through ShopHub:**
    - `DELETE /api/shops/s2ln27qpad` answered 202 at 16:54:34 UTC;
    - Shop, Wallet and DiscordChannel were gone by the next check (same second);
    - the record was 404 at 16:54:44 and the list was empty;
    - nothing left in `shops`; no errors in the ShopHub or operator logs;
    - signed out; cookie jar deleted.
  - **Correction (found at the start of T025, 2026-11-27):** the RPC Secret points to Ethereum
    **mainnet**: host `eth-mainnet.g.alchemy.com`, `eth_chainId` `0x1` instead of `0xaa36a7`.
    The token has no code there. So "cursor = head − 6" above was measured on mainnet blocks
    (Sepolia's head was about 12.2 M, not 26.5 M). It shows the watcher's paging and confirmation
    lag work, but not that it reads Sepolia. Two follow-ups:
    - **M2 redo** (maintainer): recreate `shop-operator-rpc` with a Sepolia endpoint. The watcher
      re-reads the Secret every pass, so no restart is needed; no Wallets exist, so no mainnet
      cursor is left behind.
    - **Operator defect:** the watcher never compares `eth_chainId` with `--payments-chain-id`,
      so a wrong-chain endpoint reports `PaymentsWatching=True`. It is also why this went unseen.
      Fixed and rolled out (approved as one chain, 2026-11-27):
      - shop-operator #12 adds `WrongChain`, and a read position above the head is
        `CursorAheadOfChain`; both proven by a mutation. Merged as `ca4f710`, tag `v0.4.1`,
        5 min 23 s from tag to pullable image;
      - chart shop-operator 0.5.1 (helm-charts #13, `fd52236`): appVersion 0.4.1, CRD comment sync;
      - kube-state #17 (`7620070`), all checks green incl. `e2e`;
      - `./bring-up.sh`: only `shop-operator` upgraded, 53 s; pod on `shop-operator:0.4.1`.
      - Test shop `spwdr6egua` (owner `t024-041@example.test`):
        - `PaymentsWatching=True/Watching` 6 s after the create;
        - connection log names `eth-sepolia.g.alchemy.com`, chain id `11155111`;
        - read position 12225338 with head 12225345 (one poll behind);
        - ShopHub delete 202 at 19:41:41, 404 at 19:41:47; nothing left; no operator errors.
  - **Check 2 redone on Sepolia (2026-11-27):**
    - the maintainer recreated the Secret with a rotated key: created 19:17:42 UTC, host
      `eth-sepolia.g.alchemy.com`, `eth_chainId` `0xaa36a7`;
    - 0 Wallets existed, so no mainnet read position was left anywhere;
    - test shop `sc5vaqjdo5` through the ShopHub API (owner `t024-sepolia@example.test`, password
      never shown), still under operator 0.4.0;
    - `PaymentsWatching=True/Watching` 7 s after the create; the operator logged a connection to
      `eth-sepolia.g.alchemy.com`;
    - 6 samples over 65 s: read position = head − 6 in 2, − 7 in 4 (reported as 3 at first);
      7 is expected when sampled between a new block and
      the next 12 s poll. The head was 12225233 → 12225239, the same on the Secret's endpoint
      and on a public Sepolia node;
    - delete through ShopHub: 202 at 19:19:52, 404 at 19:19:57; nothing left in `shops`; no
      operator errors; signed out, cookie jar deleted.
- [X] T025 Live payments with the maintainer in the browser (M4 wallets): quickstart Scenarios 3
  (pay, FR-005a refusal), 4 (wrong amount, wrong account, duplicate) and 5 (expiry on a `high`
  shop, then a late payment); record SC-001, SC-002, SC-003 timings here.

  Progress (2026-11-27, shop `sryrc3a77a`: high, Redis, 3/3 on `shop:0.3.0`, receiving account C
  `0x4289…CE80`, operator 0.4.1):
  - An order the maintainer thought was placed before the steps did not exist: no order in the
    shop's data, and no transaction from A. Started fresh.
  - **Scenario 3, order `RZTS29P0GM`** (2 × Item 1, 3.00; created 20:55:54 UTC, deadline 21:25:54):
    - stock of Item 1 went from 5 to 3 when the order was placed;
    - A minted 1000 (now 997 after paying);
    - payment tx `0x71194dc0…7373` was in block 12225702 at 20:59:24 UTC; the shop recorded it
      at 21:00:42 (78 s: 6 confirmations plus one poll), status `Paid`, the only payment;
    - C received exactly 3.000000 mUSDT, and nothing is left waiting;
    - A is a MetaMask EIP-7702 smart account, so its tx went through a MetaMask contract, not
      straight to the token. The match works anyway, because the shop matches on the token's
      Transfer event (`from` = A), not on the tx sender.
    - SC-001 (≤ 2 min from Confirm to Paid): 78 s from the block onward; the click-to-block
      time wasn't measured, so SC-001 is **not yet shown**.
    - FR-005a refusal (step 3.3): **not observed live** (the maintainer doesn't remember; it leaves
      no data), so not recorded as passed. Covered by tests (checked 2026-11-28 on a separate
      checkout of `v0.3.0`; release CI ran all 281 .NET and 35 web tests):
      - store, PostgreSQL and Redis: `AnAccountHasAtMostOneWaitingOrder` and, over 3 store
        instances, `ConcurrentCheckoutsWithOneAccountPlaceOneOrder`;
      - HTTP, both stores: `TheOrderPageShowsWhatToPayAndASecondCheckoutIsRefused` (409, reason
        `waitingOrder`, the reference, stock untouched);
      - page: `cart-page.spec.ts` "links to the waiting order…" (backend faked).
      Run locally: 6 of 6 backend tests pass. With Redis's check and PostgreSQL's unique index
      removed, 4 fail: all 3 on Redis, the concurrent one on PostgreSQL (its other two still
      pass without the index; the page test was not mutated).
  - **Order `051R6DFFZ2`** (1 × Item 2, 2.25; created 21:05:26 UTC) was left unpaid and expired
    before Scenario 4 started (checked 2026-11-28). Nothing was sent: A and B nonces 12 and 0,
    C still 3.000000.
    - All 3 copies answer `Expired`, Item 2 stock 5 (4 while waiting), Item 1 stock 3.
    - **SC-003 timing missed:** deadline 21:35:26.2, expired 21:37:03.7 UTC (stock write time):
      **97.5 s**, limit 60 s. Cause by design: FR-011 holds expiry until the delivered chain
      progress passes the deadline, and 6 confirmations (about 72 s) plus the 12 s poll and the
      15 s expiry job can't fit in 60 s. The returned-once part holds. Decision (maintainer,
      2026-11-28): limit raised to 2, then 3 minutes, confirmations stay 6; spec DEV-1. Against the new
      limit 97.5 s passes.
  - **Late payment (Scenario 5): not done.** The maintainer's transaction `0x904c81a8…0d39`
    (block 12233097, 2026-11-28 23:22:00 UTC) sent 0.00025 **ETH** from A to C, not mUSDT: no mUSDT
    Transfer, A still 997, C still 3.000000. The shop rightly recorded nothing.
  - **Order `KT5ZXGG6BE`** for Scenario 4 (1 × Item 2, 2.25, A to C): created 23:26:39.6, deadline
    23:56:39.6 UTC, the only waiting order, Item 2 stock 5 to 4.
    - **Paid** with "Pay with MetaMask" (checked 23:40:52 UTC): tx `0x1d1b17ed…e816`, block
      12233175 at 23:39:24; the shop recorded it at 23:40:45.5 (81.5 s after the block). `Paid`
      with the same tx on all 3 copies; nothing waiting; no unmatched payments; Item 2 stays 4;
      A 994.75, C 5.25 mUSDT (3.00 + 2.25).
    - **SC-001, 2 minutes from Confirm to Paid: met within a bound, not timed to the second.**
      MetaMask Activity shows Submitted 12:39 am local, so 00:39:00 at the earliest (and the block
      is at 00:39:24). Recorded Paid at 00:40:45.5: at most 105.5 s, or 110.5 s with the page's 5 s
      poll. Assumes Submitted is the Confirm click (slack 9.5 s); Paid on the page wasn't timed.
  - **Not observed live** (maintainer ended the live tests, 2026-11-29). 4.1, 4.2 and the 10 mUSDT
    to B were reported sent, but neither Sepolia endpoint had them (B never sent a transaction).
    Tests at `v0.3.0`, PostgreSQL and Redis; each rule was broken on both stores and the named
    tests failed (12 of 12 pass unbroken):

    | Case | Tests that fail without the rule |
    |---|---|
    | 4.1 wrong amount | `WrongTransfersAreRecordedWithTheirReason`, `DeliveredTransfersPayOrdersAndAreRecordedOnce` (HTTP) |
    | 4.2 unknown account | `WrongTransfersAreRecordedWithTheirReason`, `AdminSeesPaymentStatusAndUnmatchedTransfers` (HTTP) |
    | 4.3b duplicate | `WrongTransfersAreRecordedWithTheirReason`, `ConcurrentDeliveriesPayOnce` |
    | late, order Expired | `APaymentAfterExpiryIsRecordedLateAndChangesNothing` |
    | late, order still waiting | `WrongTransfersAreRecordedWithTheirReason` |
    | 3.3 second order | listed above under FR-005a (one exception on PostgreSQL) |

    **Gaps (no test):**
    - G-1 admin labels "Unknown account", "After the order expired" and "Order already paid"
      (only "Wrong amount" is tested);
    - G-2 duplicate and late through the HTTP API (store level only);
    - G-3 the real page against the real backend, including the 3.3 link and MetaMask;
    - G-4 a real shop app behind the real watcher: the operator tests use a fake shop, the shop
      tests post the deliveries themselves. Live, only exact payments went through both;
    - G-5 the DEV-1 time limit (one live measurement, 97.5 s).
- [x] T026 Live paths: quickstart Scenarios 6 (operator scaled to 0 for 15 min, hand change
  recorded), 7 (wallet change with a waiting order: D-6 within 5 s, D-5, D-1 hold and release),
  8 (`kubectl delete shop` denied by the guard, hand attempt recorded) and 9 (delete through
  ShopHub, gone within 2 min); record SC-004 to SC-007.
- [x] T027 Secret sweep (quickstart Scenario 10, SC-008) including the RPC URL and every
  `<shop>-internal` token, run before any shop is deleted; clean up test shops through the panel.

  Progress:
  - **Scenario 8 (2026-11-28 23:49 UTC, hand attempt):** bare `kubectl delete shop sryrc3a77a` refused
    with the guard's message. Unchanged: Shop UID, generation, no deletion mark; admin, internal
    and Redis Secrets; volume, Deployment, Wallet, channel; items, orders and the admin password
    hash (digests); all 3 copies serve. The policy's real name is `shop-operator-shop-delete-guard`.
  - **Sweep 1 (23:49 UTC):** 18 values (plain and base64) incl. the RPC URL, its key part and the
    shop's internal token: **0 matches** in 6 repositories' histories and files, logs (current and
    previous containers), resources, Helm releases and API responses. A public value was found
    where expected (control). Not searchable: the shop admin password the maintainer set
    themselves, the rotated RPC key, deleted test owners' passwords.
  - **Scenario 7** (throwaway shop `szjvwxgqkk`, standard, Redis; order `AH4YRASKRW` on the old
    address; UTC): wallet changed 23:51:48.
    - D-6: panel "preparing" 0.31 s after the change was sent (its own reply still said `ready`);
    - D-5: 0 of 11 samples (about one per 3 s) Ready for the new generation while an old copy
      existed; Ready 23:52:21; a new order carried the new address;
    - D-1: at 23:59:27, after the rollout, `-w1` held with "1 order(s) to 0x5aAe… still wait for
      payment"; the order Expired on both copies 84.3 s after its deadline (SC-003, DEV-1);
      `-w1` gone 7.3 s after that was seen (SC-005: 5 min). Settled by expiry, not payment: DEV-2.
  - **Scenario 6, unpaid half** (throwaway shop `s4v3iio5ev`, order `9WJ6F8GYP9`, hand change):
    operator at 0 replicas 00:23:18 to 00:42:45 (1,167 s).
    - 113 samples, the order stayed waiting on both copies, also 180 s past its deadline;
    - after scaling back: Expired on both copies in 31.5 s, stock back 4 to 5, still 5 45 s later.
      The read position caught up 95 blocks (12233375 to 12233470);
    - **An order paid during the outage (SC-004's main claim): not observed live** (maintainer,
      2026-11-29). Automated evidence, checked by breaking the rule in separate checkouts
      (operator `c72323b`, whose watcher logic is 0.4.1's; shop `v0.3.0`, 281 tests, both stores):

      | Rule | Broken rule | Tests that fail |
      |---|---|---|
      | catch-up from the stored position, in small ranges | skip to the head every pass | `TestWatcherCatchesUpInSmallRanges` and 3 others |
      | position held while the shop can't be reached | advance anyway | `TestWatcherHoldsTheCursorWhileTheShopFails` |
      | no expiry before the chain is read past the deadline | ignore chain progress | `OrdersExpireOnlyOnceTheChainIsReadPastTheirDeadline`, `TheExpiryJobExpiresBehindTheChain` |
      | a **restarted** operator resumes from the stored position | new watcher skips to the head | **none** (G-6) |
      | position held when reading logs or the head fails | advance or skip | **none** (G-7) |
      | paid in time, **received after** the deadline | compare the receipt time | **none** (G-8) |
      | transfers stored before the chain progress | progress first | **none** (G-9) |

      So catch-up is covered, the whole payment-across-an-outage path is not. A temporary probe
      (not committed) showed a second watcher delivering a payment 200 blocks back, so G-6 works.
    - **Bug found with a second probe (K-6):** a Wallet whose first read comes after a provider
      outage starts at the confirmed head and skips payments made before that.
  - **Sweep 2 (00:44 UTC):** 26 values, incl. 3 shops' internal tokens and the test owner's
    password, with that owner's API responses: **0 matches**. The operator's log from 23:49 to
    00:23 was lost with its pod and is in neither sweep: **known limitation** (maintainer; K-7).
  - **Throwaway shops deleted through the ShopHub API** (after sweep 2): each 202, 404 after 6.3 s,
    none of 20 objects left after 6.7 and 6.6 s. Signed out, cookie jars deleted. One operator
    "object has been modified" conflict on a channel during the delete (retried, harmless).
  - **Scenario 9** (`T025 pay`, deleted by the maintainer in the panel, 2026-11-29): ShopHub got the
    DELETE at 10:55:31.2 UTC and answered 202; all 26 objects gone by 10:55:34.3 (**3 s**, limit
    2 min), its volume by 10:55:36.5. Storefront 404, no error in the operator log, no Shop, Wallet
    or channel left in `shops`. The Discord server itself was not looked at. No sweep ran after
    sweep 2, so log lines written after 00:44 UTC are not swept.

**Checkpoint**: all scenarios recorded. Commit (spec repo).

---

## Phase 5: Polish

- [x] T028 [P] READMEs via PRs (merged 2026-11-29: shop #10, shop-operator #14, kube-state #18): shop (payments, internal port,
  settings), shop-operator (watcher settings, token and Remix deploy, RPC Secret, delete guard),
  kube-state (RPC Secret as a hand-made step next to the Discord token; `payments.tokenAddress`).
- [x] T029 Self-review of all 005 PRs (findings with file and issue); plan.md "Deferred
  follow-ups" for anything left; spec.md limits checked against T025–T027; status Implemented
  after the maintainer's OK.

  Findings for the self-review (decisions are the maintainer's):

  | # | Finding | Proposal |
  |---|---|---|
  | G-1 | 3 admin labels untested | **Fixed** in shop #11 (merged and released 2026-11-29) |
  | G-2 | duplicate and late not tested through HTTP | **Fixed** in shop #11 (merged and released 2026-11-29) |
  | G-3 | real page against real backend, MetaMask | **Deferred** (maintainer): needs a browser test setup; two live payments and a live order page exist |
  | G-4 | real watcher with real shop for unmatched transfers | **Deferred** (maintainer): a cross-repository test; both sides are tested against the contract |
  | G-5 | DEV-1's limit not tested | **Deferred** (maintainer): depends on real block times; measured live |
  | K-1 | the chain id is checked only on a new connection | **Known limitation** (maintainer): an endpoint that changes chain behind the same URL goes unnoticed until the operator restarts or the URL changes |
  | K-2 | `CursorAheadOfChain` text said it stays until cleared | **Fixed** in shop-operator #13 (merged `c72323b`, unreleased: the live message is still the old one) and contracts/operator.md; behaviour unchanged |
  | K-3 | while `CursorAheadOfChain` lasts, its message holds the head, so status is rewritten every pass | **Deferred** (maintainer): noise only |
  | K-5 | with the operator down nothing updates `PaymentsWatching`, so it keeps its last value (by design of the code; not sampled live) | **Deferred** (maintainer): known limitation, an external alert would be needed |
  | K-6 | **Bug** (SC-004): `internal/chain/watcher.go` starts a new Wallet at the confirmed head at its first successful read, and the shop takes orders without waiting for that. If the provider is down when a shop is created or its wallet changes, payments older than 6 blocks at recovery are never delivered, and the paid order then expires. Shown by a probe test (0 of 1 delivered) | **Fixed** in shop-operator #15 (merged and released 2026-11-29) |
  | K-8 | `pairing` (kube-state) runs on every PR but is not in GitHub's required checks, so a red `pairing` doesn't block a merge. The hard rollout rule was kept by hand | **Fixed** (maintainer's OK, 2026-11-29): `pairing` is a required check; nothing else in the protection changed |
  | K-9 | **Bug** (contracts/operator.md "others go on", FR-008): every pass starts at the lowest position of any Wallet and reads at most 300 blocks. Once one shop has not accepted deliveries for more than 300 blocks (about an hour), no other shop's position moves, and the watcher retries every second instead of every 12 s. Probe with 2 shops: 200 blocks behind, the healthy shop got its payment; 500 blocks behind, it got 0 of 1 (stuck at block 304 of 518) | **Fixed** in shop-operator #15 (merged and released 2026-11-29) |
  | K-10 | `shop` `wallet.ts`: MetaMask's `accountsChanged` is not followed and the first account is kept, so "switch accounts in MetaMask" on the order page only works after a reload (read in the code) | **Fixed** in shop #11 (merged and released 2026-11-29) |
  | K-11 | `shop` `order-page.ts`: "Pay with MetaMask" stays usable after the deadline until the order expires (up to 3 min); such a payment is `late` and lost (read in the code) | **Fixed** in shop #11 (merged and released 2026-11-29) |
  | K-12 | `shop` `order-page.ts`: if a sent transaction fails or is dropped, the page says "confirming" until the order expires; no retry button (read in the code) | **Deferred** (maintainer): no payment is lost, the order expires |
  | K-13 | kube-state README said shops refuse checkout without the RPC Secret; they take orders, unread (the cause behind K-6) | **Fixed** in the T028 PR |
  | K-14 | **Bug** (FR-012, SC-005): the Wallet controller released an old Wallet when the Deployment looked rolled out, without checking that it already has the new address. Right after a wallet change, or while the new Wallet or the channel isn't Ready, the old Deployment looks finished, so the old Wallet went while copies still took orders to it. Scenario 7 missed it because an order waited. envtest: released at once | **Fixed** in shop-operator #15 (merged and released 2026-11-29) |
  | K-15 | **Bug** (FR-014, SC-006): the panel looked only at the Shop's own generations, so a saved change that isn't applied yet (up to 30 s with two ShopHub copies, longer while the API server fails) still showed `ready` with the old settings. Scenario 7 saw it in the reply to the change | **Fixed** in shophub #17 (released in ShopHub 0.3.1, 2026-11-29) |
  | K-16 | `Reconciler.cs`: if the other ShopHub copy holds the lock, a wake-up is lost and the change is applied up to 30 s later (read in the code) | **Deferred** (maintainer): with K-15 the panel says "being prepared" meanwhile |
  | K-17 | a Wallet without the `shophub.io/shop` label is never read, although a Shop can use it (read in the code) | **Deferred** (maintainer): ShopHub always sets the label; only hand-made Wallets are affected |

  Fix round (2026-11-29, maintainer's approval): mutation check of shop #11 rerun one test at a time (the
  first run was stopped for low memory): 12 of 12 broken versions fail a test. Rolled out in this order:
  ShopHub 0.3.1 (chart 0.2.3, kube-state #19), operator 0.4.2 (chart 0.5.2, #20), shop 0.3.1 (#21); CI
  green on every PR and on `main`. A new Wallet (`sngbtmput6-w1`, created 12:52:13 UTC) was reading with
  `PaymentsWatching=True` within 34 s of the shop's creation.
  **Live payment on the new code** (shop 0.3.1, operator 0.4.2; order `9ANJX0K7A9`, 1 x Item 2, A to C, created
  13:08:00.6 UTC): tx `0x190a2948…6a3e` in block 12236982 (13:11:12), exactly 2.25 mUSDT; the shop recorded
  it at 13:12:27.5 (75.5 s after the block). Paid with the same tx on all 3 copies, the only payment,
  none unmatched, nothing waiting, stock 5 to 4; A 992.50, C 7.50 mUSDT (one Sepolia node); no operator error.
  - **SC-001 time not shown yet.** The maintainer's times (Confirm 13:11:00, Paid 13:11:12 UTC) are both
    exact block times (12236981 and 12236982), and "Paid" at 13:11:12 is impossible before 6
    confirmations: the page shows the block's time there. Recorded Paid at 13:12:27.5, with the page's
    5 s poll at most 13:12:32.5, so SC-001 holds if Confirm was at 13:10:32.5 or later. If 13:11:00 was
    the click, it took 87.5 s (92.5 s with the poll).
  - **Sweep 3** (after the payment): 18 values, **0 matches**, incl. the operator logs saved before both
    rollouts. Not covered: the replaced ShopHub pods' logs, the last seconds of the replaced operator
    pods, the test owner's password.
  - **Second order, timed:** `VJPWGMB8Z1` (created 13:20:44.2 UTC), tx `0xc5480657…79c0`, block 12237032
    (13:21:36), exactly 2.25 mUSDT from A to C. Confirm 13:21:30 (maintainer, time.is; their message also
    calls 14:21:30 a time copied from the page, but it is no block's time: the neighbours are
    13:21:24 and 13:21:36). Recorded Paid at 13:23:02.55: **92.6 s after Confirm, 97.6 s with the page's 5 s poll
    (limit 120 s): SC-001 met.** Of it 84 s passed until the sixth block after the payment (13:23:00,
    one slot missed). This machine's clock was within about 0.5 s of Google's and Cloudflare's.
    Independent of the Confirm time: 138.4 s from placing the order to Paid (the buyer's steps included).
    The 3 copies read one Redis, so they turn Paid with that one write; all 3 answered Paid with this
    transaction at 13:23:20. Two payments recorded in total, one per order; none unmatched; stock 3;
    A 990.25, C 9.75 mUSDT; no operator error.
  - **Sweep 4** after it: 18 values, **0 matches**.
  - **Cleanup:** `sngbtmput6` deleted through the ShopHub API by its id: 202, 404 after 6.5 s, none of 21 objects
    left after 6.9 s, volume and storefront gone, no operator error. Signed out, cookie jar deleted.
    The test owner `t029-pay@example.test` stays in the ShopHub database (no delete endpoint).

  Spec limits checked against T025–T029: spec.md "Validation". Status Implemented (maintainer's OK, 2026-11-29).
  Known leftover: the comment on `PaymentsReasonCursorAheadOfChain` (`api/v1alpha1/wallet_types.go`) still says that
  clearing `status.payments` starts at the confirmed head (comment only, not in the CRD).

  Review scope: the watcher, Wallet deletion, shop matching, expiry, order and cart page, ShopHub #16 with the
  reconciler and the state mapping, and the operator's deployment wiring (shop Deployment, Service,
  NetworkPolicy, Secrets, `main.go`, chart deployment, guard and egress policy). K-6, K-9, K-14, K-15 are
  proven by a failing test.
  | K-7 | the operator log from 2026-11-28 23:49 to 2026-11-29 00:23 UTC is in no secret sweep | **Known limitation** (maintainer): its pod was removed by the Scenario 6 hand change |
  | G-6 | no test restarts the watcher (new instance, stored position) | **Fixed** in shop-operator #15 (merged and released 2026-11-29) |
  | G-7 | no test for a provider failing after it worked (head or logs) | **Fixed** in shop-operator #15 (merged and released 2026-11-29) |
  | G-8 | no test for a payment in time but received after the deadline | **Fixed** in shop #11 (merged and released 2026-11-29) |
  | G-9 | no test that transfers are stored before the chain progress | **Fixed** in shop #11 (merged and released 2026-11-29) |
  | K-4 | quickstart, data-model and contracts/operator.md named the policy `shophub-shop-delete-guard` | **Fixed** (T028) |

---

## Dependencies & Execution Order

### Phase Dependencies

- Phase 0 order: T001 → T002 (Secret needs the endpoint); T003 merged → T004 (Remix deploys the
  merged source); T005 any time before Phase 4.
- Phase 0 → everything (T003 token for operator tests; T004 address for T024; T002 for T024).
- Phase 1 (shop) and Phase 2 (operator) can be developed in parallel once T003 is merged; the
  operator's delivery tests use a fake shop, the shop's tests call `/internal/chain` directly.
- Phase 2 T020 needs T013 (shop image default) and T019.
- Phase 3 is independent of Phases 1–2 in code; its rollout (T023) must precede T024.
- Phase 4 needs all releases; Phase 5 last.

### User Story Dependencies

- US1 (pay) needs T006–T009, T011 (shop) and T015–T017 (operator).
- US2 (expiry) needs T010 and the watcher's heartbeat (T017).
- US3 (paths) needs T014, T018, T020, T021; it is checked live in T026.
- US4 (admin) needs T012 and US1's data.

### Within Each Phase

Schema → store → endpoints → background jobs → UI → release.

### Parallel Opportunities

- T011 and T012 (Angular, different folders) while T009/T010 are in review.
- T014 alongside T015–T017 (different files).
- Phase 3 (shophub) alongside Phases 1–2 (different repos).
- T028 READMEs in three repos at once.

## Parallel Example: Phases 1 and 2

```text
shop:          T006 → T007 → T008 → T009 → T010 ; T011 ∥ T012 → T013
shop-operator: T014 ∥ (T015 → T016 → T017 → T018) → T019 → T020
shophub:       T021 → T022
```

## Implementation Strategy

### MVP First (User Story 1)

Phases 0–2 with US1 tasks give a payable order end to end on a local chain (shop + operator +
token). US2 (expiry) completes the P1 pair; together they are the MVP for Requirement 2.4.

### Incremental Delivery

1. Token on Anvil (Phase 0) → 2. shop 0.3.0 (inert without the operator) → 3. operator 0.4.0 +
chart 0.5.0 → 4. ShopHub 0.3.0 → 5. rollout ShopHub first, then the operator → 6. live check.

### Solo Developer

One phase at a time with a commit at each end; Phases 1 and 3 can interleave while PRs wait for
approval.

## Notes

- [MANUAL] tasks: the agent never handles the provider URL or keys; it checks results only (key
  present, address recorded).
- Every merge, tag, release, chart publish and kube-state merge asks the maintainer first.
- Hand cluster changes only where recorded (T026: operator scaled to 0, a hand delete attempt).
