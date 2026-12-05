# Conventional Workflows

Conventional Workflows is a naming standard for GitHub Actions workflow files and status checks. Version 2 defines a closed vocabulary, a workflow catalog, one CI workflow, and one required check per repository, so branch protection stays stable when the CI layout changes.

GitHub has no official naming standard for workflows or checks. This document defines one. It borrows the shape of Conventional Commits and Conventional Branches.

Agent skill: [SKILL.md](SKILL.md).

## Why this exists

A required status check is a contract between the ruleset and continuous integration (CI). Names such as `test`, `fast`, or `Typecheck, test and build` change when a job is renamed or split, and then merges block. A fixed gate name removes that coupling.

A job can only wait for jobs in its own workflow file. Splitting CI checks across files therefore breaks a single gate: the gate cannot see the other files and passes while they fail. Version 2 keeps every check that gates a merge in one `ci.yml`, with one summary job that waits for the rest.

Version 2 answers three questions:

1. What may a workflow be called?
2. What does each verb mean?
3. Which workflows does a repository need?

## Identifier

A workflow has a file id and a check id. The file id names the workflow file. The check id names the job, and GitHub reports it as the status check context.

```text
file-id  = "ci" | <category> [ "-" <component> ] "-" <action>
check-id = <category> [ "/" <component> ] "/" <action>
```

- CI: `.github/workflows/ci.yml`
- Other workflows: `.github/workflows/<file-id>.yml`
- Job `name`: `<check-id>`
- Lowercase letters, kebab-case segments
- Exactly one optional component
- The required gate uses the category alone: `ci`. A component summary uses `ci/<component>` and is never required.

Every check that gates a pull request is a job in `ci.yml`. The file is the one exception to the one-effect rule, because the gate must share its file to depend on its jobs.

The component is optional and mirrors a top-level path in a monorepo, such as `web`, `api`, or `infra`. Omit it for repo-wide workflows.

## Categories

The category states what the workflow protects or ships.

| Category | Scope |
|---|---|
| `ci` | correctness of a change |
| `release` | version, tag, publish |
| `docs` | documentation and Pages |
| `ops` | scheduled or manual maintenance |
| `security` | scanning and policy |
| `deps` | dependency updates |

## Actions

The action states the single effect of the workflow. The verbs are not synonyms.

| Action | Question | Does | Does not |
|---|---|---|---|
| `lint` | Is the source styled and hygienic? | format checks, linters, shellcheck, actionlint | typecheck, build, run the product |
| `verify` | Is the repo internally consistent? | typecheck, schema validation, lockfile and generated-file checks | run product behaviour, emit an artifact |
| `test` | Does the product behave correctly? | unit, integration, end-to-end tests | publish or deploy |
| `build` | Can the artifact be produced? | compile, bundle, package | publish or deploy the artifact |
| `scan` | Are there security or policy findings? | dependency, secret, container and code scans | assert functional correctness |
| `publish` | Is the artifact available to consumers? | push to a registry, package index or release | run it in an environment |
| `deploy` | Is it running in an environment? | release to Pages, a server or a cluster | create a new version |
| `sync` | Does external state match the repo? | write labels, mirrors, generated files, config | publish a versioned artifact, change a runtime |
| `drift-check` | How does external state differ? | read and report | write or repair |

Boundaries between the verbs:

- `lint` vs `verify`: style and source hygiene vs internal consistency.
- `verify` vs `test`: `verify` never runs product behaviour; `test` does.
- `verify` vs `scan`: `verify` asserts an invariant; `scan` reports risk and fails on a threshold.
- `build` vs `test`: `build` produces an artifact; `test` produces a verdict. A test may build as a side effect.
- `publish` vs `deploy`: a registry where consumers fetch vs an environment where users interact.
- `sync` vs `drift-check`: write vs read.
- `sync` vs `publish`: mutable external state vs immutable versioned artifact.
- `deploy` vs `sync`: runtime vs configuration or metadata.

A non-CI workflow names one primary effect. If it publishes and then deploys, split it. `ci.yml` is the exception: it holds every check that gates a pull request and ends in the gate.

## Standard catalog

Version 2 allows only these ids. Adding an id is a spec change.

