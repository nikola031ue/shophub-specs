# Tasks: CI (Requirements 5.1 and 5.2)

**Input**: Design documents from `specs/007-ci/` (plan.md, spec.md, research.md, data-model.md, contracts/ci.md, quickstart.md)

**Tests**: no new test suites. Each gate is proven live on GitHub by the quickstart scenarios S0 to S7, which are part of the tasks.

**Standing rules for every task**:
- **Every consequential command** (push, merge, tag, settings change, API write, cluster change) **runs on its own**: never piped,
  never with `|| true`, never inside `$(...)` or an `echo`. **Its success is judged by reading the resulting state back** from GitHub or
  the cluster, not from its output (maintainer, 2026-12-02; replaces the earlier list of patterns). Multi-step work still runs as a script
  under `bash -euo pipefail`, so a failed step stops the rest, and exit codes are recorded.
- Each merge, tag, release and GitHub settings change needs the maintainer's approval, separately.
- Every caller pins the shared workflows as `@<40-character sha> # vX.Y.Z`, so that Dependabot can read the version (maintainer). "Show" means stop and wait.
- Throwaway PRs are closed unmerged, and their branches are deleted by exact name.
- 007 never touches the cluster. Only T001 and T024 (the 006 re-run) do, and they ask first.
- **Freeze until the window's final check passes (2026-12-03 08:38 UTC)** (maintainer): no Helm upgrade, no kube-state apply, no pod
  restart, nothing that touches the cluster. Checked on 2026-12-02 that no release can reach the running shops before then:
  - the shops run `ghcr.io/nikola031ue/shop:0.5.0` with `IfNotPresent`, set by the operator's `shopImage.tag: "0.5.0"` in kube-state;
  - every chart version is pinned in kube-state, for example the operator chart at `0.6.3`;
  - Flux isn't installed (0 Flux CRDs), so nothing polls a registry, and charts change only through `bring-up.sh`, which is frozen;
  - releases refuse to overwrite an existing version, so the `0.5.0` image can't change under the same tag.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different repositories or files, no dependency on an unfinished task)
- **[Story]**: US1 image on PRs, US2 Conventional Commits, US3 trustworthy CI

## Path Conventions

