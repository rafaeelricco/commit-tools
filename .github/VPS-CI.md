# VPS CI setup

GitHub Actions routes Linux CI to the repository-scoped `r1cco-ci` label. The listener runs as `runner` inside the unprivileged `ci-commit-tools-isolated` guest on r1cco.com. Register it with custom labels only. The guest has a private filesystem, workspace, caches and network namespace.

The guest can use all four VPS CPUs and has a 4 GiB memory limit. A host-managed job hook serializes heavy jobs across repositories and requires 6 GiB of free disk before admitting work. Include the shared lock wait in job timeouts. Where a job uses Docker, its rootless daemon and child containers share the guest resource limits. Inspect and clean up containers through that private daemon.

Require workflow approval for external contributors and keep fork code off this runner. Comment-triggered workflows must validate the contributor and PR source before executing code.

## npm publishing

The isolated runner runs PR validation, the publish preview and the version check. A new version is published by a GitHub-hosted Linux runner using npm trusted publishing, GitHub OIDC and provenance. An already published version skips publication.

## Verification

Confirm the three PR jobs ran on `ci-commit-tools-isolated`. On main, inspect the version check and its decision in the publish workflow. Verify a new release in the npm registry when a version bump is intended.
