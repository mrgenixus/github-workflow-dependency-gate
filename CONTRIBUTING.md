# Contributing

## Scope

This repository is intentionally small and focused on a single reusable GitHub Actions workflow.

## Local Workflow

1. Make your changes.
1. Verify the workflow YAML and README still read clearly.
1. Update release notes when behavior changes.
1. Commit with a concise message.

## Release Process

- Update `RELEASE_NOTES.md`.
- Create or refresh the `v1` tag for the current stable release line.
- Publish a GitHub release draft from the release notes.

## Guidelines

- Keep the workflow compatible with standard GitHub Actions usage.
- Avoid adding unnecessary runtime dependencies.
- Preserve the existing dependency reference formats unless you are explicitly extending them.
