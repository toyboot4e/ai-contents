# The maspypy/library Maintainer's Book

*A guided tour of the repository for maintainers — structure, conventions, and the
design of every major data structure and algorithm.*

Generated 2026-06-12 from a full survey of the headers. The rendered
documentation site at <https://maspypy.github.io/library/> remains the
authoritative per-file index; this book explains **how the pieces fit together
and how they work inside**, which the generated docs do not.

---

## Table of contents

1. [Introduction](#chapter-1--introduction)
2. [Infrastructure: template, bundler, shell, tests](#chapter-2--infrastructure)
3. [The algebra layer (`alg/`)](#chapter-3--the-algebra-layer-alg)
4. [Data structures (`ds/`)](#chapter-4--data-structures-ds)
5. [Graphs and trees (`graph/`)](#chapter-5--graphs-and-trees-graph)
6. [Flow, matching, matroids (`flow/`, `matroid/`)](#chapter-6--flow-matching-and-matroids)
7. [Modular arithmetic and polynomials (`mod/`, `poly/`, `bigint/`)](#chapter-7--modular-arithmetic-and-polynomials)
8. [Number theory (`nt/`)](#chapter-8--number-theory-nt)
9. [Set functions and enumeration (`setfunc/`, `enumerate/`)](#chapter-9--set-functions-and-enumeration)
10. [Strings (`string/`)](#chapter-10--strings-string)
11. [Sequences and combinatorics (`seq/`)](#chapter-11--sequences-and-combinatorics-seq)
12. [Convex optimization (`convex/`)](#chapter-12--convex-optimization-convex)
13. [Linear algebra (`linalg/`)](#chapter-13--linear-algebra-linalg)
14. [Geometry (`geo/`, `geo3d/`)](#chapter-14--geometry-geo-geo3d)
15. [Games, knapsack, and miscellany](#chapter-15--games-knapsack-and-miscellany)
16. [Maintainer's handbook](#chapter-16--maintainers-handbook)

---

# Chapter 1 — Introduction

## 1.1 What this repository is

This is maspypy's personal competitive programming library: roughly **800 C++
headers** organized by algorithmic domain, plus **850+ verification tests**
that run against online judges (Library Checker / yukicoder / AOJ) and a small
shell toolkit for contest workflow. Everything is header-only, C++20,
single-translation-unit by design: a contest submission is produced by
*bundling* the used headers into one file with `expander.py`.

The library optimizes for three things, in order:

1. **Speed at the judge.** Hand-tuned NTT, Montgomery/Barrett reduction,
   CSR graph storage, bitset tricks, carefully chosen algorithmic thresholds.
2. **Composability.** Data structures are templated over *algebraic
   structures* (monoids, acted monoids) declared in `alg/`, so one
   `Lazy_SegTree` implementation serves dozens of problems.
3. **Contest ergonomics.** Short names (`vc`, `FOR`, `eb`), a rich
   `my_template.hpp`, fast custom I/O, one-keystroke compile/test aliases.

It deliberately does **not** optimize for production-software virtues:
there are no namespaces, no exceptions, no defensive checks beyond
`assert`, and `using namespace std` is global.

## 1.2 Repository map

```text
my_template.hpp   contest prelude: typedefs, macros, helpers (ch. 2)
expander.py       include-bundler for submissions (ch. 2)
shell/            compile/test aliases: cc, ccf, tt, rt ... (ch. 2)
test/             853 *.test.cpp verified by oj-verify in CI (ch. 2)

alg/       62  monoids, acted monoids — the algebraic contracts (ch. 3)
ds/       120  segtrees, BITs, UF, wavelet matrix, BBSTs, Mo ... (ch. 4)
graph/    159  Graph/Tree types + shortest path, SCC, matching, tree DP (ch. 5)
flow/      16  Dinic, MCMF, bipartite matching, binary optimization (ch. 6)
matroid/    4  matroid intersection (ch. 6)
mod/       40  modint family, Barrett/Montgomery, CRT (ch. 7)
poly/      80  NTT/FFT, formal power series, composition, multipoint (ch. 7)
new_poly/   1  embryonic Polynomial class (ch. 7)
bigint/     3  base-10^9 big integers (ch. 7)
nt/        47  primes, factorization, multiplicative sums, Stern–Brocot (ch. 8)
setfunc/   21  subset zeta/Möbius, subset convolution, SPS exp/log (ch. 9)
enumerate/ 13  callback-style enumeration: floor ranges, partitions ... (ch. 9)
string/    45  suffix array/automaton/tree, eertree, hashing, runs (ch. 10)
seq/       43  famous sequences, linear recurrences, LIS, Cartesian tree (ch. 11)
convex/    32  Li Chao, CHT, slope trick, SMAWK/LARSCH, Monge (ch. 12)
linalg/    37  matrices, char poly, Frobenius form, F2 linear algebra (ch. 13)
geo/       36  exact 2D geometry; geo3d/ minimal 3D (ch. 14)
game/       5  combinatorial game theory, surreal-ish numbers (ch. 15)
knapsack/   7  knapsack variants incl. tree-constrained (ch. 15)
other/     27  fast I/O + odds and ends (ch. 15)
random/    10  RNG and random-instance generators (ch. 15)
datetime/, heuristic/  one file each (ch. 15)
```

## 1.3 Layering

The library has a clear (if implicit) layering. Lower layers never include
higher ones:

```mermaid
graph BT
    T["my_template.hpp<br/>(typedefs, macros, helpers)"]
    ALG["alg/<br/>monoids & acted monoids"]
    CORE["mod/ · nt/ basics · ds/ primitives<br/>(modint, hashmap, bit_vector)"]
    DS["ds/ data structures"]
    GRAPH["graph/base.hpp · graph/tree.hpp"]
    POLY["poly/ (uses mod/)"]
    APPS["graph algorithms · flow/ · string/ · seq/ · convex/ ·<br/>linalg/ · setfunc/ · geo/ ..."]
    TESTS["test/ (*.test.cpp)"]

    T --> ALG
    T --> CORE
    ALG --> DS
    CORE --> DS
    CORE --> POLY
    T --> GRAPH
    DS --> GRAPH
    DS --> APPS
    GRAPH --> APPS
    POLY --> APPS
    APPS --> TESTS
```

Two relationships matter most for a maintainer:

- **`alg/` is the contract layer.** A `SegTree<Monoid_Add<ll>>` and a
  `Tree_Monoid<TREE, Monoid_Max<int>>` reuse the same tiny structs. Changing
  an interface in `alg/` ripples through `ds/`, `graph/ds/`, and many tests.
- **`graph/base.hpp` and `graph/tree.hpp` are the second contract layer.**
  Nearly every graph algorithm takes the CSR `Graph<T, directed>` type, and
  every tree algorithm takes the HLD-precomputed `Tree<GT>`.

## 1.4 How to read this book

Chapters 2–3 are mandatory reading: they describe the conventions every other
file assumes. The domain chapters (4–15) are reference material — each opens
with an inventory table, then deep-dives the load-bearing implementations.
Chapter 16 condenses everything a maintainer must do to add or modify a file.

---

# Chapter 2 — Infrastructure

## 2.1 `my_template.hpp` — the contest prelude

Every test and every contest submission starts with `my_template.hpp`
(307 lines). It pulls in `<bits/stdc++.h>` (or a precompiled header under
`-DLOCAL`), sets `using namespace std`, and defines the dialect the rest of
the library is written in.

```cpp
#if defined(LOCAL)
  #include <my_template_compiled.hpp>   // PCH, see §2.3
#else
  #pragma GCC optimize("Ofast,unroll-loops")
  #include <bits/stdc++.h>
#endif
```

**Types.**

```cpp
using ll = long long;            using u32 = uint32_t;  using u64 = uint64_t;
using i128 = __int128;           using u128 = unsigned __int128;
using pi = pair<ll, ll>;         using vi = vector<ll>;
template <class T> using vc  = vector<T>;
template <class T> using vvc = vector<vc<T>>;
template <class T> using pq_max = priority_queue<T>;
template <class T> using pq_min = priority_queue<T, vector<T>, greater<T>>;
```

**Infinity** is a variable template, sized so that `infty + infty` does not
overflow: `infty<int> = 1'010'000'000`, `infty<ll> ≈ 2.02e18`,
`infty<double> = HUGE`. Library code returns `infty<T>` for "unreachable" and
`-infty<T>` for "unbounded below"; comparisons against it are exact.

**Loop macros** dispatch on argument count, and are used universally:

```cpp
FOR(n)            // repeat n times
FOR(i, n)         // i in [0, n)
FOR(i, a, b)      // i in [a, b)
FOR(i, a, b, c)   // i = a; i < b; i += c
FOR_R(...)        // the same, reversed
```

**Other macros and helpers** you will see everywhere:

```cpp
all(x)  len(x)  elif  eb  mp  fi  se          // sugar
vv(type, name, h, w, init)                     // 2D vector declaration; vvv, vvvv
MIN(v) MAX(v) SUM<T>(v) UNIQUE(v)              // container reductions
chmin(a, b) chmax(a, b)                        // return whether changed
popcnt(x) topbit(x) lowbit(x)                  // bit ops; topbit(0) == lowbit(0) == -1
floor(a,b) ceil(a,b) bmod(a,b) divmod(a,b)     // floor-division family (signed-correct)
binary_search(check, ok, ng)                   // generic ll binary search on a predicate
argsort(A) rearrange(A, I) cumsum<T>(A)        // permutation / prefix-sum helpers
s_to_vi(S, 'a')                                // string -> vc<int>; '?' becomes -1
POP(que)                                       // pop-and-return for pq/deque/vector
```

A maintainer's note: `#define stoi stoll` — `stoi` silently becomes 64-bit.
And `topbit/lowbit` return **-1 on zero**, which downstream code relies on.

## 2.2 `expander.py` — the bundler

`expander.py` turns a `main.cpp` full of `#include "ds/segtree/segtree.hpp"`
directives into a single self-contained `temp.cpp`:

- Only **quoted** includes are expanded; `<...>` system includes pass through.
- Files are resolved against the current directory, the library root, and
  `$MASPY_EXPANDER_INCLUDE_PATHS`, in that order.
- A `visited` set deduplicates files (so `#pragma once` is logically
  unnecessary in the bundle — and the line is stripped anyway).
- `#line N "file"` directives are emitted so compiler errors in the bundled
  file point back at the original headers.
- Unresolvable quoted includes become `// [warning] include not found: ...`
  comments rather than errors — watch for that string in bundles.

Consequence for maintainers: **every header must be includable in any order
and exactly once**; never rely on macro state from a previous include, and
always use `#pragma once`.

## 2.3 `shell/compro.sh` — the contest workflow

`source shell/compro.sh` defines the aliases documented in `setup.md`:

| Command | What it does |
|---|---|
| `cc`  | bundle `main.cpp` → `temp.cpp`, compile `g++ -std=c++2a -O2 -DLOCAL -D_GLIBCXX_DEBUG` |
| `cc2` | same, plus `-fsanitize=address,undefined` |
| `ccf` | fast compile: no `LOCAL`, no debug containers (what the judge sees) |
| `tt`  | `sampletest.sh`: run `./a.out` against `test/*.in` / `test/*.out`, diff, show timing |
| `rt`  | `randomtest.sh`: stress-test against a reference `ac.cpp` using a `generate.py` |
| `aa`  | `./a.out` |
| `precompile` | build three GCC precompiled headers of `my_template.hpp`, one per flag set (`cc`/`cc2`/`ccf`) |

`precompile` strips the guard lines from `my_template.hpp` into
`my_template_compiled.hpp` and builds `.gch` files; the `-DLOCAL` branch of
the template then includes the PCH. If local compiles break mysteriously
after editing the template, **rebuild the PCH** (or delete `*.gch`).

## 2.4 Tests and CI

The `test/` tree is organized by judge:

```text
test/1_mytest/          ~400 self-contained unit tests (assert-based)
test/2_library_checker/ Library Checker (judge.yosupo.jp), by category
test/3_yukicoder/       yukicoder problems
test/4_aoj/             AOJ problems
```

Every file follows the
[verification-helper](https://github.com/online-judge-tools/verification-helper)
convention:

```cpp
#define PROBLEM "https://judge.yosupo.jp/problem/aplusb"
#include "my_template.hpp"
#include "other/io.hpp"
// ... feature under test ...
```

`oj-verify` (run by `.github/workflows`) scans for `#define PROBLEM`,
downloads the official test data, compiles each file, and runs it. Verified
states are recorded in `.verify-helper/timestamps.remote.json`, and the bot
pushes `[auto-verifier] verify commit <sha>` commits — that is why the git
log is full of them. The same machinery generates the documentation site.

`1_mytest` files use a dummy judge problem (commonly `aplusb`) and put real
coverage in local `test()` functions with `assert`s, so they verify logic
that has no judge problem.

```mermaid
flowchart LR
    A[push to main] --> B[GitHub Actions: oj-verify]
    B --> C{for each *.test.cpp<br/>changed or stale}
    C --> D[fetch judge testcases]
    D --> E[compile + run + compare]
    E -->|all pass| F["[auto-verifier] commit<br/>timestamps updated"]
    E -->|fail| G[CI red — do not merge on top]
```

## 2.5 Fast I/O: `other/io.hpp`

Tests overwhelmingly use the custom buffered I/O (2^17-byte buffers) instead
of iostreams:

```cpp
INT(n);  LL(a, b);  STR(s);  VEC(int, A, n);   // declare-and-read macros
read(x, y, z);                                  // variadic
print(ans);                                     // value + '\n'; supports tuples/vectors
```

`print` understands `modint`, `i128`, vectors and tuples. There are variants
(`io2.hpp`, `io_mmap.hpp`) for unusual judges; `io.hpp` is the default.

---

# Chapter 3 — The algebra layer (`alg/`)

This is the most important chapter in the book. Nearly every generic data
structure in `ds/` and `graph/ds/` is parameterized by one of two tiny
*duck-typed* concepts defined by the 62 headers in `alg/`. There is no C++
`concept` declaration; the contract is enforced by usage and
`static_assert`s.

## 3.1 The `Monoid` contract

A monoid is a struct of **static members only** (it is never instantiated):

```cpp
template <typename E>
struct Monoid_Add {
  using X = E;
  using value_type = X;                       // both names are used downstream
  static constexpr X op(const X &x, const X &y) noexcept { return x + y; }
  static constexpr X unit() { return X(0); }
  static constexpr bool commute = true;
  // optional, only when they exist mathematically / cheaply:
  static constexpr X inverse(const X &x) noexcept { return -x; }     // group
  static constexpr X power(const X &x, ll n) noexcept { return X(n) * x; }
};
```

Required: `value_type`, `op`, `unit()`, `commute`.
Optional: `inverse` (turns it into a group — required by `FenwickTree`,
potentialized union-find, `static_range_product_group`), `power` (fast
n-fold `op`, used by e.g. `fenwicktree_range_add`; `alg/monoid_pow.hpp`
falls back to binary exponentiation when absent).

`commute` is not decorative: structures consult it. `SegTree::xor_prod`
`static_assert`s commutativity; `Tree_Monoid` switches to maintaining a
*second, reversed* segment tree when `commute == false` so that
non-commutative path products work in both directions.

Function-like monoids represent *transformations* and compose left-to-right.
The canonical example, `alg/monoid/affine.hpp`:

```cpp
template <typename K>
struct Monoid_Affine {            // element f(x) = a*x + b, stored as pair(a, b)
  using F = pair<K, K>;
  using value_type = F;
  static constexpr F op(const F &x, const F &y) noexcept {
    return F({x.fi * y.fi, x.se * y.fi + y.se});   // op(f, g) = g ∘ f : apply f FIRST
  }
  static constexpr K eval(const F &f, K x) noexcept { return f.fi * x + f.se; }
  static constexpr F unit() { return {K(1), K(0)}; }
  static constexpr bool commute = false;
};
```

> **Convention:** `op(f, g)` means "f happens first, then g" — a *right*
> action. Every acted monoid and every dual segment tree assumes this order.
> Getting it backwards produces code that passes commutative tests and fails
> on the first affine/assignment problem.

A richer example showing how composite operations are encoded as tuples,
`alg/monoid/add_chmin_chmax.hpp`: the element `(a, b, c)` represents
`x ↦ max(min(x + a, b), c)`, closed under composition, with helper
constructors `add(a)`, `chmin(b)`, `chmax(c)`. This single monoid gives a
dual segment tree the full "range add / range clamp" vocabulary.

## 3.2 The `ActedMonoid` contract

Lazy structures need a monoid of *values* `X`, a monoid of *actions* `A`,
and a law for applying an action to an aggregated value:

```cpp
template <typename E>
struct ActedMonoid_Sum_Add {
  using Monoid_X = Monoid_Add<E>;
  using Monoid_A = Monoid_Add<E>;
  using X = typename Monoid_X::value_type;
  using A = typename Monoid_A::value_type;
  static constexpr X act(const X &x, const A &a, const ll &size) {
    return x + a * E(size);        // size = number of leaves under the node
  }
};
```

The `size` parameter is what lets a *sum* aggregate respond to a range-add
correctly; max/min aggregates ignore it. The required algebraic law (checked
nowhere, assumed everywhere):

```text
act(op(x, y), a, sx + sy) == op(act(x, a, sx), act(y, a, sy))     (distributivity)
act(x, op(a, b), s)       == act(act(x, a, s), b, s)              (right action)
```

A subtle classic, `ActedMonoid_Max_Add`:

```cpp
static constexpr X act(const X &x, const A &a, const ll &size) {
  if (x == -infty<E>) return x;    // the unit must absorb actions!
  return x + a;
}
```

Without the `-infty` guard, adding to an identity-valued node corrupts later
queries. **Every acted monoid whose value monoid has a sentinel unit needs
this guard.** This is the single most common bug when writing a new acted
monoid.

Naming convention: `ActedMonoid_<Value>_<Action>` in
`alg/acted_monoid/<value>_<action>.hpp`, e.g. `sum_affine.hpp`,
`min_assign.hpp`, `sum_mul.hpp`. There are ~23 of them; check for an
existing one before writing a new one.

There is also a small `acted_set/` family (an action on a plain set, no
value monoid) used by e.g. `discrete_log` and the `*_acted_set` balanced
trees.

## 3.3 How structures consume the contracts

```mermaid
classDiagram
    class Monoid {
      <<static contract>>
      +value_type
      +op(X, X) X
      +unit() X
      +commute : bool
      +inverse(X) X  [optional]
      +power(X, n) X [optional]
    }
    class ActedMonoid {
      <<static contract>>
      +Monoid_X
      +Monoid_A
      +act(X, A, size) X
    }
    class SegTree~Monoid~
    class FenwickTree~Group~
    class Lazy_SegTree~ActedMonoid~
    class SegTree_Beats~ActedMonoid+fail~
    class Tree_Monoid~TREE, Monoid~
    class SplayTree_AM~ActedMonoid~
    class SWAG~Monoid~

    Monoid <.. SegTree~Monoid~
    Monoid <.. FenwickTree~Group~ : requires inverse
    Monoid <.. Tree_Monoid~TREE, Monoid~
    Monoid <.. SWAG~Monoid~
    ActedMonoid <.. Lazy_SegTree~ActedMonoid~
    ActedMonoid <.. SegTree_Beats~ActedMonoid+fail~
    ActedMonoid <.. SplayTree_AM~ActedMonoid~
    ActedMonoid --> Monoid : Monoid_X, Monoid_A
```

Inside a structure the idiom is always:

```cpp
template <class Monoid>
struct SegTree {
  using MX = Monoid;
  using X = typename MX::value_type;
  // ... MX::op, MX::unit() at call sites
};
```

`alg/default_prod.hpp` provides `DefaultUnitProd<Monoid>`, a function object
returning `unit()` for any range — dynamic segment trees take such a
"default product" callable so that untouched subtrees of a huge coordinate
domain can report correct aggregates (e.g. "range length" monoids) without
allocating nodes.

## 3.4 Checklist for adding an algebraic struct

1. File under `alg/monoid/` or `alg/acted_monoid/`, `#pragma once`, no
   includes except other `alg/` files.
2. Provide *both* `using X` and `using value_type`.
3. Set `commute` honestly — structures branch on it.
4. Compose in apply-left-first order.
5. Guard sentinel units inside `act`.
6. Add a `test/1_mytest/` exercising it through at least one structure
   (commonly `Lazy_SegTree` against a brute-force vector).

---

# Chapter 4 — Data structures (`ds/`)

120 headers. Shared conventions first, because they are uniform and make the
inventory readable:

- **Intervals are 0-indexed and half-open `[l, r)`** everywhere.
- **Naming:** `build(...)` (from size / vector / function `f(i)→X`),
  `get(i)`, `set(i, x)`, `multiply(i, x)` (point `op`), `prod(l, r)`
  (range aggregate), `prod_all()`, `apply(l, r, a)` (lazy ranges),
  `max_right(check, l)` / `min_left(check, r)` (binary search on the tree:
  the longest extension keeping `check(prod)` true).
- Structures with node pools (`splaytree`, `rbst`, dynamic segtrees,
  `dynamic_lichao`) allocate from `ds/node_pool.hpp`; a source comment warns
  to make pools `static` and `reset()` them between multi-test cases.

## 4.1 Inventory

| Theme | Files (under `ds/`) |
|---|---|
| Segment trees | `segtree/segtree.hpp`, `lazy_segtree.hpp`, `dual_segtree.hpp`, `segtree_beats.hpp`, beats specializations (`beats_summin_chmax`, `beats_summax_chmin`, `beats_summinmax_chminchmax`, `beats_kinetic`, ...), `dynamic_segtree{,_sparse}`, `dynamic_lazy_segtree`, `dynamic_dual_segtree`, `segtree_2d{,_dense}`, `dual_segtree_2d_dense`, `xor_segtree`, `sortable_segtree`, `range_assignment_segtree`, `rollback_lazy_segtree`, `prefix_max_segtree`, `range_add_make_increasing/decreasing` |
| Fenwick trees | `fenwicktree/fenwicktree.hpp`, `fenwicktree_range_add`, `fenwicktree_2d{,_dense}`, `dual_fenwicktree{,_2d}` |
| Union-find | `unionfind/unionfind.hpp`, `rollback_unionfind`, `potentialized_unionfind` (+rollback), `dynamic_unionfind`, `parallel_unionfind` |
| Sparse tables | `sparse_table/sparse_table.hpp` (idempotent, O(1)), `disjoint_sparse_table` (any monoid), `xor_disjoint_sparse_table`, `sparse_table_on_segtree` |
| Wavelet matrix | `wavelet_matrix/wavelet_matrix.hpp` (+ optional per-level segtrees), `wavelet_matrix_2d_range`, legacy variant |
| Balanced BSTs | `splaytree/` (basic / monoid / commutative monoid / acted monoid / acted set), `randomized_bst/` (same five flavors, optionally persistent) |
| Offline query | `offline_query/mo.hpp`, `rollback_mo`, `mo_3d`, `parallel_binary_search`, `add_remove_query`, `point_add_rectangle_sum`, `rectangle_add_point_sum`, `rectangle_add_rectangle_sum`, `range_mex_query`, `range_xor_basis_query`, `static_monoid_products` |
| kd-tree | `kdtree/kdtree.hpp`, `kdtree_monoid`, `kdtree_acted_monoid`, `dual_kdtree_monoid` |
| RMQ helpers | `rmq/static_rmq.hpp`, `range_add_range_min/max/maxidx` |
| Bits & hashing | `hashmap.hpp`, `binary_trie.hpp`, `bit_vector.hpp`, `my_bitset.hpp`, `fastset.hpp`, `decremental_fastset` |
| Static products | `static_range_product{,_group}.hpp`, `static_range_frequency`, `cumsum_2d`, `sqrt_tree` |
| Queues & heaps | `sliding_window_aggregation.hpp` (SWAG), `meldable_heap.hpp` (persistent leftist), `removable_queue`, `double_end_queue*`, `my_deque`, `my_multiset` |
| Utilities | `index_compression`, `to_small_key`, `intervals`, `rollback_array`, `offset_vector`, `dynamic_array`, `rectangle_union`, `incremental_rectangle_union`, `power_query`, `pbds.hpp`, ... |

## 4.2 `SegTree<Monoid>` — the canonical non-recursive segment tree

`ds/segtree/segtree.hpp`. Representation: one flat array `dat[0, 2*size)`
with `size` the smallest power of two ≥ n; leaves live at `[size, size+n)`,
node `k`'s children are `2k`, `2k+1`. The whole structure is three integers
plus the array.

The core range product is the standard two-cursor walk, kept verbatim here
because half the library imitates it:

```cpp
X prod(int L, int R) {
  X vl = Monoid::unit(), vr = Monoid::unit();
  L += size, R += size;
  while (L < R) {
    if (L & 1) vl = Monoid::op(vl, dat[L++]);   // L is a right child → take it, move right
    if (R & 1) vr = Monoid::op(dat[--R], vr);   // R is a right boundary → take node left of it
    L >>= 1, R >>= 1;
  }
  return Monoid::op(vl, vr);
}
```

Left pieces accumulate into `vl` left-to-right and right pieces into `vr`
right-to-left, so **non-commutative monoids are handled correctly**.
`max_right(check, L)` descends the implicit tree greedily, accumulating
prefixes while `check` stays true — O(log n), and the basis for "find first
position where prefix sum exceeds k" patterns. `xor_prod(l, r, x)` answers
products over `{i : i = j ^ x, j ∈ [l, r)}` and statically requires
commutativity.

## 4.3 `Lazy_SegTree<ActedMonoid>` and the push/update discipline

`ds/segtree/lazy_segtree.hpp` adds `vc<A> laz`, stored **only for internal
nodes** (`k < size`); leaves are updated eagerly. The two primitives:

```cpp
void apply_at(int k, A a) {
  ll sz = 1 << (log - topbit(k));            // leaves under node k
  dat[k] = AM::act(dat[k], a, sz);
  if (k < size) laz[k] = MA::op(laz[k], a);
}
void push(int k) {                            // move pending action to children
  if (laz[k] == MA::unit()) return;
  apply_at(2 * k, laz[k]); apply_at(2 * k + 1, laz[k]);
  laz[k] = MA::unit();
}
```

`prod`/`apply` first push all ancestors of the *unaligned* boundaries
top-down, do the §4.2 walk, then recompute (`update`) the touched ancestors
bottom-up. The alignment test `((l >> i) << i) != l` is how it avoids
pushing nodes whose subtree is entirely inside the query.

```mermaid
flowchart TD
    A["apply(l, r, a)"] --> B["push ancestors of l, r-1<br/>(only where boundary cuts through)"]
    B --> C["two-cursor walk:<br/>apply_at on O(log n) maximal nodes"]
    C --> D["update ancestors bottom-up<br/>dat[k] = op(dat[2k], dat[2k+1])"]
```

## 4.4 `SegTree_Beats` — lazy propagation with a `fail` flag

`ds/segtree/segtree_beats.hpp` is structurally the same file with one extra
line: the value type must carry `bool fail`, and

```cpp
if (k < size) {
  laz[k] = MA::op(laz[k], a);
  if (dat[k].fail) push(k), update(k);   // can't summarize → recurse into children
}
```

The acted monoid signals "this action cannot be applied to this aggregate
summarily" by setting `fail` inside `act` (e.g. chmin where the action cuts
between the maximum and the second maximum). The Ji-Driscoll potential
argument gives amortized O(log² n). Concrete monoids are pre-packaged:
`beats_summin_chmax`, `beats_summax_chmin`, `beats_summinmax_chminchmax`
(the full classic), and `beats_kinetic` (kinetic segment tree: elements are
lines `y_i + a·x_i`, the aggregate caches `nxt_change`, the smallest action
parameter at which the argmax flips, and fails when the advance crosses it).

When writing a *new* beats monoid: `act` must be exact whenever it does not
set `fail`, and must set `fail` whenever it cannot be exact. Forgetting the
second half silently corrupts aggregates.

## 4.5 Fenwick trees — the group-powered workhorse

`ds/fenwicktree/fenwicktree.hpp` templates over an **abelian group** (needs
`inverse`): `prod(L, R)` walks both boundaries simultaneously and combines
`pos` with `inverse(neg)`, and a cached `total` makes `prod_all` O(1).
`kth(k)` / `max_right` do the classic O(log n) descent by peeling powers of
two — this is the cheapest "order statistics over a frequency array" tool in
the library.

`fenwicktree_range_add.hpp` implements range-add/range-sum as **two BITs**
with the identity `sum[0,i) = bit0(i) + i · bit1(i)`; in practice ~4–5×
faster than a `Lazy_SegTree` doing the same job, which is why many graph and
offline-query files prefer it. The 2D variants (`fenwicktree_2d` sparse with
coordinate compression, `_2d_dense`) and dual variants (range-update /
point-query only) round out the family.

## 4.6 Union-find family

`unionfind/unionfind.hpp` packs parent-or-negated-size into a single
`vc<int> dat` with two-pass path halving and union by size; `n_comp` is
maintained. Notable siblings:

- `potentialized_unionfind.hpp`: each node stores its group-valued offset to
  its parent; `get(v) → (root, potential)` and
  `merge(frm, to, x)` asserting `P[to] = x · P[frm]`. Path compression
  composes offsets as it relinks. Used for "difference constraints" and as
  the engine behind `graph/tree_of_unionfind`.
- `rollback_unionfind.hpp`: **no path compression** (it would be
  unrollbackable); merges push undo records onto a `rollback_array`; API is
  `time() / rollback(t)`. This is the structure offline dynamic-connectivity
  and `rollback_mo` build on.
- `parallel_unionfind`: merges whole index ranges "position-wise" using
  hashing — for problems like "strings equal under constraints".

## 4.7 Wavelet matrix

`ds/wavelet_matrix/wavelet_matrix.hpp` stores the value array as `log W`
bit-planes, **most significant bit first**. Each plane is a `Bit_Vector`
(rank-supported), plus `mid[d]` = number of zeros on plane `d` (stable
partition point). Descending one level maps an index interval `[L, R)` to
the zero-block or one-block of the next plane via two rank queries.

On top of that, the template optionally attaches **one segment tree per
plane**, aggregating monoid data in the plane's permuted order. That turns
the classic counting queries into aggregating ones:

```cpp
int  count(L, R, y1, y2);          // # of i in [L,R) with y1 <= A[i] < y2
Y    kth(L, R, k);                 // k-th smallest in window
T    prod(L, R, y1, y2);           // monoid product over those elements
```

All run in O(log W) levels × (rank + segtree) work. The recursion that
implements value ranges splits `[y1, y2)` against the midpoint of the
current bit, exactly like a segment tree over value space.
`wavelet_matrix_2d_range` wraps it for (x, y, weight) point sets.

## 4.8 Balanced BSTs: `splaytree/` and `randomized_bst/`

Both families implement the same five-flavor matrix — plain sequence /
monoid / commutative monoid / acted monoid / acted set — so the choice is:

- **SplayTree**: amortized O(log n), fastest constants, *not* persistent.
  Nodes carry `p/l/r` pointers, `size`, `rev` (lazy reversal), value, cached
  `prod`, optional `lazy`. The splay loop is the textbook zig-zig/zig-zag
  with `push` on the way down and `update` on the way up. `merge`/`split`
  expose the sequence interface; `goto_between(root, l, r)` isolates `[l, r)`
  as a subtree (and must be followed by a splay — internal use only).
- **RBST**: expected O(log n), merge chooses the left root with probability
  `size_l / (size_l + size_r)` using `xor128()`. Template flag
  `PERSISTENT` turns every mutation into path copying via
  `clone()`; with `PERSISTENT=false` clone is the identity, so the same code
  serves both. Use RBST when you need persistence or cheap split/merge of
  *whole trees*; use splay when you need raw speed.

`ds/dynamic_array.hpp` (persistent array via 16-ary trie) and
`meldable_heap.hpp` (persistent leftist heap, the standard K-shortest-walk
ingredient) complete the persistent toolbox.

## 4.9 Dynamic / sparse segment trees

`dynamic_segtree.hpp` (and `_sparse`, `dynamic_lazy_segtree`,
`dynamic_dual_segtree`) build nodes on demand over an arbitrary `[L0, R0)`
domain (up to ~1e18). Two design points worth knowing:

1. They take a **default-product function** `f(l, r) → X` (default:
   `unit()`), so absent subtrees still contribute correct values — this is
   what lets "assign over [0, 1e18), sum over ranges" problems work without
   coordinate compression.
2. Mutating calls return the (possibly new) root: with the `PERSISTENT`
   flag, `set`/`apply` path-copy O(log) nodes, giving persistent lazy
   segment trees for free. Roots are cheap handles; keep old ones to keep
   old versions.

`dynamic_segtree_sparse` stores *points* rather than intervals in nodes
(akin to a BST over touched indices), halving memory for point-update
workloads.

## 4.10 Offline query machinery

- **`mo.hpp`** — Mo's algorithm. You register queries `[l, r)`, then call
  `calc(add_l, add_r, rm_l, rm_r, answer_query)` (five lambdas). Block size
  is tuned and the order is the usual odd-even snake. `mo_3d` adds a time
  axis (updates interleaved with queries, O(N^{5/3})); `rollback_mo` runs
  with only `add_r` + snapshot/rollback for structures that cannot delete.
- **`parallel_binary_search.hpp`** — the "binary search over all queries
  simultaneously" driver: you supply `reset()`, `apply(t)` (perform t-th
  update), and per-query `check(q)`; it sorts queries by current candidate
  median and replays updates O(log T) times.
- **Rectangle/point sum trio** — `point_add_rectangle_sum`,
  `rectangle_add_point_sum`, `rectangle_add_rectangle_sum`: offline CDQ-style
  sweeps over compressed coordinates backed by Fenwick trees,
  O((N+Q) log N) and far faster than 2D trees for one-shot workloads. These
  are the intended tools for 2D dominance counting; the online structures
  (`segtree_2d`, `fenwicktree_2d`, wavelet matrix) are for when queries are
  forced online.
- **`add_remove_query.hpp`** — converts an add/remove interval timeline into
  a segment-tree-on-time decomposition (pairs each add with its remove,
  produces O(log T) "active during node" events). Combine with
  `rollback_unionfind` for offline dynamic connectivity.

## 4.11 Small structures that punch above their weight

- **`fastset.hpp`** — a 64-ary bit-trie over `[0, n)`: `insert/erase`,
  `next(x)` / `prev(x)` in O(log_64 n) with tiny constants. Used internally
  by `range_assignment_segtree` (which keeps the set of "segment break
  points" in a FastSet and assigns by erasing covered breaks — amortized
  O(log n) per assignment), by lexicographic toposort, and many solutions.
- **`hashmap.hpp`** — open-addressing, linear probing, power-of-two
  capacity, FNV-style 64-bit mixing. ~5–10× faster than `unordered_map` and
  the default associative container throughout the library
  (`Graph::get_eid`, discrete log's BSGS table, ...). Fixed capacity chosen
  at `build(n)`; it does **not** grow — size it to the worst case.
- **`bit_vector.hpp`** — the rank-only succinct bit vector (64-bit words +
  cumulative popcounts) underlying the wavelet matrix.
- **`sliding_window_aggregation.hpp`** — SWAG: queue with `prod_all()` in
  amortized O(1) for any monoid (two stacks with cached suffix/prefix
  products).
- **`binary_trie.hpp`** — *compressed* binary trie (nodes store a `width` of
  shared bits, so memory is O(#values), not O(#values·LOG)); supports
  `xor_val` on every query (min/kth/count under XOR), optional persistence.
- **`index_compression.hpp` / `to_small_key.hpp`** — the two coordinate
  compression idioms (vector-sort-unique vs hashmap-assigned ids).
- **`intervals.hpp`** — ordered map of disjoint intervals → values
  (Chtholly-style), with callbacks fired on overwritten pieces.

---

# Chapter 5 — Graphs and trees (`graph/`)

159 headers, all built on two foundational types.

## 5.1 `Graph<T, directed>` (`graph/base.hpp`)

```cpp
template <typename T = int, bool directed = false>
struct Graph {
  struct Edge { int frm, to; T cost; int id; };
  int N, M;
  vc<Edge> edges;                 // in insertion order, id = insertion index
  vc<int> indptr;                 // CSR row pointers, size N+1
  vc<Edge> csr_edges;             // built adjacency
  bool prepared;
};
```

Usage protocol, in order: construct with `N` → `add(frm, to, cost)` (or
`read_graph(M, /*1-indexed=*/1)`, which also reads weights when `T` is not
`int`... check the overload) → `build()` → iterate:

```cpp
for (auto&& e: G[v]) { /* e.to, e.cost, e.id */ }
```

`build()` counts degrees into `indptr`, prefix-sums, and scatters edges; for
undirected graphs each edge is placed in both rows **with the same `id`**,
so `e.id` identifies the undirected edge and `e.frm/e.to` tell you the
direction you saw it from. `operator[]` asserts `prepared`.

Other members maintainers reach for: `deg_array()`, `deg_array_inout()`,
`rearrange(V)` (induced subgraph with relabeled vertices — the backbone of
divide-and-conquer on graphs), `to_directed_tree(root)`, and
`get_eid(u, v)` (lazy hashmap lookup).

> **Gotcha:** after `build()`, `csr_edges` order is *not* insertion order,
> and `graph/tree.hpp` additionally **reorders each row to put the heavy
> child first**. Never assume adjacency order; use `e.id` for identity.

## 5.2 `Tree<GT>` (`graph/tree.hpp`) — Euler tour + HLD in one pass

`Tree<decltype(G)> tree(G, root)` runs one DFS computing, for every vertex:

| Array | Meaning |
|---|---|
| `parent[v]`, `depth[v]`, `depth_weighted[v]` | rooted-tree basics |
| `LID[v]`, `RID[v]` | Euler-tour in/out times; subtree of v = `[LID[v], RID[v])` |
| `V[i]` | the vertex with `LID == i` (tour order) |
| `head[v]` | top of v's heavy path |
| `VtoE[v]` | id of the edge (parent[v], v) |

Everything else is built from these:

- `LCA(u, v)` — climb `head` pointers, O(log n).
- `jump(a, b, k)` — k-th vertex on the a→b path; `LA(v, k)` — k-th ancestor.
- `dist(a, b)` / `dist_weighted(a, b)`.
- `in_subtree(a, b)`, `subtree_size(v)`, `restore_path(u, v)`.
- `get_path_decomposition(u, v, edge)` — the path as O(log n) **closed**
  index pairs `[a, b]` in tour coordinates, *ordered from u to v*, each pair
  ascending or descending depending on direction. This is the interface all
  path data structures consume; the `edge` flag shifts ranges to exclude the
  LCA position (edge values live at their lower endpoint via `VtoE`).

`graph/fast_lca.hpp` adds an O(1)-query LCA (Euler tour + sparse table) when
LCA dominates the running time.

### Path queries: `graph/ds/tree_monoid.hpp`

`Tree_Monoid<TREE, Monoid, edge>` = a `SegTree` indexed by tour position,
fed by `get_path_decomposition`. For non-commutative monoids it maintains a
second segment tree over the **reversed** tour so that "upward" path pieces
can be folded in the correct orientation. API: `set`, `multiply`,
`prod_path(u, v)`, `prod_subtree(v)`, `max_path(check, u, v)` (binary search
along a path — e.g. "first vertex where accumulated weight exceeds K").
`lazy_tree_monoid` and `dual_tree_monoid` are the acted variants;
`tree_abelgroup` is a cheaper Fenwick-backed version for commutative groups.

```mermaid
graph TD
    subgraph "HLD: heavy paths as segtree intervals"
    direction TB
    A((0)) --- B((1)); A --- C((2)); B --- D((3)); B --- E((4)); C --- F((5))
    end
    G["path(4 → 5) = up-pieces in [head] chains of 4,<br/>then down-pieces in chains of 5<br/>⇒ O(log n) segtree prods, folded in order"]
```

### `graph/ds/static_toptree.hpp`

A *static top tree*: the rooted tree is recursively decomposed into clusters
combined by two operations — `compress` (concatenate two path clusters
sharing an endpoint) and `rake` (fold a hanging subtree into a path
cluster's lower boundary). You provide a DP type with
`single(v)`, `compress(L, R)`, `rake(L, R)` and get whole-tree DP in O(n),
re-evaluable in O(log n) after a point update. This is the modern
replacement for many "dynamic tree DP" tricks (used by
`dynamic_tree_dp.hpp` / `dynamic_rerooting_tree_dp.hpp`), and the balanced
decomposition makes products of non-commutative matrices along trees fast.

### `graph/ds/link_cut_tree.hpp`

Fully dynamic trees (link/cut/evert, path and subtree aggregates) with
pluggable node types (`lct_node_base/monoid/commutative_monoid/...`).
Splay-based, amortized O(log n). Reach for it only when edges truly change;
the static structures above are much faster otherwise.

## 5.3 Tree DP: `rerooting_dp.hpp`

`graph/tree_dp/rerooting_dp.hpp` computes the DP value *for every root* in
O(n × cost(f)). The user supplies three functions over an abstract value
`Data`:

```cpp
f_ee(Data a, Data b) -> Data   // merge two sibling subtree summaries
f_ev(Data a, int v)  -> Data   // close a vertex: children-summary -> subtree(v)
f_ve(Data a, edge e) -> Data   // carry subtree(v) across edge e toward parent
```

Pass 1 computes downward DP `dp_1[v]`; pass 2 sweeps prefix/suffix products
of children summaries to compute the "rest of the tree" value `dp_2[v]`;
`dp[v] = f_ev(f_ee(dp_1 children..., dp_2[v]), v)`. The lambda split is what
allows the same code to do diameters, distance sums, subtree hashes
(`subtree_hash.hpp` is exactly this with a randomized polynomial hash), and
counting DPs. `O_NK_rerooting_tree_dp.hpp` specializes for size-bounded
(knapsack-like) data.

## 5.4 Divide and conquer on trees

- **`centroid_decomposition.hpp`** offers three *modes* differing in what
  the callback receives, all O(n log n) total:
  - mode 0: per centroid, the component as parent array + vertex list;
  - mode 1: vertices split as (centroid-side prefix ranges) for
    path-counting problems — the callback gets two ranges representing the
    two halves whose paths must be combined;
  - mode 2: a 3-coloring (`-1` = centroid, `0/1` = halves) for
    distance-pair convolution problems.
  The implementation rebuilds each component into contiguous arrays
  (via `rearrange`) instead of marking removed vertices — better locality,
  and the reason callbacks receive *relabeled* vertices plus a name table.
- **`compress_tree.hpp`** (auxiliary/virtual tree): given key vertices,
  sort by `LID`, insert consecutive LCAs, dedupe, connect by stack sweep.
  Returns `(vertex list, new Tree)` where edge costs are original weighted
  distances. O(K log K) per query set.
- **`graph/ds/contour_query_range.hpp` + `incremental_centroid.hpp`**:
  contour ("all vertices at distance d from v") queries on the centroid
  structure.
- **`dsu_on_tree.hpp`** (small-to-large / "Sack"): drives callbacks
  `add(v)`, `query(v)`, `reset()` in heavy-path order so every vertex is
  added O(log n) times.

## 5.5 Connectivity

- **SCC** (`strongly_connected_component.hpp`): iterative Tarjan-style
  low-link. Returns `(C, comp)` with components numbered **in topological
  order of the condensation** (sources first); `scc_dag` builds the
  condensed DAG with deduplicated edges. `twosat.hpp` is a thin client:
  variable x ↔ literal nodes `2x` (false) / `2x+1` (true), clause = two
  implications, satisfiable iff no variable has both literals in one SCC;
  assignment read off component order.
- **`two_edge_component.hpp`** (bridges / 2ECC) and **`block_cut.hpp`**
  (biconnected components). `block_cut` returns the block-cut tree as a
  `Graph`: nodes `[0, N)` are original vertices, `[N, N+#blocks)` are block
  nodes; a vertex is an articulation point iff its degree in this tree is
  ≥ 2. Several downstream files (`cactus.hpp`, vertex-removal connectivity)
  consume this shape, so don't change the node numbering convention.
- **`incremental_scc.hpp`**: for each edge, the time at which its endpoints
  merge into one SCC (divide and conquer over the edge sequence + repeated
  SCC). Feed the merge times into a Kruskal-tree / DSU for offline queries.
- **`graph/ds/incremental_bridge_connectivity.hpp`** and the
  `remove_one_{edge,vertex}_connectivity` files cover the one-fault and
  incremental settings.

## 5.6 Shortest paths

`shortest_path/` contains exactly what you expect, with these
library-specific notes:

| File | Notes |
|---|---|
| `dijkstra.hpp` | returns `{dist, par}`; multi-source overload also returns `root[v]`; `DENSE` template switch for O(N²) scan |
| `bfs01.hpp` | deque BFS for 0/1 weights |
| `dial.hpp` | bucket queue for small integer weights |
| `bellmanford.hpp` | O(NM); `-infty<T>` marks vertices affected by negative cycles |
| `warshall_floyd.hpp` | all pairs, in-place |
| `K_shortest_path.hpp` | k shortest **simple** paths (Yen-style) |
| `K_shortest_walk.hpp` | k shortest walks — Eppstein-style with the persistent `meldable_heap` |
| `nonzero_group_product_shortest_path.hpp` | shortest path with non-identity group product (parity/XOR constraints) |

All return `infty<T>` for unreachable; reconstruct with `restore_path(par, t)`.

## 5.7 Everything else, briefly

- **Eulerian**: `eulerwalk.hpp` (Hierholzer over CSR with edge-used marks,
  works directed/undirected; returns vertex *and* edge sequences),
  `count/BEST.hpp` (BEST theorem).
- **Matching**: `maximum_matching.hpp` — Edmonds blossom (O(N³), state
  arrays `mu/phi/rho` per the Lovász–Plummer formulation);
  `maximum_matching_size.hpp` via Tutte-matrix rank (randomized);
  `stable_matching.hpp` (Gale–Shapley). Bipartite matching lives in `flow/`
  (chapter 6).
- **MST**: `minimum_spanning_tree.hpp` (Kruskal; also the "cycle data"
  variant returning, per non-tree edge, the max tree edge on its cycle —
  for MST-second-best and bottleneck queries), `directed_mst.hpp`
  (Chu–Liu/Edmonds with skew-heap melding), `manhattan_mst.hpp` in `geo/`.
- **Order**: `toposort.hpp` (plain + lexicographically-smallest via
  FastSet), `dominator_tree.hpp` (Lengauer–Tarjan),
  `st_numbering.hpp`, `maximum_antichain.hpp` (Dilworth via bipartite
  matching), `reachability.hpp` (bitset transitive closure).
- **Special classes**: `planar_graph.hpp` (combinatorial embedding by angle
  sort, faces via next-edge-around-vertex), `series_parallel.hpp`,
  `cactus.hpp`, `outer_planar.hpp`, `functional.hpp` (ρ-shaped functional
  graphs: cycle detection, k-th successor jumps with monoid products),
  `unicyclic.hpp`.
- **`graph/count/`** (28 files): closed-form / FPS-based counting of labeled
  and unlabeled trees, forests, DAGs (Robinson-style alternating sum),
  strongly-connected digraphs, bipartite graphs, Eulerian circuits (BEST),
  cliques/independent sets (meet-in-middle for n≤40), C3/C4/K4 subgraph
  counts (degree-ordered orientation trick, O(M√M)). These lean heavily on
  chapter 7 machinery.
- **Tree utilities**: `tree_diameter`, `tree_center`, `find_centroid`,
  `prufer_code`, `tree_all_distances` (centroid + NTT convolution of depth
  arrays), `range_to_range_graph` (segment-tree node layering for
  "range → range" edges in O((N+M) log N)).

---

# Chapter 6 — Flow, matching, and matroids

## 6.1 `flow/maxflow.hpp` — Dinic

```cpp
template <typename Cap>
struct MaxFlow {
  struct Edge { int to, rev; Cap cap; };
  vc<Edge> edges; vc<int> indptr, level, prog;
  const int N, source, sink;
  Cap flow_ans; bool calculated;
};
```

Source and sink are fixed at construction. `add(frm, to, cap, rev_cap = 0)`
queues edges; the CSR is built lazily on the first `flow()`. Reverse edges
are real `Edge` entries; `e.rev` holds the index of the partner inside the
*target's* row.

The algorithm is textbook Dinic — BFS builds `level[]`, then a DFS sends
blocking flow using `prog[]` (the "current arc" optimization, so each
saturated arc is skipped forever within a phase):

```mermaid
flowchart LR
    A[BFS from source<br/>build level graph] -->|sink reached| B[DFS blocking flow<br/>advance prog pointers]
    B --> A
    A -->|sink unreachable| C[done: flow_ans]
    C --> D["cut(): v is source-side ⇔ level[v] >= 0"]
```

O(V²E) generally, O(E√V) on unit networks (so bipartite matching via flow is
fine). Post-solve goodies:

- `cut()` — min cut straight from the last BFS levels.
- `path_decomposition()` — decompose the flow into source→sink paths.
- `change_capacity(i, after)` — *incremental reflow*: increasing capacity
  just invalidates `calculated`; decreasing below current flow runs
  `flow_push_back` (walk the flow back along a cycle through the edge) so
  the next `flow()` call is incremental rather than from scratch.

`maxflow_with_lowerbound.hpp` is the standard reduction (auxiliary
source/sink absorbing the forced flow); `incremental_maxflow.hpp` keeps the
residual network across edge insertions.

## 6.2 Bipartite matching (`flow/bipartite.hpp`)

`BipartiteMatching<GT>` takes a built **undirected** graph, 2-colors it
itself (so you never pass side sizes), and runs Hopcroft–Karp
(BFS layers + DFS along shortest augmenting paths, O(E√V)). From the final
matching it derives the full König toolkit:

- `matching()` — edge list;
- `vertex_cover()` — König construction from BFS reachability;
- `independent_set()` — complement;
- `edge_cover()` — matching + greedy stars;
- `DM_decomposition()` — Dulmage–Mendelsohn: ranks vertices `W[v]` so that
  edges within a rank are "optionally in some maximum matching", and the
  fine decomposition inside the middle rank comes from an SCC pass.

`bipartite_dense.hpp` is the bitset variant (adjacency rows as
`My_Bitset`, Kuhn with word-parallel candidate scans, O(N³/w)) — the right
choice for N ≈ 10⁴ dense instances. `hungarian.hpp` solves weighted
assignment (potentials, O(N²M)); `rank_maximal_bipartite_matching.hpp`
maximizes the weight-class vector lexicographically by descending weight,
freezing covers as it goes.

## 6.3 Min-cost flow

`flow/mincostflow.hpp` — `Min_Cost_Flow<Cap, Cost, DAG>`, successive
shortest paths with potentials (Johnson reduction). Costs must be
non-negative *unless* `DAG = true`, in which case the **vertex numbering
must already be topological** and the first potential pass is a DP instead
of Dijkstra. The Dijkstra uses a `(dual, dist)` pair array and a special
queue for zero-reduced-cost edges.

The API that matters:

```cpp
auto [f, c] = mcf.flow(limit);     // max flow up to limit, min cost
auto pts    = mcf.slope(limit);    // breakpoints of the piecewise-linear cost curve
auto pot    = mcf.get_potentials();// duals after solving
```

`slope()` is used constantly: the cost curve is convex, so binary search /
Alien-trick arguments read answers off the breakpoints.

`bflow.hpp` is the heavyweight: capacity-scaling **b-flow** (supplies
`b[v]`, lower bounds, negative costs allowed), returning
`(feasible, i128 cost)` and dual potentials. `dual_mcf.hpp` wraps it to
solve the LP dual ("minimize Σ b·p + Σ c·max(0, p_v − p_u − w)") — handy for
scheduling-with-penalties problems. `cyclic_bflow.hpp`,
`min_cost_matching_on_line.hpp` (slope-trick based, O(N log N)) and
`unbalanced_transportation.hpp` are specialized fast paths.

## 6.4 `flow/binary_optimization.hpp` — project selection

Minimize (or maximize, via negation) a pseudo-boolean objective of unary,
pairwise, and ternary terms by reduction to min cut ("burning houses").

```cpp
Binary_Optimization<ll, /*MINIMIZE=*/true> B(n);
B.add_1(i, x0, x1);                       // cost if x_i = 0 / 1
B.add_2(i, j, x00, x01, x10, x11);        // requires submodular: x00+x11 <= x01+x10 (asserted)
B.add_3(i, j, k, /* 8 values */);         // auxiliary-vertex reduction
auto [opt, assignment] = B.calc();
```

The submodularity assert fires at `add_2` time, not at solve time — much
easier to debug. `k_ary_optimization.hpp` generalizes to ordered k-valued
variables (chain gadget per variable, Monge condition on pairwise terms).

## 6.5 `matroid/`

Two concrete matroids expose an exchange-oracle interface
(`prepare(I)`, `can_add(i)`, `for_add_rm(i, f)` / `for_rm_add(i, f)`):
`graphic_matroid.hpp` (independent = forest; exchange enumeration walks the
tree cycle) and `partition_matroid.hpp` (color capacities).
`matroid_intersection.hpp` runs weighted matroid intersection: build the
exchange graph from the two oracles, find shortest (by weight, then by
length) augmenting paths with potentials, flip along the path. `K_forest.hpp`
answers "do these edges decompose into K forests" via repeated max flow
(matroid union special case).

---

# Chapter 7 — Modular arithmetic and polynomials

## 7.1 The modint family (`mod/`)

| Type | Modulus | Reduction | Use |
|---|---|---|---|
| `modint<m>` (`modint998`, `modint107`) | compile-time `int` | plain `u64 % u32` | default everywhere |
| `Dynamic_Modint<id>` (`dmint`) | runtime, `set_mod` | Barrett (`mod/barrett.hpp`) | composite/unknown mod |
| `Dynamic_Modint_64` | runtime u64 | 128-bit Barrett | big moduli |
| `Mongomery_modint_{32,64}` *(sic)* | runtime **odd** | Montgomery | hot inner loops: `primetest`, `factor`, `mod_pow` |
| `modint61` | fixed 2⁶¹−1 | Mersenne fold `(y>>61) + (y&mod)` | rolling hashes |

Details a maintainer should know:

- `modint<m>::ntt_info()` hard-codes `(rank2, root)` for eleven common
  NTT primes; `can_ntt()` gates every NTT dispatch in `poly/`. If you add an
  NTT prime, extend that table. Dynamic modints compute the root at
  `set_mod` time via `primitive_root`.
- Barrett: `im = ⌊2⁶⁴/m⌋ + 1`, `modulo(z)` does one 128-bit high
  multiplication and a conditional fix-up — correct for all `z < 2⁶⁴`.
- Montgomery `set_mod` computes the inverse with five Newton iterations
  (`r *= 2 - m*r`). Values live in Montgomery form; `.val()` converts out —
  don't mix raw and Montgomery representations.
- The misspelled file/struct name `mongomery_modint` is load-bearing
  (included by `nt/primetest.hpp` etc.). Renaming it is an API break across
  the repo; don't do it casually.
- Inverses everywhere are extended-GCD, not Fermat — works for non-prime
  moduli when the element is coprime.

Supporting cast: `mod/crt3.hpp` (compile-time CRT over 2–5 fixed NTT primes
— the engine of arbitrary-mod convolution), `mod_sqrt` (Tonelli–Shanks),
`mod_log` (BSGS on the library `HashMap`), `mod_kth_root`, `all_inverse`
(O(n) batch inverse), `powertable`, `factorial998/107` (precomputed tables),
`floor_sum_of_linear` (Euclidean-style Σ⌊(ai+b)/m⌋, plus a polynomial
generalization), `q_analogue`, `modular_subset_sum`.

## 7.2 Convolution dispatch (`poly/convolution.hpp`)

Polynomials are bare `vc<mint>` (degree = `len - 1`; trailing zeros are
meaningful only where documented). The single entry point `convolution(a, b)`
hides four backends:

```mermaid
flowchart TD
    A["convolution(a, b)"] --> B{mint::can_ntt()?}
    B -->|yes| C{"min(n,m) <= 50?"}
    C -->|yes| K[Karatsuba / naive]
    C -->|no| N["convolution_ntt<br/>O(n log n)"]
    B -->|no| D{"min(n,m) <= 200?"}
    D -->|yes| K
    D -->|no| G["convolution_garner:<br/>3 NTT primes + CRT3"]
    A2["convolution(vc&lt;ll&gt;)"] --> E{"min(n,m) <= 2500?"}
    E -->|yes| F[naive, i128-safe]
    E -->|no| G2[2-prime NTT + CRT, signed-corrected]
```

`convolution_huge.hpp` handles results beyond the NTT size limit (2²³ for
998244353) by 4×4 blocking. The NTT itself (`poly/ntt.hpp`) is an in-place
radix-2/radix-4 hybrid with precomputed `rate2/rate3` twiddle-correction
tables (ACL-style), no bit-reversal pass; `transposed_ntt.hpp` provides the
transposed transform needed by the newer composition/projection algorithms.

## 7.3 Formal power series toolbox

Every FPS primitive auto-switches between a **sparse** algorithm (driven by
`count_terms(f)`, the number of nonzero coefficients) and a **dense** one:

| Op | Dense algorithm | Sparse threshold (NTT case) |
|---|---|---|
| `fps_inv` | Newton `G ← 2G − G²F` | ≤ 160 terms → O(NK) recurrence |
| `fps_log` | `∫ f'/f` | ≤ 200 |
| `fps_exp` | Newton with integrated NTT (semi-online) | ≤ 320 |
| `fps_pow` | strip `x^d`, normalize, `exp(K log f)` | ≤ 100 (`fps_pow_1` binomial recurrence) |
| `fps_sqrt` | Newton `R ← (R + f/R)/2`, uses `mod_sqrt` for the constant | ≤ 200 |

The sparse versions matter: contest FPS inputs are very often `1 - x - x^k`
shaped, where O(NK) beats O(N log N) by a large factor. When touching
thresholds, re-run the relevant `2_library_checker` timing tests.

Other heavy machinery:

- **`multipoint.hpp`** — `SubproductTree` for evaluation/interpolation in
  O(N log² N), plus *transposed-NTT* fast paths and geometric-sequence
  specializations (`multipoint_eval_on_geom_seq` — chirp-Z, O(N log N)).
- **`composition.hpp`** — `f(g(x)) mod x^n` in O(N log² N) by the
  Kinoshita–Li power-projection method (with a Garner fallback for non-NTT
  mods). `compositional_inverse.hpp` (power series reversion) rides the same
  `power_projection.hpp` core ("compute `[x^j] f(x)^i` for all i").
- **`coef_of_rational_fps.hpp`** — Bostan–Mori `[x^N] P/Q` by the
  `Q(x)Q(−x)` halving trick, O(d log d · log N). Together with
  `seq/find_linear_rec.hpp` (Berlekamp–Massey via half-GCD) this is the
  "k-th term of a linear recurrence" pipeline.
- **`poly_taylor_shift.hpp`** — `f(x + c)` in O(N log N) (binomial
  convolution); the building block for Stirling-number and shift tricks.
- `poly_divmod`, `poly_gcd` (half-GCD), `middle_product`,
  `lagrange_interpolate_iota` (O(N) on consecutive points),
  `convolution_all` (product of many polynomials by size-sorted heap),
  `sum_of_rationals`, `sparse_exp_of_div`, multivariate (`multivar_convolution`)
  and **online** (relaxed) convolution/inv/exp under `poly/online/`.

`new_poly/base.hpp` is the seed of a `Polynomial : vector<mint>` class with
operator overloads — a migration that never progressed; new code should keep
using free functions on `vc<mint>` until that design is finished.

`bigint/base.hpp` (`BigInteger`): sign + little-endian limbs in base 10⁹;
`+ − ×` with multiplication through the integer-convolution path (naive
below 500 limbs, CRT-NTT above); division only by machine ints
(`divmod(int)`). It exists to print huge exact answers, not to be a bignum
library.

---

# Chapter 8 — Number theory (`nt/`)

## 8.1 Primality and factorization

`primetest.hpp` is deterministic Miller–Rabin on Montgomery arithmetic —
bases `{2, 7, 61}` below 2³², the standard 7-base set
`{2, 325, 9375, 28178, 450775, 9780504, 1795265022}` up to 2⁶².
`factor.hpp` is Pollard rho, Brent variant, with batched GCDs
(multiply `m = 2^{lg n / 5}` differences before each gcd):

```cpp
ll rho(ll n, ll c) {
  auto f = [&](mint x) { return x * x + cc; };
  mint x = 1, y = 2, z = 1, q = 1;
  const ll m = 1LL << (__lg(n) / 5);
  for (ll r = 1; g == 1; r <<= 1) {
    x = y; FOR(r) y = f(y);
    for (ll k = 0; k < r && g == 1; k += m) {
      z = y;
      FOR(min(m, r - k)) y = f(y), q *= x - y;
      g = gcd(q.val(), n);
    }
  }
  // g == n → retry from saved z with per-step gcd
}
```

`factor(n)` returns sorted `(prime, exponent)` pairs; trial division handles
small primes first. For *bulk* factorization use `lpf_table.hpp`
(linear-sieve least-prime-factor) + `factor_by_lpf`.

`primetable.hpp` is a cached segmented sieve (segment 32768); call it freely,
it memoizes and only extends.

## 8.2 Arithmetic functions and Dirichlet machinery

- `zeta.hpp`: in-place divisor/multiple zeta and Möbius transforms over
  `[0, N]` arrays, O(N log log N) (prime-stride loops). `gcd_convolution` /
  `lcm_convolution` are zeta → pointwise × → Möbius.
- `array_on_divisors.hpp`: the same transforms on the divisor lattice of a
  *single* large N (divisors enumerated from the factorization;
  `set_multiplicative`, `set_euler_phi`, `set_mobius` helpers).
- `array_on_floor.hpp`: the canonical O(√N) container indexed by the
  distinct values of ⌊N/d⌋ — the substrate for everything below.
- `primesum.hpp` (**Lucy_Hedgehog**): Σ over primes ≤ each quotient of
  `p^k`, O(N^{3/4}/log N) — gives π(x) and prime sums at all ⌊N/i⌋ at once.
- `multiplicative_sum.hpp`: Σ_{n≤N} f(n) for multiplicative f, given
  `f(p^e)` and the prime-prefix sums from `primesum` (black-box
  Min25-style DFS over "smallest prime factor" with pruning).
- `mertens.hpp` (M(x) at all quotients, O(N^{2/3})), `sigma_0_sum`
  (hyperbola + Stern–Brocot convex hull via `convex_floor_sum`),
  `dirichlet.hpp` (convolution/division of Dirichlet series sampled on the
  quotient set).

```mermaid
flowchart LR
    PT[primetable] --> PS["primesum.hpp<br/>(Lucy_Hedgehog)"]
    AOF[array_on_floor] --> PS
    PS --> MS["multiplicative_sum.hpp<br/>Σ f(n), f multiplicative"]
    AOF --> MER[mertens] --> RRC[range_rational_count]
    AOF --> DIR[dirichlet series ops]
```

## 8.3 Diophantine, fractions, lattices

- `extgcd.hpp` — extended GCD plus `Farey_lr` (neighbors in the Farey
  order); `crt.hpp` — Garner CRT with non-coprime support via coprime
  refactoring (`coprime_factorization.hpp`), result as `i128` or mod a new
  modulus.
- `stern_brocot_tree.hpp` — exact navigation of the Stern–Brocot tree on
  `pair<ll,ll>` fractions: `get_path`, `range`, `LCA`, `LA`, `in_subtree`.
  Used by `rational_binary_search`, `range_rational_count` ("k-th rational
  with denominator ≤ N"), `pell_equation`, and `convex_floor_sum`
  (Σ⌊convex f⌋ by walking the hull's slope through SBT).
- `floor_range.hpp` / `ceil_range.hpp` (in `enumerate/`) — the quotient
  blocks ⌊N/i⌋ in O(√N) callback form; the idiom is
  `floor_range(N, [&](ll q, ll l, ll r){ ... })` with ⌊N/i⌋ = q for
  i ∈ [l, r).
- `gaussian_integers.hpp` — ℤ[i] with Euclidean gcd and prime norm
  equations; `two_square`, `three_square` (Rabin–Shallit with hardcoded
  exceptional N), `four_square` build the sum-of-squares ladder.
- `discrete_log.hpp` — BSGS generalized to any *acted set* (monoid action on
  a set with a hashable state), so it solves matrix and affine discrete logs,
  not just `a^x = b (mod p)`.
- `GF2.hpp` — GF(2^k) using carry-less multiplication (`PCLMUL`);
  `nt/nimber/` — nim-product field (with hardware-accelerated tables).

---

# Chapter 9 — Set functions and enumeration

## 9.1 Transforms (`setfunc/`)

Arrays indexed by bitmask subsets of an n-element ground set, length 2ⁿ.
The four basic transforms are in-place butterfly loops, O(n·2ⁿ):

```cpp
template <typename T>
void subset_zeta(vc<T>& a) {      // a[S] <- sum over T ⊆ S
  for (int i = 1; i != n; i <<= 1)
    for (int j = 0; j != n; j += i << 1)
      for (int k = 0; k != i; k++) a[i + j + k] += a[j + k];
}
// subset_mobius: -=     superset_zeta / superset_mobius: mirrored direction
```

From these: `or_convolution` (subset zeta → pointwise → Möbius),
`and_convolution` (superset side), and `xor_convolution` via
`hadamard.hpp` (unnormalized Walsh–Hadamard; the wrapper divides by 2ⁿ once
— don't divide twice).

**Subset convolution** (`subset_convolution.hpp`): rank the masks by
popcount (`ranked_zeta` produces `Rf[S][d] = Σ_{T⊆S, |T|=d} f[T]`), multiply
the per-mask rank polynomials, un-rank (`ranked_mobius`). O(n²·2ⁿ), with a
compile-time `LIM` bounding n. This is the multiplication of **set power
series (SPS)**, and the SPS layer builds on it:

- `sps_exp` (requires `s[∅]=0`) and `sps_log` (requires `s[∅]=1`) work
  block-by-block over bit-prefixes — the loop quoted in the header doubles
  the solved prefix using one subset convolution per bit, O(n²·2ⁿ) total.
  These are the canonical "count connected structures ↔ all structures"
  bridges (connected graphs, connected subgraph DP).
- `sps_inv`, `sps_composition` (compose an EGF/polynomial with an SPS),
  `power_projection_of_sps` (transposed composition — "Σ wt[S]·(s^k)[S]"
  for all k, the fast path for things like counting set partitions with
  weights).

Misc: `all_k_subset` (PDEP-based k-subset enumeration), `sperner.hpp`
(symmetric chain decompositions), `count_surjection`,
`division_free_xor_convolution` (XOR convolution over rings without
inverses).

## 9.2 Enumeration helpers (`enumerate/`)

All callback-based (`template <typename F>`), no allocation:

| File | Enumerates |
|---|---|
| `bits.hpp` | set bits of a word; subsets of a mask (`t = (t-1) & s` loop, optional empty set) |
| `floor_range.hpp` / `ceil_range.hpp` | quotient blocks of ⌊N/i⌋ / ⌈N/i⌉, O(√N) callbacks `(q, l, r)` |
| `partition.hpp` | integer partitions of N (decreasing vectors, with optional length/value caps); set partitions |
| `product.hpp` | mixed-radix tuples `[0,A₀)×…` |
| `multiset.hpp` | compositions a₀+…+a_{K-1} = N |
| `xor_range.hpp` | `{x : (x ^ a) ∈ [lo, hi)}` as O(log) disjoint intervals — the trick behind XOR-range segment tree queries |
| `triangle.hpp` | all triangles, O(M√M) via degree orientation |
| `clique.hpp`, `maximal_independent_set.hpp` | Bron–Kerbosch-style |
| `labeled_tree.hpp`, `unlabeled_tree.hpp`, `unlabeled_rooted_tree.hpp` | exhaustive small-tree generation (the test generator for tree algorithms) |

---

# Chapter 10 — Strings (`string/`)

## 10.1 The index structures

**Suffix array** (`suffix_array.hpp`): SA-IS, O(N + σ). The struct bundles
`SA`, `ISA`, `LCP` (Kasai) and an RMQ (`sparse_table` by default) over LCP,
giving:

```cpp
int  lcp(int i, int j);              // LCP of suffixes at positions i, j
pair<int,int> lcp_range(int i, int t); // SA interval of suffixes sharing lcp >= t with i
int  compare(int a1, int b1, int a2, int b2);  // compare substrings in O(1)
```

Most other "hard" string files reduce to it: `longest_common_substring`
(concatenate with a separator, scan adjacent LCP entries from different
strings), `sort_substrings`, `many_string_compare`,
`suffix_tree.hpp` (suffix tree built as the Cartesian tree of the LCP
array — nodes are SA-interval × depth-interval rectangles, returned as a
`Graph` plus per-node rectangles), and `basic_substring_structure.hpp`
(arXiv 2312.11873 — the diagonal-block decomposition answering "compare any
two substrings / LCE" with rolling-hash + two suffix arrays).

**Suffix automaton** (`suffix_automaton.hpp`): online construction, node =
`{array<int,σ> next; int link, size}`; distinct-substring counting via
`size[v] - size[link[v]]`.

**Palindromes**: `manacher.hpp` (generalized to any equality predicate,
returns maximal palindromic `[l, r)` per center), `palindromic_tree.hpp`
(eertree; node = `{TO[σ], link, slink, length, pos}` where `slink` jumps
between *series* of palindromic suffixes with equal period difference —
that compression is what makes `palindrome_decomposition_dp.hpp` O(n log n)),
and the rarer `double_ended_palindromic_tree.hpp` (push/pop at both ends).

**Aho–Corasick**: `trie.hpp` builds the goto/fail automaton over a fixed
alphabet in BFS order, exposing the suffix-link tree (`calc_count`, subtree
sums over it answer "how many patterns end here"). `trie_map` swaps the
child arrays for maps; `aho_corasick_for_general_trie` handles huge
alphabets.

## 10.2 The linear-time classics

`zalgorithm.hpp`, `kmp.hpp` (border array), `manacher`, `lyndon.hpp`
(Duval, incremental — maintains minimal-suffix lengths for every prefix,
which `lex_min_suffix_for_all_prefix` and `minimum_cyclic_shift` (Booth)
reuse), `run_enumerate.hpp` (all runs by the runs theorem: Lyndon roots from
two orderings + Z-based extension, O(n log n) here, ≤ n runs returned as
`(period, l, r)`).

Inverse problems are a recurring novelty: `inverse_z_algorithm`,
`inverse_manacher`, `inverse_suffix_array` reconstruct the
lexicographically-smallest string with the given fingerprint — useful for
constructing adversarial tests.

## 10.3 Hashing

`rollinghash.hpp`: polynomial hashing over `modint61` (2⁶¹−1) with a
**randomized base per run** — collision probability per comparison is
≈ n/2⁶¹, and there are no fixed-base hacks. API: `build(S) → prefix table`,
`query(table, l, r)`, `combine(h1, h2, len2)`, binary-search `lcp`.
`rollinghash_2d` uses two independent bases for rectangle hashes;
`deque_rolling_hash` maintains a hash under push/pop at both ends;
`graph/ds/rolling_hash_on_tree` lifts the scheme to paths.

`wildcard_pattern_matching.hpp` is the FFT trick: with `?` as 0, match
positions are zeros of Σ pᵢtⱼ(pᵢ−tⱼ)², computed as three convolutions —
randomized values guard against engineered zero sums.

---

# Chapter 11 — Sequences and combinatorics (`seq/`)

## 11.1 Core algorithms

- `longest_increasing_subsequence.hpp` — patience O(N log N), with
  reconstruction (returns indices of one LIS).
- `inversion.hpp` — Fenwick-based inversion counts, plus rotations
  (`inversion_rotate`: O(N log N) for all N rotations) and the pairwise
  variant.
- `cartesian_tree.hpp` — stack construction, O(N); also returns for each i
  the maximal interval `range[i]` on which `A[i]` is the min/max — that
  interval view (not the tree) is what most users actually need
  (max rectangle in histogram, "count subarrays whose min is A[i]", D&C on
  minima).
- `monotone_minima` / SMAWK and friends live in `convex/` (chapter 12).
- Permutation toolbox: `cycle_decomposition`, `factorial_digit_system`
  (Lehmer codes), `kth_next_permutation`, `kth_root_permutation`
  (solve π^k = σ cycle-by-cycle), `permutation_group_basis`
  (Schreier–Sims!), `rsk_correspondence`, `common_interval_decomposition`
  (the inc/dec/prime PQ-tree of a permutation).

## 11.2 Linear recurrences and interpolation

The pipeline for "given the first terms, find term N":

```mermaid
flowchart LR
    A["terms a_0..a_{2d}"] --> B["find_linear_rec<br/>(Berlekamp–Massey via half-GCD)"]
    B --> C["Q(x) := recurrence poly,<br/>P := (a · Q) mod x^d"]
    C --> D["coef_of_rational_fps(P, Q, N)<br/>(Bostan–Mori)"]
    D --> E["a_N in O(d log d · log N)"]
```

`interpolate_linear_rec.hpp` packages the whole chain.
`p_recursive.hpp` does the analogue for polynomial-coefficient
(holonomic) recurrences: detect from samples, then evaluate the N-th term
via factorial-style matrix products. `interpolate_poly_exp[_sum]` fit
`r^i · poly(i)` shapes; `sum_of_powers` / `faulhaber` / `bernoulli` cover
power sums.

## 11.3 `seq/famous/`

Closed-form/FPS implementations, each in the cheapest known complexity:
Stirling numbers of both kinds (full 2D tables; single-row in O(n log n) —
first kind via `poly_taylor_shift` on rising factorials, second kind via the
finite-difference convolution; plus `stirling_number_query` answering
arbitrary (n, k) **mod small p** by Lucas-style base-p decomposition),
Bell (FPS exp; `bell_number_large` for a single huge n), partition numbers
(pentagonal-number inverse, O(N√N) sparse inv), Eulerian, Catalan
convolutions, Bernoulli (`x/(eˣ−1)` inversion), Faulhaber, harmonic
asymptotics, de Bruijn sequences (Lyndon-word concatenation), Fibonacci
(fast doubling), gray codes, indecomposable/simple permutations,
`riemann_zeta_even`.

When a problem needs "famous sequence, large index, weird modulus", look
here *before* deriving anything: the file usually exists.

---

# Chapter 12 — Convex optimization (`convex/`)

## 12.1 Line containers

**Li Chao trees** — both take a *function type*, not just lines, so they
also serve "min of segments/parabolas at integer points":

- `lichao.hpp`: static domain, either raw `[lo, hi)` or a compressed
  coordinate list; `chmin_line(f)`, `chmin_segment(l, r, f)`,
  `query(x) → {value, best_function}`. MINIMIZE/MAXIMIZE by template flag.
- `dynamic_lichao.hpp`: pointer nodes over a huge domain, optional
  persistence (`Node* root` handles, path copying).
- `extended_lichao_{1,2}.hpp`: hybrids that additionally support
  "add a (full-domain) linear function to everything" via lazy tags
  (variant 2 also answers range-min queries) — these cover the
  "chmin-by-line + range add" problems plain Li Chao cannot.

**CHT** — `cht.hpp` is the KACTL-style `LineContainer` (sorted `multiset`
of lines with intersection abscissas, O(log) amortized insert/query, exact
integer `lc_div` floor division); `cht_monotone.hpp` is the deque version
when slopes and/or queries are monotone (O(1) amortized);
`cht_monotone_F` generalizes the deque to arbitrary comparable functions.

## 12.2 Slope trick — three tiers

1. `slope_trick/slope_trick_0.hpp`: classic two-priority-queue
   representation of a convex piecewise-linear function (left slopes in a
   max-heap, right slopes in a min-heap, lazy `add_l/add_r` shifts,
   `min_f` in `i128`). Operations: `add_abs(a)`, `add_a_minus_x`,
   `add_x_minus_a`, shift, `clear_right` (in-place min with prefix minima).
2. `slope_trick_1.hpp`: heaps replaced by mergeable double-ended queues, so
   two functions can be **added** (heap meld) — the small-to-large
   "slope trick on trees" workhorse.
3. `slope_super.hpp` (Slope_Trick_Super): the full algebra — functions are
   splay-tree sequences of breakpoints with sum/sum-of-products aggregates,
   supporting `add`, **(min,+) convolution** (`convolve`), domain
   restriction, shift, eval, argmin. O(log) amortized per breakpoint moved.
   Use tier 0 unless you need addition (tier 1) or convolution of whole
   functions (tier 2).

## 12.3 Monge / divide-and-conquer optimization

- `smawk.hpp` — row minima of a totally monotone H×W matrix in
  O(H + W) evaluations; interface is a `better(i, j, k)` comparator, so the
  "matrix" is implicit. `monotone_minima.hpp` is the simpler
  O((H+W) log H) D&C with the same interface.
- `larsch.hpp` + `monge/monge_shortest_path.hpp` — online row-minima
  (LARSCH) driving the one-dimensional Monge DP
  `dp[j] = min_{i<j} dp[i] + f(i, j)` in O(N) evaluations of f.
  `monge_shortest_path_d_edge` fixes the number of edges via the Alien
  trick (`monge/alien.hpp` does the integer λ search; remember the
  classical pitfall — evaluate with the *largest* optimal set per λ, the
  helper handles tie-breaking).
- `maxplus_convolution.hpp` / `minplus_convolution.hpp` — (max,+)/(min,+)
  convolution where at least one argument is concave/convex (two-pointer
  merge of difference sequences, O(N+M)); `minplus_convolution_of_triples`
  handles the "each item contributes a 3-term convex menu" case.
- `line_min_function.hpp` — lower envelope of lines as explicit interval
  list, with integer/rational exact variants; `fenchel.hpp` computes the
  discrete Legendre transform from a convex hull.

---

# Chapter 13 — Linear algebra (`linalg/`)

Matrices are plain `vvc<T>` (no class). Field operations assume `T` is a
field (modint); a few routines have `det_mod(vvc<int>, mod)`-style raw
variants using Barrett.

- Basics: `matrix_mul` (u128-accumulating specialization for modint),
  `matrix_pow`, `matrix_inv` (returns `(det, A⁻¹)`), `matrix_rank`,
  `det.hpp`, `solve_linear.hpp` (RREF; returns one solution + nullspace
  basis as rows; empty = infeasible). `adjugate_matrix`,
  `matrix_lowrank_update` (Sherman–Morrison-style) for the exotic cases.
- `characteristic_poly.hpp` — Hessenberg reduction then the O(n³) DP
  expansion. `frobenius.hpp` — randomized Frobenius normal form
  (invariant-factor companion blocks) enabling `A^e` in
  O(n³ + n² log e / something-better-than-naive) and polynomial evaluation
  at A; relies on `Basis<mint>` (incremental row basis with rollback).
- **Black-box**: `blackbox/min_poly.hpp` (Krylov sequence + Berlekamp–
  Massey), `blackbox/det.hpp` — determinant of an implicit matrix from
  O(n) `apply(v)` calls; pair with sparse matrices for
  Library-Checker-style "sparse det" problems.
- **F₂**: `xor/basis.hpp` (the 64-bit XOR basis with reduced (`rbasis`) and
  expression-tracking (`way`) forms), `xor/transpose.hpp` (recursive
  word-parallel bitset transpose, O(n log n / w)), `xor/vector_space`,
  bitset Gaussian elimination (`bitset/det.hpp`, `bitset/solve_linear.hpp`
  on `My_Bitset` rows — ~(n·m)/64 word ops), `xor/maximum_weighted_basis`.
- Counting: `hafnian.hpp` (O(2^{n/2} n²) perfect-matching count of a
  symmetric matrix), `permanent` via Ryser if present in tests.

---

# Chapter 14 — Geometry (`geo/`, `geo3d/`)

Integer-exact by default: `Point<ll>` with `dot`/`det` (cross product is
called **`det`** here), `ccw(A,B,C) ∈ {−1,0,1}`, and template `T` switched
to `double`/`Rational` only where unavoidable. When coordinates can reach
1e9, intermediate `det` values reach 1e18 — several files template on an
explicit larger type; preserve that pattern.

- `angle_sort.hpp` — argument sort by quadrant + `det` comparison, no
  floating point; the foundation of `planar_graph` embeddings and
  Minkowski sums.
- `convex_hull.hpp` — Andrew monotone chain, modes `full/lower/upper`,
  `allow_180` flag for collinear retention. `convex_polygon.hpp` wraps a
  hull with rotating-calipers style queries (extreme point in direction,
  tangents, `periodic_min_comp` binary search). `furthest_pair` = hull +
  calipers; `closest_pair` ships both the randomized grid-hash O(N) and a
  deterministic D&C.
- `minkowski_sum.hpp` — edge-vector merge of two CCW convex polygons.
- `delaunay_triangulation.hpp` — quad-edge incremental (cp-algorithms
  lineage); exact in-circle via i128.
- `manhattan_mst.hpp` (8-octant sweep, O(N log N)), `manhattan_nns`.
- Circle/segment intersection files, `polygon.hpp`
  (signed `area()`, `side(p)` containment by winding parity),
  `count_points_in_triangles` (angular sweep counting), `convex_layers`,
  `dual.hpp` (point-line duality).
- `geo3d/` is minimal: `Point_3d` / `Line_3d` / `Plane` with cross
  products, parallelism tests, and line-plane intersection.

---

# Chapter 15 — Games, knapsack, and miscellany

## 15.1 `game/` — partizan and impartial games

`dyadic_rational.hpp` represents surreal-number values `a + b/2^M` exactly
in two integers, with `simplest(x, y)` (the simplicity rule).
`number_and_star.hpp` is a game value "number + *k" with
`from_options(left, right)` implementing the simplicity rule + mex; it
*fails explicitly* (returns `ok=false`) when a position is not of that form.
`solve_partizan_game.hpp` memoizes `from_options` over a state space —
returns an empty map when the game escapes the Number-and-Star universe, so
callers can detect "this needs real CGT" instead of getting silent garbage.
`graph_game.hpp` (win/lose/draw labeling with shortest/longest play) and
`graph_path_game.hpp` (vertex-geography via matching theory: a position is
winning iff it is in every maximum matching) cover the graph games.

## 15.2 `knapsack/`

`knapsack01.hpp` *auto-selects* among three exact algorithms by estimated
cost: meet-in-the-middle O(2^{N/2}) (with dominated-pair pruning), DP over
weight O(N·W), DP over value O(N·V). `knapsack_branch_bound.hpp` is the
ratio-sorted B&B that crushes random large instances. `subset_sum.hpp`
similarly dispatches over four methods (windowed DP for small max value,
bitset, grouped-duplicates O(σ^{1.5}/w), MITM) and returns reconstruction
indices. The tree-constrained trio: `ancestor_closed_set_knapsack`
(take v ⇒ take ancestors), `connected_set_knapsack`,
`independent_set_knapsack` — all HLD/DP hybrids with documented
complexities around O(LIM·n·polylog).

## 15.3 `other/`, `random/`, `datetime/`, `heuristic/`

`other/` is the junk drawer with several gems: `io.hpp` (chapter 2),
`mex.hpp`, `dice.hpp` (the 24 orientations, rolled by name),
`knight_distance.hpp` (O(1) closed form), `fibonacci_search` /
`golden_search` (unimodal optimization over ints/reals),
`connected_dp.hpp` (the "connected-component DP" frames for grid/permutation
problems), `cuboid_union_volume`, `all_but_one_products` (prefix×suffix),
`magic_square`, `mo_ordering`. `random/base.hpp` provides `RNG(lo, hi)`
(xoshiro-style, **global state**, seeded from clock — seed manually for
reproducibility) and `random/shuffle.hpp`; the rest generate random trees,
graphs, and matrices for `1_mytest` stress tests. `datetime/datetime.hpp`
converts dates ↔ day counts with weekday. `heuristic/beam_search.hpp` is a
hash-deduplicating layered beam search template (states provide `score`,
`hash`, `generate_next_states`).

---

# Chapter 16 — Maintainer's handbook

## 16.1 Adding a new header

1. **Location and name**: `domain/thing.hpp`, snake_case file, the main
   struct in `Upper_Snake` or `CamelCase` matching neighbors
   (`Monoid_Add`, `SegTree`, `Lazy_SegTree`). `#pragma once` first line.
2. **Includes**: quoted, repo-root-relative
   (`#include "alg/monoid/add.hpp"`). Never `<>` for library files; never
   relative `../`. Each header must compile standalone (the bundler and
   oj-verify both effectively require it).
3. **Style**: the `my_template.hpp` dialect (`vc`, `FOR`, `ll`, `infty<T>`),
   no namespaces, no I/O inside library headers (I/O belongs to tests and
   `other/io.hpp`).
4. **Algebraic parametrization**: if the structure aggregates anything,
   take a `Monoid`/`ActedMonoid` template parameter instead of hardcoding —
   and check `alg/` first; the monoid you need probably exists.
5. **Tests**: add at least one `test/...` file. Prefer
   `2_library_checker` when a judge problem exists (real verification);
   otherwise `1_mytest` with randomized comparison against brute force
   (use `random/` generators; compare against an O(n²) oracle).
   Required shape:

   ```cpp
   #define PROBLEM "https://judge.yosupo.jp/problem/..."
   #include "my_template.hpp"
   #include "other/io.hpp"
   #include "your/new/file.hpp"
   ```

6. Run locally before pushing: `cc` + `tt` on the relevant test, or
   `oj-verify run test/path/to/file.test.cpp`.

## 16.2 Cross-cutting invariants (do not break)

- Half-open `[l, r)`, 0-indexed, everywhere.
- `op(f, g)` = apply f first. `act` is a right action and takes `size`.
- Acted monoids must keep units absorbing (`-infty` guards).
- `infty<T>` arithmetic: chosen so one addition cannot overflow; code
  does `dist + cost < infty` style comparisons relying on this.
- `topbit(0) == lowbit(0) == -1`.
- Graph: `build()` before reads; `e.id` is the stable identity; tree CSR
  rows are heavy-child-first after `Tree` construction.
- SCC component ids are topologically ordered; block-cut tree numbering is
  `[0,N)` vertices then blocks. Downstream files depend on both.
- Node pools are static and must be `reset()` between test cases.
- `HashMap` capacity is fixed at build; oversize it.
- Performance thresholds (Karatsuba 50/200, naive ll-conv 2500, sparse-FPS
  160/200/320/100, subset-sum/knapsack dispatch constants) are calibrated;
  treat changes as performance regressions to be measured, not refactors.

## 16.3 Debugging workflow that fits this repo

1. Reproduce with `cc` (debug + `_GLIBCXX_DEBUG`) — catches iterator and
   bounds errors that `-O2` hides.
2. Escalate to `cc2` (ASan/UBSan) for memory/overflow bugs — overflow in
   `det`/hash code is the most common geometry/string failure.
3. Stress with `rt`: write `ac.cpp` (brute force, can include the library)
   and `generate.py`; the loop diffs outputs until mismatch.
4. For wrong-answer in a lazy structure, first suspect the acted monoid laws
   (§3.2) — test the monoid alone against a vector brute force before
   suspecting the tree.

## 16.4 Things that look wrong but are intentional

- `mongomery_modint.hpp` misspelling — load-bearing filename.
- `[auto-verifier]` commits and commit messages like `a` — the history is a
  scratchpad; correctness lives in the verify timestamps, not commit
  hygiene.
- Duplicated logic between e.g. `wavelet_matrix_old` and the new one, or
  `rerooting_dp` vs `rerooting_dp_2`: old versions are kept because past
  submissions and tests reference them. Deleting requires sweeping `test/`.
- `new_poly/` (one file) — a stalled migration; don't build on it yet.
- `TODO.txt` is the author's wishlist; treat it as direction, not spec.

## 16.5 Quick index: "I need X → look at Y"

| Need | Reach for |
|---|---|
| Range query, point update | `ds/segtree/segtree.hpp` or `ds/fenwicktree/` (group ⇒ BIT is faster) |
| Range update + range query | `lazy_segtree` (+existing acted monoid), range-add/sum ⇒ `fenwicktree_range_add` |
| chmin/chmax range updates with sums | `segtree_beats` + `beats_*` monoid |
| Order statistics / k-th in range | `wavelet_matrix`, or BIT `kth` for a frequency array |
| Sequence split/merge/reverse | `splaytree` (fast) / `rbst` (persistent) |
| Path/subtree aggregates on a tree | `graph/ds/tree_monoid` family; dynamic ⇒ `link_cut_tree`; point-update whole-tree DP ⇒ `static_toptree` |
| Every-root tree DP | `graph/tree_dp/rerooting_dp` |
| Distance-pair problems on trees | `centroid_decomposition` (mode 1/2) |
| Offline 2D sums | `offline_query/point_add_rectangle_sum` etc. |
| Max flow / min cut / project selection | `flow/maxflow` / `flow/binary_optimization` |
| Min cost with convexity | `flow/mincostflow::slope`, `convex/monge/*`, slope trick |
| Arbitrary-mod convolution | `poly/convolution.hpp` (it dispatches) |
| k-th term of linear recurrence | `seq/interpolate_linear_rec` |
| Σ multiplicative f(n), N ≤ 1e12+ | `nt/multiplicative_sum` + `nt/primesum` |
| Exact fraction search / floor sums | `nt/stern_brocot_tree`, `mod/floor_sum_of_linear` |
| Connected-structure counting over subsets | `setfunc/sps_exp` / `sps_log` |
| Substring equality / LCE | `string/rollinghash` (fast) or `string/suffix_array` (exact) |

---

*End of book. Keep `book-context.md` updated when chapters are revised.*

