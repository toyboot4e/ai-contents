# book.md authoring context (for Claude)

Goal: maintainer-oriented book in ./book.md. Extra depth on CST/AST.

## Planned chapter outline
1. Introduction & philosophy (what Dada is, repo layout)
2. Build, run, dev workflow (justfile, x, cargo dada, xtask)
3. Compiler pipeline overview (source → tokens → CST → AST → symbolic IR → check → codegen/WASM)
4. Salsa architecture (database, tracked structs, queries, cycles)
5. **Tokenizer & CST** (deep dive)
6. **AST** (deep dive: dada-ir-ast structures, spans, deferred parsing)
7. Parser internals (Parse trait, commitment model, error recovery)
8. Symbolic IR (dada-ir-sym: symbols, types, permissions, generics)
9. Type checking (dada-check: orchestration, inference, predicates)
10. Codegen (dada-codegen → WASM)
11. Diagnostics & spans
12. Drivers & tooling (dada-compiler, dada-lang, LSP, debug server, probe)
13. Test infrastructure (harness, directives, spec alignment)
14. Spec & RFC workflow
15. Maintainer playbooks (adding syntax end-to-end, common pitfalls)

## Research status
- [x] Repo root survey (crates list, workspace toml)
- [ ] Agent A: ir-sym + check (running)
- [ ] Agent B: codegen + compiler + lang + lsp + debug + probe (running)
- [ ] Agent C: tests harness + spec + rfcs + justfile/xtask (running)
- [x] Self: dada-parser + dada-ir-ast deep read DONE

## Writing status
- [x] book.md DONE (written 2026-06-12, ~16 chapters, 5 mermaid diagrams; CST/AST = Part III, deep)
- Caveats embedded in book: precedence-table inversion + right-assoc grouping in expr.rs
  described from code reading only — could NOT verify empirically because workspace fails
  to build on current pinned nightly (E0446 crate-private-type-leak in
  components/dada-ir-sym/src/check/scope.rs:556,589 — pre-existing, not caused by us).
  When build works again: run a #? Ast: probe on `10 - 5 - 2` and `x = a + b`, then firm up
  book §9.4 and §16.3 accordingly.
- tmp-prec.dada was a scratch probe file for that experiment (never ran).

## CST/AST findings (self-read, complete)

### Tokenizer (components/dada-parser/src/tokenizer.rs)
- NOT a flat lexer: produces a "token tree"-ish stream. `TokenKind::Delimited { delimiter, text }`
  — bracketed regions `() [] {}` become ONE token holding the raw &str inside (matched-bracket scan,
  no tokenization inside). This is the foundation of deferred parsing.
- TokenKind: Identifier (interned `Identifier`), Keyword, Delimited, OpChar(char) — single chars!,
  Literal(LiteralKind, TokenText), Error(Diagnostic) — errors are tokens.
- `Token { span, skipped: Option<Skipped>, kind }`. `Skipped` = Whitespace < Newline < Comment;
  records what was skipped before token → enables newline-sensitive grammar
  (`Parser::next_token_on_same_line`, used for postfix `()`/`[]`, binary ops, return value, struct literals).
- Operators: lexed as individual `OpChar`s; parser's `eat_op` glues adjacent op chars (no skipped
  between) into multi-char ops (max len 5). So `> =` ≠ `>=`. Op consts in tokenizer::operator.
- Keywords: macro-generated table (as async await box boxed class crate dyn else enum export false fn
  give given if is lent let match matches mod mut my our owned perm place pub ref return self share
  shared struct tracked true type unique unsafe use where).
- Strings: escapes processed in tokenizer; multiline dedenting if content starts with `\n`
  (`dedent_multiline`); raw `"\<newline>` prefix disables dedent; triple-quoted `"""`. TokenText interned.
- Comments `#` to EOL → recorded as Skipped::Comment.
- Errors: invalid chars accumulate → `TokenKind::Error(Diagnostic)`; unterminated string/delimiter → error token.
- `tokenize(db, anchor, input_offset, input)` — offset param for re-tokenizing nested text.

