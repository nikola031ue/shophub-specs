# Feature Specification: CI (Requirements 5.1 and 5.2)

**Feature Branch**: `007-ci`

**Created**: 2026-12-02

**Status**: Implemented (2026-12-02, maintainer's OK; results and limits in "Validation")

**Input**: User description: "Start spec 007 (CI): GitHub Actions CI across the five repos (build, test, lint, image + chart
publish to GHCR using GITHUB_TOKEN), keep it minimal for a solo developer, max ~25 tasks, and no CI job may deploy to or
depend on my local cluster."

The only user is the **maintainer**. Shop owners, buyers and the running platform see nothing new. This feature changes
no application code, no chart and no cluster state, so it needs no bring-up and no live check on the maintainer's PC.

## Starting point (read on 2026-12-02)

CI was built piece by piece with each earlier spec, so this feature closes gaps and leaves what works alone. The five
repositories on GitHub are `nikola031ue/shop-spec`, `shophub-spec`, `shop-operator-spec`, `helm-charts-spec` and
`kube-state-spec`. All are public, with squash merges only and branches deleted after a merge.

| Repository | Runs on every PR | Publishes | Required checks on `main` |
|---|---|---|---|
| shop, shophub | lint, unit and integration tests (Testcontainers) | image to GHCR on a `vX.Y.Z` tag on `main`, never overwriting | `lint`, `test` |
| shop-operator | lint, unit tests and envtest | the same | `lint`, `test` |
| helm-charts | layout, lint, rendering, RBAC drift, version, install on a throwaway cluster in the runner | unpublished chart versions to GHCR on a merge to `main`, never overwriting, then checks anonymous pulls | `layout`, `lint`, `template`, `version`, `install` |
| kube-state | layout, schema, pairing, memory, secret scan, charts exist, render, unit, retention, end-to-end on a throwaway cluster in the runner | nothing | `layout`, `schema`, `charts-exist`, `render`, `secrets-scan`, `unit`, `e2e`, `pairing`, `memory` |

Every repository requires all checks to pass on an up-to-date branch, linear history and 0 approvals (deviation D-1,
solo developer, recorded since spec 001), and these rules also bind administrators. Publishing uses only `GITHUB_TOKEN`.
No job uses the maintainer's cluster.

Gaps found:

1. **The container image is built only when a release is tagged.** A broken image recipe passes every PR and shows up only
   at release time, after the merge.
