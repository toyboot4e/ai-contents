# book.md — working notes

Goal: a detailed maintainer's book for the ccusage repository at ./book.md.
Audience: current/future maintainers. Depth: toolchain (Nix, pnpm, just, Rust, Bun), architecture, release, CI, docs.

## Planned chapters

1. Introduction — what ccusage is, history (TS-first → Rust-first), repo philosophy
2. Repository map — monorepo layout, workspaces, symlinks, generated files
3. Toolchain — Nix flake, direnv, dev shell, treefmt, just as single entry point, pnpm policy, Bun, rust-toolchain
4. Rust implementation — crate layout, modules, data loading, pricing embedding (LiteLLM + models.dev), tz handling
5. TypeScript side — apps/ccusage CLI/library, tsdown bundling, packages/* (platform binaries, launchers, test-support), schema generation
6. Agent data sources — Claude Code, amp, codex, opencode, pi adapters; log locations; cost rules
7. Testing — cargo tests, fixtures, CLI snapshots, Vitest aggregation, TZ=UTC convention
8. CI/CD — GitHub Actions, Nix-built checks/coverage, pkg-pr-new previews
9. Release engineering — bumpp, changelogithub, npm publish flow, platform binary packages
10. Docs site — VitePress, AGENTS.md/skills system, cross-repo doc impact flow
11. Maintenance playbooks — updating pricing snapshots, adding an agent source, adding a CLI option, fixing CI
12. Appendix — file-by-file reference of root configs

## Progress

- [x] Initial root survey (package.json, justfile, ls)
- [x] Research: Nix/toolchain details
- [x] Research: Rust workspace
- [x] Research: TS workspace + packaging
- [x] Research: CI/release
- [x] Research: docs + agent sources + skills
- [x] Spot-check verification (adapter list, flake.nix, Cargo profiles, workflows, nix/ files)
- [x] Write book.md (16 chapters, 6 mermaid diagrams)
- [x] Review pass: fixed mermaid participant angle brackets (§6.1), removed duplicate bump.config.ts appendix row
- [ ] `typos book.md` check — skipped (Bash tool temporarily unavailable); run later if desired

## Book structure as written

1 Introduction · 2 Repository Map · 3 Toolchain (Nix/direnv/just/pnpm) · 4 Rust
implementation · 5 Pricing pipeline · 6 TS & npm distribution · 7 Agent data
sources · 8 Config & JSON schema · 9 Testing · 10 CI · 11 Release engineering ·
12 Docs site · 13 Agent skills · 14 Contribution gates · 15 Maintenance
playbooks · 16 Appendix (root file reference)

Mermaid diagrams: toolchain graph (§3.1), Rust module graph (§4.2), pricing
flowchart (§5), npm launcher sequence (§6.1), CI graph (§10.1), release
sequence (§11.2).

## Verified facts (spot-checked directly)

- 16 dirs under rust/crates/ccusage/src/adapter/: all (aggregator) + 15 sources:
  amp claude codebuff codex copilot droid gemini goose hermes kilo kimi openclaw opencode pi qwen
- 9 workflows: approve-contributor, cache-gc, check-pr-title, ci, issue-gate, pr-gate, pullfrog, release, update-pricing
- 9 custom actions incl. setup-macos-nix-cache (agents missed naming it in list)
- 17 skills in .agents/skills
- flake.nix: flake-parts; inputs nixpkgs/crane/flake-parts/agent-skills/git-hooks/litellm(flake=false)/models-dev(flake=false)/nix-filter/rust-overlay/treefmt-nix; imports 8 nix/ modules (models-dev-pricing.nix is NOT a flake module — called via pkgs.callPackage from packages.nix)
- Rust workspace: 4 crates; release profile: codegen-units=1, lto=fat, opt-level=z, panic=abort, strip=symbols; deps opt-level=s; toolchain 1.85.1 (clippy, llvm-tools-preview, rustfmt)
- nix/ contains: agent-skills.nix checks.nix coverage.nix dev-shell.nix git-hooks.nix models-dev-{compact.test.ts,compact.ts,gen.ts,pricing.nix} packages.nix static-package.nix treefmt.nix

## Cautions (do NOT put unverified claims in book)

- Avoid: "mimalloc", concrete binary-size MB numbers, "40-60% faster" — unverified agent claims.
- OK to cite from git log: snapshots -58% / binary -2.9% (commit b7948ab), tz bundle (d18721f), CI once per change (d6d34c4), coverage as Nix derivation (7195767).
- ccusage-terminal = table rendering (terminal_size, unicode-width), not a TUI framework.
- blocks + statusline commands are Claude-source-only.

## Findings scratchpad

- Root package.json: private monorepo `ccusage-monorepo` v20.0.11, pnpm@11.1.1, workspaces apps/*, docs, packages/*; preinstall only-allow pnpm.
- justfile: modules ccusage (apps/ccusage), docs, rust. `fmt`=nix fmt (treefmt), `check`=typecheck + nix flake check, schema via `nix run .#generate-schema`, pricing snapshot recipes (LiteLLM via flake input, models.dev pinned input → committed JSON), release via bumpp -r then git checkout package.json files (versions live elsewhere? verify).
- README.md and LICENSE are symlinks into apps/ccusage; CLAUDE.md → AGENTS.md.
- packages/: ccusage (npm meta pkg?), ccusage-cli, ccusage-terminal, ccusage-test-support, 6 platform binary pkgs (darwin/linux/win32 × x64/arm64).
- .claude/skills generated from .agents/skills via Nix dev-shell hook (nix/agent-skills.nix).
- Recent commits: node+bun provisioned via nix instead of pnpm; CI runs once per change; Rust coverage as Nix derivation; tz database bundled on platforms without system one.
