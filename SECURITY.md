# Security Policy

## Supported Versions

This repository uses a stable `v1` release line for workflow consumers.

## Reporting a Vulnerability

If you discover a security issue in this workflow or its release process, report it privately to the repository owner before disclosing it publicly.

Include:

- a short description of the issue
- the affected workflow usage pattern
- any proof of concept or reproduction steps
- whether the issue affects public or private repositories

Do not open a public issue for active security vulnerabilities.

## Security Expectations

- Prefer pinned tags or commit SHAs in consuming repositories.
- Treat PR body content as untrusted input.
- Use the minimum token permissions necessary for cross-repo checks.
- `DEPENDENCY_CHECK_TOKEN` is optional, but if provided it should have read access only to the repositories that need dependency inspection.
