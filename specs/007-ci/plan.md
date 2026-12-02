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

## Complexity Tracking

| Item | Why Needed | Simpler Alternative Rejected Because |
|------|------------|-------------------------------------|
| actionlint (a tool not in the technology list) | FR-008 needs a syntax and expression check of workflows | Hand-written YAML checks miss expression and job-graph errors |
| Dependabot (a tool not in the technology list) | FR-006: pinned commits go stale and nothing would say so | Moving pins by hand is a monthly chore that would be forgotten; Renovate needs an app installed (a GitHub change) |
| Shared workflows in helm-charts-spec rather than a repository of their own | FR-004b requires one copy | A new repository adds upkeep and a GitHub change for two files |
| The workflow check's rules inline, not in a tested script | A called workflow can't reliably fetch a script at its own commit | Passing the commit as an input puts the version in two places per caller; the rules are proven live instead (S3) |