2. **Nothing checks Conventional Commits** (Requirement 5.1, Principle II). With the current squash setting ("commit or PR
   title"), a PR with one commit lands with that commit's title, and a PR with more commits lands with the PR's title.
3. **helm-charts and kube-state use third-party actions by movable version tags** (21 references), while the three
   application repositories pin every action to a commit.
4. **No job has a time limit.** A hung job runs until GitHub's 6-hour cap.
5. **Two jobs that run on every PR are not required:** helm-charts `rbac-drift` (publishing waits for it) and kube-state
   `retention` (three runs, one each for Loki, Prometheus and Tempo). A PR on which they fail can still be merged.
6. **Nothing enforces the rules this feature exists for:** GitHub-hosted runners only, `GITHUB_TOKEN` as the only secret,
   no access to the maintainer's cluster. Today they hold only because nobody broke them.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A broken image is caught on the PR (Priority: P1)

When the maintainer opens a PR in shop, ShopHub or shop-operator, the container image is built exactly as a release
would build it, but not published. If the build fails, the PR can't be merged.

**Why this priority**: it is the only gap that can stop a release after the code has already been merged. Today a
broken image recipe is noticed only when a version is tagged, and then it needs a fix PR and a second tag.

**Independent Test**: in each of the three repositories, open a throwaway PR that breaks the image recipe. A required
check turns red and merging is blocked. Close the PR without merging.

**Acceptance Scenarios**:

1. **Given** a PR that changes only code, **When** its checks run, **Then** the image is built from the same recipe as a
   release and nothing is published to the registry.
2. **Given** a PR whose image recipe is broken, **When** its checks run, **Then** a required check fails and the PR
   can't be merged.
3. **Given** a `vX.Y.Z` tag on `main` after this change, **When** the release runs, **Then** it publishes the image as
   before: it refuses an existing version and a tag that isn't on `main`, and uses only `GITHUB_TOKEN`.

---

### User Story 2 - Every commit on `main` follows Conventional Commits (Priority: P2)

In all five repositories, a squash merge always lands with the PR's title (a repository setting), and a PR whose title
isn't a Conventional Commit can't be merged. The check is one shared workflow, written once and called by all five
repositories.

**Why this priority**: Requirement 5.1 and Principle II demand it, and today it holds only because the maintainer
and Claude are careful. When the PR title is always what lands, the check needs no special cases.

**Independent Test**: open a throwaway PR titled "update stuff". The required check fails. Change the title to
`docs: ...` and the check passes without a new commit.

**Acceptance Scenarios**:

1. **Given** the squash setting in each of the five repositories, **When** it is read after the change, **Then** the
   commit title on `main` is the PR's title in all five.
2. **Given** a PR whose title isn't conventional, **When** its checks run, **Then** a required check fails and names the
   title. The commits' own messages are not checked.
3. **Given** a fixed title, **When** the PR is edited, **Then** the check runs again and passes with no new commit.
4. **Given** GitHub's default title for a revert (`Revert "feat: ..."`), **When** the check runs, **Then** it passes.
5. **Given** the five repositories, **When** their workflows are read, **Then** each one calls the same shared check at the
   same pinned version, and none has a copy of its own.

---

### User Story 3 - CI that stays trustworthy and off the local cluster (Priority: P3)

The workflows themselves are checked. Third-party actions are pinned to a commit in all five repositories and kept up
to date by proposals the maintainer merges. Every job has a time limit. Every job that runs on a PR is required. A
check fails any workflow that uses a runner other than GitHub's, a secret other than `GITHUB_TOKEN`, or the
maintainer's cluster.

**Why this priority**: it hardens what already works. Nothing is broken today, but nothing stops it from breaking either.

**Independent Test**: on a throwaway PR, add a job that uses a self-hosted runner and reads a made-up secret. The check
fails and names both. Separately, count the third-party action references that aren't pinned to a commit: 0 in all five
repositories.

**Acceptance Scenarios**:

1. **Given** a workflow change that uses a runner other than GitHub's, a secret other than `GITHUB_TOKEN`, a cluster
   credential, a movable action reference or invalid workflow syntax, **When** the PR's checks run, **Then** a required
   check fails and names the file and line.
2. **Given** a newer version of a pinned action, **When** the monthly update runs, **Then** at most one PR per repository
   proposes it, with a conventional title, and nothing is merged automatically.
3. **Given** a job that hangs, **When** its time limit passes, **Then** the job fails instead of running for hours.
4. **Given** a PR on which helm-charts `rbac-drift` or kube-state `retention` fails, **When** the maintainer tries to
   merge, **Then** GitHub blocks it.

### Edge Cases

- **PR that changes only documentation**: every required check still reports a result. A check left out by a path
  filter would stay "expected" forever and block the merge, so the image build either runs or reports a pass on its own.
- **Update PRs from the bot**: they get the same checks, their titles pass the Conventional Commits check, and their
  read-only token is enough because no PR job publishes.
- **PR opened before a new required check existed**: merging still needs an up-to-date branch, so the new check runs
  after the update.
- **The same version is tagged again, or a tag isn't on `main`**: refused, as today.
- **Registry or GitHub outage during a release**: the release fails and can be re-run. No partial version is left,
  because an existing version is refused, not overwritten.
- **Image build slower than the tests**: it runs alongside them, so the PR's wait grows only by the difference (SC-005).
- **The shophub-specs repository**: has no CI and stays without it (Assumptions).
- **A merge that sets its own commit title**: it would get around the check. Merges keep GitHub's default title, which
  after FR-004a is the PR's title.
- **The shared check changes**: callers keep their pinned version until a PR moves them to the new one, so a change
  never reaches all five repositories unreviewed.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: In shop, ShopHub and shop-operator, every PR MUST build the container image from the same recipe and with
  the same build inputs as a release, without publishing it. A failed build MUST fail a required check.
- **FR-002**: Image releases MUST stay as they are: a `vX.Y.Z` tag on a commit of `main`, lint and tests first, an existing
  version refused, a Semantic Versioning tag on GHCR, `GITHUB_TOKEN` only.
- **FR-003**: Chart publishing MUST stay as it is: on a merge to `main`, only versions not yet published, never
  overwriting, each version anonymously pullable afterwards.
- **FR-004**: In all five repositories, a required check MUST fail when the PR's title isn't a Conventional Commit. It
  checks only the PR's title. The allowed types are listed in one place. GitHub's default revert title MUST pass. The
  check MUST run again when the PR's title is edited.
- **FR-004a**: All five repositories MUST be set so that a squash merge's commit title is the PR's title. Each
  repository's setting is changed only after the maintainer approves that change (FR-014). Merges MUST NOT override the
  title.
- **FR-004b**: The check MUST exist once, as a single reusable workflow that all five repositories call at the same
  pinned version. If that turns out to be impossible, the check MUST be shown live (failing, then passing) in every
  repository instead of one.
- **FR-005**: Every third-party action in the five repositories MUST be referenced by a full commit, with its version
  in a comment. Actions inside the repository are exempt.
- **FR-006**: Pinned actions MUST get update proposals at most once a month, grouped into at most one PR per repository,
  with titles that pass FR-004. Nothing MUST be merged automatically.
- **FR-007**: Every job MUST have a time limit, set to about twice its usual duration, rounded up.
- **FR-008**: In all five repositories, a required check MUST validate the workflows. It MUST fail on invalid syntax, on any
  runner that isn't GitHub-hosted, on any secret other than `GITHUB_TOKEN`, on any cluster credential, on a reference to
  the maintainer's cluster, and on any third-party action not pinned to a commit.
- **FR-009**: Every job that runs on a PR MUST be a required check, which adds helm-charts `rbac-drift` and kube-state
  `retention`. Every required check MUST report a result on every PR.
- **FR-010**: Workflows MUST grant nothing by default and read access where needed. Only publishing jobs MAY write
  packages.
- **FR-011**: No CI job MAY deploy to, connect to or depend on the maintainer's local cluster or PC. Tests that need a
  cluster MUST create a throwaway one inside the job, as they do today.
- **FR-012**: No new secret MAY be added. Publishing MUST use only `GITHUB_TOKEN`.
- **FR-013**: One contract MUST list each repository's jobs, required checks and triggers. Each repository's README
  section on CI MUST match it.
- **FR-014**: Any change to GitHub settings (required checks, merge settings, the update bot) MUST be approved by the
  maintainer each time. Merges, tags and releases also need approval each time.

### Key Entities

- **Required check**: a named CI job whose success GitHub demands before a merge, per repository.
- **Landing title**: the first line of the commit that a squash merge writes on `main`. After FR-004a it is always the PR's title.
- **Shared check**: the one reusable workflow that holds the title check, called by all five repositories.
- **Pinned action**: a third-party action referenced by its full commit, with the version as a comment.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In each of the 3 application repositories, a throwaway PR with a broken image recipe is blocked from
  merging (3 of 3), and is closed unmerged.
- **SC-002**: A throwaway PR with a non-conventional title is blocked in at least one repository, and passes after only
  its title is fixed. Each of the other four reports the same shared check, at the same version, green on a real PR. If
  the check can't be shared (FR-004b), it is shown blocked and then passing in all five. In all five, the squash setting
  reads "PR title".
- **SC-003**: 0 third-party actions not pinned to a commit, and 0 workflows with a non-GitHub runner, a secret other than
  `GITHUB_TOKEN` or a cluster credential, across the five repositories. Counted by the FR-008 check on `main`.
- **SC-004**: Every job in the five repositories has a time limit, and every job that runs on a PR is a required check
  (read from GitHub's settings after the change).
- **SC-005**: A PR's wait for all checks grows by at most 5 minutes in each repository, comparing the median of the last
  5 successful PR runs before the change with the median after. (Corrected while planning: the draft said runs on `main`, which
  don't include the new image build. Baseline in research R9.)
- **SC-006**: After the change, one image release and one chart publish succeed with `GITHUB_TOKEN` only, and both are
  pullable anonymously. This needs the maintainer's approval for the version bumps and tags.
- **SC-007**: The maintainer's routine stays the same: no new manual step per PR, and at most 5 update PRs a month across
  the five repositories.
- **SC-008**: The local cluster is never used. No bring-up, no `kubectl` against it and no live check belong to this
  feature.

## Validation

Measured on GitHub on 2026-12-02 (tasks.md T009 to T023).

| SC | Result | Target |
|---|---|---|
| SC-001 | Throwaways shop #16, shophub #22 and shop-operator #19 (broken `Dockerfile`): `image` red, merge **BLOCKED**, nothing published | 3 of 3 |
| SC-002 | shop #17: `update stuff` **BLOCKED**; after only the title changed, the check passed on the same commit. All five call the one shared check at one commit (now `v1.0.1`, `f16186e`); squash title `PR_TITLE` in 5 of 5 | as specified |
| SC-003 | `workflows / check` gave `findings: 0` on the five 007 PRs and is green on every `main`. Throwaway helm-charts #28 (self-hosted runner, `@v4`, made-up secret) gave **exactly 3 findings** | 0 findings; 3 on the throwaway |
| SC-004 | Every job that runs steps has a time limit, and every job that runs on a PR is a required check (read back in T022). Jobs that call a reusable workflow can't set a limit; the called job has its own | all |
| SC-005 | Median PR wait, before → after: helm-charts 2.7 → 2.6, kube-state 11.8 → 12.3, shop 1.9 → 1.8, shophub 2.0 → 2.0, shop-operator 2.4 → 4.2 min (+1.8) | at most +5 min |
| SC-006 | Image `shop` 0.5.1 (tag `v0.5.1` on `fd39e3a`, `release` green, anonymous manifest HTTP 200) and chart `shophub-discord` 0.3.1 (`publish` and `verify-public` green, anonymous `helm show chart`), both after the bot's action updates | 1 image, 1 chart |
| SC-007 | No new manual step per PR. The bot opens one grouped PR per repository a month; 9 bot PRs on the setup day, because every change to `dependabot.yml` starts a run | at most 5 a month in normal use |
| SC-008 | 007 never used the cluster. The 006 window re-run was a separate, approved track | 0 |

**S7 / FR-006** (the bot moves the shared workflows' pin): `v1.0.0` → `v1.0.1` in **5 of 5**, with `title / check` green on each: helm-charts #27,
shop #20, shophub #25, shop-operator #22 and kube-state #39. The first attempt was held back by the bot's 3-day cooldown ("Days since release:
0"). Excluding `nikola031ue/helm-charts-spec/*` from the cooldown fixed it; third-party actions keep 3 days.

**Limits**:
- kube-state's e2e failed once (flaky, plan.md F-2).
- The workflow check reads workflows line by line (F-3).
- Three bot PRs and one 007 PR were merged by the maintainer by hand (F-1).

## Assumptions

- The starting point above is GitHub's state as read on 2026-12-02. Being public, the repositories get branch
  protection and GitHub-hosted runner minutes for free.
- Deviation D-1 stays: 0 approvals, with self-review before every merge. Requirement 5.1's "approved by a team member"
  can't be met by one person, and GitHub doesn't let an author approve their own PR. Its "develop" branch doesn't exist
  under trunk-based development. Linear history applies to `main`.
- **Out of scope**: the shophub-specs repository (the request names five repositories; the hidden failure from 006's
  close is covered by the standing rule in 006's retrospective notes), deployment of any kind, GitOps, image scanning,
  signing, SBOMs, provenance, multi-architecture images, merge queues, automated releases (tags stay manual), and
  speeding up existing jobs.
- How releases start doesn't change: images on `vX.Y.Z` tags, charts on a merge to `main`.
- Integration and cluster tests keep their throwaway infrastructure inside the runner (containers, a throwaway cluster).
- The update proposals use GitHub's own update bot, which needs no secret.
- Required checks are changed through GitHub's settings, with approval each time (FR-014), while the PR that adds the
  job is open, so that the job has reported once.

## Clarifications

### Session 2026-12-02

- Q: How should Conventional Commits be checked? → A: set "squash merge commit title = PR title" in all 5 repositories
  (asking before each settings change), and check only the PR title, with no single-commit special case (FR-004, FR-004a).
- Q: One check or five copies? → A: a single reusable workflow called by all 5 repositories. If that isn't possible, the
  check is shown live in every repository (FR-004b, SC-002).
- Everything else in the draft was approved as written.
