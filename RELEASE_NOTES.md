# Release Notes

## 1.0.0

Initial release of the reusable dependency-gate workflow.

### Features

- Supports PR dependency markers in four forms:
  - `Depends on #123`
  - `Depends on repo#123`
  - `Depends on owner/repo#123`
  - `Depends on https://github.com/owner/repo/pull/123`
- Treats missing dependency references as warnings, not failures.
- Treats a missing dependency-check token as a warning, not a failure.
- Supports cross-repository dependency checks when a token with sufficient access is provided.

### Notes

- Callers should pin this workflow to a stable tag such as `@v1` or to a commit SHA.
- For private cross-repository checks, supply `DEPENDENCY_CHECK_TOKEN` as a repository secret.
