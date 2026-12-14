# CI/CD Pipeline Standards

> Authoritative CI/CD pipeline standards for GitHub Actions deployments to self-hosted infrastructure. Covers all stack types: Next.js, .NET, Node.js monorepos, WordPress, and static sites.

## Purpose

Define consistent, fast, and reliable deployment pipelines across all projects. These standards are derived from production experience deploying to DigitalOcean and apply to any self-hosted target using rsync + systemd.

## Core Principles

1. **OneRunner** — Build and deploy in a single job. No artefact upload/download between jobs.
2. **Cache everything** — npm/pnpm/NuGet packages and framework build caches.
3. **Concurrency control** — Prevent overlapping deploys to the same app.
4. **Path-based triggers** — Only deploy when relevant files change.
5. **Manual trigger** — Every deploy workflow supports `workflow_dispatch`.
6. **Quality gates locally, not in CI** — Pre-push hooks handle lint, type-check, and test. CI only builds and deploys.
7. **SSH keepalive** — Prevent broken pipes during long operations.
8. **Stay inside the free Actions minutes.** Every private repo on the account shares one monthly allowance (3,000 minutes); a workflow spends from it only for a change that can alter what it builds or ships. See the next section.

## GitHub Actions Minutes Budget

Private repositories share the account's monthly allowance of GitHub Actions minutes (3,000 on the current plan). When it runs out, **every** workflow on the account stops: deploys, CI and scheduled checks, until the next month or a payment. November 2026 used it all by the 22nd: one monorepo's deploys redeployed every app on any lockfile change, and Electron CI ran on macOS.

### How minutes are counted

| Runner | Counts as | Use for |
|---|---|---|
| `ubuntu-latest` | 1 minute per minute | Everything that does not need another OS |
| `windows-latest` | 2 | Nothing routine |
| `macos-*` | **10** | Only what needs macOS (Swift, Xcode, codesigning, notarisation), in its own workflow scoped by `paths:` |

Every job is rounded **up** to a whole minute, so a job that does nothing but decide to skip still costs one minute. Public repositories are free.

### Rules

