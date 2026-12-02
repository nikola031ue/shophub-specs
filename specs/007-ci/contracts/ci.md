# Contract: CI of the five repositories (FR-013)

The source of truth for jobs, triggers, time limits and required checks. Each repository's README section on CI matches it. Values in
*italics* are new in spec 007.

## Common to all five

| Item | Value |
|---|---|
| Runners | GitHub-hosted `ubuntu-*` only |
| Secrets | `GITHUB_TOKEN` only; packages written only by publishing jobs |
| Default permissions | none (`{}`) or `contents: read` at workflow level |
| Actions | pinned to a full commit with a `# vX.Y.Z` comment; local `./` actions exempt |
| *Title check* | `.github/workflows/pr-title.yaml` → job `title` calls `nikola031ue/helm-charts-spec/.github/workflows/reusable-pr-title.yaml@<commit>`; context **`title / check`**; PR events `opened, edited, synchronize, reopened`; limit 5 min |
| *Workflow check* | job `workflows` in the main workflow calls `.../reusable-workflow-check.yaml@<commit>`; context **`workflows / check`**; every PR; limit 10 min |
| Time limits | every job that runs steps; a job that calls a reusable workflow can't set one, so the called job's own limit applies |
| *Shared commit* | the same `<commit>` in all five repositories |
| *Squash title* | `PR_TITLE` (message `COMMIT_MESSAGES`); merges never set their own title |
| *Updates* | `.github/dependabot.yml`: `github-actions`, monthly, one group, prefix `ci` with scope, cooldown 3 days except `nikola031ue/helm-charts-spec/*`; it also moves the shared workflows' pin |
| *Shared versions* | SemVer tags `vX.Y.Z` in helm-charts-spec, each approved; callers pin the tag's commit with a `# vX.Y.Z` comment |
| Protection (unchanged) | required checks strict, linear history, administrators included, 0 approvals (D-1), squash only, branches deleted after merge |

## Title rule

Passes if the PR title matches either of these:

- `^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\([[:lower:][:digit:]._/-]+\))?!?: [^[:space:]]`
- `^Revert ".+"$`

Only the PR title is checked.

## Workflow rules

Each of these fails the check, with `file:line`:

- invalid workflow syntax or expressions (actionlint 1.7.12, without shellcheck and pyflakes);
- `runs-on` other than `ubuntu-*`;
- `secrets.<name>` other than `GITHUB_TOKEN`, or `secrets: inherit`;
- a `uses:` that isn't `./…`, `docker://…@sha256:…` or `…@<40 hex characters>`.

## Per repository

| Repository | Workflow | Job (trigger) | Limit, minutes | Required |
|---|---|---|---|---|
| shop, shophub | `ci.yaml` | `lint` (PR, main) | *10* | yes |
| | | `test` (PR, main) | *10* | yes |
| | | *`image` (PR)* | *10* (medians 49 s, 48 s) | *yes* |
| | | `release` (tag `vX.Y.Z` on `main`) | *15* | – |
| shop-operator | `ci.yaml` | `lint`, `test`, *`image`*, `release` as above | *10, 10, 10, 15* | `lint`, `test`, *`image`* |
| helm-charts | `charts.yaml` | `layout`, `lint`, `template`, `version`, `install` (PR; `version` and `install` PR only) | *10 each* | yes |
| | | `rbac-drift` (PR, main) | *10* | *yes* |
| | | `publish` (main), `verify-public` (after `publish`) | *15*, *10* | – |
| kube-state | `validate.yaml` | `layout`, `schema`, `pairing`, `memory`, `secrets-scan`, `charts-exist`, `render`, `unit` (PR, main) | *10 each* | yes |
| | | `retention (loki)`, `retention (prometheus)`, `retention (tempo)` (PR, main) | *20* | *yes* |
| | | `e2e` (PR, main) | *25* | yes |

All five also run *`workflows / check`* and *`title / check`*, both required.

## Releases (unchanged)

- **Images**: tag `vX.Y.Z` on a commit of `main`. Lint and test run first. An existing version is refused. Image
  `ghcr.io/nikola031ue/<app>:X.Y.Z`.
- **Charts**: on a merge to `main`, versions not yet published are pushed to `oci://ghcr.io/nikola031ue/charts`, never overwritten, then
  pulled anonymously.
