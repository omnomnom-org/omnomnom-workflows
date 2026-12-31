# omnomnom-workflows

GitHub Actions workflows shared by the repositories of omnomnom-org. The repository is public because a public repository
can only call workflows that are in a public one.

| Workflow | What it does | For |
| --- | --- | --- |
| [`workflow-lint.yml`](#workflow-lint) | actionlint and zizmor on the repository's workflows | every repository |
| [`pr-checks.yml`](#pull-request-checks) | new dependencies with known vulnerabilities, committed secrets | every public repository |
| [`node-ci.yml`](#node-ci) | installs from the lockfile and runs npm scripts | dnd-app, dnd-db-rest, dnd-app-sim's Worker |
| [`gradle-ci.yml`](#gradle-ci) | runs Gradle tasks, and SonarQube on the same build | homelab-starter, dnd-app-sim |
| [`dependabot-auto-merge.yml`](#dependabot-auto-merge) | queues patch and minor updates for merging | repositories with required checks |

Deploys are not here: each project deploys differently, and a deploy's credentials stay with its own repository.
homelab-infra has its own workflows, because its jobs run on the lab's runners.

## Rules

- **Callers pin a full commit SHA**, never `@main`: a change here then reaches a repository only through a pull request there.
- **Every action is pinned to a full commit SHA.** The organization refuses anything else, in here too.
- **Jobs run on GitHub's runners.** Never let a caller choose the runner: a pull request from a fork can edit the caller.
- **No secrets and nothing about the homelab** in this repository. Callers pass the secrets a workflow needs, by name.
- **Secrets and variables keep the names the repositories already use** (below). Never invent a second name for one.
- **Share only what two repositories use.** `ci.yml` calls each workflow on the small projects in `test/`; extend it with any
  new input.

## Calling a workflow

A shared workflow can't take more permissions than its caller gives, so each calling job lists them. Its check is named after
both jobs, for example `build / Build and test`: update the ruleset's required checks when a repository switches.

| Secret | Workflow | Where it is set |
| --- | --- | --- |
| `SONAR_TOKEN` | `gradle-ci.yml`, with `sonar: true` | Actions secret |
| `DEPENDABOT_AUTOMERGE_TOKEN` | `dependabot-auto-merge.yml` | Dependabot secret |

No workflow here reads a variable, and `pr-checks.yml` needs no `GITLEAKS_LICENSE`: it runs the gitleaks program, not the action.

### Workflow lint

```yaml
jobs:
  lint:
    permissions:
      contents: read
    uses: omnomnom-org/omnomnom-workflows/.github/workflows/workflow-lint.yml@<full commit SHA>
```

### Pull request checks

Only for `pull_request`; skipped on any other event. A repository's own `.gitleaks.toml` applies.

The calling repository needs its dependency graph on (Settings, Advanced Security). Without it the dependency review fails with
"Forbidden".

```yaml
jobs:
  checks:
    permissions:
      contents: read
    uses: omnomnom-org/omnomnom-workflows/.github/workflows/pr-checks.yml@<full commit SHA>
    with:
      fail-on-severity: moderate # the default
```

### Node CI

```yaml
jobs:
  build:
    permissions:
      contents: read
    uses: omnomnom-org/omnomnom-workflows/.github/workflows/node-ci.yml@<full commit SHA>
    with:
      scripts: |
        format:check
        lint
        build
        test:ci
      coverage-path: coverage/my-app/lcov.info # optional: the artifact "coverage", on every run
      build-path: dist/my-app/browser # optional: the artifact "build", on the default branch only
```

Node's version comes from `.node-version`, another `node-version-file`, or `node-version`. When `package.json` names an npm
version in `packageManager`, that one is used. For a project in a subfolder, set `working-directory`.

### Gradle CI

```yaml
jobs:
  build:
    permissions:
      contents: read
    uses: omnomnom-org/omnomnom-workflows/.github/workflows/gradle-ci.yml@<full commit SHA>
    with:
      sonar: true # optional; a failed quality gate fails the job
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

It runs `build` on Java 21 unless `tasks` or `java-version` says otherwise, and takes the same `coverage-path`, `build-path` and
`working-directory` as Node CI. When the build fails, its test reports are the artifact `test-reports`.

When one run calls both, or one of them twice, give only one call a `coverage-path` and only one a `build-path`: the artifact
names are fixed, so a later job couldn't tell them apart.

### Dependabot auto-merge

`.github/workflows/dependabot-auto-merge.yml` queues patch and minor Dependabot updates for merging. GitHub merges them once
every required check has passed. Major updates wait for a person.

The calling repository needs:

1. **Settings, General, Allow auto-merge** on.
2. **At least one required check** on the base branch, in a ruleset. Without one the job fails and nothing merges.
3. Optional: the Dependabot secret `DEPENDABOT_AUTOMERGE_TOKEN` (Settings, Secrets and variables, **Dependabot**), a
   fine-grained token for that repository with Contents and Pull requests set to read and write. Without it the merge starts
   no workflows on `main`, so nothing is released or deployed until the next merge by a person.

```yaml
name: Dependabot auto-merge

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions: {}

jobs:
  auto-merge:
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    permissions:
      contents: write
      pull-requests: write
    uses: omnomnom-org/omnomnom-workflows/.github/workflows/dependabot-auto-merge.yml@<full commit SHA>
    secrets:
      DEPENDABOT_AUTOMERGE_TOKEN: ${{ secrets.DEPENDABOT_AUTOMERGE_TOKEN }}
```

The check shows up on the pull request as `auto-merge / Enable auto-merge`. Don't make it a required check: it is skipped on
every pull request that isn't Dependabot's.
