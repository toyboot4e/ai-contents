# rust-analyzer: A Maintainer's Book

*A detailed guide to the architecture, invariants, and workflows of the
rust-analyzer repository, written for current and future maintainers.*

> This book complements the official in-tree documentation under
> `docs/book/src/contributing/`. Where the two disagree, trust the code; this
> book was written against the tree as of June 2026 (edition 2024,
> `rust-version = 1.95`, salsa 0.27, `ra-ap-rustc_*` 0.165).

## Table of Contents

1. [Introduction](#chapter-1-introduction)
2. [Repository Map](#chapter-2-repository-map)
3. [The Big Picture](#chapter-3-the-big-picture)
4. [The Syntax Layer](#chapter-4-the-syntax-layer)
5. [Macros and Spans](#chapter-5-macros-and-spans)
6. [The Semantic Layer](#chapter-6-the-semantic-layer)
7. [The IDE Layer](#chapter-7-the-ide-layer)
8. [Project Loading and the VFS](#chapter-8-project-loading-and-the-vfs)
9. [The Language Server](#chapter-9-the-language-server)
10. [Testing](#chapter-10-testing)
11. [Development Workflow, CI, and Releases](#chapter-11-development-workflow-ci-and-releases)
12. [Performance and Memory](#chapter-12-performance-and-memory)
13. [Style and Conventions](#chapter-13-style-and-conventions)
14. [Cookbook: Common Maintainer Tasks](#chapter-14-cookbook-common-maintainer-tasks)

---

# Chapter 1: Introduction

rust-analyzer is an implementation of the Language Server Protocol (LSP) for
Rust: a long-running process that an editor spawns, feeds with source code and
project structure, and queries for semantic information — completions, hover,
goto-definition, diagnostics, refactorings. It is, in essence, a Rust compiler
front-end re-imagined for the IDE use case.

That re-imagining is the key to understanding everything in this repository.
A batch compiler and an IDE back-end optimize for opposite things:

| Batch compiler (rustc) | IDE engine (rust-analyzer) |
| --- | --- |
| Processes a full, mostly-correct crate once | Processes broken, half-typed code continuously |
| Throughput matters; latency is whole-build | Latency matters; results needed in milliseconds |
| Errors abort or poison compilation | Errors are *normal data*; analysis never "fails" |
| Reads files from disk | Never does IO in the core; all input is pushed in |
| Computes everything | Computes *lazily*, only what the current query needs |

From these constraints fall out the design pillars that recur in every
chapter of this book:

- **Incrementality and laziness.** All derived data is computed on demand and
  cached by the [salsa](https://github.com/salsa-rs/salsa) incremental
  computation framework. The single most important performance invariant in
  the codebase is: **typing inside a function body never invalidates global
  derived data.** Editing the body of `foo` must not recompute facts about
  `bar`.
- **Error resilience.** Parsing and analysis never return `Result`; they
  return `(T, Vec<Error>)`. A syntax tree exists for any byte sequence. An
  AST accessor returning `Option` can return `None` at runtime even when the
  grammar forbids it.
- **Stateless protocol handling.** The server is "stateless à la HTTP":
  every LSP request must carry (or allow re-deriving) all the context it
  needs, because the analysis state may have been recomputed between two
  requests.
- **Cancellation.** When the user types, in-flight analysis on background
  threads becomes stale. Salsa bumps a revision counter and pending
  computations *panic* with a `Cancelled` payload, caught at the `ide`
  boundary. rust-analyzer therefore requires unwinding panics.
- **Strict layering.** Lower layers know nothing about upper ones: `syntax`
  knows nothing about salsa or LSP; `base-db` knows nothing about Cargo or
  the file system; only the `rust-analyzer` crate knows about LSP and JSON.

rust-analyzer is also unusual sociologically: it is simultaneously an
independent project (released weekly, shipped as a VS Code extension and as
binaries via rustup) *and* a subtree of the `rust-lang/rust` monorepo, kept in
sync via [josh](https://github.com/josh-project/josh) (see Chapter 11). Parts
of rustc are reused through the `ra-ap-rustc_*` crates-io mirrors — including,
since the retirement of chalk, rustc's next-generation trait solver.

### A note on contribution policy

Two policies maintainers must enforce on incoming PRs:

- **AI disclosure** (`AI_POLICY.md`, `CONTRIBUTING.md`): all AI usage must be
  disclosed in commit messages.
- **Generated code is committed**: many files (AST definitions, docs,
  configuration reference) are produced by `cargo xtask codegen` and checked
  in; CI verifies they are up to date.

---

# Chapter 2: Repository Map

The repository is a single Cargo workspace (`Cargo.toml` at the root) with
members `crates/*`, `lib/*`, and `xtask/`.

```
rust-analyzer/
├── crates/          # the product: ~40 tightly-coupled, unpublished crates (version 0.0.0)
├── lib/             # independent libraries, published to crates.io with real semver
├── xtask/           # the "build system": codegen, tidy, dist, release automation
├── editors/code/    # the VS Code extension (TypeScript)
├── docs/book/       # the user + contributor manual (mdBook)
├── bench_data/      # corpus for metrics/benchmarks
├── josh-sync.toml   # config for the rust-lang/rust subtree sync
├── triagebot.toml   # rust-lang triagebot configuration
├── AI_POLICY.md     # AI-assisted contribution policy
└── rust-version     # pin for the rust-lang/rust sync
```

## 2.1 The crates, by layer

The ~40 crates in `crates/` form a strict DAG. Grouped bottom-up:

**Foundation (no project-specific knowledge):**

| Crate | Purpose |
| --- | --- |
| `stdx` | "Missing std" helpers, plus `never!`/`always!` macros |
| `paths` | Typed absolute/relative UTF-8 paths (`AbsPathBuf`); `std::path` is avoided in upper layers |
| `intern` | Global `Arc`-based interning (`Interned<T>`, `Symbol`) |
| `edition` | The `Edition` enum (2015/2018/2021/2024), shared by parser and semantics |
| `profile` | CPU/memory profiling helpers (`RA_COUNT`, heap stats) |
| `toolchain` | Locating `cargo`/`rustc` binaries |
| `macros` | Internal proc macros |

**Syntax (Chapter 4):**

| Crate | Purpose |
| --- | --- |
| `parser` | Hand-written recursive-descent parser; events in/out, no tree knowledge |
| `syntax` | Rowan-based lossless syntax trees + generated typed AST; the "entry point" crate |
| `syntax-bridge` | Conversions between syntax trees and token trees |

**Macros (Chapter 5):**

| Crate | Purpose |
| --- | --- |
| `tt` | Token trees (the macro currency) |
| `mbe` | `macro_rules!` (Macros By Example) expansion |
| `cfg` | `cfg` expression parsing and evaluation |
| `span` | Spans and hygiene (`SyntaxContext`) for macro expansion |
| `hir-expand` | Salsa-cached macro expansion; `HirFileId` (real file *or* macro expansion) |
| `proc-macro-api` | Client for the out-of-process proc-macro server |
| `proc-macro-srv`, `proc-macro-srv-cli` | The proc-macro server: loads proc-macro dylibs via a vendored rustc bridge |

**Semantics (Chapter 6):**

| Crate | Purpose |
| --- | --- |
| `base-db` | Salsa database foundation; *input* queries (file text, crate graph, cfg) |
| `query-group-macro` | Proc macro emulating old-salsa query groups on top of salsa 0.27 |
| `hir-def` | Name resolution: item trees, `DefMap`, bodies; the "ECS" id soup |
| `hir-ty` | Type inference, trait solving (rustc next-trait-solver), const eval, MIR, layouts |
| `hir` | The façade: OO-flavored API over the id-based internals; `Semantics` |

**IDE (Chapter 7):**

| Crate | Purpose |
| --- | --- |
| `ide-db` | `RootDatabase` (the concrete salsa DB), symbol index, reference search, shared helpers |
| `ide-assists` | Code actions / refactorings |
| `ide-completion` | Completions |
| `ide-diagnostics` | Diagnostics rendering + quickfixes |
| `ide-ssr` | Structural search & replace |
| `ide` | Public façade: `AnalysisHost` / `Analysis`, POD result types |

**Loading & server (Chapters 8–9):**

| Crate | Purpose |
| --- | --- |
| `vfs`, `vfs-notify` | Virtual file system snapshots; file watching |
| `project-model` | `cargo metadata`, sysroot discovery, `rust-project.json` → `CrateGraph` |
| `load-cargo` | Batch project loading, used by the CLI and other consumers |
| `rust-analyzer` | The binary: LSP server, main loop, config, flycheck, CLI tools |

**Test support:** `test-utils` (fixtures, minicore), `test-fixture`.

## 2.2 `lib/` — published libraries

`lib/` holds genuinely reusable libraries with real versions and semver,
published to crates.io: `la-arena` (index-based arenas), `line-index`
(line/column ↔ offset), `lsp-server` (generic LSP transport), `smol_str`,
`text-size`, and `ungrammar` (the grammar DSL). The workspace consumes the
crates-io releases by default (see `[workspace.dependencies]`); `[patch]`
lines exist in the root `Cargo.toml` for local development.

## 2.3 Layering rules (the things PRs get rejected for)

- `syntax` must stay independent of salsa, LSP, and the rest of the tree.
- `base-db` and below know nothing about file paths (`FileId` is opaque) or
  the build system (cfg flags yes, Cargo features no — Cargo lowers features
  to cfgs before they reach the analyzer).
- `hir-*` crates are *not* an API boundary and never will be; `hir` is.
- Only `crates/rust-analyzer` may know about LSP and serde serialization.
  Types in `ide` and below are deliberately *not* `Serialize`: serializable
  types become accidental IPC contracts.
- The `ide` API is "POD types with public fields", phrased in editor
  vocabulary (offsets, labels), designed for a hypothetical ideal Rust IDE —
  not for LSP's convenience.

---

# Chapter 3: The Big Picture

## 3.1 From keystroke to screen

```mermaid
flowchart TD
    subgraph editor [Editor]
        E[VS Code + extension]
    end
    subgraph server [rust-analyzer process]
        ML[main_loop<br/>crates/rust-analyzer]
        VFS[VFS overlays + snapshots]
        IDE[ide: Analysis / AnalysisHost]
        HIR[hir façade + Semantics]
        TY[hir-ty: inference, trait solving]
        DEF[hir-def: name resolution]
        EXP[hir-expand: macro expansion]
        SYN[syntax: rowan trees]
        PAR[parser]
        DB[(salsa RootDatabase)]
    end
    subgraph external [External processes]
        CARGO[cargo metadata / cargo check]
        PMS[proc-macro-srv]
    end

    E -- "LSP over stdio" --> ML
    ML -- "didChange → set_file_text" --> VFS
    VFS -- "apply_change (input queries)" --> DB
    ML -- "requests → snapshot" --> IDE
    IDE --> HIR
    HIR --> TY
    TY --> DEF
    DEF --> EXP
    EXP --> SYN
    SYN --> PAR
    IDE -.-> DB
    HIR -.-> DB
    TY -.-> DB
    DEF -.-> DB
    EXP -.-> DB
    ML -- "project model, flycheck" --> CARGO
    EXP -- "expand via proc-macro-api" --> PMS
```

The lifecycle of a typical interaction:

1. **Startup.** The editor spawns `rust-analyzer` and the server discovers
   the workspace: it runs `cargo metadata`, finds the sysroot, runs build
   scripts (to learn `OUT_DIR` and collect proc-macro dylibs), and lowers all
   of it into a `CrateGraph` — pure data, no Cargo concepts (Chapter 8).
2. **Input.** File contents (from disk via the VFS, or editor overlays for
   open files) and the crate graph are applied to the salsa database as
   *input queries*. The core never reads files itself.
3. **Query.** An LSP request (say, hover) is dispatched in the main loop to a
   handler running on a thread pool against an immutable `Analysis` snapshot.
   The handler calls into `ide`, which calls `hir`, which lazily triggers
   name resolution, macro expansion, and type inference for exactly the code
   needed — each step a memoized salsa query.
4. **Change.** The user types; `didChange` arrives; the main loop applies the
   delta to the VFS and database. Salsa bumps its revision, pending queries
   on other threads observe it and unwind with `Cancelled`, and the server
   retries or drops the affected requests.

## 3.2 Why three representations of code?

A maintainer touching anything between `parser` and `hir` should keep the
three-layer data model in mind:

```mermaid
flowchart LR
    SRC["Source text<br/>(String, per file)"] --> CST["Syntax tree<br/>(rowan, lossless, per file)"]
    CST --> TT["Token trees<br/>(tt, macro currency)"]
    TT --> CST
    CST --> HIRD["hir-def IDs + DefMap<br/>(per crate, position-independent-ish)"]
    HIRD --> HIRT["hir-ty types<br/>(per body, inferred)"]
```

- The **syntax tree** is a value type: fully determined by the file's text,
  no interner, no semantic info, built per file (enabling parallel parsing).
  This is what assists and refactorings manipulate.
- **Token trees** are the macro interchange format; macro expansion is a
  `tt → tt` transformation, after which the result is re-parsed.
- **HIR** is keyed by salsa-interned IDs. Crucially, hir exists only in the
  context of a particular crate instance: the same file analyzed as part of
  two crates (e.g. shared between targets, or with different cfgs) produces
  *different* HIR.

The boundary design between the per-file syntax world and the per-crate
semantic world — and the machinery to map between them (`Semantics`,
source maps) — is where most of rust-analyzer's essential complexity lives.
Chapters 4–6 walk through it bottom-up.

---

# Chapter 4: The Syntax Layer

Crates: `parser`, `syntax`, `lib/ungrammar`. Reference doc:
`docs/book/src/contributing/syntax.md`.

## 4.1 The parser: trees from events

`crates/parser` is a hand-written recursive-descent parser (inspired by
Kotlin's parser and rustc's old libsyntax). Two properties define it:

- **It is token- and tree-agnostic.** The parser sees an abstract `Input`
  (a flat list of token kinds) and produces an `Output`: a flat stream of
  `Step`s — `Enter`/`Exit` node, `Token`, `Error`, `FloatSplit`
  (`crates/parser/src/lib.rs`). It never constructs a tree itself. This is
  what lets the *same* grammar code parse both real source text and `tt`
  token streams from macro expansion.
- **It never fails.** Malformed input yields `ERROR` nodes plus an error
  side-table, never a `Result::Err`. There is a step limit
  (`PARSER_STEP_LIMIT`) as a backstop against non-termination bugs.

Entry points matter for macros: besides `TopEntryPoint::SourceFile` there
are entries for `MacroItems`, `MacroStmts`, `Expr`, `Type`, `Pattern`,
`MetaItem`, and `PrefixEntryPoint` variants corresponding to `macro_rules!`
fragment specifiers (`$e:expr` etc.).

The grammar lives in `crates/parser/src/grammar/` (modules: `expressions`,
`items`, `patterns`, `types`, `paths`, `params`, `generic_params`,
`generic_args`, `attributes`). Conventions: `foo()` parses a production and
assumes it's at the right token; `opt_foo()` may parse nothing. The parser
is edition-aware (`crates/edition` defines the `Edition` enum); contextual
keywords like `dyn` (2015 vs 2018+) are resolved per edition.

**Inline parser tests.** Grammar functions carry comments like
`// test function_with_zero_parameters` followed by a code snippet. Running
`cargo test -p xtask` extracts these into files (committed under
`crates/parser/test_data/`) and the test runner snapshot-compares parse
trees. Adding a parser feature means: edit grammar code, add a `// test`
comment, run `cargo test -p xtask`, then `UPDATE_EXPECT=1 cargo test -p parser`.

## 4.2 Rowan: green and red trees

`crates/syntax` builds trees with [rowan](https://github.com/rust-analyzer/rowan)
(pinned exactly: `rowan = "=0.15.18"`, deliberately pre-1.0 so semver-breaking
changes stay cheap). The model is the same as Roslyn's:

- A **green tree** is an immutable, position-independent DST: each node is a
  single allocation `[refcount | kind | text_len | children…]`. Identical
  subtrees are deduplicated; in `1 + 1` the two `1` tokens share one green
  token. Green trees store *no* parent pointers and *no* absolute offsets.
- A **red tree** (`SyntaxNode`) is a cheap cursor over the green tree that
  adds parent pointers and absolute text offsets, materialized lazily.

Key invariants (enforced by review, not the compiler):

- The tree is **lossless**: every byte of input, including whitespace and
  comments, is in the tree. `syntax_node.text() == original_text` always.
- The tree is a **value type**: no interner, no semantic data, fully
  determined by file content. This makes trees trivially shareable across
  threads and snapshots, and makes refactorings (which build new trees)
  tractable.
- **Per-file**: enables parallel parsing; nothing in `syntax` knows about
  crates or projects.
- **`syntax` is an API boundary** independent of the rest of the tree: no
  salsa, no LSP. Useful tooling can be built on it alone.

There is limited **incremental reparsing** (`incremental_reparse` in
`crates/syntax/src/lib.rs`): edits inside a block or token are reparsed
locally; anything else falls back to a full-file reparse. Since parsing is
fast and per-file, this is an optimization, not a load-bearing mechanism.

## 4.3 The typed AST and ungrammar

On top of untyped `SyntaxNode`s sits a generated, typed AST: `ast::Fn`,
`ast::StructDef`, etc. — zero-cost newtype wrappers with a
`AstNode::cast(SyntaxNode) -> Option<Self>` constructor and accessor methods
that *return `Option` even where the grammar requires presence* (error
resilience again).

The AST shape is described declaratively in `crates/syntax/rust.ungram`,
written in [ungrammar](https://rust-analyzer.github.io/blog/2020/10/24/introducing-ungrammar.html)
(`lib/ungrammar`). Ungrammar describes the *tree shape*, not a parsing
algorithm — ambiguity is fine, precedence is absent. `cargo xtask codegen`
(specifically `xtask/src/codegen/grammar.rs`) lowers it into:

- `crates/parser/src/syntax_kind/generated.rs` — the `SyntaxKind` enum;
- `crates/syntax/src/ast/generated/{nodes,tokens}.rs` — the typed AST.

All generated files are **committed**; CI checks they are in sync. Changing
the grammar therefore touches three places: `rust.ungram` (shape), the
hand-written parser grammar (recognition), and regenerated files.

Note the bootstrapping invariant: codegen does *not* use rust-analyzer to
parse Rust; it uses `syn` and string munging, to keep the build simple.

## 4.4 Editing syntax trees

Since trees are immutable, "mutation" means producing new trees. There are
three idioms in the codebase, from oldest to newest:

1. builder-style construction via `ast::make` (creates detached nodes from
   strings — the blunt instrument);
2. `ted` (tree editing) APIs for in-place-looking edits on mutable clones;
3. `SyntaxEditor` / `SyntaxFactory`, the newer structured-editing API that
   records edits and supports annotations, used by newer assists.

When writing or reviewing assists, prefer the editor APIs over raw text
manipulation; they compose with snippet insertion and import insertion.

---

# Chapter 5: Macros and Spans

Crates: `tt`, `mbe`, `cfg`, `span`, `syntax-bridge`, `hir-expand`,
`proc-macro-api`, `proc-macro-srv`, `proc-macro-srv-cli`.

Macro expansion is where rust-analyzer earns its keep — and where most of
the subtle bugs live. The pipeline:

```mermaid
flowchart LR
    CALL["macro call site<br/>(syntax subtree)"] -- syntax-bridge --> ARG["tt::TopSubtree<br/>(spans attached)"]
    ARG -- "mbe / builtin / proc-macro-srv" --> OUT["tt::TopSubtree<br/>(expanded)"]
    OUT -- "syntax-bridge + parser" --> TREE["SyntaxNode of expansion<br/>+ ExpansionSpanMap"]
```

## 5.1 Token trees (`tt`)

`tt::TokenTree` is `Leaf` (ident/punct/literal) or `Subtree` (delimited
group). The representation is *flat*, not recursive: a subtree stores its
delimiter and the count of following token trees in a single vector
(`crates/tt/src/lib.rs`). Every token carries a span.

## 5.2 Spans and hygiene (`span`)

A `Span` is `{ range: TextRange, anchor: SpanAnchor, ctx: SyntaxContext }`
(`crates/span/src/lib.rs`). Two design decisions to internalize:

- **Spans are anchored, not absolute.** `SpanAnchor` is
  `{ file_id: EditionedFileId, ast_id: ErasedFileAstId }` — the range is
  relative to a nearby AST item, not to the file start. This is the
  incrementality trick: editing the top of a file does not shift (and thus
  does not invalidate) spans anchored to items below it.
- **Hygiene is a `SyntaxContext`,** an interned chain of macro expansions
  with transparency levels (`crates/span/src/hygiene.rs`), modeled on
  rustc's implementation of the Flatt hygiene algorithm. The root context is
  `SyntaxContext(0)`; each expansion layers `outer_expn` +
  `outer_transparency` on top.

`EditionedFileId` packs a `FileId` (19 bits) and `Edition` (3 bits) into a
`u32` — file identity in the semantic layers always carries the edition.

`crates/syntax-bridge` converts between syntax trees and token trees:
`syntax_node_to_token_tree` (attaching spans via a `SpanMapper`) and
`token_tree_to_syntax_node` (running the parser over the token stream and
producing an `ExpansionSpanMap`). It also desugars doc comments into
`#[doc = "…"]` attributes, with different string-quoting rules for MBE vs
proc-macro consumers.

## 5.3 Declarative macros (`mbe`)

`mbe` implements `macro_rules!` (and the unstable `macro` 2.0 syntax):
`DeclarativeMacro::parse_macro_rules` / `expand` in `crates/mbe/src/lib.rs`.
Expansion tries each rule's LHS matcher against the input; on success it
transcribes the RHS; on universal failure it reports the rule that matched
furthest. Nested repetitions bind metavariables to *trees* of matches, not
flat lists (see the worked example in `crates/mbe/src/expander.rs` comments).

`cfg` is the small crate that parses and evaluates `cfg(...)` expressions
against a `CfgOptions` set; `hir-expand`'s `cfg_process` module uses it to
process `#[cfg]`/`#[cfg_attr]` *before* expansion.

## 5.4 `hir-expand`: salsa-cached expansion

`hir-expand` lifts macro expansion into the salsa world:

- **`HirFileId`** is the load-bearing abstraction: either a real
  `EditionedFileId` or a `MacroCallId` (an interned macro call). Everything
  downstream (`hir-def`, `hir-ty`, `Semantics`) operates on `HirFileId`,
  which is why IDE features work *inside* macro expansions.
- `MacroCallLoc` records the definition (`MacroDefKind`: declarative,
  builtin fn-like / attr / derive / eager, or proc-macro), the calling
  crate, the call kind (fn-like / derive / attr), and the hygiene context.
- `ExpandDatabase` queries (`crates/hir-expand/src/db.rs`) memoize
  `parse_macro_expansion` per `MacroCallId`; because `MacroCallId` is
  salsa-interned, expansions have stable identity across edits.
- **`ExpansionInfo`** (`crates/hir-expand/src/lib.rs`) provides the
  bidirectional range mapping (`map_range_down`, `map_range_up_once`)
  between a macro call and its expansion — the primitive under
  `Semantics::descend_into_macros` and friends.
- **Eager macros** (`concat!`, `env!`, `include!`…) are expanded in the
  *caller's* context before argument passing — `include!` in particular
  punches a hole in the "per-file" worldview and has dedicated pathways
  (`original_file_respecting_includes`).

There is also a **fixup** pass: before handing a syntactically broken macro
argument to expansion, hir-expand patches obvious incompletenesses (e.g.
`x.` while typing a method call) and marks the patched tokens with a
sentinel AST id so they can be stripped from the output. This is essential
for completion inside macro calls.

## 5.5 Proc macros: out-of-process by design

Proc macros are arbitrary user code compiled as dylibs. rust-analyzer never
loads them into its own process:

- `proc-macro-api` (client, in-process) talks over a versioned IPC protocol
  to `proc-macro-srv-cli` (the `rust-analyzer-proc-macro-srv` binary), which
  wraps `proc-macro-srv` (server). The protocol has explicit version gates
  (`crates/proc-macro-api/src/lib.rs`: e.g. `RUST_ANALYZER_SPAN_SUPPORT`,
  `HASHED_AST_ID`) and the client adapts to older servers — the server
  shipped by rustup can lag the analyzer.
- The server loads the proc-macro dylib with `libloading`, snapshots and
  scopes environment variables per expansion, runs each expansion on a
  thread with a fixed 8 MiB stack, and catches panics. A crashing or
  panicking proc macro must never take down analysis — at worst it produces
  an expansion error.
- The bridge code interfacing with the dylib is a **vendored copy of
  rustc's unstable `proc_macro` bridge**: the server must be built by the
  *same* rustc version that built the proc-macro dylibs (ABI compatibility),
  which is why rustup ships a `rust-analyzer-proc-macro-srv` component built
  in-tree with rustc, and why `proc-macro-srv` has an `in-rust-tree` feature.
- Proc macros may be non-deterministic, which is fundamentally at odds with
  salsa's memoization. The expansion query treats them as deterministic
  anyway; "rebuild proc macros" / server restart is the escape hatch.

**Maintainer gotchas** (from FIXMEs with architectural weight):
`EagerCallInfo` interning can leak near-duplicate subtrees;
`ExpansionInfo::map_range_down` is a linear scan over the span map;
attribute macros on statements/expressions (`stmt_expr_attributes`) are
incompletely supported; the proc-macro server pool currently serializes
expansions, so a slow proc macro can stall concurrent salsa queries.

---

# Chapter 6: The Semantic Layer

Crates: `base-db`, `query-group-macro`, `intern`, `hir-def`, `hir-ty`,
`hir`. These are "the compiler part" — ECS-flavored, id-based, deeply
salsa-integrated, and explicitly **not** an API boundary except for `hir`.

## 6.1 base-db: the ground state

`base-db` defines the salsa inputs — the facts pushed in from outside
(`crates/base-db/src/lib.rs`):

- `FileText` — content of each `vfs::FileId`;
- `SourceRootInput` / `FileSourceRootInput` — partition of files into
  source roots (a workspace member, a dependency, the sysroot…);
- `LocalRoots` / `LibraryRoots` — which roots are workspace-local;
- the **crate graph** (`Crate` inputs + `AllCrates`): per crate, its root
  file, edition, cfg options, env, dependencies, and origin. Deliberately
  build-system-agnostic: cfgs yes, Cargo features no; `FileId`s are opaque,
  paths don't exist down here.

**Durability** is the mechanism behind the headline invariant. Library and
sysroot inputs are set with `Durability::HIGH`, workspace files with lower
durability; salsa can then skip whole dependency-validation subtrees when
only a low-durability input changed. Combined with the `ItemTree`
firewall (§6.2), typing in a body touches almost nothing.

Salsa is the **new** salsa (0.27): `#[salsa::input]`/`#[salsa::tracked]`/
`#[salsa::interned]` structs, not the old query-group style. The
`query-group-macro` crate provides a `#[query_group]` proc macro that
re-creates the old trait-based query-group ergonomics on top of new salsa —
most of `hir-def`/`hir-ty`'s database traits (`DefDatabase`, `HirDatabase`)
are written with it. LRU capacities and cycle-recovery strategies are set
per query (`#[salsa::lru]`, `#[salsa::cycle]`); e.g. parse trees have an
LRU of 128, borrowck results 2024.

**Cancellation** is salsa's: applying an input change bumps the revision
and pending queries on other threads unwind with a `Cancelled` payload,
caught in `ide` (`Analysis::with_db` wraps everything in `Cancelled::catch`).

## 6.2 hir-def: from trees to IDs

`hir-def` answers "what items exist and what do names refer to". The
pipeline:

```mermaid
flowchart LR
    ST["SyntaxTree (per HirFileId)"] --> IT["ItemTree<br/>items only, no bodies"]
    IT --> DM["DefMap (per crate)<br/>module tree + scopes"]
    DM --> DEFS["interned IDs:<br/>FunctionId, StructId, ..."]
    DEFS --> BODY["Body / ExpressionStore<br/>(per DefWithBodyId)"]
```

- **`ItemTree`** (`crates/hir-def/src/item_tree.rs`) condenses a file's
  syntax tree into a summary of its top-level items, with bodies erased.
  This is the **incrementality firewall**: editing a function body changes
  the syntax tree but produces an identical `ItemTree`, so every downstream
  query (name resolution, signatures, the world) backdates and nothing
  recomputes.
- **`DefMap`** (`crates/hir-def/src/nameres/`) is the crate's module tree
  with per-module scopes. Computing it — "collection" — interleaves import
  resolution and macro expansion to a **fixed point**: collect items, try
  to resolve imports and macro calls, expand what resolved, re-collect what
  the expansions produced, repeat. Glob imports, `#[macro_use]`,
  `macro_rules!` textual scoping, derives, and attribute macros all meet
  here; `nameres/collector.rs` is among the most subtle files in the repo.
- **IDs.** Definitions are salsa-interned: `FunctionId` ↔ `Lookup` to a
  `Loc` (container + `AstId`). An `AstId` is itself position-independent
  (an index in a per-file map of item nodes), so IDs survive edits below
  item granularity. The `impl_intern!` macro family wires this up.
- **Bodies.** `Body` (the `expr_store` module) lowers expressions and
  patterns into `la-arena` arenas (`ExprId`, `PatId`) with a parallel
  `ExpressionStoreSourceMap` mapping ids back to syntax pointers. The
  source map is how diagnostics computed on HIR point at precise source
  ranges — and it's a separate query, so consumers that don't need syntax
  back-references don't pay for them.

Remember the contextuality invariant: HIR exists only relative to a crate
instance. A file shared by two crates (or one crate appearing twice in the
graph with different cfgs) has two independent sets of HIR.

## 6.3 hir-ty: types, traits, MIR

`hir-ty` is the largest semantic crate. The current architecture is the
result of the **chalk → rustc next-trait-solver migration** (completed; no
chalk dependency remains):

- **Type representation** is `rustc_type_ir`-based: `Ty<'db>` is
  `rustc_type_ir::Ty<DbInterner<'db>>` where `DbInterner`
  (`crates/hir-ty/src/next_solver/interner.rs`) implements rustc's
  interner traits over salsa-backed storage. Interned values are
  `Arc`-backed `Stored*` types with lifetime-erasure at the storage
  boundary — the `'db` lifetime on `Ty` is advisory and transmuted at the
  edges. Treat that unsafety with respect when touching the interner.
- **Inference** runs per body: `infer_query(db, def)` builds an
  `InferenceContext` (`crates/hir-ty/src/infer.rs`), walks the body
  arena, and records results into `ArenaMap`s keyed by `ExprId`/`PatId`
  (`InferenceResult`). Method resolution, autoderef, closure capture
  inference, and coercion live here.
- **Trait solving** goes through `ra-ap-rustc_next_trait_solver` — the same
  solver code rustc uses, parameterized over `DbInterner`. Queries
  canonicalize their inputs so results are position-independent and
  cacheable.
- **MIR** (`crates/hir-ty/src/mir/`): rust-analyzer lowers bodies to its
  own MIR, used for **const evaluation** (a real interpreter with memory
  allocations and a `MemoryMap`) and **borrow-check-lite** diagnostics
  (e.g. "value moved" highlights, mutability inference for `let mut`
  suggestions). It is not a full borrowck and does not aim to be.
- **Layouts** (`crates/hir-ty/src/layout.rs`) reuse `ra-ap-rustc_abi` to
  compute struct/enum layouts — surfaced in hover ("size = …, align = …").

The `ra-ap-rustc_*` crates are auto-published snapshots of rustc internals
(`rustc_type_ir`, `rustc_abi`, `rustc_lexer`, `rustc_pattern_analysis`,
`rustc_parse_format`, `rustc_index`, …) so rust-analyzer builds on stable.
Version bumps of this family (currently 0.165) arrive regularly via the
rust-lang/rust sync (Chapter 11) and can bring behavioral changes — review
them with care.

## 6.4 hir: the façade, and `Semantics`

`crates/hir` wraps the id-soup into an OO API: `Module`, `Function`,
`Struct`, `Trait`, `Type` — inert-looking value types whose methods take
`db` and *compute* lazily. The rules:

- IDE crates **never** touch `hir-def`/`hir-ty` directly (with narrow,
  grandfathered exceptions); `hir` is the API boundary and its job is to
  hide ids, queries, and lowering details.
- `hir` is also where raw diagnostics from `hir-def` (unresolved imports,
  inactive cfg code…) and `hir-ty` (type mismatches, missing fields…) get
  collected into the `AnyDiagnostic` enum that `ide-diagnostics` consumes.

The crown jewel is **`Semantics<'db>`** (`crates/hir/src/semantics.rs`),
the bridge between syntax and semantics:

- `source_to_def`: map a syntax node to its definition, by resolving the
  *parent* syntax to a parent def, then asking the def for its child
  source map and finding the node among the children (a recursive
  pattern shared with Roslyn and the Kotlin compiler).
- `descend_into_macros` / token descent: map a token at a macro *call
  site* to the corresponding token(s) inside expansions — possibly many,
  one per expansion the token participates in.
- `Semantics` caches the syntax trees it has analyzed so node identity is
  stable within one analysis session.

Nearly every IDE feature starts with
`Semantics::resolve_*` or a token descent; when an IDE feature misbehaves
inside macros, this is where to look first.

---

# Chapter 7: The IDE Layer

Crates: `ide`, `ide-db`, `ide-assists`, `ide-completion`,
`ide-diagnostics`, `ide-ssr`.

## 7.1 `ide`: Analysis and AnalysisHost

`crates/ide/src/lib.rs` defines the consumer-facing API:

- **`AnalysisHost`** owns the mutable `RootDatabase`;
  `apply_change(ChangeWithProcMacros)` transactionally updates inputs
  (bumping salsa's revision and thereby cancelling in-flight work).
- **`Analysis`** is an immutable snapshot (a cheap clone of the database —
  salsa storage is `Arc`-shared). Every method runs through
  `Analysis::with_db`, which catches `Cancelled` unwinds and returns
  `Cancellable<T>`.

API style is rigid and worth enforcing in review: plain-old-data results
(`NavigationTarget`, `HoverResult`, `FileRange`, …) with public fields,
editor vocabulary (offsets, labels — not defs and types), no syntax or HIR
types escaping, nothing serializable. Each feature is one module with a
`// Feature: Name` doc comment that xtask codegen scrapes into the manual
(`docs/book/src/features.md` is generated).

## 7.2 `ide-db`: the shared substrate

- **`RootDatabase`** (`crates/ide-db/src/lib.rs`) is *the* concrete salsa
  database for the whole stack — `#[salsa::db]` over
  `ManuallyDrop<salsa::Storage<Self>>` (manually dropped to skip expensive
  drop glue). All database traits from `base-db` up through `hir` are
  implemented here.
- **Symbol index** (`symbol_index.rs`): per-file/per-library FST
  (finite-state-transducer) indexes over symbol names, unioned at query
  time; powers workspace-symbol search and fuzzy lookups (modes: exact,
  prefix, fuzzy; filters for types-only, library inclusion, etc.).
- **Reference search** (`search.rs`) is the classic two-phase trick: fast
  *text* search for the identifier narrows candidate files/offsets, then
  each candidate is *semantically* verified by resolving it and comparing
  definitions. `SearchScope` keeps the text pass as small as possible
  (e.g. a `let` binding only searches its enclosing function).
- **`SourceChange`** (`source_change.rs`) is the universal edit currency:
  per-file `TextEdit`s plus optional `SnippetEdit` (tab stops/placeholders),
  plus `FileSystemEdit` for create/move operations — built via
  `SourceChangeBuilder`, consumed by assists, quickfixes, rename, SSR.
- Helpers everything uses: `FamousDefs` (well-known std items),
  `imports/insert_use.rs` (import insertion respecting the configured
  granularity), `rename.rs`, `defs.rs` (`Definition` — the unified
  "thing a name refers to" enum).

## 7.3 Assists

An assist handler is `fn(&mut Assists, &AssistContext<'_>) -> Option<()>`
in `crates/ide-assists/src/handlers/`. The contract is **two-phase**:

1. *Applicability* must be cheap — assists are computed on every cursor
   move. Handlers bail early (`return None`) using syntax-level checks
   where possible.
2. The actual edit is computed inside the closure passed to
   `Assists::add(...)`, which only runs when the client *resolves* the
   assist (`AssistResolveStrategy`).

Each handler has an `// Assist: assist_id` doc comment with a
before/after example; `cargo xtask codegen` turns those into both the
user manual and `crates/ide-assists/src/tests/generated.rs` (a committed,
generated test file). Tests use `check_assist(handler, before, after)`
with `$0` cursor markers.

Philosophy: assists may be heuristic and occasionally inapplicable in
exotic cases — user-invoked, user-reviewed. Diagnostics (next section)
must not guess.

## 7.4 Completion

`ide-completion` is its own pipeline because completion runs in the
hottest path (every keystroke) against *broken* code:

1. `CompletionContext::new` re-parses the file with a **fake identifier**
   spliced in at the cursor (the file as-typed often doesn't parse into a
   useful tree), then classifies the position into a
   `CompletionAnalysis` (name, name-ref, lifetime, string literal, attr…)
   with rich context (`PathCompletionCtx`: qualifier, expected type,
   call-parens presence, …). This includes *speculative macro
   re-expansion* of the patched input — see `context.rs`.
2. Per-kind providers in `completions/` fill a `Completions` accumulator.
3. Items get `CompletionRelevance` scores (type match, name prefix match,
   locality…) — ranking is computed in-server, not left to the client.
4. Expensive parts of an accepted item (auto-import insertion) are deferred
   to `resolve_completion_edits` — the LSP `completionItem/resolve`
   round-trip — so they're only paid for the chosen item.

## 7.5 Diagnostics

`ide-diagnostics` merges three sources: syntax errors (from parsing),
semantic `AnyDiagnostic`s (from `hir`, see §6.4), and handler-specific
analysis. Organization is one file per diagnostic code in `handlers/`
(`missing_fields.rs`, `unresolved_import.rs`, …), each with a
`// Diagnostic: code` doc comment (scraped into the manual) and optional
quickfixes (`fixes: Option<Vec<Assist>>`).

Notable mechanics: lint-level resolution walks `#[allow]`/`#[warn]`/
`#[deny]` attributes up the syntax ancestors to compute effective severity,
including for rustc and clippy lint names (`crates/ide-db/src/generated/lints.rs`
is generated from rustc metadata); diagnostics inside *external* macros
are suppressed by default.

These are rust-analyzer's *native* diagnostics — computed live, on broken
code. They complement (and are deliberately deduplicated against) the
`cargo check` diagnostics that flycheck provides (Chapter 9).

## 7.6 SSR

`ide-ssr` implements structural search & replace:
`pattern ==>> template` with `$var` placeholders. Matching is semantic,
not textual — paths in the pattern are resolved and compared by
*resolution*, so `foo::bar` matches `bar` under a `use foo::bar`. Used
both as a user feature and occasionally for scripted refactorings.

## 7.7 Testing in this layer

Everything is fixture + expect-test based (Chapter 10): `check_assist`,
`check_diagnostics`, `check_edit` (completion), and `check(...)` patterns
with `expect![[...]]` snapshots updated by `UPDATE_EXPECT=1`. There are
no mocks and no API-shape tests — tests assert rendered outputs, which
keeps refactoring cheap.

---

# Chapter 8: Project Loading and the VFS

Crates: `vfs`, `vfs-notify`, `paths`, `project-model`, `load-cargo`,
`toolchain`. This is the layer that turns a messy real-world checkout into
the clean `CrateGraph` + file inputs that Chapter 6 assumed.

## 8.1 The VFS

The analysis core never reads files; the VFS (`crates/vfs`) is the sole
owner of "what does file X contain":

- `VfsPath` abstracts over real paths (`AbsPathBuf` from `crates/paths` —
  typed, always-absolute, UTF-8) and `VirtualPath`s (tests). The VFS does
  **not** assume one global filesystem: path APIs take an existing path as
  a "filesystem witness", so one server could in principle serve files from
  several machines.
- `Vfs` interns paths to `FileId`s (u32) and stores current contents plus
  an accumulated change log; the main loop drains it with `take_changes()`
  and converts the batch into one salsa `apply_change`.
- **Editor overlays win over disk.** Files open in the editor (tracked in
  `mem_docs`) are owned by the client via `didOpen`/`didChange`; watcher
  events for those paths are ignored until `didClose`.
- `vfs-notify` runs the `notify`-based file watcher on its own thread,
  loading and watching the directory roots it is configured with and
  streaming results back over a channel. Loading the workspace initially
  *is* just a big stream of these messages (`vfs::loader::Message::Loaded`
  / `Progress`).

## 8.2 project-model: from Cargo.toml to CrateGraph

`crates/project-model` understands three project shapes
(`ProjectManifest`): `CargoToml`, `ProjectJson` (the `rust-project.json`
format for non-Cargo build systems — Buck, Bazel, rustc's own build), and
`CargoScript` (single-file `#!`-style cargo scripts). Loading a Cargo
workspace involves several *external process invocations*, all of which
can fail and all of which are treated as progressively-enhancing:

1. `cargo metadata` → packages, targets, features, dependency resolution
   (`CargoWorkspace`);
2. sysroot discovery (`rustc --print sysroot`) and loading the sysroot's
   own crate structure (so std/core get analyzed like any other code);
3. `rustc --print cfg` → target cfgs;
4. **build scripts**: `cargo check` run over the workspace
   (`WorkspaceBuildScripts`) to learn each package's `OUT_DIR`, generated
   `cfg`s, and — critically — the paths of compiled **proc-macro dylibs**.

The result is lowered by `ws_to_crate_graph`
(`crates/rust-analyzer/src/reload.rs`) into the abstract `CrateGraph`:
Cargo packages/targets become plain crates, features become cfgs, paths
become `FileId`s. By the time data reaches `base-db`, Cargo has been
erased — that is the architecture invariant from Chapter 2.

A key resilience rule: **rust-analyzer must remain useful when the build
is broken.** Failure to run build scripts or load proc macros degrades
analysis (missing `OUT_DIR` includes, unexpanded proc macros) but must
never block basic IDE features.

`load-cargo` packages this whole pipeline as a library function
(`load_workspace_at`) for the CLI tools (`analysis-stats`, `scip`, …) and
external consumers that want a fully-loaded database without an LSP
server.

## 8.3 rust-project.json

`rust-project.json` is a de-facto-stable interface (stabilized by usage,
as the architecture doc ruefully notes): a JSON description of crates,
their roots, deps, cfgs, and sysroot. Treat changes to it as changes to a
public API. There is also a *project discovery* hook
(`workspace_discoverConfig`) by which an external command can be invoked
to produce `rust-project.json` on demand for monorepo setups.

---

# Chapter 9: The Language Server

Crate: `crates/rust-analyzer` (the binary), plus `lib/lsp-server`
(transport) and `editors/code` (the VS Code client).

## 9.1 Anatomy of the main loop

`lib/lsp-server` provides the dumb transport: a `Connection` of
crossbeam channels speaking LSP's framing over stdio (or TCP/in-memory
for tests). Everything interesting happens in
`crates/rust-analyzer/src/main_loop.rs`, a deliberately *explicit*,
single-threaded event loop:

```mermaid
flowchart TD
    subgraph inputs [Event sources - crossbeam channels]
        LSP[LSP messages from editor]
        TASK[task_pool results]
        FMT[fmt_pool results]
        LOADER[VFS loader messages]
        FLY[flycheck messages]
        TEST[test-run messages]
        DISC[project discovery]
    end
    SEL{select!} --> HE[handle_event on main thread]
    LSP --> SEL
    TASK --> SEL
    FMT --> SEL
    LOADER --> SEL
    FLY --> SEL
    TEST --> SEL
    DISC --> SEL
    HE -->|mutates| GS[(GlobalState)]
    HE -->|spawns work against| SNAP[GlobalStateSnapshot]
    SNAP --> POOL[task_pool threads]
    POOL --> TASK
```

- **`GlobalState`** (mutable, main-thread-only) holds the `AnalysisHost`,
  VFS, config, open-document map (`mem_docs`), diagnostics collection,
  flycheck handles, and the various `OpQueue`s. **`GlobalStateSnapshot`**
  is the immutable view captured for background work.
- **Dispatch tiers** (`handlers/dispatch.rs` + the big match in
  `main_loop.rs`): `on_sync_mut` (state-mutating: shutdown, reload,
  rebuild proc macros) and `on_sync` (sub-millisecond reads like
  `onEnter`, join-lines) run on the main thread; formatting goes to a
  dedicated `fmt_pool` so a slow rustfmt can't clog analysis; everything
  else goes to `task_pool` workers, with latency-sensitive requests
  (completion, semantic tokens) prioritized.
- Events of the same kind are **coalesced**: the loop drains a channel
  with `try_recv` before processing, so a burst of VFS events or `cargo
  check` lines becomes one state update.

**Cancellation, end to end:** an edit arrives → main loop applies it to
the VFS and database (`apply_change` bumps salsa's revision) → background
queries unwind with `Cancelled` → the dispatcher catches the unwind; if
the request is marked retryable (completion is; hover isn't) it is
re-enqueued (`Task::Retry`) and re-run against a fresh snapshot, unless
the client has since cancelled it (`$/cancelRequest`, tracked in
`req_queue`).

## 9.2 Reloading: the OpQueue chain

`reload.rs` orchestrates the state machine that keeps the crate graph in
sync with reality, as a chain of single-flight `OpQueue`s:

`fetch_workspaces` (cargo metadata etc., on a worker thread) →
`fetch_build_data` (build scripts) → `fetch_proc_macros` (dylib loading
via proc-macro-api) → `prime_caches` (parallel cache warming of
frequently-needed queries).

Reloads are requested on startup, on `Cargo.toml`/lockfile changes
(debounced), on relevant config changes, and on explicit
`rust-analyzer/reloadWorkspace`. `switch_workspaces` diffs the new
workspace set against the old to avoid needless crate-graph churn;
`is_quiescent()` (VFS done + all queues idle) gates the
"fully loaded" status reported to the editor. This file is the trickiest
operational code in the server — most "rust-analyzer got stuck/confused"
bugs trace here or to the VFS.

## 9.3 Configuration

Config is declared in `crates/rust-analyzer/src/config.rs` with the
`config_data!` macro, which generates the typed config structs *and* the
documentation/JSON-schema sources. Three scopes exist (global, local =
workspace, client) and settings can come from LSP
(`initializationOptions` + `workspace/configuration`) **and** from
`rust-analyzer.toml` files (user-level and per-directory in the source
tree, "ratoml"), with well-defined precedence. Two artifacts are
generated from the declarations and committed:
`docs/book/src/configuration_generated.md` and the `package.json` schema
of the VS Code extension. Adding an option = add an entry in
`config_data!`, run codegen, wire it into `Config::*` accessors.

## 9.4 Flycheck and diagnostics plumbing

`flycheck.rs` runs `cargo check` (or the configured override) per
workspace, parses the JSON-lines diagnostics, maps them to LSP
(`diagnostics/to_proto.rs`) and merges them into `DiagnosticCollection`
alongside rust-analyzer's native diagnostics (Chapter 7.5), with
generation counters so stale cargo diagnostics get cleared when a new
check run starts. Saving a file restarts the relevant flycheck; progress
is surfaced via LSP progress tokens.

## 9.5 LSP extensions

`crates/rust-analyzer/src/lsp/ext.rs` defines the custom protocol:
server status, memory usage, `viewSyntaxTree` / `viewHir` / `viewMir` /
`expandMacro` (debugging aids), runnables and test discovery, SSR,
related-tests, open-cargo-toml, and more. The contract with editor
maintainers is documented in
`docs/book/src/contributing/lsp-extensions.md`, whose header embeds a
**hash of `ext.rs`**; `cargo xtask tidy` fails if you change the
extensions without updating the doc. Only `crates/rust-analyzer` may
contain LSP/serde types — conversions live in `lsp/to_proto.rs` and
`lsp/from_proto.rs`, and review should reject `ide`-layer types deriving
`Serialize`.

## 9.6 The CLI

The same binary doubles as a batch tool (`crates/rust-analyzer/src/cli/`):

| Subcommand | Use |
| --- | --- |
| `analysis-stats` | Load a project, run full analysis, print timing/memory — the workhorse for performance work and the metrics CI |
| `diagnostics` | Batch-compute native diagnostics |
| `parse`, `symbols`, `highlight` | Dump syntax trees / symbols / highlighting |
| `scip`, `lsif` | Emit code-intelligence indexes (Sourcegraph et al.) |
| `ssr` | Apply structural rewrites from the command line |
| `prime-caches`, `run-tests`, `rustc-tests` | Cache warming; test running; running rustc's test suite through r-a as a correctness corpus |

## 9.7 The VS Code extension

`editors/code` is the reference client: TypeScript, activated by
`Cargo.toml`/`rust-project.json`, spawning the server binary (bundled in
the `.vsix` or found on PATH), passing config through, and implementing
the client side of the LSP extensions (syntax-tree view, runnables UI,
ANSI-colored diagnostics rendering, etc.). Its `package.json`
configuration schema is generated from `config_data!` — do not edit it by
hand. Nightly extension versions use the pre-release channel
(0.4.x; stable is 0.3.x).

---

# Chapter 10: Testing

rust-analyzer's testing strategy is unusual and worth internalizing
before reviewing any PR: tests are **data-driven snapshots**, never
API-shape tests, and they never touch the real standard library or the
network.

## 10.1 The fixture mini-language

Almost every test below the LSP boundary is a string in the fixture
format (`crates/test-utils/src/fixture.rs`, surfaced through
`crates/test-fixture` which builds a real `RootDatabase` from it):

```text
//- minicore: option, iterator
//- /main.rs crate:main deps:dep edition:2021 cfg:test
fn f() { dep::foo($0); }
   // ^^^ annotation attached to the line above
//- /lib.rs crate:dep new_source_root:library
pub fn foo(x: i32) {}
```

- `//- /path.rs` starts a file; inline meta declares the crate
  (`crate:name`), `deps:`, `edition:`, `cfg:`, `env:`, `extern-prelude:`,
  `crate-attr:`, and `new_source_root:local|library` (library roots get
  HIGH durability — fixtures model the workspace/dependency split).
- `$0` marks the cursor (twice for a selection); `// ^^^` carets attach
  expected annotations to the previous line.
- Global headers: `//- minicore: flag,…` (see below),
  `//- proc_macros: identity,…` (built-in fake proc macros),
  `//- toolchain:`.

**minicore** (`crates/test-utils/src/minicore.rs`) is the heart of the
"no std in tests" invariant: a single file containing a miniature `core`,
chopped into `// region:flag … // endregion:flag` sections (~90 flags:
`sized`, `option`, `iterator`, `fn`, `future`, `derive`, …). A fixture
requests only the flags it needs, keeping tests fast and hermetic. When a
test needs a lang item that minicore lacks, extend minicore (gated behind
a new region) rather than pasting `core` snippets into fixtures.

## 10.2 Snapshots and marks

- Expected outputs use [`expect-test`](https://docs.rs/expect-test):
  `expect![[...]]` literals updated in place by `UPDATE_EXPECT=1 cargo test`.
  Parser tests work the same way with `.rast` files under
  `crates/parser/test_data/`.
- `cov_mark::hit!/check!` marks tie a test to the specific code branch it
  exercises, so a future maintainer editing the branch finds the test.
- Style rules: no `#[ignore]`, no `#[should_panic]` — if behavior is
  wrong, write the test asserting the *current* wrong output with a
  comment, so the fix produces a visible snapshot diff.

## 10.3 The test pyramid

1. **Crate-level tests** (the bulk): hir-ty inference snapshots,
   ide-assists `check_assist`, ide-diagnostics `check_diagnostics`, etc.
2. **`ide`-boundary tests**: build `AnalysisHost` from a fixture, call
   `Analysis` methods, snapshot the result.
3. **Heavy integration tests** (`crates/rust-analyzer/tests/`): spawn the
   real server over the LSP protocol, with real cargo and real files —
   gated behind `RUN_SLOW_TESTS=1` and kept deliberately few.
4. **proc-macro-srv tests** require the pinned nightly toolchain
   (`rust-version` file) because of the rustc bridge ABI; CI runs them in
   a dedicated job with `RUSTC_BOOTSTRAP=1`.
5. **Corpus runs** as ultimate regression nets: `analysis-stats` on the
   repo itself and on the sysroot in CI; `rust-analyzer rustc-tests`
   (running rustc's own test suite through analysis) in metrics.

---

# Chapter 11: Development Workflow, CI, and Releases

## 11.1 xtask

`cargo xtask` (a workspace member, not a shell script — see
[the xtask pattern](https://github.com/matklad/cargo-xtask)) is the
project's build system:

- **`cargo xtask codegen [job] [--check]`** — regenerates committed
  artifacts: `grammar` (ungrammar → AST), `parser-tests` (inline `// test`
  extraction), `assists-doc-tests` (assist docs + `tests/generated.rs`),
  `diagnostics-docs`, `feature-docs`, `config` docs/schema, and
  `lint-definitions` (scraping rustc/clippy lint tables; network-touching,
  only on demand). Every generated file starts with a
  "Generated by `cargo xtask codegen …`, do not edit by hand" preamble.
- **`cargo xtask tidy`** — repo hygiene: the lsp-extensions.md hash check,
  Cargo.toml dependency rules, license allowlist, trailing whitespace,
  cov_mark consistency.
- **`cargo xtask install`** — build + install server and/or VS Code
  extension locally (the standard dev loop for dogfooding).
- **`dist`, `release`, `promote`, `publish-release-notes`, `metrics`,
  `pgo`** — release machinery, below.

## 11.2 CI

`.github/workflows/ci.yaml` runs on `pull_request` and `merge_group` —
merging goes through the **GitHub merge queue** (no bors). The matrix:

- tests via `cargo nextest` on Linux/Windows/macOS (with
  `RUSTFLAGS="-D warnings …"`);
- `rustfmt` and clippy jobs (`cargo lint` = clippy with the workspace
  lint table; `dbg!`, `todo!`, `print_*` are denied in CI);
- `codegen --check` (Linux) — the "generated files are committed" enforcer;
- proc-macro-srv against the pinned nightly; miri on the `intern` crate;
  cross-compilation checks (musl, wasm32, powerpc); cargo-machete for
  unused deps;
- `analysis-stats` smoke runs on the repo itself and on sysroot crates;
- TypeScript checks only when `editors/code` changed (path filter).

## 11.3 Releases

The cadence is the famous **Monday release train**, automated end to end:

- Every night, `release.yaml` builds **nightly** releases (tag `nightly`,
  pre-release VSIX 0.4.x) from `master`.
- The weekly stable release (`xtask release`) force-resets the `release`
  branch to the `nightly` tag, generates a changelog skeleton into the
  `rust-analyzer.github.io` checkout, and publishes; stable VSIX is 0.3.x.
- Artifacts: server binaries for 8 targets (Windows x86_64/i686/aarch64,
  Linux gnu x86_64/aarch64/armhf + musl, macOS x86_64/aarch64), built with
  PGO (`xtask pgo` trains on a real crate) and platform-appropriate
  allocators; per-platform `.vsix` bundles embedding the server.
- `autopublish.yaml` publishes the internal crates to crates.io as
  `ra_ap_*` with auto-incremented versions on every release-branch push —
  this is how downstream tools (and rustc) consume rust-analyzer as a
  library.
- rustup independently ships `rust-analyzer` and
  `rust-analyzer-proc-macro-srv` components built **in-tree** in
  rust-lang/rust — that build uses the `in-rust-tree` features and is why
  in-tree breakage matters (next section).

## 11.4 The rust-lang/rust subtree sync (josh)

rust-analyzer lives a double life as `src/tools/rust-analyzer` in
rust-lang/rust, synchronized bidirectionally with
[josh](https://github.com/josh-project/josh) (`josh-sync.toml`; the
`rustc-pull.yml` workflow opens automated "rustc-pull" PRs twice a week —
you can see them as `Merge ref … from rust-lang/rust` commits). What this
buys: rust-analyzer can use real rustc internals (via the `ra-ap-rustc_*`
auto-published mirrors), rustc's tooling gets a working in-tree analyzer,
and changes that touch both sides land atomically on either end. What it
costs maintainers:

- sync PRs are special: merge commits are allowed for them (triagebot's
  `no-merges` exempts them), and issue references must not use bare
  `#123` form lest they close the wrong repo's issues;
- the `rust-version` file pins the rustc commit the repo is currently
  synced against (used by CI's nightly proc-macro job);
- breakage in the in-tree build surfaces in rust-lang/rust CI, sometimes
  requiring fixes to flow through a pull/push cycle.

## 11.5 Metrics

`cargo xtask metrics` (CI: `metrics.yaml`) measures build time and
`analysis-stats` (time + memory) over a fixed corpus — rust-analyzer
itself, ripgrep, webrender, diesel, hyper — plus the rustc-tests
conformance run; results are published to the
`rust-analyzer/metrics` repo and charted. Use it to judge performance
PRs; `bench_data/` holds pathological local fixtures
(`glorious_old_parser`, `numerous_macro_rules`) for micro-benchmarks.

## 11.6 Triage and contribution policy

- triagebot auto-labels new PRs `S-waiting-on-review`; anyone can toggle
  `S-*`/`A-*` labels via rust-lang's triagebot.
- `AI_POLICY.md`: AI assistance is allowed as a tool, **must be disclosed
  in commit messages**, the human author must be able to explain every
  change, and fully autonomous agent PRs and AI-generated discussion
  comments are forbidden.
- Review culture follows the "scale of changes" doctrine (§13): internal
  changes merge fast, API changes get scrutiny, new dependencies are
  near-frozen.

---

# Chapter 12: Performance and Memory

Performance work in rust-analyzer is mostly about *not doing work*:

- **Durability + firewalls.** Re-check the two big levers from Chapter 6:
  inputs for libraries/sysroot are `Durability::HIGH`, and `ItemTree`
  isolates body edits. When a profile shows global queries re-running on
  keystrokes, one of these two has been broken — a classic regression
  class (e.g. an item-level query accidentally reading body data).
- **Interning everywhere.** `intern::Symbol` for strings,
  `Interned<T>` for frequently-duplicated HIR data, salsa-interned IDs
  for definitions and macro calls, green-subtree dedup in rowan. The
  `intern` crate has a garbage collector hook (`collect_ty_garbage` is
  triggered from `AnalysisHost`).
- **Arenas, not pointers.** `la-arena` indices (`ExprId`, `PatId`, local
  ids) keep HIR compact and copyable; `ArenaMap` for side tables.
- **LRU caps** bound the memory of bulky caches (parse trees: 128;
  borrowck: 2024; file texts: 16) — tune via the `#[salsa::lru]`
  attributes.

**Tools of the trade:**

| Tool | What it gives you |
| --- | --- |
| `RA_PROFILE='*>50'` | hierarchical profiler: spans >50 ms, with per-query call counts (cheap enough for users to run) |
| `RA_LOG=module=debug`, `RA_LOG_FILE` | tracing logs |
| `rust-analyzer analysis-stats .` | end-to-end load+analyze timing and memory for a real project |
| `rust-analyzer/memoryUsage` LSP request (Status Bar → "Memory Usage") | per-query-group memory breakdown from salsa |
| `RA_COUNT=1` | live object counts |
| `cargo xtask metrics` | the regression corpus (Chapter 11.5) |

When reviewing for performance: be suspicious of anything that walks all
crates/modules eagerly, anything that calls `cargo` or touches IO outside
the loading layer, `format!` in hot paths, and new dependencies of
queries on high-churn inputs.

---

# Chapter 13: Style and Conventions

Full text: `docs/book/src/contributing/style.md`. The rules a maintainer
applies most often in review:

**Architecture-level**

1. Classify PRs by blast radius: internal change < API expansion < new
   dependency. The latter two need justification; new deps especially
   (check `Cargo.lock` transitive impact; prefer `stdx` for small utils).
2. Don't hide control flow: keep `if`/`return` visible in the caller
   rather than buried in helpers; prefer early returns.
3. Encode preconditions in types (`Walrus`, not `Option<Walrus>`, once
   checked).
4. Avoid monomorphization at wide boundaries (`&dyn Fn`, concrete
   `&Path`, not `impl AsRef<Path>`) — compile time is a feature.
5. Push allocations and IO to the caller; return iterators or take
   accumulator parameters (`fn collect_into(&self, acc: &mut Vec<_>)`).

**Code-level**

6. `stdx::never!` / `stdx::always!` instead of `assert!` for recoverable
   invariants — log-and-continue, because a long-running server must not
   die on a broken edge case.
7. `FxHashMap`/`FxHashSet` (rustc-hash), not std's SipHash maps.
8. Keyword-name mangling, not underscores: `krate`, `func`, `strukt`,
   `ty`, `imp`, `mac`, `trait_`/`enum_` only where mangling is awkward.
9. Idiomatic locals: `res` (result accumulator), `it` (iterator/closure
   var), `n_foos`, `foo_idx`.
10. Import discipline: std / external / `crate::` groups; *qualify* `ast::`
    and `hir::` items at use sites (`ast::Fn`, not bare `Fn`).
11. Items ordered public-first, types before their impls, callers above
    callees.
12. `match` over `if let … else`; comparisons written `<`/`<=` (number-line
    order); `T![fn]` instead of `SyntaxKind::FN_KW`.
13. Getters return borrows, no setters — invariants live in constructors.
14. Tests: data-driven, single string fixtures, `expect![[…]]`, cov-marks;
    test *current* behavior even when wrong.
15. Commit hygiene: no merge commits (rebase), AI disclosure, and an
    `// Assist:`/`// Feature:`/`// Diagnostic:` doc block for any new
    user-visible feature (codegen enforces the docs).

---

# Chapter 14: Cookbook: Common Maintainer Tasks

### Add an assist

1. Create `crates/ide-assists/src/handlers/your_assist.rs` with a
   `// Assist: your_assist` doc example and a
   `pub(crate) fn your_assist(acc: &mut Assists, ctx: &AssistContext<'_>) -> Option<()>`.
2. Register it in `crates/ide-assists/src/lib.rs` (`handlers::all()`).
3. Keep the applicability path cheap; build edits with
   `SourceChangeBuilder`/`SyntaxEditor`; use `insert_use` for imports.
4. `cargo test -p ide-assists`, then `cargo xtask codegen assists-doc-tests`
   (refreshes `tests/generated.rs` + manual). Tests: `check_assist`,
   `check_assist_not_applicable`.

### Add a diagnostic (with quickfix)

1. Emit the raw diagnostic from `hir-def`/`hir-ty` (or reuse one), surface
   it in `hir`'s `AnyDiagnostic`.
2. Add `crates/ide-diagnostics/src/handlers/your_code.rs` with a
   `// Diagnostic: your-code` doc comment; map to `Diagnostic` with
   `DiagnosticCode` and optional `fixes`.
3. Wire the match arm in `ide-diagnostics/src/lib.rs`; run codegen for
   the docs; test with `check_diagnostics` / `check_fix`.

### Add a configuration option

1. Add the field to the right block in `config_data!`
   (`crates/rust-analyzer/src/config.rs`) with doc comment + default.
2. Expose a typed accessor on `Config`; thread it to the consuming crate
   via that crate's own config struct (e.g. `CompletionConfig`) — lower
   layers never read global config.
3. `cargo test -p rust-analyzer` (regenerates/validates
   `configuration_generated.md` and `package.json` schema via codegen
   checks).

### Support new syntax (language feature)

1. Grammar shape: edit `crates/syntax/rust.ungram`; run
   `cargo xtask codegen grammar`.
2. Recognition: extend `crates/parser/src/grammar/…` with `// test`
   inline tests; `cargo test -p xtask` to extract them, `UPDATE_EXPECT=1`
   to bless trees.
3. Lower it: `hir-def` item-tree/body lowering, then `hir-ty` if it has
   type-system meaning; add inference snapshot tests.
4. Sweep IDE features that pattern-match on the syntax (completion
   contexts, highlighting, folding…) — grep for sibling syntax kinds.

### Add an LSP extension

1. Define request/notification types in
   `crates/rust-analyzer/src/lsp/ext.rs`; implement the handler; convert
   types in `lsp/to_proto.rs`/`from_proto.rs` (never make `ide` types
   serializable).
2. Document it in `docs/book/src/contributing/lsp-extensions.md` and
   update the hash in its header (xtask tidy will tell you the new one).
3. Implement the client side in `editors/code` if VS Code should use it.

### Debug a user-reported server problem

- Reproduce with `RA_LOG=info RA_PROFILE='*>50'`; check
  `rust-analyzer: Status`/`analyzerStatus` and the syntax/HIR/MIR view
  commands; `rust-analyzer analysis-stats /path/to/project` reproduces
  most analysis crashes headlessly.
- For server debugging under VS Code: build with debug info
  (`dev-rel` profile), use `--wait-dbg`/`RA_WAIT_DBG=1` and attach (see
  `docs/book/src/contributing/debugging.md`).
- For incrementality bugs, `analysis-stats --run-all-ide-things` and the
  salsa event logs are your friends; suspect durability/firewall
  violations first (Chapter 12).

### Bump the rustc crates / handle a sync

- `ra-ap-rustc_*` versions move in `[workspace.dependencies]`; expect
  type-ir/solver churn in `hir-ty/src/next_solver/`. Run the full test
  suite plus `analysis-stats` on a real project; watch the metrics CI on
  the PR.
- For josh sync PRs: don't squash, keep merge structure, follow the
  rustc-pull checklist in the PR template; if the in-tree build breaks,
  coordinate on the t-rust-analyzer Zulip stream.

---

# Appendix: Quick Reference

```bash
cargo build                         # build everything
cargo test -p <crate>               # focused tests
UPDATE_EXPECT=1 cargo test          # bless expect-test snapshots
RUN_SLOW_TESTS=1 cargo test         # heavy LSP integration tests
cargo lint                          # clippy, as CI runs it
cargo xtask codegen [--check]       # regenerate committed artifacts
cargo xtask tidy                    # hygiene checks (lsp-ext hash, deps…)
cargo xtask install [--client]      # dogfood locally
rust-analyzer analysis-stats .      # headless full analysis + timings
RA_PROFILE='*>50' …                 # hierarchical profiler
RA_LOG=module=debug RA_LOG_FILE=…   # logging
```

Key invariants, one more time — the things to protect in every review:

1. Typing in a body never invalidates global derived data.
2. Parsing and analysis never fail; errors are data.
3. Syntax trees are per-file value types; `syntax` stays independent.
4. `base-db` knows no paths and no Cargo; only `rust-analyzer` knows LSP.
5. The server stays useful when the build is broken.
6. Everything below `rust-analyzer` is cancellation-safe (unwinding!) and
   does no IO.
7. Generated code is committed and regenerated by `cargo xtask codegen`.
8. Tests are hermetic: no std, no network, no API-shape assertions.

