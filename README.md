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

This repo is a reusable workflow. Call it from a workflow in the consuming repository with `jobs.<job_id>.uses`.

Minimum caller shape:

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
```

## Token requirements

- `dependency_check_token` is optional.
- If the token is missing, the workflow warns and exits successfully without checking dependency PR merge state.
- If you want to check PRs in another private repository, provide `dependency_check_token` with read access to that repository.
- For same-repository checks only, the workflow can usually run without a custom token.

Example with a token:

```yaml
jobs:
  dependency-gate:
    uses: your-org/dependency-gate/.github/workflows/dependency-gate.yml@v1
    with:
      pr_body: ${{ github.event.pull_request.body }}
      repo_owner: ${{ github.repository_owner }}
      repo_name: ${{ github.event.repository.name }}
    secrets:
      dependency_check_token: ${{ secrets.DEPENDENCY_CHECK_TOKEN }}
```

Example without a token:

```yaml
jobs:
  dependency-gate:
    uses: your-org/dependency-gate/.github/workflows/dependency-gate.yml@v1
    with:
      pr_body: ${{ github.event.pull_request.body }}
      repo_owner: ${{ github.repository_owner }}
      repo_name: ${{ github.event.repository.name }}
```

## Reference

- Reusable workflow syntax: `your-org/dependency-gate/.github/workflows/dependency-gate.yml@v1`
- Required inputs: `pr_body`, `repo_owner`, `repo_name`
- Optional secret: `dependency_check_token`

## Release strategy

Pin callers to a tag like `@v1` or a commit SHA for stability.