Repositories sit side by side under `C:\Git\shophub-workspace\` (GitHub: `nikola031ue/<name>-spec`). Each gets one branch `007-ci` and
one 007 PR. helm-charts gets three PRs (A, B, C) because of the shared versions (research R1, R6).

---

## Phase 1: Setup

- [x] T001 006 track, in parallel with 007: re-run the SC-004/SC-011 24-hour idle window.
  - After the maintainer approves the cluster change, create the 2 shops SC-011 requires (one `high`/PostgreSQL, one `standard`/Redis,
    as in 006 T024) through ShopHub's API.
  - When both are Ready and no alert is pending, run `scratchpad/win2.py start` as a script with its exit code recorded. Its files go in
    `scratchpad/t030w/`, so 006's evidence stays untouched.
  - Schedule the final check at start + 24 h (T024). The memory gates apply: 1.5 GB free before starting.
  - **Done (2026-12-02, UTC)**: `t024-live`'s password was deleted in 006's cleanup and is not reset (maintainer). A new owner
    `t030-window@example.test` was registered through `POST /api/register` (202, sign-in 204). Its generated password is only in
    `C:\Git\shophub-workspace\t030-window\` (not in git, not in Temp), to be deleted after T024.
    - Shops `sjw32pmpn6` ("Window high", high/PostgreSQL) and `sfimfz7p7y` ("Window light", standard/Redis) were Ready after 38 s.
      Free memory was 2.84 GB before, lowest 2.22, and 2.28 after both were Ready, so the gate passed.
    - The first start was refused (2 `ShopNotReady` pending, 1 target down from the creation), cleared 45 s later.
    - **Window started 08:37:56** (`win2.py start`, exit 0). **Free memory was 1.40 GB at that moment, and 1.44 GB a minute later: below the
      1.5 GB gate**, which had read 2.28 GB right after Ready. Reported to the maintainer.
    - A read-only memory log runs through the window (`t030w/mem.log`; it alerts if under 0.7 GB for 60 s). Final check scheduled for
      2026-12-03 09:41 local.

---

## Phase 2: Foundational (shared workflows; blocks US2 and US3)

- [x] T002 Write `helm-charts/.github/workflows/reusable-pr-title.yaml` (`on: workflow_call`, one job `check`, `permissions: {}`, limit 5 min,
  title passed through `env:`) implementing contracts/ci.md "Title rule" (research R2).
- [x] T003 [P] Write `helm-charts/.github/workflows/reusable-workflow-check.yaml` (`on: workflow_call`, one job `check`, limit 10 min).
  - It checks out the calling repository with `persist-credentials: false`.
  - It downloads actionlint 1.7.12 and verifies its SHA-256, which is written in the file.
  - It implements contracts/ci.md "Workflow rules" and prints `findings: N` (research R3).
  - **Done**: actionlint 1.7.12's SHA-256 was taken from the release's checksums file and matches the downloaded file.
    - Local run of the rules step, with the Windows actionlint 1.7.12, over today's workflows: shop, shophub and shop-operator **0 findings**.
      helm-charts 10 and kube-state 11, exactly the 21 movable references of research R5, which T004 and T013 pin. actionlint itself found
      nothing.
    - A negative fixture produced 10 findings: all 9 planted rule breaks (self-hosted, a runner list, `secrets.MADE_UP`, `toJSON(secrets)`,
      `secrets: inherit`, `@v4`, a docker tag, `@main`, `@v4` in a composite action), plus actionlint's error on `if: false`. A clean
      fixture produced 0. Ordinary text such as "No secrets" in a step name is not flagged.
- [x] T004 In `helm-charts/.github/workflows/charts.yaml`:
  - Pin its 10 action references to the commits in research R5, after confirming that `v4.4.0` is `11d5960…`, with `# vX.Y.Z` comments.
  - Add `timeout-minutes` to every job (research R7).
  - Add job `workflows` calling `./.github/workflows/reusable-workflow-check.yaml`.

  Also add `helm-charts/.github/workflows/pr-title.yaml`, whose job `title` calls `./.github/workflows/reusable-pr-title.yaml` on
  `opened, edited, synchronize, reopened`.
  - **Done**: `v4` and `v4.4.0` are both commit `11d5960…`, and kind-action `v1.12.0` is `a1b0e39…`. 9 checkout references and 1 kind
    reference are pinned, each with its version comment.
    - Time limits: 10 minutes for `layout`, `lint`, `template`, `rbac-drift`, `version`, `install` and `verify-public`, 15 for `publish`.
      The `workflows` job calls a reusable workflow, so it can't have its own limit; the called job has 10 minutes.
    - Local run of the shared check over helm-charts' 5 workflow and action files: **0 findings**, actionlint included.
    - The S3 throwaway file (`on: workflow_dispatch`, valid for actionlint) gave exactly 3 findings locally, one per rule.