### Spans & anchors (dada-ir-ast/src/span.rs)
- `Span<'db> { anchor: Anchor, start/end: Offset }` — offsets RELATIVE to anchor (SourceFile | Class(AstAggregate) | Function(AstFunction)). Key for Salsa incrementality: editing one fn body doesn't shift spans in others.
- `AbsoluteSpan { source_file, AbsoluteOffset start/end }` for diagnostics/output only. `Span::absolute_span` walks anchor chain. `Anchor::absolute_span_of_contents` uses `.narrow()` to skip `{`/`}` delimiter chars.
- `Spanned` trait (error-reporting span) vs `SourceSpanned` (true source span). u32 newtypes: Offset, AbsoluteOffset, Zero/OneLine, Zero/OneColumn.
- AbsoluteSpan Ord: A < B if enclosed/earlier — total order trick `(file, end, other_start).cmp(...)`.

### AST (dada-ir-ast/src/ast*.rs)
- Salsa-first design: nodes are `#[salsa::tracked]` structs (AstModule, AstFunction, AstAggregate, AstLetStatement, AstBlock, AstTy, AstPerm, AstUse, AstFieldDecl, AstSelfArg, VariableDecl, AstGenericDecl, AstWhereClauses, AstPath, SquareBracketArgs), interned (Identifier, Literal, TokenText), or plain enums/structs deriving `salsa::Update` (AstExpr — Box'd kind, AstItem, AstStatement, SpannedIdentifier, DeferredParse...). `SpanVec<T>` = Vec + span. dada-util FromImpls derive for enum From impls. SalsaSerialize for serde via attached db.
- `DeferredParse { span, contents: String }` — unparsed text. Used for: fn bodies (AstFunction.body), class bodies (AstAggregate.contents), `x[...]` args (SquareBracketArgs.deferred — genuinely ambiguous: types vs exprs, resolved by type checker later via parse_as_generics).
- Lazy/deferred parse via salsa-tracked prelude traits (dada-parser/src/prelude.rs): SourceFileParse::parse → AstModule; ClassItemMembers::members (classes.rs) → SpanVec<AstMember>; FunctionBlock::body_block (functions.rs) → AstBlock; SquareBracketArgs::parse_as_generics (square_bracket_args.rs). Each is #[salsa::tracked] ⇒ memoized, fns become incremental firewalls.
- `Parser::deferred` re-tokenizes contents with correct offset; two anchor cases (same-anchor: sq bracket args; grandanchor: class/fn bodies — apply offset deferred.span.start - anchor_span.start). Panics if no anchor relation.
- AstExprKind: Block, Literal, Id, DotId, SquareBracketOp, ParenthesisOp, Tuple, Constructor, Return, Await, PermissionOp{Mutate,Reference,Give,Share}, BinaryOp, UnaryOp, If(Vec<IfArm>). NOTE Match/loop not in AST yet.
- AstTyKind: Perm(perm, ty) | Named(path, args) | GenericDecl. AstPermKind: Referenced/Mutable/Given (each with optional [place] paths), My, Our, Variable(id), GenericDecl. AstGenericTerm: Ty|Perm|Id(ambiguous single ident — disambiguated by checker).
- AstModule items: SourceFile|Use|Aggregate|Function|MainFunction. Top-level statements wrapped into AstMainFunction (implicit main) in module_body.rs.
- inputs.rs: salsa inputs CompilationRoot{crates: Vec<Krate>}, Krate{name}, SourceFile{url, contents: Result<String,String>}; line_starts tracked query; libdada_crate lookup.
- diagnostic.rs: Diagnostic is a `#[salsa::accumulator]`; .report(db) accumulates + sends DebugEvent; Reported(AbsoluteSpan) token; Errors<T> = Result<T, Reported>; Level Note..Error; labels must be same file.
- Db trait (dada-ir-ast/src/lib.rs): root() -> CompilationRoot, source_file(), url_display(), debug_tx() for debug events.

### Parser (components/dada-parser)
- Entry: `#[salsa::tracked] SourceFile::parse` → tokenize whole file → `AstModule::eat` (infallible) → report diagnostics.
- `Parser` struct: token slice, next_token idx, last_span, Vec<Diagnostic> (buffered for speculation; reported only at the end). `fork()` for speculation (`can_eat`).
- Eager error consumption: `eat_errors()` after every advance; error tokens → diagnostics, never seen by grammar.
- `Parse` trait: implement `opt_parse` only; derived: eat, can_eat (fork+check no diagnostics), eat_many, eat_comma/opt_parse_comma (via opt_parse_separated), opt_parse_delimited (recurse into Delimited token w/ sub-Parser, take_diagnostics), opt_parse_guarded (guard op/keyword), expected() → Expected enum for messages.
- COMMITMENT MODEL (docs/overview.md): Ok(None)=no tokens consumed, no commitment; Err=committed & consumed ≥1 token; diagnostics never reported directly by parse fns — accumulated.
- `OrOptParse::or_opt_parse` chains alternatives (miscellaneous.rs).
- Prefix probing: AstFunctionPrefix/AstAggregatePrefix (visibility+effects+keyword) used with can_eat to decide alternative w/o committing (handles `pub fn` vs `pub class`).
- Module body: loop items-then-statements; items only allowed before first statement; skip+diagnose unknown tokens; trailing stmts → AstMainFunction.
- Expressions (expr.rs): precedence climbing via BINARY_OP_PRECEDENCE table (note: table index 0 = +/-, parsed by recursing precedence+1 first... actually LHS parsed at precedence+1, RHS at same precedence ⇒ right-assoc-ish per level? RHS parsed at *current* precedence makes it right-associative! check: lhs_kind loop continues 'outer so left-folding for repeated same-level... RHS recursion at same precedence means `a-b-c` = a-(b-c)?? Actually loop: after making BinaryOp, continue 'outer — but RHS already consumed rest. Hmm — RHS parses at current precedence level, which would consume `b-c`. So `-` is effectively right-associative as parsed?? BUT the RHS closure calls binary_expr_with_precedence_level::<SELECT>(db,parser,precedence) — same level — so yes a-(b-c). Wait that's a real subtlety; mention precisely: RHS at same precedence ⇒ right associativity. Double-check before writing in book. Line expr.rs:116-135.
- SELECT_STRUCT const-generic bitmask: `if cond { }` ambiguity — struct literals `X { }` disabled while parsing if/else-if conditions (SELECT_ALL - SELECT_STRUCT).
- Newline sensitivity: binary op must be on same line as LHS; postfix `()`/`[]` same line; `return expr` same line; `X {` same line.
- Postfix loop: `.id`, `.await`, `.give/.mut/.ref/.share` (PermissionOp), `[...]` → SquareBracketArgs deferred, `(...)` → ParenthesisOp.
- Types (types.rs): cover grammar `TyOrPerm` (Path, Generic decl, PermKeyword, Apply perm ty) then converted via into_ty/into_perm; single-ident generic arg stays ambiguous as AstGenericTerm::Id.
- ParseFail: Expected / ExpectedTokenToBeFollowedBy (prefers blaming previous token: "I expected this to be followed by...").
- parser docs/overview.md exists (#![doc = include_str!] in lib.rs) — book should reference it. NOTE: overview.md mentions "check parser.cursor" which doesn't exist (it's next_token); also stale string-escape-bug comments in expr.rs (tokenizer now handles escapes).

### Misc observed
- "CST" framing for book: Dada has no separate CST type à la rust-analyzer; the closest analog = token trees with Delimited tokens + DeferredParse text. AST nodes carry full span info. Frame chapter as "from text to token trees (CST-ish layer) to AST".
- Binary op precedence table order: [+- ], [*/], [comparisons], [&&], [||], [=] — index 0 binds LOOSEST?? Check: binary_expr_with_precedence_level(0) parses LHS at level 1... if precedence >= len → postfix. Level 0 ops are tried at outermost loop ⇒ level 0 = lowest precedence = +,-?? That means `a + b * c`: level0 parses LHS at level1; level1 = */ ... wait then + binds looser than *, but table[0] is +- and table[5] is `=` ⇒ `=` binds TIGHTEST? That seems wrong: `x = a + b` would parse as (x = a) + b? Hmm actually `a = b + c`: level0 (+-) parses LHS at level1 ... eventually `a`, then sees `=`? No - level 0 only matches +-. The `=` is matched at level 5, which is parsed deepest: postfix... Let me re-trace in book draft. lvl0 LHS=lvl1(...lvl5 LHS=postfix...). At lvl5, after parsing `a`, loop looks for `=`, eats it, RHS = lvl5 again: parses `b + c`? No — lvl5's RHS call parses at lvl5, whose LHS chain only handles postfix and `=`; `b` parsed, then sees `+` — not at lvl5 — returns just `b`. So `a = b + c` parses as `(a = b) + c`?! Suspect actual precedence is inverted-looking but RHS at same level... Test before writing! Use cargo dada or just reason: hmm. Actually wait — after lvl5 returns `a = b` to lvl4, lvl4 loop sees `+`? No, lvl4 is ||. Returns up to lvl0 which matches `+`, RHS = lvl0 → `c`. Result `(a=b)+c`. That seems like a bug or I misread. RE-CHECK expr.rs before book claims. Possibly precedence table comment says "BINARY_OP_PRECEDENCE[0] = highest"? There's no comment. Write test mentally: maybe fine because assignment is a statement-ish expr rarely mixed. In book: describe mechanism, note ordering table as potential gotcha (do not assert bug w/o testing).

## Agent findings (summarized; full reports were in transcript)

### A: ir-sym + check
- dada-ir-sym = symbolic IR + the actual type-check algorithms; dada-check = thin orchestration (`Check` trait impl'd for SourceFile→SymModule→items→members→fields/functions; fns invoke checked_signature + checked_body queries).
- IR (ir/): SymModule (class_map/function_map/ast_use_map, items(), mod_scope()); SymAggregate (+SymField, SymClassMember); SymFunction (source can be Function|Constructor|MainFunction; queries signature(), checked_signature(), checked_body() → SymExpr); SymExpr tracked {span, ty, kind}; SymPlaceExpr; Binder<T> (open/substitute, used signature generics & field tys: Binder<Binder<SymTy>>); SymVariable {kind: Type|Perm|Place, name, span}.
- Types: SymTy interned, SymTyKind: Perm(SymPerm, SymTy) | Named(SymTyName, Vec<SymGenericTerm>) | Infer(InferVarIndex) | Var | Never | Error. SymTyName: Primitive|Aggregate|Future|Tuple{arity}. SymPerm interned, SymPermKind: My|Our|Referenced(Vec<SymPlace>)|Mutable(Vec<SymPlace>)|Apply|Or|Var|Infer|Error. SymPlace: Var|Field|Index|Erased|Error.
- Permission lattice: my → mut/our → ref. docs at components/dada-ir-sym/docs/{overview,permission_system,type_checking,constraint_system_deep_dive,type_inference,subtyping}.md — cite these!
- Lowering: prelude `Symbol` trait (memoized .symbol(db)); ir/populate.rs PopulateSignatureSymbols collects inline generic decls.
- check/: Env (scope, variable_tys, return_ty, assumptions, runtime, log); Runtime = ASYNC constraint solver — type checking written as async fns; tasks block on inference vars (waiting_on_inference_var wakers); two-phase: drain ready tasks, then mark_complete + drain again; if main task incomplete → "insufficient type annotations". InferenceVarData bounds: lower/upper (RedPerm/RedTy, ArcOrElse error-context). Predicate enum {Shared, Unique, Owned, Lent} with is_provably_* / require_* modules; term_is_provably/require_term_is async fns. Subtyping in check/subtype/{terms,perms,is_future,is_numeric,relate_infer_bounds}.rs.
- Red types (check/red.rs): canonicalized perms for borrow analysis: RedPerm{chains: Vec<RedChain>}, RedChain{links}, RedLink: Our|Ref(Live,place)|Mut(Live,place)|Var|Err. LivePlaces currently placeholder (always live).
- check/live_places.rs unimplemented placeholder. Diagnostics via OrElse/ArcOrElse deferred error contexts.

### B: codegen/drivers
- dada-compiler: `Compiler` #[salsa::db] {storage, inputs, vfs: Arc<dyn VirtualFileSystem>, debug_tx}. VFS trait {contents, exists, path_url, url_display}; RealFs prod impl. load_source_file walks up dirs for parent .dada to find crate root (module a/b/c.dada = a.b.c). root() → CompilationRoot incl. embedded libdada (rust-embed). Fork<C> for thread-safe LSP snapshots. check_all, codegen_main_fn methods.
- dada-lang CLI (structopt): Command::{Compile, Run, Test, Debug}; src/main_lib/{compile,run,test,debug}.rs. run.rs: load → codegen_main_fn → check_all → print diagnostics; EXECUTION CURRENTLY STUBBED (wasm bytes unused).
- dada-codegen: codegen_main_fn(db, sf) / #[salsa::tracked] codegen(db, fn, generics) → Vec<u8> via wasm-encoder. Cx {type/function/code sections, functions: Map<FnKey,FnIndex>, codegen_queue} breadth-first monomorphizing queue. WasmRepr: Val(ValType)|Struct(inline)|Class(heap+flag word)|Nothing. ExprCodegen: local 0 = stack pointer, frame in linear memory.
- dada-lsp-server: Server{db: Compiler, diagnostics: EditorDiagnostics} impl Lsp trait (src/lsp.rs); did_open/did_change(full text)/hover (→ dada_probe::probe_expression_type); background check via fork(). vscode ext = thin LanguageClient.
- dada-debug: axum web server (default port 2222), receives DebugEvent mpsc, endpoints /, /events, /events/{i}, /view/{i}, /source/{path}.
- dada-probe: probe_expression_type, probe_variable_type, probe_ast (parser-level, compact format) — walks smallest containing span; used by LSP + test harness probes.
- dada-util: Map/Set = FxHash, Fallible=anyhow::Result, bail!, vecset, typedvec, fixed_depth_json; procmacro: FromImpls, SalsaSerialize.
- libdada/prelude.dada: String{data: Pointer[u8], length, capacity, literal(), len()}, Pointer[type T], async fn print(s: String).

### C: tests/spec/rfc/build
- Harness: Cargo [[test]] name="harness" harness=false → tests/harness.rs spawns `dada test -- tests`. Real runner: components/dada-lang/src/main_lib/test.rs (+expected.rs annotation parsing, spec_validation.rs, panic_hook.rs). Parallel via rayon.
- Run: `cargo dada test --porcelain [path]` → JSON {summary,tests[{path,status,reason,details}]}. Failures → <name>.test-report.md beside test. Bless .ref files: UPDATE_EXPECT=1 or UPDATE_EXPECT=<file>.
- Directives `#:` header-only: #:spec <paragraph-id> (validated against spec), #:skip_codegen, #:fn_asts (vs .ref), #:FIXME, #:FIXME_ICE. Diagnostics `#!` (optional ^^^ carets, /regex). Probes `#?` kinds: VariableType, ExprType, Ast (caret col or ^^ span on prev line; /regex ok).
- tests/ dirs: adhoc, parser, symbols, syntax (spec-mirrored), type_check, spikes, tutorial, default_perms.
- spec/ mdbook + dada-mdbook-preprocessor; MyST `:::{spec} name rfcNNNN unimpl` blocks + inline {spec}`name`; paragraph IDs from path + headings (H2+, lowercased, hyphens) + names; dada-spec-common computes IDs.
- rfcs/src/NNNN-name/{README.md, impl.md, spec.md?, todo.md?}; `cargo xtask rfc new <name>`; xtask: build|deploy|rfc. justfile: test, doc, doc-open, doc-serve. CI .github/workflows/test.yml: check/test/deploy --check/rustfmt/clippy/typos on nightly.
- book/ = Docusaurus website; tutorial/ numbered .dada walkthroughs; walkthrough.md = design notes for lazy compilation (token trees) — historical.

## Empirical checks
- [ ] PENDING: verify binary-op grouping via tmp-prec.dada Ast probe (10-5-2, 1+2*3). Expectation from code-read: table idx 0 (+,-) parsed outermost = loosest; RHS at same level ⇒ right-assoc grouping a-(b-c); `=` at idx 5 binds tightest (suspicious). VERIFY then DELETE tmp-prec.dada + report.


