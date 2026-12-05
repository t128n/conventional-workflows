---
name: conventional-workflows
description: Names GitHub Actions workflow files and status checks with Conventional Workflows v2. Use when creating or renaming workflows, naming jobs, choosing required checks, or reviewing CI naming in a repo.
---

# Conventional Workflows

Name workflow files as `ci.yml` or `<category>[-<component>]-<action>.yml`, and jobs as `<category>[/<component>]/<action>`. Every check that gates a pull request is a job in `ci.yml`. The full spec is [README.md](README.md).

## Quick start

Single repo:

| File | Job `name` | Required |
|---|---|---|
| `ci.yml` | `ci/lint` | no |
| `ci.yml` | `ci/test` | no |
| `ci.yml` | `ci` | yes |

Monorepo:

| File | Job `name` | Required |
|---|---|---|
| `ci.yml` | `ci/web/test` | no |
| `ci.yml` | `ci/web` | no |
| `ci.yml` | `ci` | yes |

## Workflows

### Name a workflow

1. Pick one category: `ci`, `release`, `docs`, `ops`, `security`, or `deps`.
2. Pick one action: `lint`, `verify`, `test`, `build`, `scan`, `publish`, `deploy`, `sync`, or `drift-check`.
3. Add a component only in a monorepo, matching a top-level path.
4. Set the job `name` to the check id. Set the workflow `name` for display only.
5. Quote the workflow `name` if it contains a colon.
6. Use `ci.yml` for every check that gates a pull request. Use one file per effect for everything else.

### Add a required check

- Require only the gate: `ci`. Never require a CI job or a component summary.
- Put the gate and its jobs in `ci.yml`; `needs` does not cross workflow files.
- Run the gate on every pull request. Do not use `paths` or `paths-ignore`; a skipped required check stays pending.
- Use `if: always()`, depend on the jobs, fail on `failure` or `cancelled`, treat `skipped` as pass.
- Keep matrix jobs as leaves. Never add a matrix to a gate.

```yaml
jobs:
  test:
    name: ci/test
  ci:
    name: ci
    needs: [test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

### Monorepo

Keep every component's checks in `ci.yml`, with its own jobs and a component summary:

```yaml
jobs:
  web-test:
    name: ci/web/test
  web:
    name: ci/web
    needs: [web-test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
  api-test:
    name: ci/api/test
  api:
    name: ci/api
    needs: [api-test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
  ci:
    name: ci
    needs: [web, api]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

Require only `ci`. A component summary is a job, not a second required check; `ci` already fails when a component fails. Skip untouched components with a job-level `if`; a skipped summary counts as pass.

### Review existing workflows

- `ci.yml` exists and runs on every pull request.
- Every pull-request check is a job in `ci.yml`.
- The gate is named `ci`, uses `if: always()`, needs the jobs, and fails on failure or cancelled.
- Only gates are required in branch protection.
- Every other file is `<category>[-<component>]-<action>.yml` with one primary effect.
- Job `name` matches the check id.

## Action meanings

| Action | One job only |
|---|---|
| `lint` | style and source hygiene |
| `verify` | types, schemas, lockfiles, generated files |
| `test` | product behaviour |
| `build` | produce an artifact |
| `scan` | security or policy findings |
| `publish` | artifact to a registry |
| `deploy` | artifact running in an environment |
| `sync` | write external state to match the repo |
| `drift-check` | read and report divergence |

Boundaries: `verify` never runs product behaviour; `test` does. `publish` puts an artifact in a registry; `deploy` runs it. `sync` writes; `drift-check` reads.

## Standard catalog

Every repo needs `ci.yml` with the `ci` gate. Add jobs only for concerns that exist: `ci/lint`, `ci/verify`, `ci/test`, `ci/build`. Conditional files: `security-scan`, `release-publish`, `docs-deploy`, `ops-drift-check`, `ops-verify`, `ops-sync`.

Full definitions and archetype baselines: [README.md](README.md).
