# Research: CI (spec 007)

All facts read from GitHub on 2026-12-02, read-only. No open questions remain.

## R1 Where the shared checks live

- **Decision**: two reusable workflows in **helm-charts-spec**, under `.github/workflows/`: `reusable-pr-title.yaml` (FR-004) and
  `reusable-workflow-check.yaml` (FR-008). All five repositories call them as
  `nikola031ue/helm-charts-spec/.github/workflows/<file>@<40-character commit>`, all with the same commit. helm-charts calls them the same way,
  not by a local path, so that it runs the same pinned version as the others (spec US2 scenario 5).
- **Bootstrapping**: the helm-charts PR that adds the workflows calls them by local path, because no commit on `main` holds them yet. Its
  merge commit is tagged `v1.0.0` (approval), and every repository, helm-charts included, pins that commit. Later versions reach each
  repository through the update bot's PR (R6).
- **The workflow check becomes required only after it reports 0 findings in all five repositories** (maintainer, 2026-12-02). It runs as a
  non-required check on each repository's 007 PR over all of that branch's workflows, and the five results (finding count, conclusion, run
  link) are shown to the maintainer first. The `title / check` context is not held back by this.
- **Rationale**: the repository is public, so other repositories may call its workflows. It already has CI, so a change to a shared check
  goes through a reviewed PR with checks. No new repository is needed. Its layout check allows only `charts/` as a visible top-level directory,
  and `.github/` is hidden, so Principle I holds.
- **Alternatives**: a new repository just for CI (one more repository, a GitHub change, more upkeep); shophub-specs (public, but has no CI,
  and per CLAUDE.md it holds specs, not code); a copy in each repository (rejected by the maintainer: FR-004b).
- **Check names**: GitHub names a called job `<caller job> / <called job>`. The required contexts become `title / check` and
  `workflows / check`.

## R2 Conventional Commits on the PR title

