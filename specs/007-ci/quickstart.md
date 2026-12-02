# Quickstart: validating CI (spec 007)

Everything runs on GitHub. No bring-up, no `kubectl`, and memory gates don't apply (SC-008). Throwaway PRs are closed unmerged and their
branches deleted, by their exact names.

Prerequisites: `gh` signed in as the maintainer. Phases 1 to 3 of the plan are merged, and each required context has been added after approval.

## S0 The workflow check finds nothing in the existing workflows (before it becomes required anywhere)

Each repository's 007 PR (helm-charts PR B, kube-state, shop, shophub, shop-operator) runs `workflows / check` over all of its branch's
workflows. Collect the five results: `findings: 0`, conclusion `success`, and the run link.

Pass: 0 findings in 5 of 5. Show them to the maintainer before asking to make the check required in any repository.

## S1 A broken image recipe blocks the PR (SC-001, US1)

In each of shop, shophub and shop-operator:

1. Branch `throwaway-007-image`. Break the image recipe with one invalid instruction in the `Dockerfile`, and open a PR titled
   `test: throwaway, broken image (do not merge)`.
2. Expected: `image` fails; `lint` and `test` pass. `gh pr view --json mergeStateStatus` reports `BLOCKED`. No package version is added on GHCR.
3. Close the PR and delete the branch.

Pass: 3 of 3 blocked.

## S2 A title that isn't conventional blocks the PR, and fixing it unblocks it (SC-002, US2)

In shop, on the S1 throwaway PR, before closing it:

1. Change its title to `update stuff`. Expected: `title / check` fails, prints the title, and the merge state is `BLOCKED`.
2. Change it back to `test: ...`. Expected: `title / check` runs again on the same commit and passes.

In the other four repositories: `title / check` is green on their own 007 PR, and their callers name the same commit (S4).

## S3 The workflow check catches forbidden workflows (SC-003, US3)

In helm-charts, on a throwaway PR, add the workflow file `.github/workflows/throwaway-s3.yaml`. It is triggered only by
`on: workflow_dispatch`, so it never runs and never waits for a runner. It has `permissions: {}` and one job with `runs-on: self-hosted`,
a step `uses: actions/checkout@v4`, and a step reading `secrets.MADE_UP`. The file is valid for actionlint and breaks only the 3 project
rules.

Expected: `workflows / check` fails with **exactly 3 findings**, one per rule, and actionlint reports nothing. This was checked locally
in T004: 3 findings, 0 from actionlint. Close the PR and delete the branch.

## S4 Settings and pins as recorded (SC-002, SC-003, SC-004)

Read-only, for each of the five repositories:

- `gh api repos/nikola031ue/<repo>` gives `squash_merge_commit_title` = `PR_TITLE`.
- `gh api repos/nikola031ue/<repo>/branches/main/protection` lists the contexts of [contracts/ci.md](../contracts/ci.md).
- In `.github/`, every `uses:` is local or pinned to a commit, every job has `timeout-minutes`, and the shared commit is the same in all five.
- `workflows / check` is green on `main` in all five.

## S5 The PR wait (SC-005)

Take the median duration of the last 5 successful PR runs per repository and compare it with the baseline in research R9. Pass: at most
5 more minutes in each.

## S7 The update bot moves the shared workflows' pin (FR-006, maintainer's addition)

Setup: all five callers pin `v1.0.0`; `v1.0.1` is tagged in helm-charts-spec (approval); then each repository's `dependabot.yml` lands
(research R6).

Expected: in each of the five, within an hour of its `dependabot.yml` landing, a bot PR titled `ci(deps): ...` moves both shared workflows
from `v1.0.0`'s commit to `v1.0.1`'s and updates the comment. `title / check` and all other required checks pass on it. Merge each after
approval.

Pass: 5 of 5. Otherwise, report which repositories got no PR and let the maintainer decide. Pins are not moved by hand.

## S6 Releases still work (SC-006, needs approval)

After approval: tag `shop` `v0.5.1` on its `main`, and merge `shophub-discord` `0.3.1` in helm-charts.

Expected: both runs are green; `docker manifest inspect ghcr.io/nikola031ue/shop:0.5.1` and
`helm show chart oci://ghcr.io/nikola031ue/charts/shophub-discord --version 0.3.1` both work without signing in. kube-state is not changed.
