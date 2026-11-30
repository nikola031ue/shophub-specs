# Quickstart: Observability (006)

How to prove each phase. Contracts: [monitoring](contracts/monitoring.md), [operator](contracts/operator.md); data: [data-model.md](data-model.md).
Live checks use throwaway shops; hand changes are recorded and undone at once. Close other programs first (research R3).

## Manual steps

| # | Step | Done when |
|---|------|-----------|
| M0 | `.wslconfig` as proposed in research R15, `wsl --shutdown`, start Docker Desktop | `MemTotal` about 7 GB; at least 1.5 GB free and 5 GB of commit left with the cluster running |
| M1 | In your own terminal: `read -rs GRAFANA_PW`, then `kubectl create namespace monitoring` and `kubectl create secret generic monitoring-grafana -n monitoring --from-literal=admin-user=admin --from-literal=admin-password="$GRAFANA_PW"`, then `unset GRAFANA_PW` | the Secret exists (length check only; never in chat) |
| M2 | kube-state README "Local HTTPS" with the third name: `mkcert -cert-file shophub.pem -key-file shophub-key.pem shophub.localhost '*.shops.localhost' grafana.localhost`, then `kubectl delete secret shophub-tls -n traefik`, `kubectl create secret tls shophub-tls -n traefik --cert=shophub.pem --key=shophub-key.pem`, `rm shophub.pem shophub-key.pem` | the certificate lists three names; ShopHub still opens |

## Phase 1

1. `./bring-up.sh` on the running cluster, and in CI on an empty one. Expected: all releases installed, a second run all unchanged; without M1's Secret the platform installs and only
   `monitoring` fails.
2. Sign in at `https://grafana.localhost`. Expected: the platform dashboard with CPU, memory, file system and network of the cluster, operator and ShopHub up.
3. Scale the operator to 0 (hand change). Expected: a message on `platform-alerts` within 5 min; back to 1: "resolved" within 5 min (SC-001).
4. Cluster alerts: the `promtool` results in helm-charts CI; live, the host's file systems are measured (R7).
5. `https://grafana.localhost`: sign-in page. Without sign-in, `/api/search` answers 401 and `/metrics` redirects to the sign-in. `kubectl get ingress -A`: no other monitoring route (SC-009).
6. From another pod outside `monitoring`, Prometheus, Alertmanager and kube-state-metrics refuse the connection (FR-006).

## Phase 2

1. Create two shops. Expected: each has its own dashboard within 5 min; each shows only its own data (SC-005).
2. Break shop B (`light`): scale `redis-operator` and B's StatefulSet `<B>-redis` to 0 (hand changes on a throwaway shop; a wrong image
   wouldn't do, the rollout keeps the old copies). Undo both afterwards. Expected: one message on B's channel and one on the platform's within 15 min, none on A's; "resolved" after undoing it (SC-003).
3. Scale the operator to 0 for 12 min with a shop running. Expected: `OperatorDown`, and `PaymentsNotRead` on that shop's channel (SC-002, K-5).
4. Create, change and delete a shop normally. Expected: 0 messages; its dashboard is gone within 5 min.
5. Change a wallet, restart the operator. Expected: one `Wallet created` and one `Wallet deleted` line with both names, none repeated (SC-007).

## Phase 3

Shop on `high` (3 copies): 2 orders waiting, 3 paid, 1 expired. Expected: exactly 2, 3, 1 on the payments and the shop's dashboard, on both database types (tests) and live. Port 8082 is refused from another pod.
Paying 3 orders needs the maintainer's MetaMask.

## Phase 4

1. Send a known set: 40 × 200, 10 × 301/304, 7 × 404 on 3 paths, 3 × 400, from 2 browsers. Expected: the exact numbers (SC-006) and GB; the redirect from HTTP isn't counted.
2. Replace a copy of the operator, ShopHub and a shop. Expected: their old logs are found (SC-008). Traefik's log has no SafeNaming warning; entries have no cookie or authorization.

## Phase 5

20 known requests to a shop (both database types) and to ShopHub. Expected: 20 of 20 traces within 1 min with their database calls and shop; ShopHub's call to a shop in the same trace; the log line's trace id finds it (SC-013).
With Tempo stopped, requests are as fast as before.

## Phase 6

1. 24 hours untouched with 2 shops: 0 alerts (SC-004), memory at most 2.5 GB, 0 restarts (SC-011).
2. Monitoring scaled to 0 (hand change): a shop is created, an order placed and paid (SC-012; the payment needs the maintainer).
3. Sweep as in spec 005 Scenario 10, also over Prometheus labels, Loki, Tempo, dashboards and Discord messages: 0 matches (SC-010).