1. **Linux unless the step itself needs another OS.** Type-check, lint, test and build of a desktop app run on Linux. A macOS-only step (building Swift helpers, signing) gets its own small workflow, triggered only by `paths:` that can change it.
2. **Start no runner for a change that cannot alter the output.** CI uses `paths-ignore` for Markdown, docs, `.claude/`, task notes and scripts that the build does not use. Deploy workflows use `paths:` and exclude tests, test config and docs (see the deploy example above).
3. **Run each check once.** PR CI runs on `pull_request`; it does not run again on `push` to main for the same change. (A repository released by pushing to main, with no PRs, keeps `push`.) Drafts wait: `types: [opened, synchronize, reopened, ready_for_review]` and `if: github.event.pull_request.draft == false`.
4. **Monorepos check and deploy what a change affects, not everything.** A lockfile or shared-package change maps to the apps that depend on what changed (the lockfile lists each importer's workspace links); everything else is skipped. Never trigger every app on `pnpm-lock.yaml` alone. A git submodule's changes do not appear in the outer repo's diff, so compute them inside the submodule. The-forge's `tools/affected.mjs` does both.
5. **One app half per change.** A deploy builds and ships the frontend or the backend only when that half is affected; a frontend-only change never rebuilds the backend.
6. **Cancel superseded CI, queue deploys.** CI uses `cancel-in-progress: true`; deploys never cancel (see Concurrency Control).
7. **Bound memory, not runners.** Run big builds two at a time on one runner (`turbo --concurrency=2`) rather than fanning out to a matrix of runners, each of which pays its own install and its own rounding.
8. **Scheduled workflows are rare and short.** A health check or link checker runs at most daily, in seconds, never a build.
9. **Batch automated updates.** Dependency bots (Renovate, Dependabot) are limited to the packages that matter and grouped into one PR per repo, so one release opens one PR, not one per package.
10. **Check the spend.** Settings, Billing and plans, Usage, per repository, monthly; a repo using more than its share gets these rules applied first.

### Trade-off

A rule here never removes a check that guards main: a skipped run must be one that could not have failed. When unsure whether a change can alter a build, run it.

## OneRunner Pattern

All deploy workflows use a single job that checks out, builds, and deploys from the same runner. This eliminates artefact transfer overhead and duplicate installs.

```yaml
jobs:
  deploy:                           # or build-and-deploy
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
      # Setup runtime, cache, install, build, SSH, rsync, restart
      # All in one job — no artefact upload/download
```

**Why not multi-job?** The old pattern uploaded build artefacts then downloaded them in a separate deploy job. For large bundles, the upload alone took 7+ minutes. OneRunner eliminates this entirely.

**Exception:** Monorepo workflows may use a lightweight `detect-changes` job before the main `build-and-deploy` job to determine which apps changed. This is acceptable because the detection job is fast (~5s) and carries no artefacts.

## Workflow Skeleton

Every deploy workflow follows this structure:

```yaml
name: Deploy {APP_NAME}

on:
  push:
    branches:
      - main
    paths:
      - '{SOURCE_DIR}/**'
  workflow_dispatch:

concurrency:
  group: deploy-{APP_NAME}-${{ github.ref }}
  cancel-in-progress: false

env:
  # Runtime versions as workflow-level env vars
  NODE_VERSION: '20'          # Node.js projects
  # DOTNET_VERSION: '8.0.x'  # .NET projects

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: prod          # If secrets are scoped to a GitHub environment
    steps:
      # 1. Checkout
      # 2. Setup runtime + cache
      # 3. Install dependencies
      # 4. Build
      # 5. Setup SSH
      # 6. rsync to server
      # 7. Restart service
```

### Required Elements

| Element | Purpose | Required |
|---------|---------|----------|
| `paths:` trigger | Only deploy when relevant files change | Yes |
| `workflow_dispatch:` | Allow manual deploys | Yes |
| `concurrency:` | Prevent overlapping deploys | Yes |
| `environment:` | Access environment-scoped secrets | If secrets are scoped |
| Runtime version env var | Consistent, easy to update | Yes |
| Dependency caching | Faster installs | Yes |
| Build caching | Faster builds | Yes (where available) |
| SSH keepalive | Prevent broken pipes | Yes |

> **GitHub Environments:** If secrets (SSH keys, API tokens, database URLs) are configured under a [GitHub environment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) rather than as repo-level secrets, the job **must** include `environment: <name>`. Without it, `${{ secrets.* }}` resolves to empty strings and the build will fail silently or with cryptic errors like `Invalid URL`.

## Concurrency Control

Every deploy workflow must include a concurrency group:

```yaml
concurrency:
  group: deploy-{APP_NAME}-${{ github.ref }}
  cancel-in-progress: false
```

- **Group format:** `deploy-{APP_NAME}-${{ github.ref }}`
- **`cancel-in-progress: false`** — deploys **queue**; they never cancel each other.

### Why deploys queue and builds do not

`cancel-in-progress: true` is right for a build you can re-run, and wrong for a
deploy. Two things go wrong when a deploy is cancelled.

**Releases are silently discarded.** On 2026-07-31 two merges to `main` four
minutes apart shared one concurrency group, because `github.ref` is
`refs/heads/main` for both. The second cancelled the first, and the second was a
docs-only change whose `paths` filter then correctly skipped Build & Deploy. A
196-file release reported "success" twice and was never deployed at all, which is
the worst failure mode available: nothing looks wrong.

**A half-finished rsync leaves a mixed bundle.** Cancelling mid-transfer strands
the server on a mix of old and new files.

Keep `cancel-in-progress: true` for CI and PR-validation workflows, where the
only cost of cancelling is a re-run:

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

The trade-off to accept: on a busy repo, queued deploys back up behind each
other. That is strictly better than dropping one.

## Caching Strategies

### Node.js (npm)

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: ${{ env.NODE_VERSION }}
    cache: 'npm'
    cache-dependency-path: '{SOURCE_DIR}/package-lock.json'
```

**Requirement:** `package-lock.json` must be committed. Without it, the cache key cannot be generated and the step fails.

### Node.js (pnpm)

```yaml
- uses: pnpm/action-setup@v4
- uses: actions/setup-node@v4
  with:
    node-version: ${{ env.NODE_VERSION }}
    cache: 'pnpm'
```

### .NET (NuGet)

```yaml
- name: Cache NuGet packages
  uses: actions/cache@v4
  with:
    path: ~/.nuget/packages
    key: ${{ runner.os }}-nuget-${{ hashFiles('**/*.csproj') }}
    restore-keys: |
      ${{ runner.os }}-nuget-
```

### Next.js Build Cache

Speeds up incremental builds by caching `.next/cache`:

```yaml
- name: Cache Next.js build
  uses: actions/cache@v4
  with:
    path: {SOURCE_DIR}/.next/cache
    key: ${{ runner.os }}-nextjs-${{ hashFiles('{SOURCE_DIR}/package-lock.json') }}-${{ hashFiles('{SOURCE_DIR}/**/*.tsx', '{SOURCE_DIR}/**/*.ts') }}
    restore-keys: |
      ${{ runner.os }}-nextjs-${{ hashFiles('{SOURCE_DIR}/package-lock.json') }}-
      ${{ runner.os }}-nextjs-
```

### Turborepo Cache (Monorepos)

```yaml
- name: Restore Turbo cache
  uses: actions/cache@v4
  with:
    path: .turbo
    key: turbo-${{ runner.os }}-${{ hashFiles('pnpm-lock.yaml') }}-${{ hashFiles('packages/**/package.json') }}-${{ github.sha }}
    restore-keys: |
      turbo-${{ runner.os }}-${{ hashFiles('pnpm-lock.yaml') }}-${{ hashFiles('packages/**/package.json') }}-
      turbo-${{ runner.os }}-
```

Three-tier key strategy:
1. **Exact match** (lockfile + packages + commit SHA) — full cache hit.
2. **Lockfile + packages match** — same deps and shared package metadata, Turbo invalidates changed packages.
3. **OS match** (runner OS only) — fallback, avoids cold-start rebuilds.

> **Important:** Include `packages/**/package.json` in the cache key. Without it, changes to shared package metadata (version bumps, new exports) won't bust the Turbo cache, causing stale builds of downstream apps.

## SSH & Deployment

### SSH Setup

```yaml
- name: Setup SSH Agent
  uses: webfactory/ssh-agent@v0.9.0
  with:
    ssh-private-key: ${{ secrets.SSH_KEY }}

- name: Add server to known_hosts
  run: |
    mkdir -p ~/.ssh
    ssh-keyscan -H ${{ secrets.SERVER_IP }} >> ~/.ssh/known_hosts
```

### rsync Flags

Always use the same flag set for consistency:

```yaml
rsync -rz --delete \
  --no-times --no-perms --no-owner --no-group --omit-dir-times \
  {SOURCE}/ \
  ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:{DEST}/
```

| Flag | Purpose |
|------|---------|
| `-r` | Recursive |
| `-z` | Compress during transfer |
| `--delete` | Remove files on server that are no longer in source |
| `--no-times --no-perms --no-owner --no-group` | Avoid permission conflicts with systemd service user |
| `--omit-dir-times` | Skip directory timestamp updates |
| `-l --safe-links --force` | Keep symlinks, drop any that leave the bundle, replace old folders with links (required for monorepo backends using `pnpm deploy`) |

**Monorepo backends (`pnpm deploy --prod`):** Add `-l --safe-links --force`. `pnpm deploy` builds `node_modules/` from symlinks into `node_modules/.pnpm`, workspace packages (e.g. `@org/*`) included. Plain `-r` silently skips symlinks, so shared module code never reaches the server. Do not use `-L` (`--copy-links`): it copies each linked package flat into `node_modules/`, where Node resolves its dependencies from the hoisted top level instead of its own `.pnpm` siblings, so a package that needs a newer version than the hoisted one fails to load (`Cannot find module 'entities/decode'` from htmlparser2 10 against a hoisted entities 2). `--safe-links` drops links that point outside the bundle (the app's own self-link back to the CI checkout); `--force` lets rsync replace a folder left by an earlier `-L` deploy with a link.

> **Important:** If the deploy bundle cleanup removes large packages (e.g. `next`, `@playwright`, `prettier`), run `find . -xtype l -delete 2>/dev/null || true` afterwards to prune dangling symlinks. Dangling links otherwise reach the server as broken links.

```yaml
# Backend (monorepo with workspace packages)
rsync -rzl --safe-links --force --delete \
  --no-times --no-perms --no-owner --no-group --omit-dir-times \
  /tmp/deploy-backend/ \
  ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:{DEST}/
```

**Shared package `dist/` in monorepos:** If the `packages/` directory has a `.gitignore` that excludes `dist/`, `pnpm deploy` will also exclude built output from the bundle. Add `"files": ["dist"]` to each shared package's `package.json` to override `.gitignore` and ensure compiled code is included.

**Common excludes:**
- `.NET`: `--exclude 'appsettings*.json'` — server config stays on server
- `Next.js`: No excludes needed (build output only)

### SSH Keepalive

Always use `-o ServerAliveInterval=30` on SSH commands that may take time (migrations, restarts):

```yaml
- name: Restart
  run: |
    ssh -o ServerAliveInterval=30 ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }} 'bash -s' <<'EOF'
      set -euo pipefail
      sudo systemctl restart {APP_NAME}
      sleep 3
      systemctl is-active --quiet {APP_NAME}
    EOF
```

`set -euo pipefail` and the `is-active` check make a unit that does not come back fail the deploy. Never install
dependencies on the server (see [Ship dependencies, never install on the server](#ship-dependencies-never-install-on-the-server)).

### Ship dependencies, never install on the server

Install and prune dependencies on the runner and rsync them with the build. The server only restarts.

**Why:** a small droplet has too little free memory for `npm ci`. On 2026-11-12 `npm ci --omit=dev` on a 4 GB
droplet running eight apps (about 0.9 GB free) was killed by the kernel twice (exit 137). `npm ci` deletes
`node_modules` before it reinstalls, so each kill left the live app with half its dependencies: still running on
what it had loaded, but unable to start again. Installing on the runner also makes the deploy repeatable: the
server runs exactly what CI built.

**Condition:** native modules (Prisma engines, libsql, sharp, better-sqlite3) are compiled for the runner. This is
safe only while the runner and the server share an OS and architecture: `ubuntu-latest` on x64 against an Ubuntu
24.04 x64 droplet. A server on another architecture (an ARM machine, an Ubuntu VM on Apple silicon) needs a
matching runner (`ubuntu-24.04-arm`) or a Prisma `binaryTargets` entry for it.

### SERVER_USER

`SERVER_USER` must be the **app-specific deploy user** (e.g., `my-app`, `api-my-app`), not `ops` or `root`. This ensures rsync writes files owned by the correct user, matching the systemd service.

## Quality Gates: Pre-Push, Not CI

Deploy workflows do **not** run type-check, lint, test, or smoke tests. These are handled by local pre-push hooks.

| Local preflight (pre-push) | Deploy workflow (GitHub Actions) |
|---|---|
| Type checking | Build only |
| Linting | rsync to server |
| Build verification | Database migrations (if applicable) |
| Smoke tests | Service restart |
| Dependency verification | |

**Trade-off:** This relies on developers not bypassing the hook (`--no-verify`). For teams, add a separate `ci-quality` workflow on pull requests instead of the deploy path.

## Branch Protection + PR Validation

Pre-push hooks have escape hatches: `--no-verify`, `SKIP_BUILD=true`, and any other env vars the hook respects. CI on a protected branch is the only place those hatches don't reach. The pattern below is the canonical safety net for "no failed CI builds on main".

### 1. PR-validation workflow

A workflow scoped to `pull_request` (not `push`) that runs the same checks the pre-push hook does, but with no opt-outs.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  validate:
    name: Validate
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Required for `turbo --filter '[origin/main...HEAD]'`

      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile
      - run: node tools/check-backend-deps.mjs
      - run: node tools/check-frontend-deps.mjs
      - run: pnpm build:packages
      - run: pnpm turbo run type-check --filter='[origin/main...HEAD]' --output-logs=errors-only
      - run: pnpm turbo run lint --filter='[origin/main...HEAD]' --output-logs=errors-only
      - run: pnpm turbo run build --filter='[origin/main...HEAD]' --output-logs=errors-only
```

Scope the heavy steps (type-check, lint, build) to changed apps using Turbo's `[origin/main...HEAD]` filter — a one-app PR doesn't pay the full-monorepo cost.

### 2. Branch protection rule

Trigger the workflow at least once (push the workflow file, then `gh workflow run ci.yml` or open a no-op PR) so GitHub registers the check name. Then enable protection on `main`:

```sh
cat <<'JSON' | gh api -X PUT repos/{owner}/{repo}/branches/main/protection --input -
{
  "required_status_checks": {
    "strict": true,
    "contexts": ["Validate"]
  },
  "enforce_admins": false,
  "required_pull_request_reviews": {
    "required_approving_review_count": 0,
    "dismiss_stale_reviews": false,
    "require_code_owner_reviews": false
  },
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false
}
JSON
```

Settings rationale:

- `contexts: ["Validate"]` — the job `name:` field, not the workflow name.
- `strict: true` — branch must be up-to-date with `main` before merging; prevents the "two PRs both green individually but break together" failure.
- `required_approving_review_count: 0` — solo dev or trusted small team. Raise to 1+ when you add collaborators.
- `enforce_admins: false` — keeps an emergency-pushes escape hatch for the repo owner. Flip to `true` for teams.
- `allow_force_pushes: false`, `allow_deletions: false` — prevents history rewrites on `main`.

### 3. Order of operations matters

Branch protection rejects the rule if no run of the named check exists yet — GitHub doesn't validate check names against workflow files. Sequence:

1. Push the `ci.yml` workflow to `main` (still unprotected at this point).
2. Trigger the workflow once via `workflow_dispatch` or an initial PR.
3. Apply the protection rule.
4. From this point on, all `main` changes go through PR + green CI.

## Stack-Specific Patterns

### Next.js (npm, standalone repo)

```yaml
name: Deploy {APP_NAME}

on:
  push:
    branches: [main]
    paths: ['{SOURCE_DIR}/**']
  workflow_dispatch:

concurrency:
  group: deploy-{APP_NAME}-${{ github.ref }}
  cancel-in-progress: false

env:
  NODE_VERSION: '20'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
          cache-dependency-path: '{SOURCE_DIR}/package-lock.json'

      - name: Cache Next.js build
        uses: actions/cache@v4
        with:
          path: {SOURCE_DIR}/.next/cache
          key: ${{ runner.os }}-nextjs-${{ hashFiles('{SOURCE_DIR}/package-lock.json') }}-${{ hashFiles('{SOURCE_DIR}/**/*.tsx', '{SOURCE_DIR}/**/*.ts') }}
          restore-keys: |
            ${{ runner.os }}-nextjs-${{ hashFiles('{SOURCE_DIR}/package-lock.json') }}-
            ${{ runner.os }}-nextjs-

      - name: Install Dependencies
        working-directory: {SOURCE_DIR}
        run: npm ci

      - name: Build Application
        working-directory: {SOURCE_DIR}
        env:
          NODE_ENV: production
        run: npm run build

      # Production dependencies are installed here and shipped; the server
      # never runs npm (see "Ship dependencies, never install on the server").
      - name: Prune Dev Dependencies
        working-directory: {SOURCE_DIR}
        run: npm prune --omit=dev

      - name: Setup SSH Agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_KEY }}

      - name: Add server to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H ${{ secrets.SERVER_IP }} >> ~/.ssh/known_hosts

      - name: Sync Files
        run: |
          rsync -rz --delete \
            --no-times --no-perms --no-owner --no-group --omit-dir-times \
            {SOURCE_DIR}/.next/ \
            ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/.next/

          rsync -rz \
            --no-times --no-perms --no-owner --no-group --omit-dir-times \
            {SOURCE_DIR}/package.json {SOURCE_DIR}/package-lock.json \
            ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/

          rsync -rz \
            --no-times --no-perms --no-owner --no-group --omit-dir-times \
            {SOURCE_DIR}/public/ \
            ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/public/

          # -l keeps node_modules/.bin links (`next start` runs through them);
          # --safe-links drops any link that points outside the bundle.
          rsync -rzl --safe-links --delete \
            --no-times --no-perms --no-owner --no-group --omit-dir-times \
            {SOURCE_DIR}/node_modules/ \
            ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/node_modules/

      - name: Restart
        run: |
          ssh -o ServerAliveInterval=30 ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }} 'bash -s' <<'EOF'
            set -euo pipefail
            sudo systemctl restart {APP_NAME}
            sleep 3
            systemctl is-active --quiet {APP_NAME}
          EOF