- **Setting** (FR-004a): `squash_merge_commit_title=PR_TITLE`, `squash_merge_commit_message=COMMIT_MESSAGES` ("pull request title and commit
  details", which keeps today's message body). It is set in each repository with `gh api -X PATCH repos/nikola031ue/<repo>`, after the
  maintainer approves that repository's change. GitHub adds ` (#N)` to the title. Merges keep GitHub's default title:
  `land.sh` never passes `--subject`.
- **Caller** `.github/workflows/pr-title.yaml` in every repository: `on: pull_request` with types `opened, edited, synchronize, reopened`, and
  `permissions: {}`. `edited` re-runs the check after a title fix (US2 scenario 3). `synchronize` is needed because a required check attaches
  to the head commit, and a new commit would otherwise have no result. The check has its own file because a title edit should not re-run the
  whole CI.
- **Check**: one job, `bash` only, with the title passed through `env:`, never written into the script (no injection through the title).
  It passes when the title matches either of these:
  - `^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([[:lower:][:digit:]._/-]+\))?!?: [^[:space:]]`
  - `^Revert ".+"$` (GitHub's default revert title)

  On a failure it prints the title and both patterns.
  The patterns use POSIX classes, not `[a-z]`: in some locales `[a-z]` also matches capitals (seen in T002's local test).
- **Alternatives**: a third-party title action (one more dependency to pin and trust, for a single regular expression); commitlint (Node, a
  configuration file in each repository, and it checks commits, which the setting makes unnecessary).

## R3 The workflow check (FR-008)

- **Decision**: `reusable-workflow-check.yaml`, a single job `check`:
  1. Check out the calling repository. `actions/checkout` is pinned and `persist-credentials: false`.
  2. Download actionlint **v1.7.12** (released 2026-03-30) for linux_amd64 from its GitHub release. Its SHA-256 is written in the workflow
     and verified before the binary runs.
  3. Run `actionlint` with shellcheck and pyflakes switched off. The existing scripts are linted by each repository's own jobs, and turning
     shellcheck on would make this feature a script clean-up.
  4. Apply four rules with `grep`, over `.github/workflows/*.y*ml` and `.github/actions/**/action.y*ml`. Each failure prints `file:line`:
     - `runs-on` must be a GitHub-hosted `ubuntu-*` label (catches `self-hosted` and any other label);
     - no `secrets.<name>` other than `secrets.GITHUB_TOKEN`, and no `secrets: inherit`;
     - every `uses:` must be a local `./` path, a `docker://` image by `@sha256:`, or end in `@` followed by 40 hex characters;
     - the rules above cover FR-011. With only GitHub's runners and only `GITHUB_TOKEN`, a job has no credential for, and no network path
       to, the maintainer's cluster (Docker Desktop's API listens on the PC itself).
  5. Print `findings: N` at the end and exit non-zero when N > 0. N is the actionlint errors plus the rule violations.
- **Not a text match on `docker-desktop`**: kube-state's `e2e` renames its throwaway cluster's context to `docker-desktop`, because
  `bring-up.sh` expects that name. That is legitimate and must not fail.
- **The rules stay inline** in the reusable workflow, about 30 lines. A called workflow can't reliably learn its own commit to fetch a
  script file from its repository, and passing the commit as an input would put the version in two places per caller. They are proven
  live: once failing on a throwaway PR (quickstart S3), then green in all five repositories.
- **Alternatives**: actionlint's Docker image (pulls an image on every run; the release binary is smaller and checksummed); only
  actionlint, without the rules (it doesn't know this project's rules); zizmor (a broader security linter, too much for this feature).

## R4 Building the image on PRs (FR-001)

- **Decision**: a new job `image` in the `ci.yaml` of shop, shophub and shop-operator. It runs on `pull_request` only, with
  `permissions: contents: read`. It uses the same `docker/setup-buildx-action` and `docker/build-push-action` commits as `release`, with the
  same `context`, `platforms: linux/amd64` and `build-args`. The differences: `push: false`, `VERSION=0.0.0`, no registry login, no tags.
  It runs alongside `lint` and `test`, without `needs`, so the PR waits only as long as the slowest job.
- **No build cache at first**. A cache (`type=gha`) is added only if SC-005's budget of 5 more minutes is exceeded.
- **Alternatives**: building inside `test` (makes `test` longer and mixes two failures in one check); building on pushes to `main`
  (too late, after the merge).

## R5 Pinning in helm-charts and kube-state (FR-005)

There are 21 references: 19 `actions/checkout@v4` and 2 `helm/kind-action@v1.12.0`. They are pinned to the commits these tags point to
today, with no version change, so behaviour stays the same:

| Action | Tag today | Commit |
|---|---|---|
| actions/checkout | `v4` (newest v4 release: v4.4.0) | `11d5960a326750d5838078e36cf38b85af677262` |
| helm/kind-action | `v1.12.0` | `a1b0e391336a6ee6713a0583f8c6240d70863de3` |

During implementation, check that `v4.4.0` points to the same commit, and write the exact version in the comment. Upgrades, for example
checkout v6 as in the application repositories, come later as update PRs.

## R6 Update proposals (FR-006)

- **Decision**: `.github/dependabot.yml` in each repository with ecosystem `github-actions`, directory `/`, schedule `monthly`, one group
  for all actions, and `commit-message: prefix: ci, include: scope`, which gives titles like `ci(deps): bump the actions group ...` that pass
  R2. The composite actions in `.github/actions/setup-tools` contain no `uses:`, so they need no entry.
- **The bot also moves the shared workflows' pin in every caller** (maintainer, 2026-12-02). Dependabot updates reusable workflows referenced
  by commit ([GitHub changelog, 2023-03-13](https://github.blog/changelog/2023-03-13-dependabot-updates-support-reusable-workflows-for-github-actions/)).
  Whether it can do this without a version tag is not documented, so the shared workflows get **SemVer tags in helm-charts-spec** (`v1.0.0`,
  `v1.0.1`, …). Callers pin the tag's commit with a `# vX.Y.Z` comment, as for every other action. helm-charts-spec's existing tags
  (`spec-00N-done`) aren't versions, and chart publishing doesn't read git tags, so they don't interfere. Each tag is pushed only after the
  maintainer approves it.
- **Live confirmation** (quickstart S7): all five callers pin `v1.0.0`. Then `v1.0.1` is tagged in helm-charts-spec, on a commit with
  the same shared workflows, before the repositories' `dependabot.yml` files land. A new or changed `dependabot.yml` on `main` starts an
  update run at once, so each of the five should get a bump PR from `v1.0.0` to `v1.0.1`.
  - helm-charts' own `dependabot.yml` lands in its phase 4 PR, after the tag.
  - The bump PRs are merged after approval, which also proves that a bot PR passes every required check.
  - If the bot doesn't open them in all five, the result is reported and the maintainer decides. The pin is never moved by hand to make it
    look as if the bot did it.
- Version updates run from the file alone in public repositories, so no secret and no token are needed. A bot's PR gets a read-only token,
  which is enough because no PR job publishes.
- **Cooldown** (found in T021): Dependabot holds back versions younger than 3 days by default. `cooldown: default-days: 3` with
  `exclude: ["nikola031ue/helm-charts-spec/*"]` keeps that for third-party actions and lets the shared workflows through at once.
- **Out of scope**: updates for NuGet, npm, Go modules and base images.

## R7 Time limits (FR-007)

Rule: twice the median, rounded up to a multiple of 5 minutes, at least 10 minutes (Testcontainers and kind pull images, and their
durations vary). Medians of the last 5 successful PR runs:

| Repository | Job: median, so limit |
|---|---|
| shop, shophub | `lint` 0.7 to 0.8, so 10; `test` 1.6 to 1.9, so 10; `release` 15; `image` 15 at first, then 10 (medians 49 s and 48 s, T022) |
| shop-operator | `lint` 1.1, so 10; `test` 2.3, so 10; `release` 15; `image` 10 (median 133 s) |
| helm-charts | `install` 2.7, so 10; `layout`, `lint`, `template`, `rbac-drift`, `version` at most 0.8, so 10; `publish` 15; `verify-public` 10 |
| kube-state | `e2e` 11.8, so 25; `retention` (Loki 9.4, Prometheus 5.0, Tempo 5.2), so 20 for all three; all others at most 0.6, so 10 |
| shared | `title / check` 5; `workflows / check` 10 |

## R8 Required checks (FR-009, FR-014)

Added to the existing contexts (strict mode stays on). Each is a settings change made with `gh api` on
`branches/main/protection/required_status_checks`, after the maintainer approves it, while the PR that adds the job is open and has reported
once:

| Repository | Contexts added |
|---|---|
| shop, shophub, shop-operator | `image`, `title / check`, `workflows / check` |
| helm-charts | `rbac-drift`, `title / check`, `workflows / check` |
| kube-state | `retention (loki)`, `retention (prometheus)`, `retention (tempo)`, `title / check`, `workflows / check` |

No workflow has path filters (checked), so every required check reports on every PR (FR-009).

## R9 Baseline for SC-005

The image job runs only on PRs, so the baseline is the PR runs: medians of the last 5 successful runs, in minutes, were shop 1.9,
shophub 2.0, shop-operator 2.4, helm-charts 2.7 and kube-state 11.8. (The spec first said runs on `main`; corrected, because runs on `main`
don't include the new job.)

## R10 Proving releases still work (SC-006)

The release jobs gain only a time limit, and helm-charts' `publish` gains only pinned actions. Proposal, which needs the maintainer's approval
at implementation:

- **Image**: tag `shop` `v0.5.1` on its `main` after 007's merge. The code doesn't change; the image is rebuilt by the new workflow.
- **Chart**: `shophub-discord` `0.3.1`, a version bump with no other change.

kube-state keeps its current versions; nothing is deployed (SC-008). Both new versions are pulled anonymously afterwards.
