# Implementation Plan: CI (Requirements 5.1 and 5.2)

**Branch**: `007-ci` | **Date**: 2026-12-02 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/007-ci/spec.md`

## Summary

Close the six CI gaps without rebuilding what works. Approach:

- **One shared title check and one shared workflow check** (R1 to R3): two reusable workflows in helm-charts-spec, called by all five
  repositories at the same pinned commit. The squash setting "PR title" is set in all five, each after the maintainer approves it.
- **Image built on every PR** (R4) in shop, ShopHub and shop-operator: the release's own build step, without pushing.
- **Hardening** (R5 to R8): pin the 21 movable action references, add monthly grouped update PRs, add time limits to every job, and make
  every job that runs on a PR a required check.

Nothing touches the cluster. Every change is a workflow or settings change in the five repositories, proven on GitHub.

## Technical Context

**Language/Version**: GitHub Actions YAML, bash

**Primary Dependencies**: actionlint 1.7.12 (release binary, checksum verified); the existing pinned actions (`actions/checkout`,
`docker/setup-buildx-action`, `docker/build-push-action`, `docker/login-action`, `helm/kind-action`); Dependabot (GitHub's own)

**Storage**: N/A

**Testing**: live on GitHub. Throwaway PRs show each gate failing (quickstart S1 to S3), and real PRs show them passing. No local cluster.

**Target Platform**: GitHub-hosted `ubuntu-latest` runners; GHCR

**Project Type**: CI configuration in five existing repositories

**Performance Goals**: a PR's wait grows by at most 5 minutes per repository (SC-005; baseline R9)

**Constraints**: `GITHUB_TOKEN` only; GitHub-hosted runners only; no deployment; each settings change, merge, tag and release approved by
the maintainer separately

**Scale/Scope**: 5 repositories, 7 PRs, at most about 25 tasks (expected 20)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | How |
|-----------|--------|-----|
| I. Immutable IaC layout | Pass | helm-charts and kube-state change only under the hidden `.github/`. Their layout checks allow only `charts/` and `clusters/` as visible top-level directories (R1) |
| II. Repo per service, trunk-based | Pass, strengthened | Conventional Commits become a required check (FR-004). Every job that runs on a PR becomes required (FR-009). Linear history and squash merges are unchanged. Images are still published by SemVer from `vX.Y.Z` tags on `main`, as since spec 002 |
| III. Tested before merge | Pass | Tests are unchanged. The image is now built before the merge too (FR-001) |
| IV. Sepolia | N/A | CI keeps using a local chain only. With no secrets beyond `GITHUB_TOKEN` (FR-012), it can't hold an RPC key |
| V. Platform in git, shops via API | N/A | No cluster state changes |
| VI. Secrets | Pass | No new secret. The workflow check fails on any secret other than `GITHUB_TOKEN` (FR-008), stricter than the principle allows |
| VII. Per-shop observability | N/A | – |
| D-1 (solo, 0 approvals) | Unchanged | Self-review and required checks stay mandatory |

Re-check after design: unchanged. Two tools new to the project (actionlint, Dependabot) are justified under Complexity Tracking.

## Project Structure

### Documentation (this feature)

```text
specs/007-ci/
├── plan.md              # this file
├── research.md          # R1–R10
├── data-model.md        # required checks, shared workflows, settings
├── quickstart.md        # live validation S1–S6
├── contracts/ci.md      # per-repository jobs, triggers, limits, required checks (FR-013)
└── tasks.md             # /speckit-tasks
```

### Source Code (repository root)

```text
helm-charts/.github/
├── workflows/charts.yaml                    # pinned actions, time limits, `workflows` job calls the shared check
├── workflows/pr-title.yaml                  # new: calls the shared title check
├── workflows/reusable-pr-title.yaml         # new: the shared title check (R2)
├── workflows/reusable-workflow-check.yaml   # new: the shared workflow check (R3)
└── dependabot.yml                           # new (R6)
kube-state/.github/
├── workflows/validate.yaml                  # pinned actions, time limits, `workflows` job
├── workflows/pr-title.yaml                  # new
└── dependabot.yml                           # new
shop/, shophub/, shop-operator/.github/
├── workflows/ci.yaml                        # new `image` job, time limits, `workflows` job
├── workflows/pr-title.yaml                  # new
└── dependabot.yml                           # new
each repository's README.md                  # CI section matches contracts/ci.md
```

**Structure Decision**: no new repository and no new directory. The shared workflows live in helm-charts-spec (R1).

## Phases (commit at the end of each; merges, tags, releases and settings changes need approval)

| Phase | What | Proof | Settings changes (each approved) | ~Tasks |
|---|---|---|---|---|
| **1 Shared checks** | helm-charts PR A: both reusable workflows (callers by local path), pinned actions, time limits; tag `v1.0.0` | its PR is green; a throwaway PR fails the workflow check (S3) | squash title in helm-charts; contexts `rbac-drift`, `title / check` | 5 |
| **2 Callers** | helm-charts PR B (pin `v1.0.0`), then tag `v1.0.1`; kube-state PR (callers, pins, time limits, Dependabot) | both green; the same commit in both | squash title in kube-state; `retention` ×3, `title / check` | 3 |
| **3 Image on PRs** | shop, shophub, shop-operator PRs: `image` job, callers, time limits, Dependabot; then S0 and `workflows / check` required in all five | 3 throwaway PRs blocked by a broken image recipe (S1); the title check failing, then passing, in shop (S2); 0 findings in 5 of 5 (S0) | squash title, `image`, `title / check` in each; then `workflows / check` in all five | 7 |
| **4 Close** | helm-charts Dependabot; the bot's bump PRs (S7); contract and READMEs; SC-005 measurement; the two proof releases (R10); self-review; the spec's status | S4 to S7 | none (tags and releases approved separately) | 6 |

Each phase works without the later ones. The squash setting is changed in a repository before its title check becomes required.

Maintainer's additions (2026-12-02):

- **`workflows / check` becomes required in no repository until it reports 0 findings in all five** (quickstart S0). It runs as a
  non-required check on the five 007 PRs first, and the results are shown before the first request to make it required.
- **The update bot moves the shared workflows' pin in every caller.** The shared workflows get SemVer tags in helm-charts-spec (each
  approved), and the move from `v1.0.0` to `v1.0.1` is confirmed live in all five (research R6, quickstart S7).

## Self-review (T025)

Read again on 2026-12-02: the final workflow files, the two shared workflows (`v1.0.1`), and the `dependabot.yml` and README changes of
helm-charts #24 to #29, kube-state #36 to #39, shop #15 to #21, shophub #21 to #26 and shop-operator #18 to #23. No finding is a security hole
or a wrong result.

| # | Finding | Decision |
|---|---|---|
| F-1 | **Process**: the maintainer merged kube-state #37, shop-operator #20 and helm-charts #27 **by hand, outside the process**: without Claude's pre-merge check of the shared pin, and without a read-back. Their checks were green. #37 and #20 didn't move the shared pin; the later bot PRs kube-state #39 and shop-operator #22 did. The maintainer also used "Update branch" on shop-operator #21, and merged shop-operator #23 at 12:25 UTC, after Claude's script had been stopped for low memory; its checks were green | recorded (maintainer) |
| F-2 | kube-state `e2e` ("Logs and exact traffic"): the port-forward to Prometheus is used after a fixed `sleep 2`, and an empty answer counts as "no data". It failed once on #38 (all 60 queries empty) and passed on the re-run | **deferred**: wait until Prometheus answers, fail loudly on a failed connection |
| F-3 | The shared workflow check reads workflows line by line (`grep`). It misses flow-style YAML (`{uses: …}`) and `secrets` outside a one-line `${{ }}`; a `runs-on` block list is flagged (the safe side) | accepted (low) |
| F-4 | The title check also runs when only the PR body is edited (`edited`); a 4-second run | accepted |
| F-5 | actionlint is downloaded from its GitHub release on every run (checksum pinned); a GitHub outage fails the check | accepted |
| F-6 | The bot moved actions across major versions (checkout v7, docker actions v7/v4, setup-go v7, kind-action v1.15.2). All CI and both proof releases ran with them | accepted |
| F-7 | `image` limit set from its runs: medians 49 s, 48 s and 133 s give 10 min (rule R7) | done (shop #21, shophub #26, shop-operator #23) |
| F-8 | Shared-workflow tags in helm-charts are made by hand after approval. A change is tested by the `-local` jobs on its own PR first | accepted |
| F-9 | Claude's slips, all caught before any wrong state: script output piped through `grep` (twice); a wrong check that called the shop deletion "NOT clean" (the read-back was clean); escaping errors in generated scripts | recorded |
| F-10 | **Leftover `mutations` workflows** from 006's mutation checks, made by Claude (session `01JHteRJas67gM3NJiwv1edU`, 2026-11-30; both helm-charts commits carry its `Claude-Session` trailer). Throwaway branches `mut/p4`, `mut/p5` and `mut/ret` ran `.github/workflows/mut.yaml`: triggered only by a push to that branch, `contents: read`, no secrets, no push or publish step. Claude deleted the branches the same day, but GitHub keeps listing a workflow while it has runs. helm-charts (2026-12-02, approved): run 46387499335 deleted; Claude Code's permission check blocked deleting run 46385883666, so the entry stays listed (inert: its branch is gone). kube-state (12 runs), shop (1) and shophub (2) keep theirs; none of the branches exists. 2026-12-03 (approved): the remaining 16 runs deleted by ID (helm-charts 1, kube-state 12, shop 1, shophub 2); no `mut.yaml` run or workflow is listed in any of the four repos | done |
| F-11 | **Lookup of a run by commit lagged.** After helm-charts #30 merged as `7ef356a` (16:08:37 UTC), `gh run list --commit` and `runs?head_sha=` returned nothing for at least 8 minutes, so the deploy stopped. Run 46922801456 had been created at 16:08:41 and was green: `publish` pushed `shophub` 0.6.2 at 16:10:48, digest `sha256:8b06e1f6…`, the same as the registry. It was found by listing all runs in a time window | recorded: when a lookup by commit is empty, also list runs by time and check the run's own head commit |
| F-12 | **Known limitation: the operator started new shop pods while the shop was being deleted.** Shop `s5inqzbnxt` was deleted through ShopHub (`DELETE /api/shops/s5inqzbnxt`, 202, 2026-12-02 about 22:18 UTC). During the deletion the shop Deployment got a new ReplicaSet (`s5inqzbnxt-56d9786679`, scaled 0 to 2) whose pods failed with `secret "s5inqzbnxt-admin" not found`; garbage collection then removed everything and nothing was left behind. The Shop reconciler does return early on `DeletionTimestamp` (`shop_controller.go:101`), but a Shop has no finalizer, so its children are removed by garbage collection while events from them (owned Secrets, the Wallet) still queue reconciles. Likely cause, not verified: such a reconcile works on a cached Shop from before the deletion and rewrites the pod template. Harmless in this case (pods that never started, cleaned up within seconds). Also seen in the same deploy: at about 00:18 UTC on 2026-12-03, after the bring-up had finished, the cluster restarted Traefik, the ShopHub database and 4 monitoring pods (likely Docker/WSL reclaiming memory); ShopHub was unreachable for about 1 minute and all pods came back Ready | accepted, not fixed now (maintainer, 2026-12-03) |

## Deferred follow-ups

- kube-state `e2e` port-forward to Prometheus (F-2).
- shophub-specs has no CI (out of scope: the request named five repositories). The 006 hidden failure is covered by the standing rule.
- Image scanning, signing, SBOMs, provenance and multi-architecture images (out of scope).
- A structural (YAML-parsing) workflow check instead of line-based rules (F-3).

## Complexity Tracking

| Item | Why Needed | Simpler Alternative Rejected Because |
|------|------------|-------------------------------------|
| actionlint (a tool not in the technology list) | FR-008 needs a syntax and expression check of workflows | Hand-written YAML checks miss expression and job-graph errors |
| Dependabot (a tool not in the technology list) | FR-006: pinned commits go stale and nothing would say so | Moving pins by hand is a monthly chore that would be forgotten; Renovate needs an app installed (a GitHub change) |
| Shared workflows in helm-charts-spec rather than a repository of their own | FR-004b requires one copy | A new repository adds upkeep and a GitHub change for two files |
| The workflow check's rules inline, not in a tested script | A called workflow can't reliably fetch a script at its own commit | Passing the commit as an input puts the version in two places per caller; the rules are proven live instead (S3) |