```

A Next.js app built with `output: 'standalone'` ships its own traced `node_modules` inside `.next/standalone`, so it
needs neither the prune step nor the `node_modules` rsync; it runs with `node server.js`, as the reference monorepo's frontends do.

#### NEXT_PUBLIC Environment Variables

Two approaches:

1. **`.env.production` committed to repo** (preferred for non-sensitive values). Next.js loads it automatically during build. No need to add `NEXT_PUBLIC_*` vars to GitHub Secrets.

2. **GitHub Secrets** (required for sensitive values). Add each variable to the `Build Application` step's `env:` block.

Never put secrets with a `NEXT_PUBLIC_` prefix — they become visible in the browser bundle.

#### Prisma (if applicable)

Add these steps between Install and Build:

```yaml
- name: Generate Prisma Client
  working-directory: {SOURCE_DIR}
  run: npx prisma generate
```

And sync the Prisma schema + generated client in the Sync Files step:

```yaml
# After other rsync commands
if [ -d "{SOURCE_DIR}/prisma" ]; then
  rsync -rz \
    --no-times --no-perms --no-owner --no-group --omit-dir-times \
    {SOURCE_DIR}/prisma/ \
    ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/prisma/
fi
```

The client is generated on the runner, before the prune step removes the `prisma` CLI. With the default output it
lands in `node_modules/.prisma` and ships with `node_modules`; a custom `output` folder (for example
`lib/generated/prisma`) needs its own rsync. The runner's Linux engine runs on the server only under the condition in
[Ship dependencies, never install on the server](#ship-dependencies-never-install-on-the-server); never run
`prisma generate` or an install on the server.

### .NET (ASP.NET Core)

```yaml
name: Deploy {APP_NAME}

