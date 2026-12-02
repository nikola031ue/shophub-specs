# Data model: CI (spec 007)

No application data. The "entities" are GitHub settings and workflow files. Their values are in [contracts/ci.md](contracts/ci.md).

| Entity | Where | Fields | Rules |
|---|---|---|---|
| **Required check** | branch protection of `main`, per repository | context name, strict | Every job that runs on a PR has one (FR-009). Changed only with approval (FR-014), after the job has reported once |
| **Squash setting** | repository settings | title `PR_TITLE`, message `COMMIT_MESSAGES` | Same in all five (FR-004a). Set before `title / check` becomes required |
| **Shared workflow** | helm-charts-spec `.github/workflows/reusable-*.yaml` | file, commit | Exactly one copy each (FR-004b). Called by all five at one commit; moved by a PR in each repository |
| **Caller** | each repository's workflow | job id (`title`, `workflows`), shared commit | The check's context is `<job id> / check` |
| **Pinned action** | every `uses:` | owner/repo, 40-character commit, version comment | FR-005. Proposals come monthly from the update bot (FR-006) |
| **Time limit** | every job | minutes | Rule in research R7 |

## States

- **Shared version**: A (bootstrap, local path in helm-charts only) → A merged and tagged `v1.0.0` → all five pinned to it → `v1.0.1`
  tagged → the update bot opens a bump PR in each of the five → each is merged after approval. A version never reaches all five at once.
- **New required context**: job added in a PR → it reports once → the maintainer approves → it is added to protection → the PR is merged.
  For `workflows / check` there is one more step before approval: 0 findings in all five repositories, shown to the maintainer.
