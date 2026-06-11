# book.md — working notes

Goal: a detailed maintainer-oriented book in `./book.md`. Audience: maintainers of garnix CI.

## Status

1. [x] Survey top level (README, justfile, cabal.project).
2. [x] Parallel exploration via 5 Explore agents (backend, frontend, nix, aux services, sql/secrets/workflow).
3. [x] Spot-verified agent claims (backend/src module list, dns Cargo.toml/hickory-server, nix/modules & packages listing, pgSQL quasiquoter in DB.hs).
4. [x] Final outline below.
5. [x] Write book.md.
6. [x] Final consistency pass.

## Condensed findings

### Backend (Haskell, `backend/`, package `garnix`)
- Servant (generic record routes, `Garnix.API.WholeAPI`), postgresql-typed (`[pgSQL|...|]` compile-time-checked SQL), custom `M` monad (Reader Env + error handling + ForkT resource tracking) in `Garnix.Monad`.
- Executables: `server` (exe/Server.hs → Garnix.run), `convert-hashids`, `generate-yaml-config-docs`. Test suite `spec` (hspec, golden via `.golden/`, tags `@slow`, `@skip-ci`).
- Build flow: GhWebhooks → Orchestrator (handleCommit/handlePullRequest/handleRerun) → Build.buildFlake (async Promise) → Checkout → Evaluation (nix eval, nixEvalPool fair queue per repo owner) → Package.doBuild (nix build, FOD check) → S3Cache.upload (xz nar, sign, s3UploadPool) → DB + GithubReporter (debounced check updates) + OpenSearchReporter.
- TestFeature flags via `--enable`: DevApi, OpenSearchMocks, StripeMocks, CacheUploadMocks, FodCheckMocks. Mocks wired with `mockable #fieldMock` against `EnvMocks` in Env.
- Pools (Garnix.Monad.Pool FairQSem): nixEvalPool 50/owner-keyed, s3UploadPool 100/owner-keyed, fodCheckPool 20/global.
- Hosting: Hosting/Deploy.hs (rolloutNewServerVersion, stopUnusedServers every 5 min), ServerPool (Hetzner tiers I2x4..I16x32), HetznerInterface.
- Other: Entitlements (plan limits), StripeLib, Access (permissions), YamlConfig (garnix.yaml parsing), BuildLogs (secret-filtering), FeatureFlags (DB percentage rollouts, cached), Request (retry policies).

### Frontend (Next.js 14 App Router, `frontend/`)
- NextUI, CSS modules, Zod-validated `fetchFromAPI` wrapper (src/services/index.ts) returning Result type; no codegen from backend — Zod schemas hand-maintained (drift risk).
- Context-based state (userContext, configContext). Hooks: useLoading, useForm, useLogStream.
- age-wasm/: Go + filippo.io/age compiled to WASM (GOOS=js), wasm-opt'ed, TS bindings; client-side secret encryption for module configs (`encryptedSecret` schema type).
- Auth: GitHub OAuth via backend /api/login → /login/cb; session = cookie; whoami on mount. login-target-page in localStorage.
- Build: `output: "standalone"`; nix default.nix splits standalone runtime ($out) from static assets ($assets) for CDN; symlinks needed: src/age-wasm-compiled/, legal/terms.md (from terms-and-conditions flake input). GARNIX_SERVER_ORIGIN drives dev proxy rewrites; `devAgainstVm` uses nixos-compose ip.
- Tests: jest (jsdom, wasm mock); knip for dead code; CSP middleware in src/middleware.ts.