on:
  push:
    branches: [main]
    paths: ['{PROJECT_DIR}/**']
  workflow_dispatch:

concurrency:
  group: deploy-{APP_NAME}-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Cache NuGet packages
        uses: actions/cache@v4
        with:
          path: ~/.nuget/packages
          key: ${{ runner.os }}-nuget-${{ hashFiles('{PROJECT_DIR}/**/*.csproj') }}
          restore-keys: |
            ${{ runner.os }}-nuget-

      - name: Publish Application
        run: dotnet publish {PROJECT_DIR}/{PROJECT_NAME}.csproj -c Release -o publish

      - name: Setup SSH Agent
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_KEY }}

      - name: Add server to known_hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H ${{ secrets.SERVER_IP }} >> ~/.ssh/known_hosts

      - name: Deploy Files
        run: |
          rsync -rz --delete \
            --no-times --no-perms --no-owner --no-group --omit-dir-times \
            --exclude 'appsettings*.json' \
            publish/ \
            ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/

      - name: Restart Service
        run: |
          ssh -o ServerAliveInterval=30 ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }} \
            "sudo systemctl restart {APP_NAME}"
```

**.NET-specific notes:**
- `dotnet publish -c Release -o publish` produces a self-contained output directory.
- Always exclude `appsettings*.json` — server config stays on the server.
- Server env vars are loaded from `/etc/{APP_NAME}.env` via `EnvironmentFile=` in systemd.
- `ProtectSystem=strict` in the systemd unit locks down filesystem access.

#### EF Core Migrations (if applicable)

Add migration step after deploy, before restart:

```yaml
- name: Run Migrations
  run: |
    ssh -o ServerAliveInterval=30 ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }} \
      "cd /var/www/{APP_NAME} && dotnet {APP_DLL}.dll --migrate"
