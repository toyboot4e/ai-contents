# The Garnix Maintainer's Book

*A guided tour of the garnix-ci repository, for people who have to keep it running and evolve it.*

---

## Table of contents

1. [Introduction & repository map](#1-introduction--repository-map)
2. [System architecture](#2-system-architecture)
3. [The backend: anatomy](#3-the-backend-anatomy)
4. [The backend: life of a build](#4-the-backend-life-of-a-build)
5. [Concurrency & reliability machinery](#5-concurrency--reliability-machinery)
6. [The HTTP API surface](#6-the-http-api-surface)
7. [The database](#7-the-database)
8. [The binary cache](#8-the-binary-cache)
9. [The hosting subsystem](#9-the-hosting-subsystem)
10. [The frontend](#10-the-frontend)
11. [Observability: watchdog, logs, metrics](#11-observability-watchdog-logs-metrics)
12. [The Nix layer](#12-the-nix-layer)
13. [Secrets management](#13-secrets-management)
14. [Developer workflows](#14-developer-workflows)
15. [Dogfooding: how garnix builds itself](#15-dogfooding-how-garnix-builds-itself)
16. [The gotcha index](#16-the-gotcha-index)

---

## 1. Introduction & repository map

Garnix is a CI **and hosting** service for Nix-flake-based GitHub repositories. A user installs the garnix GitHub App on a repo; on every push, garnix evaluates the repo's flake, builds the outputs selected by the repo's `garnix.yaml`, reports results as GitHub checks, uploads build outputs to a binary cache (`cache.garnix.io`), and — if the repo asks for it — deploys NixOS configurations to ephemeral VMs that get DNS names and TLS certificates automatically.

This repository is the whole service: server, web UI, deployment glue, and the satellite services that make hosting work. It is a polyglot monorepo unified by Nix:

| Directory | Language | What it is |
|---|---|---|
| `backend/` | Haskell | The core server: HTTP API, webhook handling, build orchestration, GitHub/Stripe/Hetzner integration. The big one (~100 modules). |
| `frontend/` | TypeScript (Next.js 14) | The web UI at garnix.io. Includes `age-wasm/`, a Go→WASM age-encryption helper. |
| `watchdog/` | Haskell | Synthetic end-to-end monitoring (second package in `cabal.project`). |
| `hosting-gateway/` | Go + TypeScript + Nix | Caddy/Traefik reverse-proxy stack that routes traffic to hosted user VMs. |
| `dns/` | Rust | Authoritative DNS server for hosted-deployment domains (`*.garnix.me`). |
| `opensearch/` | Nix | NixOS module for the OpenSearch log cluster. |
| `sql/` | SQL (sqitch) | Postgres schema, migrations, analytics queries, dev fixtures. |
| `nix/` | Nix | Flake plumbing: NixOS modules, package overrides, VM tests, shared data. |
| `examples/` | Nix | A local multi-VM deployment (`nixos-compose`) for development. |
| `secrets/` | sops/age | Encrypted dev secrets (`dev.yaml`). |
| `dns/`, `garnix.yaml`, `justfile`, `flake.nix` | — | See below. |

Top-level files worth knowing on day one:

- **`flake.nix`** — the single entry point for building, testing, and developing everything. All packages, checks, NixOS configurations, and the dev shell come from here.
- **`cabal.project`** — declares the two Haskell packages: `backend` and `watchdog`.
- **`justfile`** — developer task runner: `just watch` (test loop), `just server` (local backend with mocks).
- **`garnix.yaml`** — garnix's own CI config. Garnix builds itself with garnix; there are no GitHub Actions workflows in this repo.
- **`LICENSE`** — BSD 3-Clause, © 2026 garnix, Co.

A note on history: the git history was erased when the project was open-sourced (see the README's acknowledgments), so `git log` archaeology only goes back to the import commit. Tribal knowledge that would normally live in old commit messages lives — ideally — in this book instead.

---

## 2. System architecture

Production garnix is a fleet of single-purpose NixOS machines (the authoritative registry is `nix/modules/monitoring.nix`): the main servers (`garnix-server1/2`), a Postgres machine (`db1`), build machines (`garnix5`–`9`, `arm-server-0/1`, `macMini1/2`), an OpenSearch cluster (`opensearch1`–`3`), the hosting gateway (`hosting-gateway1`), the DNS server (`ns1`), an action runner (`action-runner2`), and a monitoring host.

The backend is the hub. Every satellite service learns what it needs by **polling the backend's HTTP API** — there is no message queue and no shared database access from satellites:

```mermaid
graph TB
    subgraph External
        GH[GitHub<br/>webhooks + checks API]
        Stripe[Stripe]
        Hetzner[Hetzner Cloud API]
        User[Browser]
        NixClient[nix clients<br/>cache.garnix.io]
    end

    subgraph Core
        FE[frontend<br/>Next.js]
        BE[backend<br/>Haskell server]
        DB[(PostgreSQL<br/>db1)]
        S3[(S3/R2 buckets<br/>binary cache)]
    end

    subgraph Hosting
        GW[hosting-gateway<br/>Caddy + Traefik]
        DNS[dns<br/>Rust, ns1]
        VMs[user deployment VMs<br/>on Hetzner]
    end

    subgraph Observability
        OS[(OpenSearch cluster)]
        FB[fluent-bit<br/>on every host]
        Mon[monitoring host<br/>Prometheus + Grafana]
        WD[watchdog]
    end

    User --> FE
    FE -->|/api/*| BE
    GH -->|webhooks /api/events/github| BE
    BE -->|checks, statuses| GH
    Stripe -->|webhooks /api/events/stripe| BE
    BE --> DB
    BE -->|nar upload| S3
    NixClient --> S3
    BE -->|create/destroy VMs| Hetzner

    GW -->|poll /api/hosts/traefik 5s| BE
    GW -->|POST /api/hosts/heartbeat 30s| BE
    GW --> VMs
    DNS -->|poll /api/hosts/dns 5s| BE

    FB --> OS
    BE -->|build logs| OS
    Mon -->|scrape| BE
    Mon -->|scrape| WD
    WD -->|git push test repos,<br/>probe cache + deployments| GH
```

Key architectural decisions a maintainer should internalize:

1. **The backend is the single source of truth.** Routing tables (Traefik), DNS records, and valid-certificate domains are all computed by the backend from the database and served over `/api/hosts/*`. Satellites poll and cache; if the backend is down, they serve stale data and degrade gracefully.
2. **Builds run in-process, asynchronously.** There is no separate worker fleet consuming a job queue. Webhook handlers return HTTP 200 immediately and fork the build pipeline onto a background thread (a `Promise` in the codebase's terms), throttled by fair in-memory queues. Restarting the server kills in-flight builds — that's part of why the watchdog exists.
3. **Everything is typed end to end where practical.** Servant for routes, `postgresql-typed` for compile-time-checked SQL, Zod on the frontend. The notable *gap*: frontend Zod schemas are hand-written, not generated from the backend (see §10).
4. **Mock boundaries are first-class.** Stripe, OpenSearch, S3 upload, and FOD checking can each be swapped for in-memory mocks with a CLI flag, which is what makes both local development and the integration test suite feasible.

---

## 3. The backend: anatomy

The backend lives in `backend/`, package name `garnix` (see `backend/garnix.cabal`). Roughly 100 modules under `backend/src/Garnix/`. Three executables:

- **`server`** (`backend/exe/Server.hs`) — the production binary. `main = run` where `run` lives in `backend/src/Garnix.hs`.
- **`convert-hashids`** — utility to convert between hash-id text and integer representations.
- **`generate-yaml-config-docs`** — emits documentation for the `garnix.yaml` schema.

Plus the test suite **`spec`** (hspec), covered in §14.

### 3.1 Startup (`backend/src/Garnix.hs`)

`run` parses CLI options (`--enable <feature>`, `--port`, `--monitoring-port`, `--metrics-port`, `--build-logs-dir`, `--provision-server-pool`, …), then:

1. Loads secrets from environment variables or `/run/secrets/` files (the two paths correspond to `withSecrets` in dev and sops-nix in production).
2. Builds the Postgres connection pool and the three throttling pools (§5.2).
3. Initializes GitHub App auth, Stripe, and Hetzner credentials.
4. Assembles the `Env` record — the dependency-injection hub for the entire app.
5. Registers Prometheus metrics; forks the periodic cleanup task (`stopUnusedServers`, every 5 minutes); optionally starts server-pool provisioning.
6. Starts Warp with gzip and request-logging middleware.

### 3.2 Module areas

A map of `backend/src/Garnix/`, grouped by responsibility:

**HTTP API** — `API.hs` defines `WholeAPI`, a Servant *generic record* of routes; each field is implemented in `API/*.hs` (`GhWebhooks`, `Stripe`, `Account`, `Auth`, `Builds`, `Commits`, `Runs`, `Modules`, `Keys`, `Cache`, `Badges`, `Hosts`, `Health`, `ConfigSchema`, `Dev`). §6 details the routes.

**Orchestration** — `Orchestrator.hs` holds the high-level event handlers (`handleCommit`, `handlePullRequest`, `handleRerun`) that translate GitHub events into build/deploy work.

**Build pipeline** — `Build.hs` plus `Build/{Checkout,Evaluation,Package,Flake,Module,Action,FodCheck,MetaCheck,Reporting,Helpers,Types}.hs`. §4 walks through it.

**Persistence** — `DB.hs` (the bulk of queries), `DB/FeatureFlags.hs` (+ `Types`), `DB/ModuleValues.hs`. All SQL is inline via `postgresql-typed`'s `[pgSQL| ... |]` quasiquoter, which type-checks queries against a real database **at compile time** (§7.3).

**External interfaces** — `GithubInterface.hs` (a record of GitHub operations, so tests can substitute fakes), `HetznerInterface.hs` (VM lifecycle), `StripeLib.hs` (billing; ships a `testImplementation`), `S3Cache.hs` (cache upload).

**Hosting** — `Hosting/Deploy.hs` (`rolloutNewServerVersion`, `startServer`, `stopUnusedServers`, `redeployServer`), `Hosting/ServerPool.hs` (pre-provisioned Hetzner servers; tiers `I2x4` through `I16x32` in `ServerPool/Types.hs`). §9.

**Reporters** — `Reporters/GithubReporter.hs` (check-run updates, debounced ~15 s so log streaming doesn't hammer GitHub) and `Reporters/OpenSearchReporter.hs` (build logs to OpenSearch).

**The monad & infrastructure** — `Monad.hs` and `Monad/*` (§5), `Log.hs`, `Request.hs` (HTTP with retry policies), `Prelude.hs` (custom prelude), `ExpiringCache.hs`, `Duration.hs`.

**Domain logic** — `Types.hs` (Build, System, CommitInfo, RepoInfo, …), `YamlConfig.hs` (parses users' `garnix.yaml`; schema served at `/api/garnix-config-schema.json` and golden-tested), `Entitlements.hs` (plan limits: CI minutes, hosting hours, allowed server tiers), `Access.hs` / `AccessToken.hs` (authorization), `FlakeInputAuthorization.hs` (which flake inputs a build may fetch), `BuildLogs.hs` (log capture; strips ANSI codes and filters secrets), `Incremental.hs`, `MonetaryCost.hs`, `Sandbox.hs`, `NixConfig.hs`, `Nix/*` (store paths, plans, path info).

### 3.3 `Env`, `TestFeature`, and the mock system

`Garnix.Monad` defines the app monad `M` and its environment `Env`. Two pieces deserve special attention because they shape every test and every dev session:

**`TestFeature`** is an enum of runtime-enabled features: `DevApi`, `OpenSearchMocks`, `StripeMocks`, `CacheUploadMocks`, `FodCheckMocks`. They're switched on with `--enable` (you can see all of them in the `just server` recipe). `DevApi` unlocks `/api/dev` (notably a "log me in as anyone" endpoint used by dev and the admin page); the others swap external services for in-memory fakes.

**`EnvMocks`** is a record of optional mock functions inside `Env` (`buildFlakeMock`, `executeDeployPlanMock`, `storeLogLineMock`, `s3CacheUploadMock`, …). Production code opts into mockability at the call site with the `mockable` combinator:

```haskell
buildFlake = curry $ mockable #buildFlakeMock $ \(reporter, commitInfo) -> ...
```

If the corresponding mock is set in `Env`, it's called instead of the real implementation. This is the seam the test suite uses to run near-full-stack tests without GitHub, Stripe, S3, or Hetzner. When you add a new external side effect, follow this pattern — add a field to `EnvMocks`, wrap the implementation in `mockable` — or the integration tests won't be able to cover code that reaches it.

---

## 4. The backend: life of a build

This is the most important flow in the system. Read it once top-to-bottom and most of the backend's structure makes sense.

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant WH as API/GhWebhooks
    participant Orc as Orchestrator
    participant B as Build.buildFlake (async)
    participant Nix as nix (subprocess)
    participant S3 as S3Cache
    participant Rep as GithubReporter
    participant DB as DB

    GH->>WH: POST /api/events/github (signed webhook)
    WH->>Orc: handleCommit / handlePullRequest / handleRerun
    Orc->>DB: registerPush, create build rows
    Orc->>B: spawn Promise (returns immediately)
    WH-->>GH: 200 OK
    Note over B: background thread, per-owner fair queue
    B->>B: Checkout.withCheckout (git clone, SSH/installation token)
    B->>Nix: Evaluation.evaluateAttribute (nix eval, JSON out)
    B->>Rep: create check runs per attribute
    B->>Nix: Package.doBuild (nix build) + FodCheck
    Nix-->>B: store paths / failure + logs
    B->>S3: upload (nar pack, xz, sign) [s3UploadPool]
    B->>DB: reportBuildResultDB (status, timings, uploads)
    B->>Rep: final check-run conclusion (debounced during run)
    Rep->>GH: Checks API updates
    B->>DB: mark complete
```

Step by step, with the modules that own each step:

1. **Webhook ingress** (`API/GhWebhooks.hs`). GitHub delivers `check_suite`, `check_run`, `push`, and `pull_request` events to `/api/events/github`, verified by `servant-github-webhook` against the webhook secret. The handler dispatches to the orchestrator and returns immediately — long-running work never blocks the webhook response.
2. **Orchestration** (`Orchestrator.hs`). Decides *what* to do: which commit, which repo config applies, whether this is a rerun, whether PR deployments are requested. Writes the initial DB rows.
3. **Spawning** (`Build.hs`, `buildFlake`). The pipeline is forked as a `Promise` (§5.1). Note `buildFlake` is `mockable` — tests intercept right here.
4. **Checkout** (`Build/Checkout.hs`). Clones the repo at the right commit, authenticating with the GitHub App installation token or repo SSH keys (private flake inputs are governed by `FlakeInputAuthorization.hs`).
5. **Evaluation** (`Build/Evaluation.hs`). Runs `nix eval` on the attributes selected by the user's `garnix.yaml` include/exclude globs, with timeouts (`Duration`) and memory limits (per-repo `eval memory` lives in `repo_config`). Evaluation slots come from `nixEvalPool`, keyed by repo owner so one org can't starve everyone (§5.2).
6. **Building** (`Build/Package.hs`, `doBuild`). Runs `nix build` on each derivation. Fixed-output derivations get verified by `Build/FodCheck.hs` (results recorded in the `verified_fods` table); `Build/MetaCheck.hs` validates package metadata. NixOS-configuration and module builds go through `Build/Module.hs`; user-defined actions through `Build/Action.hs`.
7. **Cache upload** (`S3Cache.hs`). Successful outputs are packed (`nix nar pack`), xz-compressed, signed with the cache key, and uploaded to the public or private bucket depending on `repo_config`. Uploads run through `s3UploadPool`, dedupe against a memo table of paths already in the NixOS cache, and retry up to 5 times with jitter under a 30-minute cumulative budget.
8. **Reporting** (`Build/Reporting.hs`, `Reporters/*`). Status and logs stream to GitHub check runs (debounced) and to OpenSearch. Final results land in the `builds` table via `DB.hs`.

Two non-obvious consequences:

- **Builds die with the process.** Because the pipeline is in-process async work, a deploy or crash of the backend abandons in-flight builds. The watchdog's `ci_push_to_cache` check (§11.1) is the safety net that notices systemic breakage.
- **GitHub is updated by API calls, not by webhook replies.** All check-run state flows through `GithubReporter`, so GitHub-side rate limiting and the debounce interval are the levers if check updates lag.

---

## 5. Concurrency & reliability machinery

The backend has its own small concurrency toolkit under `Garnix/Monad/`. Don't reinvent these; don't bypass them either.

### 5.1 The `M` monad, `ForkT`, and `Promise`

- **`M`** (`Monad.hs`) is the app monad: a Reader over `Env`, error handling via an `ExceptT`-style layer, and a `ForkT` layer for resource-tracked forking. Errors are values (`ErrorWithContext`, carrying a callstack plus the current span context), and runtime exceptions are caught and converted to `UncaughtRuntimeException` rather than escaping.
- **`ForkT`** (`Monad/ForkT.hs`) tracks forked threads so resources are cleaned up when a scope exits.
- **`Promise`** (`Monad/Async.hs`) is an MVar-backed async handle that propagates *both* exceptions and monadic errors — unlike `lifted-async`, a failure in a forked `M` action isn't lost.
- **`forkM`** (`Monad/Concurrency.hs`) is fire-and-forget with error logging; there is deliberately no cross-cancellation.
- **Tracing**: `Env.spanCtx` is a list of key/value pairs (`event_id`, `build_id`, …) threaded through logs via `withSpan` / `withTextSpan`. Always add a span when you start a logically distinct unit of work; it's how production logs stay greppable in OpenSearch.

### 5.2 Fair queues (`Monad/Pool.hs`)

`FairQSem` is a semaphore with *round-robin fairness across keys*. Three instances live in `Env`:

| Pool | Slots | Key | Purpose |
|---|---|---|---|
| `nixEvalPool` | 50 | repo owner | nix evaluations — fairness across orgs |
| `s3UploadPool` | 100 | repo owner | cache uploads |
| `fodCheckPool` | 20 | global `()` | FOD re-builds |

If builds seem stuck, these pools (and their Prometheus gauges, see `Monad/Metrics.hs`) are the first thing to check.

### 5.3 Retries, polling, debouncing, caching

- `Request.retryingWithPolicy` wraps the `retry` package; used for GitHub, S3, and other flaky externals.
- `Monad/Polling.hs` provides poll-until-predicate-with-timeout.
- GitHub check-run log updates are debounced (~15 s) in `GithubReporter`.
- `ExpiringCache.hs` is a TTL cache; feature flags are also cached in-memory (`DB/FeatureFlags.hs`).
- `Monad/Memoization.hs` provides memo tables (e.g., "is this path already in cache.nixos.org").

### 5.4 Feature flags (the *other* flag system)

Don't confuse `TestFeature` (CLI `--enable`, §3.3) with **database feature flags** (`DB/FeatureFlags.hs`, table `feature_flags`): JSON-configured, percentage-based rollouts evaluated with `isFeatureOn` / `whenFeature`, cached in memory. Use DB flags for gradual production rollouts; use `TestFeature` for dev/test machinery.

---

## 6. The HTTP API surface

`Garnix/API.hs` defines everything as one Servant generic record. The major groups:

| Route | Handler module | Auth | Notes |
|---|---|---|---|
| `POST /api/events/github` | `API/GhWebhooks.hs` | webhook signature | the main ingress |
| `POST /api/events/stripe` | `API/Stripe.hs` | Stripe signature | billing events |
| `/api/login`, `/api/login/cb`, `/api/signup`, `/api/whoami` | `API/Auth.hs` | — / cookie | GitHub OAuth; cookie session; `DELETE /api/login` = logout |
| `/api/auth/jwt` | `API/Auth.hs` | API token | exchange access token for JWT |
| `/api/account/**` | `API/Account.hs` | cookie/JWT | usage, plans, access tokens, org settings |
| `/api/build/**` | `API/Builds.hs` | cookie/JWT | build status/logs; `POST /api/build/submit` (used in README quick-start) |
| `/api/commits/**`, `/api/run/**` | `API/Commits.hs`, `API/Runs.hs` | cookie/JWT | listings & details |
| `/api/modules/**` | `API/Modules.hs` | cookie/JWT | module schemas/config (publishing restricted to the garnix-io org, main branch only) |
| `/api/keys/{owner}/{repo}/...` | `API/Keys.hs` | varies | public SSH keys for repos/actions |
| `/api/cache/**` | `API/Cache.hs` | basic auth | binary-cache auth/permission checks |
| `/api/hosts/{traefik,dns,heartbeat,on-demand-resolver}` | `API/Hosts.hs` | internal | feeds the satellites (§9) |
| `/api/badges/{owner}/{repo}` | `API/Badges.hs` | public | SVG status badges (`backend/data/badge_favicon.svg`) |
| `/api/garnix-config-schema.json` | `API/ConfigSchema.hs` | public | JSON schema of `garnix.yaml`; golden-tested |
| `/api/health` | `API/Health.hs` | public | health checks |
| `/api/dev/**` | `API/Dev.hs` | gated | only with `--enable DevApi`; includes log-me-in |

Authentication uses `servant-auth-server` (JWT + cookies). When changing any response shape, remember the frontend's Zod schemas are maintained **by hand** (§10.3) — grep `frontend/src/services/` for the corresponding schema and update it in the same change.

---

## 7. The database

### 7.1 Migrations: sqitch

`sql/` is a [sqitch](https://sqitch.org) project (`sql/sqitch.conf`, engine `pg`). The plan (`sql/sqitch.plan`) currently contains a single consolidated change, `init`, whose deploy script `sql/deploy/init.sql` creates the entire schema. New migrations are added with `sqitch add <name>`, producing `deploy/`, `revert/`, and `verify/` scripts. `nix/packages/migrate.nix` wraps `sqitchPg` with this directory and a Postgres 18 client; the NixOS database module runs migrations as part of deployment.

For local development, `nix/packages/db.nix` provides a `db` script: `db new` (create + migrate a local Postgres), `db copy`, `db clear`, `db backup`. `sql/local-fixtures.sql` seeds a test user, the three products (free/individual/union), sample builds/commits, and several module definitions.

### 7.2 Schema overview

The enums (`build_status`, `check_status`, `commit_status`, `package_type`, `subscription_type`, `system`) encode the domain vocabulary. Main tables:

```mermaid
erDiagram
    users ||--o{ installations : "has"
    installations ||--o{ commits : "via repos"
    commits ||--o{ builds : "evaluated into"
    commits ||--o{ runs : "actions"
    commits ||--o{ servers : "deploys"
    server_pool ||--o{ servers : "drawn from"
    users ||--o{ access_tokens : "owns"
    products ||--o{ users : "entitles"
    modules ||--o{ commits : "configured in"

    builds {
        build_status status
        text package
        system system
    }
    commits {
        text repo_user
        text repo_name
        text git_commit
    }
    servers {
        text hetzner_id
        text deployment_log
    }
    server_pool {
        text hetzner_id
        timestamptz ready_at
    }
```

(Read this as a sketch, not an exact column listing — `sql/deploy/init.sql` is the source of truth.)

Grouped by purpose:

- **CI core**: `builds`, `commits` (PK: repo_user/repo_name/git_commit), `runs`.
- **Hosting**: `servers` (live deployments, Hetzner IDs, deployment logs), `server_pool` (pre-provisioned standby servers with `ready_at`).
- **Accounts & billing**: `users` (GitHub identity + subscription tier), `installations` (GitHub App installation ↔ Stripe customer), `products` (entitlements: CI minutes, hosting minutes, …), `access_tokens`, `internal_access_tokens`.
- **Cache**: `cache_store_hashes`, `cache_store_hash_tags`.
- **Secrets**: `repo_secrets`, `action_secrets` (encrypted; see §13).
- **Config & ops**: `repo_config`, `feature_flags`, `heartbeat`, `verified_fods`, `modules`, `waitlist`.

`sql/queries/*.sql` are standalone analytics queries (build-time percentiles, monthly build times) — operator tooling, not consumed by the application.

### 7.3 Access pattern: postgresql-typed

All application SQL is inline in Haskell via the `[pgSQL| ... |]` quasiquoter (`Garnix/DB.hs` and friends). This means **compiling the backend connects to a Postgres instance** to type-check every query against the live schema. Consequences:

- You need a running, migrated database to build the backend (the dev shell/`db` script provide this; the Nix build arranges it too).
- A schema migration that renames or retypes a column produces *compile errors* in every affected query — this is a feature; treat the compiler as your migration impact report.
- Connections come from a `Data.Pool` (2 stripes × 10 connections, 60 s timeout) held in `Env.dbConn`.

---

## 8. The binary cache

`cache.garnix.io` is backed by S3-compatible object storage (Cloudflare R2 in the dev config — see the `S3_CACHE_*` variables in `just server`), with a public and a private bucket. The backend's role (`Garnix/S3Cache.hs`):

1. After a successful build, `upload` packs each store path with `nix nar pack`, compresses with xz, and signs narinfo with the cache private key (`cache-priv-key` secret).
2. Whether a repo's outputs go to the public or private bucket is per-repo configuration (`repo_config`); private-cache access is enforced by `/api/cache` (basic-auth checks against access tokens).
3. Uploads are throttled by `s3UploadPool`, deduped against paths already in the upstream NixOS cache (memo table), and retried with jitter.
4. `CacheUploadMocks` (`--enable`) stubs all of this out for local dev/tests.

The cache is also the watchdog's primary probe target: `ci_push_to_cache` asserts the *whole* pipeline — webhook → eval → build → upload — by checking that an expected store path appears in the cache within 10 minutes (§11.1).

---

## 9. The hosting subsystem

Hosting ("deploy a NixOS configuration from your PR and get a URL") is the most distributed feature, spanning the backend, three satellite services, and Hetzner. The moving parts:

### 9.1 Deploys (backend: `Hosting/Deploy.hs`, `Hosting/ServerPool.hs`)

When a commit/PR requests a server (via `servers:` in the user's `garnix.yaml`), the orchestrator computes a **deploy plan**: which servers to start, stop, or redeploy. `executeDeployPlan` (mockable) realizes it via the Hetzner API (`HetznerInterface.hs`). To keep deploy latency low, garnix maintains a **server pool** of pre-provisioned machines (`server_pool` table; tiers `I2x4`, `I4x8`, `I8x16`, `I16x32`; pool provisioning is enabled on the production server with `--provision-server-pool`). Costs are tracked (`MonetaryCost.hs`) and gated by plan entitlements (`Entitlements.hs`).

A periodic task (every 5 minutes, forked at startup) runs `stopUnusedServers` — the reaper for deployments nobody is using. How does it know what's used? Heartbeats:

### 9.2 Traffic routing (hosting-gateway/)

`hosting-gateway1` runs a Caddy → Traefik chain, configured by `hosting-gateway/nixos-module.nix`:

- **Caddy** terminates TLS on :443 and forwards to Traefik (:8080). Its **on-demand TLS** feature asks permission before issuing a cert for an unknown domain — that "ask" is an HTTP call to the **on-demand-resolver** (`hosting-gateway/on-demand-resolver/`, TypeScript, :8081), which validates the domain against the backend's list (`GET /api/hosts/on-demand-resolver`, cached 10 s) and, for custom domains, checks that their CNAME resolves (depth ≤ 2) to a garnix domain.
- **Traefik** routes by hostname to user VMs, fetching its dynamic config from the backend (`GET /api/hosts/traefik`, poll every 5 s).
- **heartbeatmiddleware** (`hosting-gateway/heartbeatmiddleware/plugin.go`) is a local Traefik plugin that records every `Host` header passing through and POSTs the set to `POST /api/hosts/heartbeat` every 30 s. This is what feeds `stopUnusedServers` — a deployment that receives traffic stays alive.

```mermaid
sequenceDiagram
    participant C as Client (https://pkg.branch.repo.owner.garnix.me)
    participant Caddy
    participant ODR as on-demand-resolver
    participant BE as backend
    participant T as Traefik(+heartbeat plugin)
    participant VM as user VM

    C->>Caddy: TLS handshake (unknown cert)
    Caddy->>ODR: may I issue a cert for this domain?
    ODR->>BE: GET /api/hosts/on-demand-resolver (cached)
    ODR-->>Caddy: yes/no
    Caddy->>T: proxy request
    T->>VM: route by Host header
    T--)BE: POST /api/hosts/heartbeat (every 30s, batched hostnames)
    Note over BE: stopUnusedServers (5 min loop)<br/>reaps VMs without heartbeats
```

Gotcha: the Traefik plugin must live at the exact path `/var/lib/traefik/plugins-local/src/github.com/garnix-io/garnix/heartbeatmiddleware`, and the heartbeat report URL is baked into the Traefik config that the *backend* serves — changing it is a backend change, not a gateway change.

### 9.3 DNS (dns/)

`ns1` runs the custom authoritative DNS server (`dns/`, Rust, `hickory-server`). It polls `GET /api/hosts/dns` every 5 s, which returns:

```json
{ "byHash": { "<hash>": {"ipv4": "..."} },
  "byName": { "package.branch.repo.owner": {"ipv4": "..."} } }
```

and serves **A records** for `*.hash.garnix.me` and `*.raw.garnix.me` with a **5-second TTL** (SOA names `ns1.garnix.io`; serial = timestamp of last successful fetch). Listen addresses are derived at service start from all non-loopback IPs (`dns/nixos-module.nix`); the binary binds port 53 via `cap_net_bind_service`. Limitations to remember: IPv4/A records only (no AAAA), and `API_ORIGIN` is hardcoded to `https://garnix.io` in the production module.

---

## 10. The frontend

### 10.1 Stack and layout

`frontend/` is a Next.js **14** app (App Router, React 18), with NextUI components, CSS modules (Tailwind is in devDependencies but components don't use it), `ts-pattern`, and Zod. Output mode is `standalone` (a self-contained Node server). Routing mirrors the product:

- `app/login`, `app/login/cb`, `app/logout`, `app/signup/**` — auth flows.
- `app/account/**` — dashboard, access tokens, plans (Stripe), usage, per-org settings.
- `app/repo/[owner]/[repo]`, `app/build/[slug]`, `app/commit/[slug]`, `app/run/[slug]` — CI views.
- `app/modules/configure/**` — the biggest piece of UI: a schema-driven form editor for garnix modules, with preview/reset/open-PR modals and per-type input widgets (`moduleInputs/`).
- `app/garnix-admin/**` — the admin page mentioned in the README; includes the "create a GitHub App" flow used to bootstrap dev environments.

Cross-cutting code: `src/services/` (API clients), `src/store/` (`UserContext`, `ConfigContext`), `src/hooks/` (`useLoading`, `useForm`, `useLogStream`, …), `src/components/` (UI kit + domain components like `buildLog/`, `terminal/`), `src/utils/` (incl. an ANSI parser for log rendering and Plausible analytics). `src/middleware.ts` sets the CSP (allows Stripe, GitHub, Plausible; nonce-based scripts).

### 10.2 Talking to the backend

`src/services/index.ts` exports `fetchFromAPI(schema, method, path, opts)`: every response is validated with a Zod schema and returned as a Result (`{ok: true, data} | {ok: false, error}` with reasons `not-ok` / `server-error` / `schema-invalid`). Auth is cookie-based; `UserProvider` calls `/api/whoami` on mount.

Dev proxying: `next.config.js` rewrites `/api/*` to `GARNIX_SERVER_ORIGIN` when set. `npm run devAgainstVm` sets it to `http://$(nixos-compose ip exampleGarnixServer)` — the standard way to develop the UI against a real backend (README flow).

### 10.3 The schema-drift hazard

**There is no codegen between the Haskell API and the frontend.** Zod schemas in `src/services/*.ts` are written by hand to match the backend's JSON. If you change a backend response, you must update the matching Zod schema, or users get `schema-invalid` errors at runtime. The module-configuration types are the hairiest spot: `services/modules/index.ts` defines a recursive discriminated union (`encryptedSecret | bool | path | str | enum | submodule | attrsOf | listOf | nullOr`, using `z.lazy`), and the page logic assumes a specific top-level shape (`submodule { stackName = attrsOf {...} }` — see `peelOffToplevel`). Treat backend module-schema changes as frontend changes too.

### 10.4 age-wasm

`frontend/age-wasm/` is a small Go program (`main.go`, using `filippo.io/age`) compiled to WebAssembly (`GOOS=js GOARCH=wasm`, optimized with binaryen) that exposes `__garnixAgeEncrypt(publicKey, secret)` to JS. The module-config UI uses it to **encrypt user secrets in the browser** before they're ever sent to the server (`encryptedSecret` fields). Its Nix derivation (`age-wasm/default.nix`) builds the WASM, generates TS bindings, and ships Go's `wasm_exec.js`. The frontend expects it symlinked at `src/age-wasm-compiled/` (the Nix build and dev shell arrange this; Jest mocks `.wasm` imports via `jest-wasm-mock.js`).

### 10.5 Building & packaging

`frontend/default.nix` runs `next build --no-lint`, then splits the result: the standalone server goes to `$out`, static assets to a separate `$assets` output (`public/_next/static`) so they can be served/CDN'd independently. It also symlinks `legal/terms.md` from the `terms-and-conditions` flake input. Nix checks run `knip` (dead code), `lint`, and `test`. Env vars that matter: `GARNIX_SERVER_ORIGIN` (dev proxy), `NEXT_BUILD_ID` (chunk-name cache busting), `ANALYZE=true` (bundle analyzer).

---

## 11. Observability: watchdog, logs, metrics

### 11.1 Watchdog (synthetic monitoring)

`watchdog/` is the second Haskell package: a daemon that continuously exercises the *production* system from the outside and exposes Prometheus metrics. Entry point `watchdog/src/Main.hs` (flags: `--no-daemon` to run once, `--run-check NAME`; env: `PORT` default 5555, `DATA_DIR`, `WATCHDOG_SSH_IDENTITY_FILE`). The checks (`src/Garnix/Watchdog/Checks.hs`):

| Check | What it does | Interval / budget |
|---|---|---|
| `ci_push_to_cache` | Pushes a templated commit (from `watchdog/data/ci/`) to `garnix-watchdog/watchdog-test-repo` branch `ci-check`, then waits for the build output to appear on cache.garnix.io for x86_64-linux, aarch64-linux, and aarch64-darwin | every 5 min / 10 min cutoff |
| `pr_deployments_push` | Pushes to branch `test-pr-1` (templates in `watchdog/data/pr-deployment/`), waits for the deployed server to respond with the expected content at its `garnix.me` URL | hourly / 15 min cutoff |
| `nar_download` | Downloads a known NAR from cache.garnix.io | every 5 min |

Each check exports `watchdog_<name>_error_total`, `_error_gauge`, and `_latency_seconds`. Git operations (`src/Garnix/Watchdog/Github.hs`) **force-push** the test repo — it must stay isolated and writable by the watchdog's SSH key. Alerting rules are *not* in this repo; the watchdog only exposes metrics.

### 11.2 Logs: fluent-bit → OpenSearch

Every host runs fluent-bit (`nix/modules/fluent-bit.nix`) with two pipelines — the systemd journal (index prefix `garnix-system`, daily Logstash-style indices `garnix-system-YYYY.MM.DD`) and nginx JSON access logs (with a Lua throughput filter) — shipping over TLS with basic auth to the OpenSearch cluster. The backend additionally writes *build logs / user-facing logs* to OpenSearch via `OpenSearchReporter` / `UserLogs.hs` (mockable with `OpenSearchMocks`; the dev fluent-bit can also dump to `/tmp/fluent-bit-test-output` via `devModeOutputsToFile`).

OpenSearch itself is configured by `opensearch/nixos-module.nix`: OpenSearch on `[::1]:9200` and Dashboards on `[::1]:5601`, exposed only through an nginx TLS vhost (`opensearch.garnix.io`, `/dashboards`) with basic auth from sops. Cluster options: `isSingleNode` (dev/tests), `heapSize` (default 1 GB; production needs much more — the VM tests give these machines 8 GB), node roles, memory locking. Data under `/opensearch/{node,dashboards,snapshots}`.

### 11.3 Metrics: Prometheus + Grafana

The monitoring host (`nix/modules/monitoring-server.nix`) runs Prometheus (port 2433, 90-day retention) and Grafana (port 2432, behind nginx at monitoring.garnix.io, with the pre-provisioned node-exporter dashboard from `nix/data/grafana-node-exporter-full.json`). Every machine runs `monitoring-client.nix`: a node exporter proxied by nginx with basic auth and ACME certs. **The scrape topology is a static registry**: `nix/modules/monitoring.nix` lists every monitored host (`garnix5`–`9`, `arm-server-0/1`, `hosting-gateway1`, `ns1`, `opensearch1`–`3`, `monitoring`, `db1`, `garnix-server1/2`, `action-runner2`, `macMini1/2`) with per-host scrape flags. The `nodeId` option on each client must match a registry key (it's an enum, so typos fail at eval time). **Adding a machine means adding it to this registry.** The backend also serves its own app metrics (`--metrics-port`, `Monad/Metrics.hs`), and the database machine runs a SQL exporter with business-level queries (build counts, active repos/users).

---

## 12. The Nix layer

Everything builds, tests, and deploys through `flake.nix`.

### 12.1 Inputs and overlays

Inputs: `nixpkgs` (**pinned to `nixos-25.11-small`** — deliberate, for stability), `sops-nix`, `flake-utils`, `treefmt-nix`, `crane` (Rust builds, used by `dns/`), and garnix-io's own `treetop`, `comment`, `cradle`, `terms-and-conditions`.

Two overlays:
1. **Haskell**: GHC **9.6.7** package set with overrides from `nix/packages/` (`generic-random`, `HDBC`, `servant-github-webhook`, `generics-eot`, `iso-deriving`, `github-app`, `github-webhooks`, `oauth2-simple`, plus `cradle` and the `garnix` package itself via `nix/packages/garnix.nix`). Bumping GHC or nixpkgs means re-validating all eight overrides.
2. **OpenSearch**: a patched `opensearch` and a custom `opensearch-dashboards` package (`nix/packages/opensearch-dashboards/`), working around nixpkgs issue #319323.

Outputs are namespaced per area: `packages.backend_*`, `apps.examples_spinUpVms`, `checks.backend_*` / frontend / age-wasm checks, `formatter` (treefmt via `nix/treefmt.nix`), `devShells.default`, and `nixosConfigurations` from `examples/`.

### 12.2 NixOS modules — how a garnix machine is composed

`nix/modules/default.nix` is the all-in-one import used by every machine; per-machine config then toggles `garnix.*` options. It pulls in:

- **Service modules from their own directories**: `backend/nixos-module.nix` (the garnix server: systemd service, sops secret mounts, env wiring), `opensearch/nixos-module.nix`. (The hosting-gateway, dns, and watchdog modules live in their directories too and are used by the relevant machines.)
- **`common.nix`** — operator tool belt (ripgrep, htop, tcpdump, …), Nix settings (flakes + recursive-nix, `cache.garnix.io` substituter via `garnix.useGarnixCache`, auto-GC keep-30d).
- **`linux-common.nix`** — systemd-networkd static dual-stack networking, Quad9 DNS, OpenSSH (key-only, tuned limits), fail2ban, nginx defaults, sops age keys derived from the SSH host key, systemd-boot generation limit, and a watchdog timer that kills orphaned `nix-daemon` processes (3-hour limit) — important on builders.
- **`database.nix`** — PostgreSQL **18** with mandatory SSL (`verify-full`; snakeoil certs in dev, ACME in prod), port 9178, CIDR allow-list, sqitch migrations, 6-hourly zstd backups, ZFS auto-snapshots, and the Prometheus SQL exporter.
- **`dev-mode.nix`** — the switch that makes all of the above run in VMs: snakeoil certs instead of ACME, test SSH host key (so the committed dev age key works), reduced OpenSearch heap, forced local database on the example server.
- **`fluent-bit.nix`**, **`monitoring-client.nix`**, **`monitoring.nix`** — §11.
- **`custom-gc.nix`** — disk-pressure-aware Nix GC (`targetPercent`/`upperLimitPercent`, generation retention, optional `nix-heuristic-gc`, an `isBuilder` mode that waits for builds to drain).

Not in the default import but available: `monitoring-server.nix` (the Grafana/Prometheus host) and `action-runner.nix` (sandboxed user-action runners: rootless podman with crun/libkrun VM isolation, or bubblewrap + slirp4netns).

### 12.3 VM tests

`nix/tests/default.nix` builds NixOS VM tests (`nixpkgs.lib.nixos.runTest`, VMs sized 2 cores / 6 GB) in two flavors: per-service tests (`database`, `garnixServer`, `opensearch`, `fluent-bit`, `monitoring-node`, `monitoring-server`, `hosting-gateway`, fail2ban) and per-production-machine tests generated from the machine definitions (garnix-server1, ns1, db1, opensearch1–3, arm servers on aarch64, …). They assert things like "no failed systemd units", "GC timers enabled", and service-specific behavior (the `garnixServer` test does HTTP checks including a JWT login; the `ns1` test checks DNS binds on all addresses). These run as flake checks — i.e., in garnix's own CI.

### 12.4 The local dev deployment (`examples/`)

`examples/example-multi-server-deployment.nix` defines three `nixosConfigurations` — `exampleGarnixServer` (backend + frontend + local DB), `exampleDb`, `exampleOpenSearch` — each importing `nix/modules` with dev-mode on. `nix run -L .#examples_spinUpVms` boots them with [nixos-compose](https://github.com/garnix-io/nixos-compose) (the README's quick-start). This is the closest thing to production you can run on a laptop.

---

## 13. Secrets management

Two regimes, one format:

**Dev**: `secrets/dev.yaml` is sops-encrypted with a single age key whose *private half is committed* at `nix/data/ssh-key-for-local-dev-secrets` — deliberately, so dev VMs can decrypt; obviously never reuse it for anything real. `.sops.yaml` restricts the rule to `secrets/dev.yaml`. The `withSecrets` wrapper (`nix/packages/withSecrets.nix`, in the dev shell) decrypts the file and exports ~20 environment variables — GitHub App credentials (`GITHUB_APP_ID`, client id/secret, webhook secret, app private key), JWT key, Stripe keys, S3 cache credentials, Hetzner token, OpenSearch credentials, cache signing keys, and several SSH keys (written to temp files, removed on exit). A `personal-dev.sh` file, if present, can override values locally. `just server` runs the backend under `withSecrets`; the README's GitHub-App bootstrap flow (admin page → "Submit to GitHub" → `sops edit secrets/dev.yaml`) fills in the GitHub values.

**Prod**: sops-nix. Each machine's age key is derived from its SSH host key (`linux-common.nix`); `backend/nixos-module.nix` declares `sops.secrets.*` entries that mount each secret as a root-owned file (mode 0400/0440, owner `garnix`) under `/run/secrets/`, which is exactly where the backend's startup looks when env vars are absent (§3.1).

Separately, **user secrets** (module config values typed `encryptedSecret`) are age-encrypted *in the browser* via age-wasm (§10.4) and stored encrypted (`repo_secrets`/`action_secrets` tables; key material is the `repo-secrets-key` secret). The backend also scrubs secrets from build logs (`BuildLogs.hs`).

---

## 14. Developer workflows

### 14.1 The Haskell loop

```bash
just watch        # ghcid: cabal repl test:spec, reruns ':main' on save
just watch-fast   # same, but --skip @slow
just watch -- --match "some spec"   # extra args go to hspec
```

ghcid runs with `--allow-eval` and restarts on `garnix.cabal` changes. The test suite (`backend/test/spec/`) is hspec with:

- **Unit specs** per module (`Garnix/*Spec.hs`) and **integration specs** (`Integration/*.hs`).
- **Tags**: `@slow` (skipped by `watch-fast`; e.g., `DeploySpec`, `StripeLibSpec`, `Hosting.ServerPoolSpec`) and `@skip-ci` (e.g., `Integration.FlakesSpec`, which builds real flakes).
- **Golden tests** (`hspec-golden`) under `backend/.golden/` — currently the `garnix.yaml` JSON schema (`ConfigSchemaSpec`) and host/Traefik configurations (`HostSpec`). If you intentionally change these outputs, regenerate the golden files; review the diff like an API change, because it is one.
- **Test helpers** in `test/spec/TestHelpers/` and `Garnix.TestHelpers*`: `withTestEnvironment` (isolated `Env` with mocks), fake `GithubInterface`, `HetznerMock`, `WithServer`.

Remember `postgresql-typed`: compiling tests needs a migrated local database (`db new` from the dev shell).

### 14.2 Running the stack locally

- **Backend only**: `just server` — runs on port 8017 (monitoring 8018, metrics 8019) with `DevApi`, `OpenSearchMocks`, `StripeMocks`, `CacheUploadMocks` enabled and secrets injected by `withSecrets`.
- **Full system**: `nix run -L .#examples_spinUpVms`, then `nixos-compose tap` / `status`; browse to the `exampleGarnixServer` IP. Admin tasks at `/garnix-admin`. Submit a test build with the `curl` shown in the README.
- **Frontend**: `cd frontend && npm run dev` (against VMs: `npm run devAgainstVm`). Tests `npm test`; also `lint`, `typecheck`, `knip`.

### 14.3 Formatting and docs

`nix fmt` runs treefmt (`nix/treefmt.nix`). `just docs-infrastructure-generate` renders `docs/infrastructure.d2` with d2 — note the `.d2` source is not currently committed, so this recipe is aspirational until someone (re)creates it.

---

## 15. Dogfooding: how garnix builds itself

There are no GitHub Actions workflows. The repo's own `garnix.yaml` is the CI config:

```yaml
builds:
  include:
    - "*.x86_64-linux.*"                  # all per-system flake outputs (incl. VM tests as checks)
    - defaultPackage.x86_64-linux
    - nixosConfigurations.*               # the example machines must build
    - "checks.aarch64-darwin.macMini1"    # darwin checks on the two Mac minis
    - "checks.aarch64-darwin.macMini2"
servers:
  - configuration: website-pr-qa
    deployment:
      type: on-pull-request               # PR preview deployments of the website
actions:
  - on: push
    run: backend_specs                    # the backend test suite, as a garnix action
    sandboxType: shared-resources
```

Practical upshots: a change to the flake's check set changes what CI runs; the backend test suite runs as a garnix *action* (`backend_specs`); PRs get a deployed preview (`website-pr-qa`); and a regression in garnix itself can break garnix's own CI — when debugging "CI is down", remember the system under test is also the test runner, and the watchdog (§11.1) is the independent observer.

---

## 16. The gotcha index

A flat list of the sharp edges documented above, for quick reference:

**Backend**
- Builds are in-process: restarting/deploying the backend abandons in-flight builds.
- New external side effects must be wired through `EnvMocks`/`mockable`, or tests can't reach them.
- Two unrelated flag systems: `TestFeature` (CLI `--enable`) vs. DB `feature_flags` (percentage rollouts).
- Compile needs a live migrated Postgres (`postgresql-typed`).
- GitHub check updates are debounced ~15 s — "logs lag on GitHub" is usually this, not a bug.
- Module publishing is hard-restricted to the garnix-io org, main branch.
- Fair pools (`nixEvalPool`/`s3UploadPool`/`fodCheckPool`) are the choke points when "everything is queued".

**Frontend**
- No API codegen: backend JSON changes require manual Zod schema updates (`src/services/`), else runtime `schema-invalid`.
- The module-config editor's `peelOffToplevel` assumes a specific schema shape; backend module-schema changes break it.
- Build needs the `src/age-wasm-compiled/` and `legal/terms.md` symlinks (Nix provides them).
- Mostly `"use client"` pages; no static generation; standalone output with split static assets.

**Hosting**
- Heartbeats keep VMs alive; the heartbeat endpoint URL is generated by the *backend* into Traefik config.
- Traefik plugin path is exact and load-bearing.
- DNS: 5 s TTL, A records only, `API_ORIGIN` hardcoded in the prod module.
- on-demand-resolver caches the domain list for 10 s and serves stale data on backend errors.

**Watchdog**
- Force-pushes `garnix-watchdog/watchdog-test-repo`; keep that repo isolated, writable, and don't reuse it.
- `DATA_DIR` is baked in via Nix; histogram buckets are hardcoded per check.
- Exposes metrics only; alert rules live outside this repo.

**Nix / deployment**
- nixpkgs pinned to `nixos-25.11-small`; GHC pinned to 9.6.7 with 8 Haskell overrides — bump together, test everything.
- `monitoring.nix` is a static host registry; new machines must be added there (the `nodeId` enum catches typos).
- `dev-mode.enable` cascades (certs, heap, DB locality) — don't enable it anywhere near production.
- Postgres is SSL-mandatory even in dev (snakeoil); port 9178.
- OpenSearch wants ≥8 GB RAM; single-node mode is a distinct discovery configuration.
- The custom GC and nix-daemon-reaper timers are what keep builders healthy; check them before blaming Nix.
- `cache.garnix.io` is a default substituter — fully offline builds will stall without disabling it.

**Secrets**
- The age key in `nix/data/` is intentionally public — dev only, never reuse.
- `withSecrets` exports ~20 vars; a missing one tends to fail cryptically at startup.
- `secrets/dev.yaml` is the only sops-managed file per `.sops.yaml`.

---

*This book was generated from a survey of the repository as of commit `8f8da68` (June 2026). The deeper sources of truth are, as always: `flake.nix`, `backend/src/Garnix/`, `sql/deploy/init.sql`, and the NixOS modules next to each service. When this book and the code disagree, the code wins — then please fix the book.*
