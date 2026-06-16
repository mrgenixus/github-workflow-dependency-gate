# dependency-gate

Reusable GitHub Actions workflow that checks PR body dependency declarations before allowing a pull request to proceed.

## Repository Files

- [License](./LICENSE)
- [Release notes](./RELEASE_NOTES.md)
- [Security policy](./SECURITY.md)
- [Contributing guide](./CONTRIBUTING.md)

## Supported formats

- `Depends on #123`
- `Depends on repo#123`
- `Depends on owner/repo#123`
- `Depends on https://github.com/owner/repo/pull/123`

Missing tokens or missing dependency references are treated as non-blocking warnings.

## How to use from another repository

Call the workflow from your repo:

```yaml
name: dependency-gate

on:
  pull_request:
    types: [opened, edited, reopened, synchronize]

jobs:
  dependency-gate:
    uses: your-org/dependency-gate/.github/workflows/dependency-gate.yml@v1
    with:
      pr_body: ${{ github.event.pull_request.body }}
      repo_owner: ${{ github.repository_owner }}
      repo_name: ${{ github.event.repository.name }}
    secrets:
      DEPENDENCY_CHECK_TOKEN: ${{ secrets.DEPENDENCY_CHECK_TOKEN }}
```

If you do not need cross-repo checks, you can omit `DEPENDENCY_CHECK_TOKEN` and the workflow will pass with a warning.

## Release strategy

Pin callers to a tag like `@v1` or a commit SHA for stability.