```

Or handle migrations on application startup via `Database.Migrate()`.

### Monorepo (Turborepo + pnpm)

Key additions beyond the standard skeleton for monorepo deployments:

- **`detect-changes` job** using `dorny/paths-filter@v3` to determine which apps changed.
- **Turbo cache** via `actions/cache@v4` for `.turbo/` directory.
- **Filtered builds** using `pnpm --filter @org/{APP_NAME}... build`.
- **Separate SSH keys per role** — frontend and backend deploy users each have their own key.
- **`NODE_OPTIONS: '--max-old-space-size=4096'`** to prevent OOM during builds.
- **`PUPPETEER_SKIP_DOWNLOAD: 'true'`** if puppeteer is a dependency.

### WordPress

WordPress deploys are simpler — no build step, just rsync themes and mu-plugins:

```yaml
- name: Deploy theme
  run: |
    rsync -az --delete \
      wp-content/themes/{THEME_NAME}/ \
      ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/wp-content/themes/{THEME_NAME}/
```

No service restart needed. No caching required.

### Static Sites

Static site deploys are the simplest — checkout and rsync:

```yaml
- name: Deploy Files
  run: |
    rsync -rz --delete \
      --no-times --no-perms --no-owner --no-group --omit-dir-times \
      {SOURCE_DIR}/ \
      ${{ secrets.SERVER_USER }}@${{ secrets.SERVER_IP }}:/var/www/{APP_NAME}/