- [x] T005 Land helm-charts PR A:
  - Open it with title `ci: shared title and workflow checks (spec 007)`, and wait until every check is green, `workflows / check` with
    `findings: 0`.
  - Set the squash setting (data-model.md "Squash setting"; approval).
  - Add the required contexts `rbac-drift` and `title / check` (approval; research R8). `workflows / check` waits for T017.
  - Merge (approval).
  - Tag `v1.0.0` on the merge commit (approval) and record the commit.
  - **Done (2026-12-02, UTC, maintainer's approval for all four steps after every check was green)**: PR #24
    (`ci: shared title and workflow checks (spec 007)`, head `5db26b9`).
    - Its checks were all green: `install`, `layout`, `lint`, `rbac-drift`, `template`, `version`, `title / check`, `workflows / check`
      (`files checked: 5`, `findings: 0` in its log). `publish` and `verify-public` were skipped, as on every PR.
    - (1) The squash setting moved from `COMMIT_OR_PR_TITLE` to `PR_TITLE`, with message `COMMIT_MESSAGES`.
    - (2) The first call was malformed (`gh api` has no `-c`) and failed before any request; protection was read back unchanged. The retry
      gave the contexts `layout`, `lint`, `template`, `version`, `install`, `rbac-drift`, `title / check` (strict). Linear history,
      administrators and 0 approvals are unchanged.
    - (3) Merged as `e09620a` "ci: shared title and workflow checks (spec 007) (#24)": the PR title. Main's CI was green, and `publish`
      had nothing new to push.
    - (4) Annotated tag **`v1.0.0`** (`8e72350`) → **`e09620a5c7914a46a408ddd89d0f02c822de25bb`**. Callers pin
      `@e09620a5c7914a46a408ddd89d0f02c822de25bb # v1.0.0`.

**Checkpoint**: the shared workflows exist at `v1.0.0`. Commit the spec progress.

---

## Phase 3: User Story 1 – a broken image is caught on the PR (P1) 🎯 MVP

**Goal**: shop, ShopHub and shop-operator build their image on every PR, exactly as a release does, without pushing.

**Independent test**: quickstart S1, a throwaway PR with a broken image recipe is `BLOCKED` in 3 of 3 repositories.

- [x] T006 [P] [US1] In `shop/.github/workflows/ci.yaml`, add job `image` per research R4 (the same buildx and build-push commits, context,
  platforms and build-args as `release`; `push: false`, `VERSION=0.0.0`; `permissions: contents: read`; `timeout-minutes: 15`; PR only; no `needs`).
  - **Done (T006 to T008)**: shop `2da55ba`, shophub `db810b5`, shop-operator `d2ca9fa`. shop-operator's release passes no build-args,
    so its `image` job passes none either. Each file keeps its line endings, and the local workflow check gives 0 findings in all three.
    The 007 PRs are shop #15, shophub #21 and shop-operator #18.
- [x] T007 [P] [US1] Same as T006 in `shophub/.github/workflows/ci.yaml`.
- [x] T008 [P] [US1] Same as T006 in `shop-operator/.github/workflows/ci.yaml`.
- [x] T009 [US1] Open the 007 PR in shop, shophub and shop-operator (title `ci: ... (spec 007)`).
  - When `image` is green on a PR, add `image` as a required context in that repository (approval each).
  - Then run quickstart S1 in each repository: a throwaway branch off `007-ci`, a broken `Dockerfile`, a PR to `main`. Expected: `image`
    red, merge state `BLOCKED`, no new package version. Close the PR and delete the branch.
  - Record the image job's durations, to set its final limit after 5 runs.
  - **Done (2026-12-02, UTC; the maintainer approved requiring `image` in each repository once its 007 PR was green and the broken image
    was shown)**:
    - 007 PRs green: shop #15, shophub #21 and shop-operator #18 (`image` 46 s, 48 s and 1 min 50 s; `lint` and `test` green).
    - Throwaways shop #16, shophub #22 and shop-operator #19: `image` red with "dockerfile parse error … unknown instruction:
      THIS_IS_NOT_A_DOCKERFILE_INSTRUCTION", `lint` and `test` green. GitHub showed them as `UNSTABLE`, because a failing check that isn't
      required doesn't block. So in each repository: `image` was added to the required checks (`lint,test` → `lint,test,image`, strict),
      the throwaway turned **`BLOCKED`**, and the 007 PR stayed `CLEAN`. **3 of 3 (SC-001).**
    - Throwaways closed unmerged; `throwaway-007-image` deleted on GitHub and locally. GHCR's tags are unchanged (the newest is `0.5.0`),
      read anonymously, because `gh` lacks `read:packages`.
    - Found on the way: `git push … | grep -v … || true` in the throwaway script could have hidden a failed push. All three branches were
      checked on GitHub afterwards. A failing `$(…)` inside an `echo` doesn't stop a `bash -e` script either (the 403 above); both are
      now in the standing rule.

**Checkpoint**: US1 proven (SC-001), before any 007 PR in these repositories is merged.

---

## Phase 4: User Story 2 – every commit on `main` follows Conventional Commits (P2)

**Goal**: in all five repositories a squash merge lands with the PR title, and a title that isn't conventional blocks the merge.

**Independent test**: quickstart S2, a title of `update stuff` is `BLOCKED`; after only the title is fixed, the check passes on the same commit.

- [x] T010 [P] [US2] Add `.github/workflows/pr-title.yaml` (job `title`, events `opened, edited, synchronize, reopened`, `permissions: {}`)
  calling `nikola031ue/helm-charts-spec/.github/workflows/reusable-pr-title.yaml@<v1.0.0 commit> # v1.0.0` to the `007-ci` branches of
  `kube-state/`, `shop/`, `shophub/` and `shop-operator/`. Open kube-state's 007 PR.
  - **Done**: pinned `@e09620a5c7914a46a408ddd89d0f02c822de25bb # v1.0.0`, checked against tag `v1.0.0` on GitHub. Pushed branches read
    back from GitHub: kube-state `72a2ce5`, shop `3af464e`, shophub `b68ba31`, shop-operator `0757bfa`. The local workflow check finds
    nothing in the new file; kube-state's 11 findings are its unpinned actions (T013). kube-state's 007 PR is #36.
- [x] T011 [US2] Set the squash setting (data-model.md "Squash setting") in kube-state, shop, shophub and shop-operator, approval for each.
  Then read it back from all five through the API: `PR_TITLE` in 5 of 5.
  - **Done (maintainer's approval for all four)**: each changed from `COMMIT_OR_PR_TITLE` to `PR_TITLE` (message `COMMIT_MESSAGES`), each
    read back with a separate request. All five read `PR_TITLE / COMMIT_MESSAGES`, squash only.
- [x] T012 [US2] Once `title / check` has reported on each 007 PR, add it as a required context in kube-state, shop, shophub and
  shop-operator (approval each).
  - Run quickstart S2 on a throwaway PR in shop: title `update stuff`, so `title / check` is red and the PR `BLOCKED`. Retitle it
    `test: ...`, so the check passes on the same commit. Close the PR and delete the branch.
  - **Done (2026-12-02, UTC; maintainer's approval)**: first confirmed on GitHub that all five callers trigger on `pull_request` types
    `opened, edited, synchronize, reopened`, and that the shared workflow (`workflow_call` only) reads the title from that event. Nothing
    needed fixing.
    - `title / check` was added to the required checks of kube-state, shop, shophub and shop-operator, each read back.
    - **S2 (SC-002)** on shop throwaway #17 (an empty commit on top of `007-ci`, head `507e2b0`): `image`, `lint` and `test` green,
      `title / check` red ("PR title is not a Conventional Commit: update stuff"), merge state **`BLOCKED`**. The title alone changed to
      `test: throwaway for the title check (do not merge)`; the head was still `507e2b0`. The check ran again (run 46850892069, same
      commit, success) and the state turned **`CLEAN`**.
    - Closed unmerged; `throwaway-007-title` deleted on GitHub and locally, read back.

**Checkpoint**: US2 proven (SC-002).

---

## Phase 5: User Story 3 – CI that stays trustworthy and off the local cluster (P3)

**Goal**: every action pinned, every job time-limited and required, every workflow checked against the project's rules, update PRs from the bot.

**Independent test**: quickstart S3, a forbidden workflow fails `workflows / check` with its three lines named. S0: 0 findings in 5 of 5.

- [x] T013 [P] [US3] In `kube-state/.github/workflows/validate.yaml`:
  - Pin its 11 action references (research R5).
  - Add `timeout-minutes` to every job (research R7).
  - Add job `workflows` calling the shared workflow check as `@<sha> # v1.0.0`.

  Also add `kube-state/.github/dependabot.yml` (research R6), and write the README's CI section from contracts/ci.md in `kube-state/README.md`.
  - **Done**: `535dc17`, read back from GitHub. 10 checkout references and 1 kind-action reference pinned. Limits: 10 min for each
    job, 20 for `retention`, 25 for `e2e`. Job `workflows` pinned `@e09620a… # v1.0.0`; `dependabot.yml` added. README: the new checks and
    the full context list in its protection command. Local workflow check: 0 findings.
- [x] T014 [P] [US3] In `shop/`, `shophub/` and `shop-operator/` `.github/workflows/ci.yaml`:
  - Add `timeout-minutes` to `lint`, `test` and `release` (research R7).
  - Add job `workflows` calling the shared check as `@<sha> # v1.0.0`.

  Also add `.github/dependabot.yml` (research R6) and each `README.md`'s CI section from contracts/ci.md.
  - **Done**: shop `bf12a54`, shophub `25ca5d9`, shop-operator `b86372d`, read back from GitHub. Limits 10/10/15, job `workflows`,
    `dependabot.yml` (checked in each commit), and a new README section "CI". Local workflow check: 0 findings in each.
- [x] T015 [US3] Land helm-charts PR B:
  - Move `pr-title.yaml` and the `workflows` job in `helm-charts/.github/workflows/` from the local paths to `@<sha> # v1.0.0`, and write
    the CI section of `helm-charts/README.md` from contracts/ci.md.
  - Merge (approval).
  - Tag `v1.0.1` on the merge commit (approval). The shared workflows are unchanged, so this is only the bot's test version (research R6).
  - **Maintainer's addition**: helm-charts keeps the pinned callers and adds PR-only jobs `title-local` and `workflows-local`. These run
    the branch's own copy of the shared workflows, so a change to them is tested on its own PR before it is tagged. They are not
    required.
  - **Opened**: branch `007-ci-b` from `main` `e09620a`, commit `c186150`, PR #25 (head read back). Local workflow check: 0 findings.
  - **Done (maintainer's conditional pre-approval; condition met in T016)**:
    - Merged as `f16186e` "ci: pin the shared workflows to v1.0.0 (spec 007) (#25)". Main's CI was green; `workflows-local` was
      skipped on the push to `main`, as designed.
    - The shared workflows are byte-identical to `v1.0.0`. Annotated tag **`v1.0.1` → `f16186e2586be5ee546bf45336d4ac676620cccf`**,
      read back from GitHub.
- [x] T016 [US3] Quickstart S0: collect `workflows / check` on helm-charts PR B and on the 007 PRs of kube-state, shop, shophub and
  shop-operator (`findings: N`, conclusion, run link). **Show the five results to the maintainer and wait.** If any N > 0, fix it in that
  repository's PR first.
  - **Result (2026-12-02; each on the PR's current head, every other check green, every PR `CLEAN`)**:
    - helm-charts #25 `c186150`: 5 files, **findings: 0**, success ([run 46852058290](https://github.com/nikola031ue/helm-charts-spec/actions/runs/46852058290/job/143359014995))
    - kube-state #36 `535dc17`: 3 files, **findings: 0**, success ([run 46851875168](https://github.com/nikola031ue/kube-state-spec/actions/runs/46851875168/job/143358373246))
    - shop #15 `bf12a54`: 2 files, **findings: 0**, success ([run 46851897137](https://github.com/nikola031ue/shop-spec/actions/runs/46851897137/job/143358451500))
    - shophub #21 `25ca5d9`: 2 files, **findings: 0**, success ([run 46851906619](https://github.com/nikola031ue/shophub-spec/actions/runs/46851906619/job/143358484033))
    - shop-operator #18 `b86372d`: 2 files, **findings: 0**, success ([run 46851922038](https://github.com/nikola031ue/shop-operator-spec/actions/runs/46851922038/job/143358540645))
- [x] T017 [US3] After the maintainer's OK on S0:
  - Add `workflows / check` as a required context in all five repositories (approval each).
  - Add `retention (loki)`, `retention (prometheus)` and `retention (tempo)` in kube-state (approval).
  - **`workflows / check` done** (maintainer's conditional pre-approval, condition met): added in helm-charts, kube-state, shop, shophub and
    shop-operator, each read back. The three `retention` contexts were not part of that approval and are not added yet.
  - **`retention` done** (maintainer's approval): confirmed first on GitHub that `validate.yaml` has no `paths:`, `paths-ignore:` or
    `branches-ignore:` (on `main` and on `007-ci`) and that the job has no `if:`, so it runs on every PR. `retention (loki)`,
    `retention (prometheus)` and `retention (tempo)` were added to kube-state's required checks and read back (14 contexts).
- [x] T018 [US3] Land the 007 PRs of kube-state, shop, shophub and shop-operator (approval each). Their `dependabot.yml` files land after
  `v1.0.1` exists, as S7 needs.
  - **Freeze check before kube-state #36**: it changes only `.github/` and the README. The cluster has no Flux or Argo CRDs and no
    CronJobs; all jobs run on GitHub's runners without secrets; no self-hosted runner is registered; no scheduled task on the PC runs
    bring-up, helm or kubectl. CI runs `bring-up.sh` only against stubs or kind.
  - **Done (maintainer's approval, each only on green)**: every PR was `CLEAN` on its checked head with every check green. Each was
    merged, read back (commit title = PR title), and main's CI was green before the next:
    - kube-state #36 → `626be8f`
    - shop #15 → `19feacf`
    - shophub #21 → `9cab7e0`
    - shop-operator #18 → `dabb52d`
    The cluster was not touched.
- [x] T019 [US3] Run quickstart S3 on a throwaway PR in helm-charts.
  - It adds `.github/workflows/throwaway-s3.yaml`, valid for actionlint, as in quickstart S3: `on: workflow_dispatch` (it never runs),
    one job with `runs-on: self-hosted`, `uses: actions/checkout@v4` and `secrets.MADE_UP`.
  - Expected: `workflows / check` red with **exactly 3 findings**, one per rule, and none from actionlint.
  - **Done**: helm-charts #28 (head `b65bfa5`). `workflows / check` (`v1.0.1`) and `workflows-local / check` each gave exactly 3:
    `runs-on … self-hosted` (line 6), `actions/checkout@v4` (line 8), `secrets.MADE_UP` (line 9). Merge state `BLOCKED`. Closed
    unmerged; branch deleted on GitHub and locally, read back.
  - Close the PR and delete the branch.

**Checkpoint**: US3 proven (SC-003, SC-004).

---

## Phase 6: Polish and close

- [x] T020 Land helm-charts PR C: `helm-charts/.github/dependabot.yml` (research R6), after `v1.0.1`, with the same
  `commit-message: prefix: ci, include: scope` as the other four. Merge (approval).
  - **Done**: helm-charts #26 (with the cooldown exclusion) merged as `5095886`, main's CI green.
- [x] T021 Quickstart S7: in each of the five repositories, the bot opens a `ci(deps): ...` PR moving both shared workflows from `v1.0.0`'s
  commit to `v1.0.1`'s, and every required check passes on it. Merge each (approval). If a repository gets none, report it and stop. The pin is
  never moved by hand.
  - **A bot PR counts as a success only if `title / check` is green on it** (maintainer).
  - Checked on 2026-12-02 on GitHub: kube-state (on `main`), shop, shophub and shop-operator (on `007-ci`) all have
    `commit-message: prefix: ci, include: scope`, so titles start with `ci(deps):`. Locally the title rule passes
    `ci(deps): bump …` and `ci(deps): Bump …`, and fails the same title without the prefix (`Bump the actions group …`).
    helm-charts' file comes with PR C (T020).
  - **First result (2026-12-02): S7 not met yet.** Each `dependabot.yml` started an update run as it landed, and each repository got one
    bot PR: kube-state #37, shop #18, shophub #23, shop-operator #20, titled `ci(deps): Bump the actions group with N updates`. All
    checks are green, `title / check` included.
    - They move only third-party actions, several across a major version: checkout v4.4.0/v6.0.2 → v7.0.1, kind-action → v1.15.2,
      docker actions → v7/v4, setup-go → v7.1.0. **None moves the shared workflows' pin.**
    - Cause, from the bot's own log (kube-state run 46857902278): "Available release version/ref is 1.0.1 … Days since release: 0
      (cooldown days 3) … All versions are in cooldown period, returning current version 1.0.0". The bot reads the version from the tag,
      but a 3-day cooldown holds back versions younger than 3 days; `v1.0.1` was tagged at 09:46 UTC. No bot PR is merged; the next
      step is the maintainer's decision.
  - **Maintainer's decision (option 1)**: every `dependabot.yml` gets `cooldown: default-days: 3, exclude: ["nikola031ue/helm-charts-spec/*"]`,
    so third-party actions keep 3 days and the shared workflows have none. One PR each, merged on green: kube-state #38, shop #19,
    shophub #24, shop-operator #21. The same lines are in helm-charts PR C (#26; its merge needs approval).
    - Then the bot refreshes its four PRs. If each now moves `v1.0.0` → `v1.0.1` with every check green, they are merged one at a time
      (approved). If the bot doesn't include the pin, stop and show its log.
  - **Done, 5 of 5**: the cooldown PRs kube-state #38, shop #19, shophub #24 and shop-operator #21 were merged on green.
    - kube-state #38's `e2e` failed once (plan.md F-2), passed on its one approved re-run, and passed again after a branch update.
    - The bot then moved `v1.0.0` → `v1.0.1`, with every check green including `title / check`:
      - shop #20 → `4fc39c8`, shophub #25 → `212d602`, shop-operator #22 → `62d2382` and kube-state #39 → `d265b73`, each
        merged by Claude and read back (2 workflow files on `main` pin `v1.0.1`), main's CI green;
      - helm-charts #27 → `d63e30d`, merged by the maintainer by hand (plan.md F-1), main's CI green.
    - Earlier bot PRs without the pin: kube-state #37 and shop-operator #20, merged by the maintainer by hand. shop #18 and
      shophub #23 were closed by the bot when it replaced them.
- [x] T022 Run quickstart S4 (settings, contexts, pins and time limits read back from all five; the same shared commit everywhere;
  `workflows / check` green on `main`) and S5 (median of the last 5 successful PR runs per repository against research R9, at most 5 minutes
  more). Set `image`'s final time limit from its runs (research R7) if it differs from 15.
  - **Done**: final read-back **PASS** in 5 of 5: squash `PR_TITLE`, contexts as the contract, strict/linear/admins/0 approvals, every
    `uses` pinned, every step job with a limit, `workflows / check` green on `main`, one shared commit everywhere (`f16186e`, `v1.0.1`).
    - PR wait (median of the last 5 successful PR runs): helm-charts 2.6, kube-state 12.3, shop 1.8, shophub 2.0, shop-operator 4.2 min,
      at most +1.8 against research R9.
    - `image` limit 15 → 10 min (medians 49 s, 48 s, 133 s): shop #21, shophub #26 and shop-operator #23 (the last merged by the
      maintainer, F-1), main's CI green in each.
- [x] T024 006 track (**closed without the final check**, maintainer's decision): at start + 24 h (2026-12-03T08:37:56Z, before Prometheus drops the window's first block), run
  `bash -euo pipefail C:/Git/shophub-workspace/t030-window/window/final-window.sh`. The maintainer can run it too; it is scheduled in this
  session for 2026-12-03 09:41 local.
  - It runs 006's `win2.py check` report and then `final.py`'s verdict, and writes `window-final.txt` with both exit codes. Exit 0 =
    VALID, 1 = INVALID, 2 = could not check.
  - **Any restart, OOM kill or replaced pod in the window invalidates the run** (maintainer), as do any alert (firing or pending), any
    Discord message, monitoring above 2.5 GB, missing samples, or a changed Helm release.
  - Tested before use:
    - a dry run on the first 0.19 h: VALID;
    - a control over the R-3 test: INVALID (alerts, 4 messages, missing samples);
    - a control over 12-01 19:00 onward: INVALID (Tempo's restart and its OOM kill).
  - **Closed (maintainer, 2026-12-02)**: the window was stopped after 2.22 h to finish the project the same day, and the final check was
    not run.
    - Partial result, both exit codes 0: 0 alerts, 0 messages, max 1,274 MiB, 0 restarts, 0 OOM kills, 266 of 266 samples.
    - Recorded with the leftover account as an accepted known limitation in 006 plan.md (shophub-specs #10, `bfefc3e`).
    - Both shops were deleted through ShopHub and read back as gone. `C:\Git\shophub-workspace\t030-window\` was deleted
      afterwards. The freeze is lifted.
  - Write the result and the exit code into `specs/006-observability/plan.md` "Retrospective notes", as the verified replacement for the
    unverified window checks, through its own PR (merge approval).
  - Delete the 2 shops from T001 (approval).
- [x] T023 Quickstart S6, **only after T024's final check is VALID and after the bot PRs of T021 are merged** (maintainer), so the
  releases prove the release path with the new action versions. Each step after approval:
  - Tag `shop` `v0.5.1` on its `main`.
  - Bump `helm-charts/charts/shophub-discord/Chart.yaml` to `0.3.1` and merge it.
  - Check that both pull anonymously. kube-state is not changed.
  - **Done** (after the bot merges; the window was stopped, so the freeze no longer applied):
    - chart `shophub-discord` 0.3.1: helm-charts #29 → `4af0788`, `publish` pushed it, `verify-public` green, anonymous `helm show chart`
      OK;
    - image: tag `shop` `v0.5.1` on `fd39e3a` (read back), its run's `release` job green, anonymous manifest of `shop:0.5.1` HTTP 200.
    - kube-state not changed; nothing deployed.
- [x] T025 Self-review of all 007 PRs, recorded in `specs/007-ci/plan.md`.
  - Tick the tasks and add a "Validation" table (SC-001 to SC-008) to `specs/007-ci/spec.md`, then set its status to Implemented.
  - Open `007-ci` → `main` in shophub-specs, merge (approval), and tag `spec-007-done` on the merge commit (approval).

---

## Dependencies and execution order

- **T001 → T024**: the 006 track runs alongside everything. Neither task blocks 007, and 007 never touches the cluster.
- **Phase 2 (T002 to T005)** blocks US2 and US3 (the callers need `v1.0.0`). US1 (T006 to T009) needs only Phase 1 and can start at once.
- **US2**: T010 → T011 → T012. T012 needs each repository's squash setting from T011.
- **US3**: T013, T014 and T015 run in parallel, then T016 (stop for the maintainer) → T017 → T018. T019 can run any time after T005.
- **T015 before T018 and T020**: `v1.0.1` must exist before any `dependabot.yml` lands (research R6).
- **Polish**: T020 → T021. T022 needs T018 and T021. **T023 needs T024's VALID result** (freeze until 2026-12-03 08:38 UTC), plus T018
  and T020. T025 is last.

## Parallel opportunities

- T002 and T003, two files in helm-charts.
- T006, T007 and T008, three repositories.
- T010, which covers 4 repositories with one file each.
- T013, T014 and T015 (kube-state, the three application repositories, helm-charts).

## Implementation strategy

1. **MVP = US1** (T006 to T009): the one gap that can stop a release after a merge. It needs no shared workflow and can run before Phase 2.
2. Then Phase 2 and US2: Conventional Commits are enforced everywhere.
3. Then US3, with the S0 stop, then the bot (S7), the measurements, the release proofs and the close.

25 tasks: 2 for the 006 track (T001, T024) and 23 for 007.
