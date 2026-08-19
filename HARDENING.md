<!-- markdownlint-disable -->

# Hardening Report: hashicorp--setup-copywrite/v1.1.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **hashicorp--setup-copywrite/v1.1.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): A `${{ env.PRODUCT_VERSION }}` expression is directly interpolated inside a `run:` shell command string. The offending line is: `run: "copywrite --version | grep --silent 'copywrite version ${{ env.PRODUCT_VERSION }}'"`. Any `${{ ... }}` expression inside a `run:` block is a script-injection risk because YAML template substitution occurs before the shell ever sees the value, allowing an attacker who can influence the `env` context to inject arbitrary shell commands.

Locations:

- `.github/workflows/action-self-test.yml:30`

### missing-permissions (severity: medium)

The workflow file has no top-level `permissions:` key and no job-level `permissions:` key on any of its jobs. Without explicit permissions, the GITHUB_TOKEN is granted default (potentially broad) permissions. A minimal permissions block (e.g. `permissions: contents: read`) should be added.

Locations:

- `.github/workflows/action-self-test.yml:1`
- `.github/workflows/action-unit-test.yml:1`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, missing-permissions

**Notes:**

1. Fixed script-injection in .github/workflows/action-self-test.yml line 30: moved `${{ env.PRODUCT_VERSION }}` out of the `run:` shell string into the step's `env:` block as `EXPECTED_VERSION`, then referenced it as `$EXPECTED_VERSION` in the shell command. 2. Added `permissions: contents: read` top-level block to both .github/workflows/action-self-test.yml and .github/workflows/action-unit-test.yml to satisfy the missing-permissions requirement.

