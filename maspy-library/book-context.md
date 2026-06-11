# book.md — Plan & Progress (agent context file)

This file is the working context for agents writing/maintaining `./book.md`,
a maintainer's book for this repository (maspypy's competitive programming library).

## Goal

A detailed, well-structured book for repository maintainers covering:
- repository layout, infrastructure, conventions, test/CI workflow
- the algebraic-structure layer (`alg/`) that everything builds on
- per-domain chapters explaining each major data structure and algorithm
  (representation, API, complexity, implementation tricks, gotchas)
- Mermaid diagrams where they genuinely illustrate something

Audience: a maintainer who knows competitive programming and C++ but is new
to *this* codebase.

## Method / provenance

Content was gathered on 2026-06-12 by 8 parallel "Explore" survey agents,
one per domain group, each reading the actual headers and quoting code.
The book is a synthesis of those reports. When editing the book, prefer
re-reading the actual header over trusting prose here — file APIs drift.

Repo stats at time of writing: ~813 library headers (923 files outside
`test/`), 853 `*.test.cpp` under `test/`, branch `main`.

## Book structure (chapters)

1. Introduction — what this library is, design philosophy, repo map
2. Infrastructure — my_template.hpp, expander.py, shell/, test/ + CI
3. The algebra layer (alg/) — Monoid / ActedMonoid contracts
4. Data structures (ds/)
5. Graphs and trees (graph/)
6. Flow, matching, matroids (flow/, matroid/)
7. Modular arithmetic & polynomials (mod/, poly/, new_poly/, bigint/)
8. Number theory (nt/)
9. Set functions & enumeration (setfunc/, enumerate/)
10. Strings (string/)
11. Sequences & combinatorics (seq/)
12. Convex optimization (convex/)
13. Linear algebra (linalg/)
14. Geometry (geo/, geo3d/)
15. Games, knapsack & miscellany (game/, knapsack/, other/, random/, datetime/, heuristic/)
16. Maintainer's handbook — adding files, verifying, gotcha index

## Progress

- [x] Survey: infra + alg + shell + test
- [x] Survey: ds/
- [x] Survey: graph/
- [x] Survey: poly/ mod/ bigint/ new_poly/
- [x] Survey: nt/ setfunc/ enumerate/
- [x] Survey: string/ seq/
- [x] Survey: convex/ linalg/ geo/ other/
- [x] Survey: flow/ matroid/ game/ knapsack/
- [x] Write ch. 1–3 (intro, infrastructure, algebra layer)
- [x] Write ch. 4–5 (ds, graph)
- [x] Write ch. 6–8 (flow, poly/mod, nt)
- [x] Write ch. 9–11 (setfunc, string, seq)
- [x] Write ch. 12–15 (convex, linalg, geo, misc)
- [x] Write ch. 16 (maintainer's handbook) + final read-through

## Known gaps / future work for the book

- `graph/` has 159 headers; the chapter covers the load-bearing ~40.
  Counting (`graph/count/`) is summarized as a table only.
- `poly/online/`, `nt/nimber/`, `graph/blackbox/` only briefly mentioned.
- Numeric thresholds (Karatsuba cutoffs, sparse-vs-dense FPS switches)
  are recorded as of 2026-06; re-check before citing them in changes.
- No per-file exhaustive index; the library's generated docs site
  (https://maspypy.github.io/library/) already serves that purpose.

## Conventions for editing book.md

- GitHub-flavored markdown, Mermaid in fenced ```mermaid blocks.
- Headers: `#` per chapter, `##` per section. Chapter numbers explicit.
- Code quotes are abridged from real headers; keep `// ...` ellipses.
- Paths like `ds/segtree/segtree.hpp` always relative to repo root.