### Nix (`flake.nix`, `nix/`)
- Inputs: nixpkgs nixos-25.11-small, sops-nix, flake-utils, treetop, crane, comment, cradle, treefmt-nix, terms-and-conditions.
- Overlays: haskell ghc967 + 8 package overrides (nix/packages/*.nix); opensearch-dashboards patch.
- nix/modules/default.nix imports: backend/nixos-module.nix, opensearch/nixos-module.nix, common, custom-gc, database (Postgres 18, SSL, sqitch, exporter, backups, ZFS snapshots), dev-mode (snakeoil certs, overrides), fluent-bit (journal+nginx → OpenSearch), linux-common (networkd, SSH, fail2ban, nix-daemon cleanup), monitoring-client, monitoring (host registry: garnix5-9, arm-server-0/1, hosting-gateway1, ns1, opensearch1-3, monitoring, db1, garnix-server1/2, action-runner2, macMini1/2), sops. monitoring-server.nix (Grafana/Prometheus) and action-runner.nix (podman+libkrun / bubblewrap sandboxes) not in default import.
- nix/tests: runTest VM tests per service + per machine. nix/data: grafana dashboard JSON, dev-only SSH age key.
- examples/: example-multi-server-deployment.nix → exampleGarnixServer, exampleDb, exampleOpenSearch; spinUpVms via nixos-compose.

### Aux services
- hosting-gateway: Caddy (TLS, on-demand certs, ask → on-demand-resolver TS service :8081, validates against /api/hosts/on-demand-resolver + CNAME check) + Traefik (routes from /api/hosts/traefik, poll 5s) + heartbeatmiddleware Go Traefik plugin (collects Host headers, POSTs /api/hosts/heartbeat every 30s → keeps VMs alive).
- dns/: Rust, hickory-server; polls /api/hosts/dns every 5s; serves A records for *.hash.garnix.me and *.raw.garnix.me; TTL 5s; SOA ns1.garnix.io.
- watchdog/: Haskell synthetic monitoring. Checks: ci_push_to_cache (push to garnix-watchdog/watchdog-test-repo, wait for cache.garnix.io, 3 systems, 5 min), pr_deployments_push (hourly), nar_download (5 min). Prometheus metrics watchdog_*_{error_total,error_gauge,latency_seconds}. Force-pushes test repo.
- opensearch/: nixos-module only; OpenSearch+Dashboards behind nginx basic auth at opensearch.garnix.io; fluent-bit pushes garnix-system-YYYY.MM.DD indices.

### SQL / secrets / workflow
- sqitch (sql/sqitch.conf, sqitch.plan single `init` change). init.sql: enums (build_status, system, subscription_type...), tables: builds, commits, runs, servers, users, modules, products, repo_config, installations, cache_store_hashes(+tags), repo_secrets, action_secrets, access_tokens, internal_access_tokens, server_pool, heartbeat, feature_flags, verified_fods, waitlist. sql/queries/*.sql = analytics. local-fixtures.sql dev seed. nix/packages/db.nix = `db new|copy|clear|backup` helper; migrate.nix wraps sqitchPg.
- secrets/dev.yaml sops/age-encrypted (key in nix/data — dev only!). withSecrets.nix decrypts → ~20 env vars; personal-dev.sh override hook.
- garnix.yaml: dogfooding — builds x86_64-linux + nixosConfigurations + macMini darwin checks; website-pr-qa server on PR; backend_specs action on push (sandboxType shared-resources). No .github/workflows.
- justfile: list, watch, watch-fast (--skip @slow), _watch (ghcid cabal repl test:spec --allow-eval), server (mocks + withSecrets, ports 8017/8018/8019), docs-infrastructure-generate[-watch] (d2; docs/infrastructure.d2 not committed yet).
- LICENSE BSD-3, copyright 2026 garnix, Co.

## Book chapter map (as written)

1. Introduction & repo map
2. System architecture (Mermaid context diagram)
3. Backend: anatomy
4. Backend: life of a build (sequence diagram)
5. Backend: concurrency & reliability machinery
6. HTTP API surface
7. Database (schema ER-ish diagram, sqitch)
8. Binary cache & secrets-in-builds
9. Hosting subsystem (deploy flow, gateway, dns, heartbeat lifecycle diagram)
10. Frontend
11. Watchdog & observability (fluent-bit, opensearch, prometheus/grafana)
12. Nix layer: flake, modules, packages, VM tests
13. Secrets management
14. Developer workflows (just, ghcid, VMs, db helper, golden tests)
15. Dogfooding: garnix.yaml
16. Maintainer's gotcha index
