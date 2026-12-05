# Conventional Workflows

Conventional Workflows is a naming standard for GitHub Actions workflow files and status checks. Version 1 defines a closed vocabulary, a workflow catalog, and one required check per repository, so branch protection stays stable when the CI layout changes.

GitHub has no official naming standard for workflows or checks. This document defines one. It borrows the shape of Conventional Commits and Conventional Branches.

Agent skill: [SKILL.md](SKILL.md).

## Why this exists

A required status check is a contract between the ruleset and continuous integration (CI). Names such as `test`, `fast`, or `Typecheck, test and build` change when a job is renamed or split, and then merges block. A fixed gate name removes that coupling.

Version 1 answers three questions:

1. What may a workflow be called?
2. What does each verb mean?
3. Which workflows does a repository need?

## Identifier

A workflow has a file id and a check id. The file id names the workflow file. The check id names the job, and GitHub reports it as the status check context.

```text
workflow-id = <category> [ "-" <component> ] "-" <action>
check-id    = <category> [ "/" <component> ] "/" <action>
```

- File: `.github/workflows/<workflow-id>.yml`
- Job `name`: `<check-id>`
- Lowercase letters, kebab-case segments
- Exactly one optional component
- A gate uses the category alone as its check id: `ci` or `ci/web`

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

One workflow names one primary effect. If it publishes and then deploys, split it.

## Standard catalog

Version 1 allows only these ids. Adding an id is a spec change.

| Id | Check | Trigger | Required | When |
|---|---|---|---|---|
| `ci.yml` | `ci` | pull request, main | yes | every repo |
| `ci-lint.yml` | `ci/lint` | pull request, main | no | the repo has format or static checks |
| `ci-verify.yml` | `ci/verify` | pull request, main | no | the repo has types, schemas, lockfiles, or generated files |
| `ci-test.yml` | `ci/test` | pull request, main | no | the repo has tests |
| `ci-build.yml` | `ci/build` | pull request, main | no | the repo produces an artifact |
| `security-scan.yml` | `security/scan` | pull request, weekly | no | the repo has dependencies, containers, or secrets |
| `deps-sync.yml` | `deps/sync` | weekly | no | the repo uses update automation |
| `release-publish.yml` | `release/publish` | tag `v*` | no | the repo is a library or app |
| `docs-deploy.yml` | `docs/deploy` | main | no | the repo has a Pages site |
| `ops-drift-check.yml` | `ops/drift-check` | weekly | no | the repo manages infrastructure or external config |
| `ops-sync.yml` | `ops/sync` | schedule, dispatch | no | the repo inventory syncs with GitHub |
| `ops-verify.yml` | `ops/verify` | pull request | no | the repo enforces policy, including this spec |

A repository needs the gate and only the leaves that match its concerns:

| Archetype | Workflows |
|---|---|
| all | `ci.yml` |
| library or app | `ci-test`, `ci-build`, `release-publish` in addition to the gate |
| site | `ci-build`, `docs-deploy` in addition to the gate |
| config or infra | `ops-verify`, `ops-drift-check` in addition to the gate |
| profile or docs | `ci.yml` only |

## Gates

Only gates count as required checks. Never require a leaf.

- Always require `ci`.
- You may require `ci/<component>` per component in a monorepo.
- Run the required gate on every pull request. Do not use `paths`, `paths-ignore`, or any filter that can skip the workflow. GitHub leaves a skipped required check pending and blocks the merge.
- Use `if: always()` in the gate, depend on the leaves, fail on `failure` or `cancelled`, and treat `skipped` as pass.
- Never rename a gate. Rename leaves at any time.
- Keep matrix jobs as leaves. Do not add a matrix to a gate.

```yaml
jobs:
  web-test:
    name: ci/web/test
  api-test:
    name: ci/api/test

  ci:
    name: ci
    needs: [web-test, api-test]
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Check results
        if: contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
        run: exit 1
```

## Examples

| Repo | File | Check | Required |
|---|---|---|---|
| single | `ci-lint.yml` | `ci/lint` | no |
| single | `ci.yml` | `ci` | yes |
| single | `release-publish.yml` | `release/publish` | no |
| monorepo | `ci-web-test.yml` | `ci/web/test` | no |
| monorepo | `ci-web.yml` | `ci/web` | optional |
| monorepo | `ci.yml` | `ci` | yes |

The workflow `name` field is display only, for example `name: "CI: web test"`. Never use it as a required context.

## Versioning

Version 1 is this document. A breaking change, such as a new category, a renamed action, or a different gate grammar, produces a new version. Additive clarifications stay in version 1.

## License

Licensed under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/).