```

No service restart, no install, no build (unless using a static site generator).

## Anti-Patterns

| Anti-Pattern | Why It's Wrong | Correct Approach |
|---|---|---|
| Multi-job with artefact transfer | Slow (7+ min upload), duplicates install | OneRunner: single job |
| Quality gates in deploy CI | Duplicates pre-push hook work | Pre-push hooks locally |
| Reusable deploy workflow | Adds indirection without real DRY benefit | Inline deploy steps |
| `--no-verify` on git push | Bypasses quality gates | Never skip hooks |
| `npm install --production` | Deprecated flag | `npm prune --omit=dev` on the runner |
| `npm ci` (or any install) on the server | Killed for lack of memory on a small droplet, leaving `node_modules` half deleted under a live app | Install and prune on the runner, rsync `node_modules`; the server only restarts |
| Hardcoded Node version | Hard to update | `env.NODE_VERSION` |
| Missing `concurrency:` | Overlapping deploys corrupt state | Always add concurrency group |
| `SERVER_USER: ops` | Permission conflicts with systemd | Use app-specific deploy user |
| `runs-on: macos-*` for type-check, lint, test or build | Costs ten times a Linux runner for work that needs no Mac | `ubuntu-latest`; macOS only for macOS-only steps, scoped by `paths:` |
| Every app deploys on `pnpm-lock.yaml` | One shared-package change rebuilds and ships every app, both halves | Deploy the apps whose dependencies changed (Actions Minutes Budget, rule 4) |
| CI on both `pull_request` and `push: main` | Runs every check twice | `pull_request` only, unless the repo is released by pushing to main |

## Checklist

When creating a new deploy workflow, verify:

- [ ] `paths:` trigger scoped to relevant directories
- [ ] `workflow_dispatch:` present for manual deploys
- [ ] `concurrency:` group with `cancel-in-progress: false` (deploys queue; see Concurrency Control)
- [ ] `environment:` set if secrets are scoped to a GitHub environment
- [ ] Runtime version as workflow-level `env:` variable
- [ ] Dependency cache configured (`setup-node` cache, `actions/cache` for NuGet)
- [ ] Build cache configured (Next.js `.next/cache`, Turbo `.turbo/`)
- [ ] Single job (OneRunner) — no artefact upload/download
- [ ] rsync uses standard flag set (`-rz --delete --no-times --no-perms --no-owner --no-group --omit-dir-times`)
- [ ] SSH keepalive (`-o ServerAliveInterval=30`) on long-running SSH commands
- [ ] Nothing is installed on the server: dependencies are pruned on the runner and shipped, and the remote step only restarts and checks the unit is active
- [ ] `SERVER_USER` is the app-specific deploy user
- [ ] No lint/test/type-check steps (these belong in pre-push hooks)
- [ ] Lockfile committed to repo (required for cache key generation)
- [ ] Server config files excluded from rsync (`appsettings*.json`, `.env`)
- [ ] `runs-on: ubuntu-latest` (macOS only for a macOS-only step, in its own workflow scoped by `paths:`)
- [ ] A monorepo deploy runs only for apps the change affects; a lockfile change alone does not deploy every app
- [ ] PR CI: `pull_request` only, `paths-ignore` for docs and Markdown, drafts skipped, `cancel-in-progress: true`

## Related Standards

- [CI Preflight Strategy](/standards/quality/ci-preflight-strategy) — Defines the local-first quality gate system. Deploy workflows here are the "deploy only" half of that strategy.
- [Git Hooks (Husky)](/standards/development/git-hooks-husky) — Pre-push hook implementation that enforces quality gates locally.
- [Git Standards](/standards/development/git-standards) — Branch naming, commit conventions, and merge strategies.