| Id | Check | Trigger | Required | When |
|---|---|---|---|---|
| `ci.yml` | `ci` | pull request, main | yes | every repo |
| `ci.yml` job | `ci/lint` | same run | no | the repo has format or static checks |
| `ci.yml` job | `ci/verify` | same run | no | the repo has types, schemas, lockfiles, or generated files |
| `ci.yml` job | `ci/test` | same run | no | the repo has tests |
| `ci.yml` job | `ci/build` | same run | no | the repo produces an artifact |
| `security-scan.yml` | `security/scan` | pull request, weekly | no | the repo has dependencies, containers, or secrets |
| `deps-sync.yml` | `deps/sync` | weekly | no | the repo uses update automation |
| `release-publish.yml` | `release/publish` | tag `v*` | no | the repo is a library or app |
| `docs-deploy.yml` | `docs/deploy` | main | no | the repo has a Pages site |
| `ops-drift-check.yml` | `ops/drift-check` | weekly | no | the repo manages infrastructure or external config |
| `ops-sync.yml` | `ops/sync` | schedule, dispatch | no | the repo inventory syncs with GitHub |
| `ops-verify.yml` | `ops/verify` | pull request | no | the repo enforces policy, including this spec |

A repository needs `ci.yml` and only the CI jobs and extra workflows that match its concerns:

| Archetype | Workflows |
|---|---|
| all | `ci.yml` |
| library or app | `ci.yml` with `ci/test` and `ci/build`, plus `release-publish` |
| site | `ci.yml` with `ci/build`, plus `docs-deploy` |
| config or infra | `ci.yml` with `ci/verify`, plus `ops-drift-check` and `ops-verify` when they apply |
| profile or docs | `ci.yml` only |

Only `ci.yml` gates a merge. The other workflows trigger on tags, schedules, or `main`, or report without gating.

## Gates

Only gates count as required checks. Never require a CI job (`ci/lint`, `ci/test`, …) or any other leaf.

- Always require `ci`.
- Run `ci.yml` on every pull request. Do not use `paths`, `paths-ignore`, or any filter that can skip the workflow. GitHub leaves a skipped required check pending and blocks the merge.
- Do not require a component summary (`ci/web`); `ci` already waits for it.
- Put every check that must gate a pull request as a job in `ci.yml`.
- Use `if: always()` in the gate, depend on the jobs, fail on `failure` or `cancelled`, and treat `skipped` as pass.
- Never rename a gate. Rename CI jobs and other workflows at any time.
- Keep matrix jobs as leaves. Do not add a matrix to a gate.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint:
    name: ci/lint
  test:
    name: ci/test
  ci:
    name: ci
    needs: [lint, test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Check results
        if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

## Monorepos

A component keeps its own jobs because its checks differ: `ci/web/test` runs the frontend suite, `ci/api/test` the backend suite. Group each component's jobs in a component summary, then let `ci` wait for the component summaries.

```yaml
jobs:
  web-lint:
    name: ci/web/lint
  web-test:
    name: ci/web/test
  web:
    name: ci/web
    needs: [web-lint, web-test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Check results
        if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
  api-test:
    name: ci/api/test
  api:
    name: ci/api
    needs: [api-test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Check results
        if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
  ci:
    name: ci
    needs: [web, api]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Check results
        if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

Require `ci`. A component summary is a job, not a second required check: `ci` already fails when `ci/web` or `ci/api` fails, so a component summary is never required.

Skip untouched components with a job-level `if` and a change-detection job. A skipped component summary reports `skipped`, which the parent gate treats as pass.

Keep matrix jobs inside the component and out of the summaries.

## Examples

| Repo | File | Job `name` | Required |
|---|---|---|---|
| single | `ci.yml` | `ci/lint` | no |
| single | `ci.yml` | `ci/test` | no |
| single | `ci.yml` | `ci` | yes |
| single | `release-publish.yml` | `release/publish` | no |
| monorepo | `ci.yml` | `ci/web/test` | no |
| monorepo | `ci.yml` | `ci/web` | no |
| monorepo | `ci.yml` | `ci` | yes |

The workflow `name` field is display only, for example `name: "CI: verify"`. Never use it as a required context.

## Versioning

Version 2 replaces the separate `ci-lint.yml`, `ci-verify.yml`, `ci-test.yml`, and `ci-build.yml` files from version 1 with jobs inside `ci.yml`, and makes `ci` the only required check. Splitting CI across files cannot satisfy a gate, because `needs` does not cross workflows.

A further breaking change, such as a new category, a renamed action, or a different gate grammar, produces a new version. Additive clarifications stay in version 2.

## License

Licensed under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/).
