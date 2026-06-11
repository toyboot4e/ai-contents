# The ccusage Maintainer's Book

*A field guide to the ccusage repository: architecture, toolchain, and operations.*

> Generated June 2026, against monorepo version 20.0.11. Verify details against the
> current tree before acting on them — this book describes mechanisms and intent,
> but the code is always the source of truth.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Repository Map](#2-repository-map)
3. [The Toolchain: Nix, direnv, just, pnpm](#3-the-toolchain-nix-direnv-just-pnpm)
4. [The Rust Implementation](#4-the-rust-implementation)
5. [The Pricing Pipeline](#5-the-pricing-pipeline)
6. [TypeScript and npm Distribution](#6-typescript-and-npm-distribution)
7. [Agent Data Sources](#7-agent-data-sources)
8. [Configuration and the JSON Schema](#8-configuration-and-the-json-schema)
9. [Testing](#9-testing)
10. [Continuous Integration](#10-continuous-integration)
11. [Release Engineering](#11-release-engineering)
12. [The Documentation Site](#12-the-documentation-site)
13. [Repo-Local Agent Skills](#13-repo-local-agent-skills)
14. [Contribution Gates and Community Policy](#14-contribution-gates-and-community-policy)
15. [Maintenance Playbooks](#15-maintenance-playbooks)
16. [Appendix: Root File Reference](#16-appendix-root-file-reference)

---

## 1. Introduction

### What ccusage is

`ccusage` is a CLI that analyzes local usage logs written by AI coding agents —
Claude Code first and foremost, plus fourteen other sources (Codex, OpenCode, Amp,
Droid, Codebuff, Hermes, pi, Goose, Kilo, Copilot, Gemini, Kimi, Qwen, OpenClaw) —
and reports token counts and estimated USD costs as tables or JSON. It runs entirely
offline against files already on the user's disk; the only network access is an
optional refresh of model pricing data.

Users invoke it as `npx ccusage` / `bunx ccusage` (or via Nix), with report
subcommands such as `daily`, `weekly`, `monthly`, `session`, `blocks`, and
`statusline`, and per-agent subcommands such as `ccusage codex daily`.

### The two-language reality

The most important fact for a maintainer: **the production CLI is Rust**, living
under `rust/crates/ccusage`. The project began as a TypeScript CLI; today the
TypeScript that remains exists for three reasons only:

1. **npm distribution** — `apps/ccusage` publishes a tiny Node launcher that
   resolves and spawns a prebuilt Rust binary shipped in platform-specific
   optional dependencies.
2. **Tooling and scripts** — benchmark harnesses, fixture generators, package
   validation scripts, all run with Bun.
3. **The docs site** — a VitePress app under `docs/`.

When you add runtime behavior, it goes in Rust. The repo's `AGENTS.md` states this
explicitly: *"The production CLI is Rust-first under `rust/crates/ccusage`. Put new
runtime behavior there unless the work is specifically about npm packaging,
generated schemas, docs tooling, or benchmark scripts."*

A second invariant worth internalizing early: the canonical user-facing command is
`ccusage` with agent *subcommands* (`ccusage codex`, `ccusage amp`, ...). The old
standalone wrapper packages (`ccusage-codex` etc.) were removed and must not be
re-promoted in docs, tests, or features.

### Repo philosophy in one paragraph

Everything reproducible flows through **Nix**: the dev shell, formatters, linters,
git hooks, release binaries, coverage builds, even the pricing data snapshots are
pinned as flake inputs. **`just`** is the single human entry point that routes to
either the pnpm workspace or the Nix flake. **pnpm** governs the JS workspace with
strict catalogs and supply-chain hardening. The result is that "works on my
machine" and "works in CI" are the same machine, byte for byte.

---

## 2. Repository Map

```
ccusage/
├── flake.nix, flake.lock        # Nix flake: dev shell, checks, packages, pricing inputs
├── nix/                         # Flake modules + pricing generation scripts
├── default.nix, package.nix     # Non-flake entry → Rust binary build (crane)
├── justfile                     # Root task runner; mods: ccusage, docs, rust
├── package.json                 # Private monorepo root (v20.0.11, pnpm-only)
├── pnpm-workspace.yaml          # Workspaces + dependency catalogs + security policy
├── bump.config.ts               # bumpp hook: syncs Rust crate versions on release
├── vitest.config.ts             # Aggregates every package's Vitest project
├── rust-toolchain.toml          # Rust 1.85.1 (clippy, llvm-tools-preview, rustfmt)
├── .cargo/config.toml           # SQLite feature trimming for binary size
├── .envrc                       # direnv → `use flake`
├── AGENTS.md  (CLAUDE.md →)     # Agent/maintainer routing rules
├── .agents/skills/              # Source of repo-local skills (17)
├── .claude/skills/              # GENERATED from .agents/skills by the Nix shell hook
│
├── apps/
│   └── ccusage/                 # npm package `ccusage`: launcher + scripts + schema
├── packages/
│   ├── ccusage-darwin-arm64/    # @ccusage/ccusage-* platform binary packages (×6)
│   ├── ccusage-darwin-x64/
│   ├── ccusage-linux-arm64/
│   ├── ccusage-linux-x64/
│   ├── ccusage-win32-arm64/
│   └── ccusage-win32-x64/
├── rust/
│   ├── Cargo.toml               # Workspace + aggressive size-optimized release profile
│   ├── justfile                 # `just rust::test`
│   └── crates/
│       ├── ccusage/             # Main binary + business logic + adapters
│       ├── ccusage-cli/         # Argument parsing, CLI types, help text
│       ├── ccusage-terminal/    # ANSI table rendering, width handling
│       └── ccusage-test-support/# Fixture helpers (fs_fixture! macro)
├── docs/                        # VitePress site → ccusage.com (Cloudflare)
└── .github/
    ├── workflows/               # 9 workflows (see §10)
    └── actions/                 # 9 composite actions (Nix setup, platform builds…)
```

Symlinks to know about:

| Link | Target | Why |
|---|---|---|
| `README.md` | `apps/ccusage/README.md` | One README serves repo and npm package |
| `LICENSE` | `apps/ccusage/LICENSE` | Same |
| `CLAUDE.md` | `AGENTS.md` | One instruction file for all agents |
| `.claude/skills/*` | Nix store paths | Generated; never edit by hand |

Generated-but-committed artifacts (regenerate, don't hand-edit):

- `apps/ccusage/config-schema.json` — from Rust `schemars` types (`just schema`); drift is a CI failure.
- `rust/crates/ccusage/src/models-dev-pricing.json` — from the pinned `models-dev` flake input (`just gen-models-dev-pricing`).
- `docs/public/config-schema.json` — copied from `apps/ccusage` during docs build.

---

## 3. The Toolchain: Nix, direnv, just, pnpm

This chapter is the heart of the book for a new maintainer. The toolchain is
unusual and deliberate; once you understand the flake, everything else follows.

### 3.1 The big picture

```mermaid
graph TD
    direnv[".envrc (direnv)"] -->|use flake| shell["Nix dev shell"]
    shell -->|provides| tools["rust 1.85.1 · node · bun · pnpm · just · tsgo<br/>treefmt · oxlint/oxfmt · gitleaks · gh · rg/fd/jq …"]
    shell -->|shellHook| pnpmi["pnpm install (if lock stale)"]
    shell -->|shellHook| skills["sync-agent-skills → .claude/skills"]
    just["justfile (single entry point)"] --> pnpmw["pnpm workspace<br/>(vitest, tsdown, vitepress)"]
    just --> flake["Nix flake<br/>(fmt, checks, schema, pricing)"]
    just --> cargo["cargo (via rust/justfile)"]
    flake --> pkgs["packages: ccusage · ccusage-static<br/>ccusage-coverage · models-dev-pricing"]
    flake --> checks["checks: clippy · rustfmt · oxlint ·<br/>gitleaks · schema drift · config example"]
    flake --> hooks["git hooks (prek): pre-commit / pre-push"]
```

### 3.2 The Nix flake

`flake.nix` is intentionally tiny: it declares inputs and imports eight modules
from `nix/`. It is built on **flake-parts**, supporting `x86_64-linux`,
`aarch64-linux`, `x86_64-darwin`, `aarch64-darwin`.

**Inputs:**

| Input | Kind | Purpose |
|---|---|---|
| `nixpkgs` | flake (unstable) | All tools and libraries |
| `crane` | flake | Rust builds in Nix with dependency-layer caching |
| `flake-parts` | flake | Module system for flake outputs |
| `rust-overlay` | flake | Provides the exact toolchain from `rust-toolchain.toml` |
| `treefmt-nix` | flake | Unified formatter wrapper (`nix fmt`) |
| `git-hooks` | flake | cachix/git-hooks.nix → pre-commit/pre-push hooks |
| `agent-skills` | flake | Kyure-A/agent-skills-nix → builds `.claude/skills` |
| `nix-filter` | flake | Source filtering so unrelated edits don't rebuild Rust |
| `litellm` | **non-flake pin** | BerriAI/litellm — source of the embedded pricing snapshot |
| `models-dev` | **non-flake pin** | anomalyco/models.dev — fallback pricing catalog |

The last two are the unusual ones: **pricing data is pinned in `flake.lock`** like
any other dependency. Updating model prices is `nix flake update litellm` — a
one-line lockfile diff, reproducible everywhere. See §5.

**Modules in `nix/`:**

| File | Provides |
|---|---|
| `dev-shell.nix` | The dev shell (see below) |
| `packages.nix` | `packages.ccusage` (crane build of the Rust binary), `packages.models-dev-pricing` (via `callPackage` of `models-dev-pricing.nix`), the `generate-schema` app |
| `static-package.nix` | `packages.ccusage-static` — musl cross-builds on Linux (x86_64/aarch64), validated to have no `PT_INTERP` header (truly static) |
| `coverage.nix` | `packages.ccusage-coverage` — cargo-llvm-cov via crane, emits Cobertura XML; sets `TZDIR` and a fake `HOME` so timezone- and Claude-dir-dependent tests pass in the sandbox |
| `checks.nix` | `nix flake check` members: clippy (`-D warnings`), `cargo fmt` check, oxlint, gitleaks, **config-schema drift check**, `ccusage.example.json` validation |
| `treefmt.nix` | Formatter pipeline: deadnix → statix → nixfmt → oxfmt → actionlint → zizmor → oxlint → rustfmt → schema-gen (priority-ordered) |
| `git-hooks.nix` | prek-managed hooks (see §3.6) |
| `agent-skills.nix` | Discovers `.agents/skills/`, bundles them, exposes `sync-agent-skills` which the shellHook runs to populate `.claude/skills` |
| `models-dev-pricing.nix` | `runCommand` derivation running `models-dev-gen.ts` with Bun to produce a compacted pricing JSON from the pinned `models-dev` input (vendors `remeda`/`zod` via `fetchurl` so the build is network-free) |

`models-dev-pricing.nix` is *not* a flake-parts module — it's imported via
`pkgs.callPackage` from `packages.nix`. `default.nix`/`package.nix` at the root
are a thin non-flake entry to the same Rust package build (useful for `nix-build`
consumers and nixpkgs-style packaging).

**Key detail of `packages.nix`:** the build sets `CCUSAGE_PRICING_JSON_PATH` to
the litellm input's pricing JSON, so the Rust `build.rs` reads the *pinned*
snapshot rather than hitting the network (see §5). It also splits dependency
compilation into a `depsOnly` derivation keyed only on `Cargo.lock`, so source
edits reuse the dependency layer. On macOS, a post-install hook verifies the
produced binary links no `/nix/store` dylibs (a binary that did would break on
end-user machines).

### 3.3 The dev shell and direnv

`.envrc`:

```bash
if has nix; then
  watch_file pnpm-lock.yaml
  watch_file pnpm-workspace.yaml
  watch_file flake.nix
  watch_file flake.lock
  watch_file rust-toolchain.toml
  watch_dir nix
  use flake
fi
```

`direnv allow` once, and the shell reloads automatically whenever any toolchain
input changes. The first thing to tell a new contributor: **run `direnv allow`**
(this is also in `AGENTS.md`).

The shell (`nix/dev-shell.nix`) provides, among other things:

- **Runtimes:** Node.js, Bun, pnpm — all from nixpkgs. As of commit `42e5b16`,
  Node and Bun come from Nix rather than being pnpm-managed; `package.json`'s
  `packageManager: pnpm@11.1.1` still pins the pnpm version for non-Nix consumers.
- **Rust:** toolchain 1.85.1 via rust-overlay (reads `rust-toolchain.toml`), plus
  `cargo-edit` (provides `cargo set-version`, used by releases), `cargo-insta`
  (snapshot review), `cargo-llvm-cov`, `mold` (Linux fast linker), Apple SDK 15 /
  `libiconv` on Darwin.
- **Formatters/linters:** treefmt wrapper, nixfmt, deadnix, statix, oxfmt, oxlint,
  rustfmt, typos + typos-lsp, actionlint, zizmor.
- **TypeScript:** `typescript-go` (`tsgo`) — typechecking uses the Go-based
  compiler, not `tsc`.
- **Utilities the skills expect:** `rg`, `fd`, `fzf`, `delta`, `dust`, `jq`, `gh`,
  `hyperfine`, `similarity`, `ast-grep`, `gitleaks`, `renovate`, `prek`.

The **shellHook** does two things on every shell entry: runs `pnpm install` if the
lockfile is newer than `node_modules`, and runs `sync-agent-skills` to regenerate
`.claude/skills` from `.agents/skills` (see §13).

If a tool would be repeatedly useful for agent work and is missing, the policy is
to **add it to `flake.nix`** (i.e., the dev shell), not to install it ad hoc.

### 3.4 just — the single entry point

`just --list` is always the answer to "how do I do X here". The root `justfile`
imports three modules:

```just
mod ccusage 'apps/ccusage'   # build (pnpm run build), typecheck (tsgo)
mod docs                     # build, dev, preview, typecheck
mod rust                     # test (cargo test --workspace)
```

Root recipes and their routing:

| Recipe | What it runs | Routed to |
|---|---|---|
| `build` | `ccusage::build docs::build` | pnpm |
| `typecheck` | `ccusage::typecheck docs::typecheck` | tsgo (dev shell) |
| `test` | `rust::test` + `test-vitest`, **in parallel** | cargo + pnpm |
| `test-vitest` | `TZ=UTC pnpm exec vitest run` | pnpm |
| `fmt` | `nix fmt` (treefmt) | Nix |
| `check` | `typecheck` + `nix flake check` | tsgo + Nix |
| `schema` | `nix run .#generate-schema` | Nix |
| `update-litellm-pricing` | `nix flake update litellm` + `just check` | Nix |
| `gen-models-dev-pricing` | `nix build .#models-dev-pricing` → copy into Rust src → `nix fmt` | Nix |
| `update-models-dev-pricing` | flake update + regen + check | Nix |
| `release` | typecheck + build, `pnpm bumpp -r`, then restore package.json files | pnpm (§11) |
| `generate-large-fixture` | Bun fixture generator for perf comparisons | Bun |

The routing policy (documented in the justfile header): repo-global tools that the
Nix shell provides (`cargo`, `tsgo`, `nix`) are invoked directly; package-scoped
node binaries (`vitest`, `vitepress`, `tsdown`) go through pnpm; `build` is
delegated as `pnpm run build` because npm's `prepack` invokes that script by name.

### 3.5 pnpm workspace and catalogs

`pnpm-workspace.yaml` defines workspaces (`apps/*`, `docs`, `packages/*`) and —
critically — **catalogs** in strict mode. Every dependency version lives in a
named catalog; package.json files reference `"catalog:release"` etc. Catalogs in
use: `build` (tsdown, @oxc-project/runtime, unplugin-macros, unplugin-unused),
`docs` (vitepress 2.0.0-alpha.x + plugins), `lint` (publint), `release` (bumpp,
changelogithub, clean-pkg-json, pkg-pr-new), `runtime` (gunshi, valibot,
ansi-escapes, …, used by *scripts*, not shipped code), `testing` (vitest, mitata,
fs-fixture), `types`.

Supply-chain hardening settings worth knowing:

- `strictDepBuilds: true`, `blockExoticSubdeps: true` — postinstall scripts only
  for an explicit `allowBuilds` list (esbuild, sharp, sqlite3, workerd).
- `minimumReleaseAge: 2880` — npm packages must be ≥48 h old before pnpm will
  install a new version (mitigates hijacked-release attacks).
- `trustPolicy: no-downgrade`.
- Root `preinstall: npx only-allow pnpm` — npm/yarn installs fail fast.

Dependency policy from `AGENTS.md`: **runtime libraries for bundled packages go in
`devDependencies`** — because everything that ships is either bundled by tsdown or
compiled Rust, nothing needs to be a production dependency. The published
`ccusage` package has zero `dependencies`.

### 3.6 Formatting, linting, hooks

- `just fmt` = `nix fmt` = treefmt running the §3.2 pipeline over the whole tree.
  Run it after changes; CI and pre-push enforce `--fail-on-change`.
- Git hooks are managed by `nix/git-hooks.nix` via **prek** (a parallel
  pre-commit runner), installed by the dev shell:
  - **pre-commit:** renovate-config-validator, treefmt (`--no-cache`), gitleaks
    on staged changes.
  - **pre-push:** treefmt `--fail-on-change`, gitleaks full detect, oxlint on
    JS/TS, clippy on Rust, `vitest related` for touched TS, `cargo test` for
    touched Rust.
- Spelling: `typos` with `typos.toml` (supports `spellchecker:off/on` directives).
- Secrets: `.gitleaks.toml` (allowlists `pnpm-lock.yaml`).

Because hooks cover so much, `AGENTS.md` tells agents to rely on hooks/CI for
covered checks and run `just typecheck` / `just test` manually only when the
change touches behavior, types, or files hooks won't see.

---

## 4. The Rust Implementation

### 4.1 Workspace layout

`rust/Cargo.toml` defines four crates:

| Crate | Role | Notable deps |
|---|---|---|
| `ccusage` | Main binary + all business logic; second binary `generate-config-schema` | jiff, schemars, serde_json, sqlite, ureq, phf, smallvec, compact_str, rustc-hash |
| `ccusage-cli` | Argument parsing, command/flag types, help text. Zero production deps; arguments are tokenized with `lexopt`-style hand parsing | insta (dev) |
| `ccusage-terminal` | ANSI table rendering: alignment, width measurement, truncation, compact layouts | terminal_size, unicode-width |
| `ccusage-test-support` | Test fixtures: `Fixture` wrapper over assert_fs, `fs_fixture!` macro (not published) | assert_fs |

The release profile is tuned hard for size:

```toml
[profile.release]
codegen-units = 1
lto = "fat"
opt-level = "z"
panic = "abort"
strip = "symbols"

[profile.release.package."*"]
opt-level = "s"
```

Additional size measures: `.cargo/config.toml` strips the bundled SQLite build
down to the features the OpenCode adapter needs (no JSON1, no UTF-16, etc.), and
the embedded pricing snapshots are compacted at build time (commit `b7948ab`
shrank snapshots 58% and the binary ~2.9%). The repo-local `rust-binary-size`
skill collects the playbook for further size work.

### 4.2 Module tour of `crates/ccusage/src`

```mermaid
graph LR
    main[main.rs] --> cli[cli.rs → ccusage-cli]
    cli --> commands[commands/]
    commands --> adapter["adapter/* (16 modules)"]
    adapter --> types[types.rs]
    types --> summary[summary.rs]
    summary --> blocks[blocks.rs]
    types --> cost[cost.rs]
    cost --> pricing[pricing.rs]
    summary --> output[output.rs]
    blocks --> output
    output --> terminal[ccusage-terminal]
    config[config.rs] --> cli
    schema[config_schema.rs] -.->|generate-config-schema bin| schemajson[(config-schema.json)]
```

- **`main.rs` / `cli.rs`** — entry point; parsing is delegated to `ccusage-cli`,
  then merged with config-file values via `ConfigContext` before dispatch.
- **`commands/`** — one handler per report (`run_daily`, `run_bucket` for
  weekly/monthly, `run_session`, `run_blocks`) plus the per-agent report wiring.
- **`types.rs`** — core data model: `UsageEntry`, `TokenUsageRaw` (raw JSONL
  shape), `TokenCounts` (aggregated), `Speed` (Standard/Fast), and
  `CacheCreationRaw` (the ephemeral 5-minute vs 1-hour cache-creation split).
- **`summary.rs`** — generic aggregation: `summarize_by_key` groups entries with a
  key function; bucketing for weekly/monthly; `SessionAccumulator` collects
  tokens, costs, credits, and models per group.
- **`blocks.rs`** — Claude's 5-hour billing windows: `identify_session_blocks`
  groups entries by time gaps; detects the active block, computes burn rate
  (tokens/min, cost/hour), and projects forward.
- **`pricing.rs`** and **`cost.rs`** — see §5.
- **`config.rs` / `config_schema.rs`** — see §8.
- **`date_utils.rs`** — dependency-free date arithmetic (`TimestampMs`,
  `IsoDate`, `UtcParts`); timezone-aware parsing goes through **jiff**.
- **`output.rs`** — table and JSON rendering; `--jq` pipes JSON through a jq
  filter; `--compact` and terminal-width thresholds control table layout.
- **Support modules:** `logger.rs` (stderr debug/verbose), `home.rs` (HOME /
  USERPROFILE / HOMEDRIVE+HOMEPATH resolution), `fast.rs` (FxHashMap aliases),
  `progress.rs`, `project_names.rs`, `utils.rs`.
- **`adapter/`** — one module per data source; see §7.

### 4.3 The CLI surface

Commands (defined in `ccusage-cli`):

- **Claude-source reports:** `daily`, `weekly`, `monthly`, `session`, `blocks`,
  `statusline` (statusline reads a JSON payload on stdin — it powers Claude
  Code's status-line hook integration).
- **Aggregated:** the default/`all` view combines every detected source.
- **Per-agent:** `codex`, `opencode`, `amp`, `droid`, `codebuff`, `hermes`, `pi`,
  `goose`, `kilo`, `copilot`, `gemini`, `kimi`, `qwen`, `openclaw` — each takes a
  report subcommand (`daily`/`monthly`/`session`; some support `weekly`).

Shared flags: `--since`/`--until` (date filters, `YYYY-MM-DD` or `YYYYMMDD`),
`--json`, `--jq <filter>`, `--mode auto|calculate|display`, `--breakdown`,
`--offline`/`--no-offline`, `--timezone <IANA tz>`, `--order asc|desc`,
`--color`/`--no-color`, `--compact`, `--debug`, `--config <path>`. Some agents add
source-specific flags (e.g. Codex speed selection, `--pi-path`).

Help output is snapshot-tested in `ccusage-cli` (insta `.snap` files), so any flag
change requires reviewing snapshots (`cargo insta review`).

### 4.4 Timezones

Date grouping is timezone-sensitive, and ccusage takes it seriously:

- **jiff** provides tz handling with features `tz-system`, `tzdb-zoneinfo`, and
  `tzdb-bundle-platform`. The bundle feature (commit `d18721f`) embeds the IANA
  database on platforms without `/usr/share/zoneinfo` — notably the static musl
  Linux binaries.
- `--timezone America/New_York` (or config) changes which calendar day an entry
  falls on. Adapters call a shared `parse_tz` helper.
- Tests run under `TZ=UTC` (root justfile sets it for Vitest; the coverage
  derivation sets `TZDIR` in the Nix sandbox so jiff finds zoneinfo).

---

## 5. The Pricing Pipeline

Cost estimation needs per-model pricing. ccusage gets it from two snapshots, both
pinned in `flake.lock`, with an optional runtime refresh. This is one of the most
distinctive subsystems in the repo.

```mermaid
flowchart TD
    subgraph pins["flake.lock pins"]
        litellm["litellm input<br/>(BerriAI/litellm)"]
        modelsdev["models-dev input<br/>(anomalyco/models.dev)"]
    end

    subgraph build["cargo build time (build.rs)"]
        litellm -->|"Nix sets CCUSAGE_PRICING_JSON_PATH<br/>(fallback: fetch raw GitHub @ locked rev)"| compact["compact: filter model prefixes,<br/>shorten field names"]
        compact --> outdir["OUT_DIR/litellm-pricing.json<br/>(include_str! → binary)"]
    end

    subgraph repo["committed snapshot"]
        modelsdev -->|"nix build .#models-dev-pricing<br/>(Bun: models-dev-gen.ts)"| mdjson["src/models-dev-pricing.json<br/>(committed, embedded)"]
    end

    subgraph runtime["ccusage runtime"]
        outdir --> map["PricingMap"]
        mdjson --> map
        overrides["fast-multiplier-overrides.json"] --> map
        net["optional online refresh (ureq, 10s timeout)<br/>skipped with --offline"] -.-> map
        map --> cost["cost.rs: tokens → USD"]
    end
```

Mechanics worth knowing:

- **`build.rs`** reads `flake.lock`, extracts the locked litellm revision, and
  fetches `model_prices_and_context_window.json` from raw.githubusercontent at
  that exact rev — *unless* `CCUSAGE_PRICING_JSON_PATH` is set, which Nix builds
  always do, making them fully offline. It then compacts the JSON: only model
  families ccusage cares about are kept, and field names are shortened
  (`input_cost_per_token` → `i`, etc.). The result is embedded via
  `include_str!(concat!(env!("OUT_DIR"), "/litellm-pricing.json"))`.
- **models.dev snapshot** is generated by `nix/models-dev-gen.ts` (run under Bun
  inside a derivation; its npm deps are vendored with fixed hashes so no network
  is needed) and *committed* at `rust/crates/ccusage/src/models-dev-pricing.json`.
  It fills gaps LiteLLM doesn't cover and patches special cases (e.g. Z.AI GLM
  cache rates).
- **`fast-multiplier-overrides.json`** patches "fast mode" pricing multipliers
  (exact and prefix matched) for entries where upstream data omits them.
- **Runtime refresh:** by default ccusage will try to fetch fresher pricing
  (ureq + rustls, 10 s timeout, backoff on failure) and degrade gracefully to the
  embedded data. `--offline` skips the attempt entirely; `--no-offline` makes
  network failure an error.
- **Cost modes** (`cost.rs`): `auto` (use a log entry's precomputed `costUSD`
  if present, else calculate), `calculate` (always recompute from tokens),
  `display` (only trust precomputed values). Tiered pricing applies above 200k
  tokens; 1-hour ephemeral cache-creation tokens are charged at 2× the 5-minute
  rate; fast-mode entries get the fast multiplier.

**Keeping pricing fresh is automated:** `update-pricing.yaml` runs hourly, does
`nix flake update litellm` / `nix flake update models-dev`, regenerates the
committed snapshot when content actually changed (skipping lock-only churn), and
opens/updates PRs on `automation/litellm-pricing` and
`automation/models-dev-pricing` branches. Manual equivalents:
`just update-litellm-pricing`, `just update-models-dev-pricing`.

---

## 6. TypeScript and npm Distribution

### 6.1 What `npm install ccusage` actually installs

The `ccusage` package (`apps/ccusage`) contains a single ~300-line launcher
(`src/cli.ts`, bundled to `dist/cli.js` by tsdown) plus `config-schema.json`. It
has **zero runtime dependencies** and six **optionalDependencies** — the platform
binary packages. npm/pnpm/bun install only the one whose `os`/`cpu` fields match.

```mermaid
sequenceDiagram
    participant U as user: npx ccusage daily
    participant L as dist/cli.js (Node launcher)
    participant P as platform package (@ccusage/ccusage-...)
    participant R as Rust binary

    U->>L: node runs bin entry
    L->>L: map process.platform × process.arch → package name
    L->>P: createRequire().resolve("…/bin/ccusage[.exe]")
    alt not found
        L-->>U: error: native binary unavailable for platform
    end
    L->>P: chmod +x if needed (extraction bug repair, non-Windows)
    L->>R: spawn(binary, argv, { stdio: "inherit" })
    R-->>U: report output; launcher propagates exit code
```

There is **no postinstall script** — the binary ships inside the platform package
(`files: ["bin/ccusage"]`), staged there by release CI, never built on the user's
machine. The launcher passes argv through untouched, so the CLI surface is exactly
the Rust binary's.

### 6.2 The platform packages

`packages/ccusage-{darwin,linux,win32}-{x64,arm64}` are six near-identical
packages: a `package.json` with `os`/`cpu` constraints and a `prepack` that runs
`verify-native-package.mjs` (binary exists, is the right one), `clean-pkg-json`,
and `publint`. The `bin/` payload is git-ignored and placed by
`stage-native-package.mjs` during CI from the build output.

The other `packages/*` directories visible in the tree (`ccusage`, `ccusage-cli`,
`ccusage-terminal`, `ccusage-test-support`) mirror Rust crate names for workspace
plumbing/test purposes — check their individual `package.json` files before
assuming they publish anything.

### 6.3 Build tooling

- **tsdown** bundles `src/cli.ts` → `dist/cli.js`: ESM, minified, sourcemaps,
  treeshaken, `dts: false` (no public API), publint validation built in, and
  `define: { 'import.meta.vitest': 'undefined' }` to strip in-source tests.
- **`scripts/ensure-native-binary.ts`** (Bun) runs after build and enforces
  binary portability: Linux binaries must be fully static (`ldd`), macOS binaries
  may link only system dylibs (`otool -L`, `/nix/store` paths are fatal).
- **Other scripts:** `generate-large-fixture.ts` (synthesizes ~1 GiB of realistic
  JSONL for benchmarks), `compare-pr-performance.ts` (base-vs-head perf
  comparison used by CI comments), `bench.mjs` (mitata micro-benchmarks),
  `stage-native-package.mjs` / `verify-native-package.mjs` (release packaging).

### 6.4 TypeScript conventions

From `AGENTS.md` and the `typescript` skill — these are enforced expectations:

- `satisfies` / `as const satisfies` for typed literals.
- `.ts` extensions on local imports; `node:` protocol for builtins; no dynamic
  imports.
- Vitest globals (`describe`, `it`, `expect`, `vi`) without importing them
  (an ESLint rule bans importing them).
- `logger.ts` instead of `console.log` in package code.
- Typecheck is `tsgo --noEmit` (TypeScript-Go), wired as `just ccusage::typecheck`.

---

## 7. Agent Data Sources

The adapter layer is where ccusage earns its keep: 15 sources, each with its own
log format, paths, and cost quirks. `rust/crates/ccusage/src/adapter/` has one
module per source plus `all/` (the aggregator that loads every source in parallel
and merges rows). Each adapter follows a conventional layout:

```
adapter/<agent>/
├── mod.rs      # public surface, command wiring
├── paths.rs    # env vars, default directories, discovery
├── parser.rs   # raw record parsing, token/model mapping
├── loader.rs   # file walking / SQLite reads, dedup, date filtering
├── report.rs   # agent-specific output shaping (when needed)
└── types.rs    # source-local types (when needed)
```

Per-adapter READMEs and `adapter/AGENTS.md` document the details; the
`agent-sources` skill routes agents there. Highlights of the major sources:

| Source | Where logs live | Format | Cost basis |
|---|---|---|---|
| **Claude Code** | `~/.config/claude/projects/`, `~/.claude/projects/`, or `$CLAUDE_CONFIG_DIR` (comma-separated allowed) | JSONL per session (nested and legacy-flat layouts) | Precomputed `costUSD` and/or token×pricing; cache-creation 5m/1h split |
| **Codex** | `$CODEX_HOME` (default `~/.codex`) `sessions/` + `archived_sessions/` | JSONL of events; token counts from `token_count` events (cumulative + per-turn deltas) | Token×pricing; falls back to a default model for early sessions lacking metadata; standard/fast speed modes |
| **OpenCode** | `$OPENCODE_DATA_DIR` (default `~/.local/share/opencode`) — `opencode.db` SQLite, legacy JSON fallback | SQLite (primary) | Precomputed `cost` per message when present |
| **Amp** | `$AMP_DATA_DIR` (default `~/.local/share/amp`) `threads/T-*.json` | JSON threads, usage ledger + per-message usage | Tracks **credits** alongside USD |
| **pi** | `~/.pi/agent/sessions/` or `--pi-path` | JSONL | Token×pricing |

Cross-cutting rules:

- **Deduplication:** Claude drops replayed sidechain copies (`isSidechain: true`)
  when the parent entry exists (fixes double-counting); Codex prefers active
  `sessions/` over `archived_sessions/`; OpenCode prefers DB rows over legacy
  JSON files.
- **Report support varies:** all sources support daily/monthly/session; weekly is
  supported by some (e.g. OpenCode and the unified view); `blocks` and
  `statusline` are Claude-only.
- **Adding a source** is a recognized, recurring task — see the playbook in §15.

---

## 8. Configuration and the JSON Schema

### 8.1 Runtime configuration

`config.rs` discovers configuration in priority order: CLI args beat config files
beat defaults. Files are searched at `./.ccusage/ccusage.json` and under the
Claude config dirs (`$CLAUDE_CONFIG_DIR`, falling back to XDG paths). The file
supports hierarchical merging: `defaults` → per-command (`commands.daily` etc.) →
per-agent blocks. `ccusage.example.json` at the repo root is a living example and
is validated against the schema by a flake check.

### 8.2 Schema generation — Rust is the source of truth

`config_schema.rs` derives `schemars::JsonSchema` on the whole config type tree;
doc comments become schema descriptions. The `generate-config-schema` binary
writes `apps/ccusage/config-schema.json` (~420 KB, committed), which is:

- shipped in the npm package (IDE autocomplete for `ccusage.json`),
- copied into `docs/public/` at docs build time,
- **drift-checked in CI**: `nix flake check` regenerates the schema and fails if
  the committed file differs.

So the iron rule: **change a config struct → run `just schema` → commit the JSON
together with the Rust change.** The treefmt pipeline also has a schema-gen step,
so `just fmt` usually catches forgotten regeneration too.

---

## 9. Testing

### 9.1 Rust

- `just rust::test` → `cargo test --workspace`.
- **Unit tests** live in-module (pricing parsing/fallback logic, summary
  bucketing, output JSON shapes, config merging, cost tiers).
- **Snapshot tests** use **insta**: CLI help output (`ccusage-cli`), table
  rendering (`ccusage-terminal`), adapter report output. Snapshots live in
  `src/snapshots/` directories. After intentional changes: `cargo insta review`
  (cargo-insta is in the dev shell).
- **Fixtures** come from `ccusage-test-support`'s `fs_fixture!` macro, which
  declares a temp directory tree inline:

  ```rust
  let fixture = fs_fixture!({
      "projects/example/session.jsonl": "{...}\n",
  });
  ```

  Parser/loader tests should be fixture-backed (per `AGENTS.md`).

### 9.2 TypeScript

- Root `vitest.config.ts` aggregates `apps/*/vitest.config.ts`,
  `packages/*/vitest.config.ts`, plus projects for `nix/` TS scripts
  (`models-dev-compact.test.ts`) and `.github` scripts. One `just test-vitest`
  runs everything, always with `TZ=UTC`.
- Tests are often **in-source** (`import.meta.vitest`), e.g. the launcher's
  platform-resolution tests inside `src/cli.ts`; tsdown strips them from the
  published bundle.

### 9.3 What runs when

| Layer | Trigger | Contents |
|---|---|---|
| pre-commit | every commit | treefmt, gitleaks (staged), renovate config |
| pre-push | every push | treefmt strict, gitleaks, oxlint, clippy, vitest related, cargo test |
| `just test` | manual | cargo test + vitest, parallel |
| `just check` | manual | typecheck + full `nix flake check` |
| CI | PR / main push | everything above plus builds, coverage, E2E, perf (§10) |

---

## 10. Continuous Integration

Nine workflows in `.github/workflows/`. CI runs on **Blacksmith** runners; Linux
jobs mount a per-job persistent "sticky disk" at `/nix`, which is the caching
backbone — warm Nix store, warm crane `cargoArtifacts`.

### 10.1 `ci.yaml`

Triggers: `pull_request` (all) and `push` to `main` only — commit `d6d34c4`
removed the duplicate run that used to happen on PR-branch pushes.

```mermaid
graph TD
    changes["changes<br/>(detect-code-changes action;<br/>skip if docs/*.md only)"] --> check
    changes --> test
    changes --> native
    check["check<br/>nix flake check + just typecheck<br/>(blacksmith arm64, sticky /nix)"]
    test["test<br/>vitest (nix profile install pnpm/nodejs/just)<br/>+ nix build .#ccusage-coverage → codecov"]
    native["build-native-packages<br/>matrix: linux x64/arm64 (Nix static),<br/>macOS (Nix / cargo), windows (cargo)"]
    native --> preview["npm-publish-dry-run +<br/>pkg-pr-new preview publish"]
    preview --> e2e["preview E2E:<br/>npx/pnpm dlx on 4 platforms (PRs)"]
    native --> perf["perf comparison jobs:<br/>1 GiB fixture + hyperfine,<br/>PR comment (PRs)"]
```

Notable design points:

- **Doc-only changes skip CI** via the `detect-code-changes` composite action.
- **Coverage is a Nix derivation** (`.#ccusage-coverage`, commit `7195767`): it
  reuses crane's cached dependency artifacts on the sticky disk and produces
  Cobertura XML inside the sandbox (with `TZDIR`/`HOME` arranged for the tests),
  uploaded to Codecov.
- **The test job avoids the full dev shell** — it `nix profile install`s only
  pnpm, nodejs, just, saving roughly a minute per run.
- **pkg-pr-new** publishes installable preview packages for every PR; an E2E job
  then literally runs `npx <preview-url> daily --json` on Linux x64/arm64, macOS,
  and Windows.
- **Performance gates as comments:** two jobs generate a large fixture, run
  base-vs-head comparisons with hyperfine, and upsert a PR comment with the
  results (TS and Rust paths).

### 10.2 Custom actions (`.github/actions/`)

| Action | Purpose |
|---|---|
| `setup-nix` | Quick-install Nix; Linux: mount Blacksmith sticky disk at `/nix`; macOS: cache via cache-nix-action |
| `setup-linux-blacksmith-sticky-disk` | The sticky-disk mount, keyed per job to avoid closure thrash |
| `setup-macos-nix-cache` | macOS Nix store caching |
| `setup-native-build-cache` | Windows cargo registry/target cache |
| `detect-code-changes` | Doc-only-change detection |
| `build-linux-native-package` | `nix build .#ccusage-static`, verify static, stage, upload |
| `build-macos-nix-native-package` | `nix build .#ccusage`, stage, upload |
| `build-macos-cargo-native-package` | `cargo build --release`, verify system-only dylibs |
| `build-windows-native-package` | `cargo build --release` with cache |

### 10.3 Housekeeping workflows

- `cache-gc.yaml` — weekly Nix store GC on the sticky disks (paths >7 days old).
- `update-pricing.yaml` — hourly pricing-snapshot automation (§5).
- `check-pr-title.yaml` — semantic PR titles (conventional-commit style), since
  PRs are squash-merged and titles become commit messages.
- `pullfrog.yml` — manual dispatch entry point for AI-agent runs.
- `pr-gate.yaml`, `issue-gate.yaml`, `approve-contributor.yaml` — see §14.

---

## 11. Release Engineering

### 11.1 Version model

One version number (currently 20.0.11) spans the root package.json, every
workspace package, and **every Rust crate**. The synchronization glue is
`bump.config.ts`: when `bumpp` computes the new version, a hook runs
`cargo set-version --workspace` (from cargo-edit, provided by the dev shell) and
registers the modified Cargo files with bumpp so they land in the same release
commit and tag.

### 11.2 The flow

```mermaid
sequenceDiagram
    participant M as maintainer
    participant J as just release
    participant B as bumpp (+bump.config.ts)
    participant G as GitHub (tag push)
    participant W as release.yaml
    participant N as npm

    M->>J: just release
    J->>J: ccusage::typecheck + ccusage::build
    J->>B: pnpm bumpp -r
    B->>B: bump all package.json + cargo set-version --workspace
    B->>G: commit, tag vX.Y.Z, push
    J->>J: git checkout -- **/package.json (restore working tree)
    G->>W: tag triggers release.yaml
    W->>W: build native packages — 6 platforms in parallel
    Note over W: linux x64/arm64: nix .#ccusage-static (musl)<br/>macos arm64: nix · macos x64: cargo<br/>windows x64/arm64: cargo
    W->>W: download artifacts, stage bin/ into packages/ccusage-*
    W->>N: pnpm publish --provenance --access public<br/>(ccusage + 6 platform packages)
    W->>G: pnpm changelogithub → GitHub Release notes
```

Details a maintainer should not be surprised by:

- The binaries are **staged into the platform packages by CI**, never committed;
  each platform package's `prepack` re-verifies the binary before publish.
- `--provenance` produces npm provenance attestations via GitHub OIDC.
- changelogithub derives release notes from conventional-commit messages between
  tags — another reason PR titles are gated.
- The `git checkout -- $(git ls-files '*package.json')` step after bumpp restores
  the local working tree; the canonical version bump lives in the pushed
  tag/commit.
- PR branches are **squash-merged**; prefer small follow-up commits over amends
  on PR branches (per `AGENTS.md`).

---

## 12. The Documentation Site

`docs/` is a VitePress 2 (alpha) app deployed to **ccusage.com** on Cloudflare
(`wrangler.jsonc`; assets from `.vitepress/dist`). Plugins: group-icons,
`vitepress-plugin-llms` (LLM-readable docs output), and a Cloudflare redirect
plugin.

Structure (sidebar): Introduction → Usage Views (all/daily/weekly/monthly/session)
→ Data Sources (one page per agent, 15 + a support Q&A) → Configuration (overview,
CLI options, env vars, config files, cost modes) → Integration (JSON output) →
Community. Standalone pages cover live monitoring, blocks reports, and statusline.

Operationally:

- `just docs::dev` / `just docs::build` / `just docs::preview` /
  `just docs::typecheck`.
- The build copies `apps/ccusage/config-schema.json` into `docs/public/`.
- The root `README.md` *is* `apps/ccusage/README.md` (symlink) — editing the
  README changes the npm package page too.
- `docs/AGENTS.md` carries content rules: unified command form (`ccusage codex`,
  never `ccusage-codex`), screenshot placement conventions, cross-linking.

**The cross-cutting flow** (from `AGENTS.md`): any change to user-facing
commands, options, report modes, config, or JSON output must be followed by a docs
impact audit — root README, `apps/ccusage/README.md`, the relevant `docs/guide/`
pages, and VitePress navigation. Internal-only refactors skip this.

---

## 13. Repo-Local Agent Skills

This repo invests heavily in making AI agents effective maintainers. The
mechanism:

- **`.agents/skills/`** is the committed source: 17 skills (`development`,
  `rust`, `typescript`, `testing`, `profile`, `agent-sources`, `docs`,
  `ast-grep`, `bun-api-reference`, `rust-binary-size`, `tdd`,
  `reduce-similarities`, `cmux-debug`, `create-pr`, `fix-ci`, `commit`,
  `skill-creator`).
- **`.claude/skills/`** is generated from it by `nix/agent-skills.nix`
  (agent-skills-nix) via the dev-shell hook — **never edit `.claude/skills`
  directly**; edit `.agents/skills` and re-enter the shell (or run
  `sync-agent-skills`).
- The root `AGENTS.md` is a routing table into these skills plus the short list
  of always-on rules; `CLAUDE.md` symlinks to it. Packages have their own
  `AGENTS.md` (`apps/ccusage/`, `docs/`, `rust/.../adapter/`).

When maintaining skills, use the `skill-creator` skill — it encodes the
frontmatter and trigger-description conventions.

---

## 14. Contribution Gates and Community Policy

This is a high-traffic repository, and it automates triage aggressively:

- **`issue-gate.yaml` / `pr-gate.yaml`** auto-close new issues/PRs from authors
  not listed in `.github/APPROVED_CONTRIBUTORS` (maintainers with write access
  bypass). The file maps usernames to capabilities (`issue` or `pr`).
- **`approve-contributor.yaml`** lets a maintainer approve by commenting `lgtm`
  (issues + PRs) or `lgtmi` (issues only) — the workflow commits the
  APPROVED_CONTRIBUTORS update itself.
- The expected contributor path (CONTRIBUTING.md): open an issue first, get
  approved, then PR. Contributors must run `just fmt` / `just typecheck` /
  `just test`; AI-generated code is acceptable if the contributor understands and
  can explain it.
- Repository-facing communication (issues, PR descriptions, review replies,
  triage notes) is **US English**.
- PR titles must be semantic (enforced) because squash-merge turns them into
  the commit history that changelogithub reads.

---

## 15. Maintenance Playbooks

Condensed recipes for the most common maintainer tasks.

### 15.1 Set up a fresh clone

```bash
ghq get ryoppippi/ccusage   # or git clone
cd ccusage
direnv allow                # builds dev shell, pnpm install, syncs skills
just --list                 # discover tasks
just check                  # typecheck + nix flake check (warm the caches)
```

### 15.2 Day-to-day change loop

1. Edit code (Rust for runtime behavior).
2. `just fmt` (treefmt — also regenerates the schema if config types changed).
3. `just test` if behavior changed; `cargo insta review` if snapshots moved.
4. Commit — pre-commit hooks run; push — pre-push hooks run clippy/tests.
5. PR with a semantic title; CI posts perf comparison and preview-package links.

### 15.3 Update pricing data

Normally the hourly `update-pricing.yaml` PRs handle it — just review and merge.
Manually:

```bash
just update-litellm-pricing      # flake update litellm + just check
just update-models-dev-pricing   # flake update models-dev + regen snapshot + check
```

If only `flake.lock` changes but the regenerated snapshot is identical, upstream
changed nothing relevant — fine to skip.

### 15.4 Change CLI flags or config options

1. Edit `ccusage-cli` types / `config.rs` / `config_schema.rs` in Rust.
2. `just schema` (regenerates `apps/ccusage/config-schema.json`) — commit it.
3. `cargo insta review` for help-text snapshots.
4. Update `ccusage.example.json` if relevant (it's schema-validated in CI).
5. Run the docs cross-cutting flow (§12): README(s), `docs/guide/cli-options`,
   related pages, navigation.

### 15.5 Add a new agent data source

1. Create `rust/crates/ccusage/src/adapter/<agent>/` following the conventional
   module layout (`mod.rs`, `paths.rs`, `parser.rs`, `loader.rs`, …) — copy a
   similar existing adapter (JSONL → codex/pi; SQLite → opencode; JSON → amp).
2. Wire the subcommand in `ccusage-cli` and `commands/`; register in the `all`
   aggregator.
3. Add fixture-backed parser/loader tests (`fs_fixture!`) and report snapshots.
4. Regenerate schema if you added config options.
5. Write the adapter README; update the `agent-sources` skill if mappings/cost
   rules are non-obvious.
6. Docs: new `docs/guide/<agent>/` page, sidebar entry, README sources table.
7. Remember: subcommand of `ccusage`, never a standalone wrapper package.

### 15.6 Cut a release

```bash
just release    # typecheck + build, bumpp -r (choose version), tag + push
```

Then watch the `release.yaml` run: 6 platform builds → npm publish with
provenance → GitHub release notes. If a platform build fails, fix and re-tag; npm
publish only happens after all builds succeed.

### 15.7 Fix failing CI

Use the `fix-ci` skill. The usual suspects:

| Symptom | Likely cause | Fix |
|---|---|---|
| `config-schema` check fails | Forgot `just schema` | Regenerate, commit |
| treefmt check fails | Forgot `just fmt` | Run it |
| insta test failures | Intentional output change | `cargo insta review` |
| Timezone-flaky test | Missing `TZ=UTC` / tzdb assumption | Mirror coverage.nix's `TZDIR` approach |
| macOS package build fails on dylibs | New dep links non-system lib | Check `ensure-native-binary.ts` output; adjust deps/features |
| Vitest passes locally, fails in CI | Vitest globals import rule, or TZ | Check eslint rule + `TZ=UTC` |

### 15.8 Binary size regression

The release profile is already maximal (§4.1). Investigate with the
`rust-binary-size` skill; usual angles: new dependency features (check `cargo
tree -e features`), embedded data growth (pricing snapshots are the big ones),
and the trimmed SQLite config in `.cargo/config.toml`.

### 15.9 Performance work

Use the `profile` skill. CI's hyperfine PR comments are the regression gate;
locally, `just generate-large-fixture` builds a ~1 GiB corpus and
`apps/ccusage/scripts/compare-pr-performance.ts` compares branch vs main.

---

## 16. Appendix: Root File Reference

| File | Role |
|---|---|
| `flake.nix` / `flake.lock` | Toolchain + pricing pins; imports `nix/*.nix` modules |
| `default.nix` / `package.nix` | Non-flake build entry for the Rust binary (crane) |
| `nix/` | Flake modules + models.dev generation scripts (TS, run under Bun) |
| `justfile` | Task entry point; `mod ccusage`, `mod docs`, `mod rust` |
| `package.json` | Private monorepo root; release tooling devDeps; pnpm-only guard |
| `pnpm-workspace.yaml` | Workspaces, strict catalogs, supply-chain policy |
| `pnpm-lock.yaml` | The JS lockfile (watched by direnv) |
| `bump.config.ts` | bumpp hook syncing Rust crate versions |
| `vitest.config.ts` | Aggregates all Vitest projects (incl. nix/ and .github scripts) |
| `rust-toolchain.toml` | Rust 1.85.1 + components (consumed by rust-overlay & rustup) |
| `.cargo/config.toml` | SQLite feature trimming for size |
| `.envrc` | direnv: `use flake`, watches toolchain inputs |
| `AGENTS.md` (`CLAUDE.md`) | Agent routing + always-on rules |
| `.agents/skills/` → `.claude/skills/` | Skill source → generated bundle |
| `ccusage.example.json` | Example user config, schema-validated in CI |
| `.oxlintrc.json` / `.oxfmtrc.json` | oxlint/oxfmt config (tabs, single quotes) |
| `typos.toml` | Spell-checker config |
| `.gitleaks.toml` | Secret-scanning allowlist |
| `CONTRIBUTING.md` | Contributor gate process, quality bar |
| `.github/APPROVED_CONTRIBUTORS` | Gate allowlist (managed by workflow) |

---

*End of book. When something here contradicts the tree, trust the tree — then fix
the book.*
