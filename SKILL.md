---
name: conventional-workflows
description: Names GitHub Actions workflow files and status checks with Conventional Workflows v1. Use when creating or renaming workflows, naming jobs, choosing required checks, or reviewing CI naming in a repo.
---

# Conventional Workflows

Name workflow files as `<category>[-<component>]-<action>.yml` and jobs as `<category>[/<component>]/<action>`. The full spec is [README.md](README.md).

## Quick start

Single repo:

| File | Job `name` | Required |
|---|---|---|
| `ci-lint.yml` | `ci/lint` | no |
| `ci.yml` | `ci` | yes |

Monorepo:

| File | Job `name` | Required |
|---|---|---|
| `ci-web-test.yml` | `ci/web/test` | no |
| `ci-web.yml` | `ci/web` | optional |
| `ci.yml` | `ci` | yes |

## Workflows

### Name a workflow

1. Pick one category: `ci`, `release`, `docs`, `ops`, `security`, or `deps`.
2. Pick one action: `lint`, `verify`, `test`, `build`, `scan`, `publish`, `deploy`, `sync`, or `drift-check`.
3. Add a component only in a monorepo, matching a top-level path.
4. Set the job `name` to the check id. Set the workflow `name` for display only.
5. Quote the workflow `name` if it contains a colon.

### Add a required check

- Require only the gate: `ci` or `ci/<component>`. Never require a leaf.
- Run the gate on every pull request. Do not use `paths` or `paths-ignore`; a skipped required check stays pending.
- Use `if: always()`, depend on the leaves, fail on `failure` or `cancelled`, treat `skipped` as pass.
- Keep matrix jobs as leaves. Never add a matrix to a gate.

```yaml
jobs:
  web-test:
    name: ci/web/test
  ci:
    name: ci
    needs: [web-test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

### Review existing workflows

- File id matches `<category>[-<component>]-<action>.yml`.
- Job `name` matches the check id.
- The workflow has one primary effect.
- Only gates are required in branch protection.
- `ci` exists and runs on every pull request.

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

Every repo needs `ci.yml`. Add leaves only for concerns that exist: `ci-lint`, `ci-verify`, `ci-test`, `ci-build`. Conditional: `security-scan`, `release-publish`, `docs-deploy`, `ops-drift-check`, `ops-verify`, `ops-sync`.

Full definitions and archetype baselines: [README.md](README.md).
