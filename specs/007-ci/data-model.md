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

- **Shared commit**: A (bootstrap, local path in helm-charts only) → A merged → all five pinned to A's merge commit → a later version
  B arrives in each repository through its own PR, never all at once.
- **New required context**: job added in a PR → it reports once → the maintainer approves → it is added to protection → the PR is merged.
