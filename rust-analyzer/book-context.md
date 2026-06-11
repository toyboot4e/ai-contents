# book.md — working notes (Claude)

Goal: a detailed maintainer-oriented book about this repository, written to ./book.md.
Audience: new and existing rust-analyzer maintainers/contributors who need to understand
architecture, invariants, and day-to-day workflows.

## Sources
- docs/book/src/contributing/{architecture,guide,syntax,style,testing,debugging,lsp-extensions}.md
- Cargo.toml (workspace layout, salsa 0.27, ra-ap-rustc_* 0.165 incl. next_trait_solver)
- Crate sources (lib.rs docs of each crate), xtask/, editors/code, .github CI

## Planned chapters
1.  Introduction — what rust-analyzer is, core design constraints (laziness, incrementality,
    error resilience, stateless server)
2.  Repository map — workspace members, crates/, lib/, xtask/, editors/, docs/
3.  The big picture — data flow from keystroke to screen (mermaid), layering rules
4.  Syntax — rowan red/green trees, parser crate, ungrammar→AST codegen, editing
5.  Macros & spans — span, tt, mbe, syntax-bridge, hir-expand, proc-macro-api/srv
6.  Semantics — base-db + salsa, hir-def (item tree, def map, name resolution),
    hir-ty (inference, next-gen trait solver), hir façade, Semantics type
7.  IDE layer — ide, ide-db, assists, completion, diagnostics, ssr; AnalysisHost/Analysis
8.  Project loading & VFS — project-model, load-cargo, vfs/vfs-notify, toolchain, flycheck
9.  The server — rust-analyzer crate: main loop, GlobalState, config, lsp-server lib,
    LSP extensions, cancellation
10. Testing — expect-test snapshots, fixture mini-language, minicore, test layers, slow tests
11. Dev workflow — xtask (codegen/tidy/dist/release/metrics), CI, josh sync with rust-lang/rust,
    release train
12. Performance & memory — interning, arenas, profiling (RA_PROFILE, tracing), memory usage
13. Style & conventions — key style-guide points, invariants, naming (krate/func/strukt/ty)
14. Cookbook — how to: add assist / diagnostic / completion / config option / LSP extension /
    support new syntax; debugging tips

## Progress
- [x] Survey repo root, Cargo.toml, docs layout
- [x] Research pass (5 parallel explore agents: syntax+macros, hir stack, ide stack,
      server+project-model+vfs, xtask+CI+testing) — all completed
- [x] Read architecture.md myself (NOTE: it is partially stale — still mentions chalk
      and a crates/flycheck + crates/rustc-dependencies that no longer exist;
      flycheck now lives in crates/rust-analyzer/src/flycheck.rs)
- [x] Write book.md chapters 1–14 + appendix (3 writing passes: ch1–3, ch4–7, ch8–9, ch10–14)
- [x] Final consistency pass (3 mermaid blocks checked, TOC anchors match headers)

DONE 2026-06-12.

## Corrections made to agent findings
- Syntax agent claimed generated AST files are NOT committed — wrong; verified via
  `git ls-files | grep generated`: crates/syntax/src/ast/generated/{nodes,tokens}.rs,
  parser syntax_kind/generated.rs etc. ARE committed (CI runs codegen --check).
- Chalk removal confirmed independently (no chalk in workspace deps; hir-ty uses
  rustc_type_ir + ra-ap-rustc_next_trait_solver via DbInterner).

## Notes / facts gathered
- Workspace: crates/* + lib/* (la-arena, line-index, lsp-server, smol_str, text-size,
  ungrammar published separately) + xtask
- salsa 0.27 (new salsa), query-group-macro crate emulates old salsa query-group syntax
- ra-ap-rustc_* 0.165 incl. next_trait_solver — check whether chalk is still used
- edition 2024, rust-version 1.95
- josh-sync.toml: this repo is josh-synced with rust-lang/rust (rustc-pull commits in log)
- AI usage must be disclosed in commit messages (CONTRIBUTING.md)
