# The Library Checker Problems Maintainer's Book

*A field guide to `yosupo06/library-checker-problems` — how the repository works, why it is
shaped the way it is, and what you need to know to maintain it.*

> Generated June 2026 against the repository state at commit `b7f044ba`.
> When the code and this book disagree, trust the code and fix the book.

---

## Table of Contents

1. [What This Repository Is](#1-what-this-repository-is)
2. [Repository Map](#2-repository-map)
3. [Anatomy of a Problem](#3-anatomy-of-a-problem)
4. [`info.toml` Reference](#4-infotoml-reference)
5. [`task.md` and the Placeholder Language](#5-taskmd-and-the-placeholder-language)
6. [The Generation Pipeline: `generate.py` in Depth](#6-the-generation-pipeline-generatepy-in-depth)
7. [Shared C++ Infrastructure: `common/`](#7-shared-c-infrastructure-common)
8. [Testing and CI](#8-testing-and-ci)
9. [Conventions and Style](#9-conventions-and-style)
10. [Maintainer Workflows](#10-maintainer-workflows)
11. [Gotchas and FAQ](#11-gotchas-and-faq)
12. [Appendix](#12-appendix)

---

## 1. What This Repository Is

This repository is the **problem source** for [Library Checker](https://judge.yosupo.jp),
an online judge whose purpose is unusual among competitive-programming judges: it exists to
let people **verify their algorithm libraries**, not to rank contestants. Each problem is a
single, distilled algorithmic task ("Convolution mod 998244353", "Unionfind",
"Suffix Array", …) with constraints tuned so that only an honest implementation of the
intended algorithm passes.

The repository contains, for every problem:

- the problem statement,
- deterministic test-case **generators** (not the test cases themselves),
- an **input validator** (verifier),
- an **output checker** (diff or special judge),
- the author's **reference solution** plus deliberately wrong/slow solutions,
- and a **hash manifest** that pins the exact bytes of every generated test file.

Test data is *reproduced* on demand by `generate.py` rather than stored in git. This keeps
the repository small, makes test data reviewable (you review the generator, not megabytes
of integers), and lets anyone regenerate byte-identical data locally — which is also how
users of [online-judge-tools](https://github.com/online-judge-tools/oj) and
[verification-helper](https://github.com/online-judge-tools/verification-helper) consume
this repository from their own CI.

### 1.1 The three-repository ecosystem

Library Checker is split across three repositories. This one is the upstream of the other
two:

```mermaid
flowchart LR
    subgraph this["yosupo06/library-checker-problems (this repo)"]
        P["Problem sources<br/>statements · generators · checkers<br/>solutions · hash.json"]
    end
    J["yosupo06/library-checker-judge<br/>judge server, deployment,<br/>test-case build & upload"]
    F["yosupo06/library-checker-frontend<br/>judge.yosupo.jp web UI,<br/>renders task.md placeholders"]
    U["Library authors<br/>(oj / verification-helper / manual)"]

    P -- "push to master triggers<br/>repository_dispatch:<br/>prod-problems-deploy" --> J
    J --> F
    P -- "clone & ./generate.py" --> U
```

Consequences for maintainers:

- **Merging to `master` deploys.** `.github/workflows/deploy.yml` fires a
  `repository_dispatch` event (`prod-problems-deploy`) at `library-checker-judge` on every
  push to `master`. There is no staging branch ritual here; the PR review *is* the gate.
- **Statement rendering lives in the frontend.** The `@{...}` placeholders in `task.md`
  (see [chapter 5](#5-taskmd-and-the-placeholder-language)) are expanded by the frontend,
  not by anything in this repository. You can change a statement here, but if a placeholder
  misbehaves, the bug may be downstream.
- **External users depend on file layout and CLI flags.** For example, the deprecated
  `--compile-checker` flag of `generate.py` is kept alive because
  `online-judge-verify-helper` calls it (there is even a regression test for this in
  `generate_test.py`). Treat `generate.py`'s CLI, the `in/`/`out/` layout, the `checker`
  binary location, and `hash.json` format as **public API**.

### 1.2 Licensing and vendored code

- The repository itself is **Apache 2.0** (`LICENSE`).
- `common/testlib.h` is MikeMirzayanov's [testlib](https://github.com/MikeMirzayanov/testlib)
  (MIT), vendored.
- `toml.py` is a vendored copy of [uiri/toml](https://github.com/uiri/toml) (MIT) — the
  repository deliberately avoids a pip dependency for TOML parsing; the only pip
  requirement is `colorlog` (and even that is optional at runtime — `generate.py` degrades
  to plain logging with a warning if it is missing).
- Individual checkers sometimes embed testlib's standard checkers (e.g. `wcmp.cpp`) with
  their MIT headers; keep those headers when copying.

---

## 2. Repository Map

```
library-checker-problems/
├── generate.py            # THE tool: builds test data for one or more problems
├── generate_test.py       # unittest suite for generate.py + CI "generate all" entry point
├── toml.py                # vendored TOML parser (uiri/toml, MIT)
├── requirements.txt       # colorlog only
├── categories.toml        # display order of problems on the website, by category
├── common/                # C++ headers shared by all problems (-I common is always passed)
│   ├── testlib.h          #   vendored testlib (validators & checkers)
│   ├── random.h           #   deterministic PRNG for generators (xoshiro256**)
│   └── fastio.h           #   fast Scanner/Printer used by solutions & graders
├── docs/                  # contributor / problem-setter documentation
│   ├── guideline.md / guideline.en.md     # how to create a problem
│   ├── generator.md / generator.en.md     # how to write test generators
│   ├── checker.md                         # checker CLI & exit-code notes (ja)
│   ├── style.md                           # problem-setting conventions (ja)
│   └── CONTRIBUTING.md                    # contribution workflow (ja)
├── test/                  # fixture "problems" used only by generate_test.py + C++ unittests
│   ├── simple_aplusb/ failed_verify/ unused_gen/ no_title/ allow_re/ allow_tle/
│   ├── other_checker_place/ other_verifier_place/ differ_id/
│   └── cpp_unittest/      # gtest + CMake + ASan/UBSan tests for common/fastio.h
├── sample/                # the 3 sample problems (aplusb is the canonical reference)
├── data_structure/  graph/  tree/  string/  number_theory/  convolution/
├── polynomial/  linear_algebra/  matrix(=linear_algebra)/  big_integer/
├── enumerative_combinatorics/  set_power_series/  geo/  other/
└── .github/
    ├── workflows/         # CI (see chapter 8)
    └── ISSUE_TEMPLATE/    # "[Problem proposal]" template
```

### 2.1 Problem categories and scale

As of this writing there are **250 problems** (`info.toml` files outside `test/`):

| Directory | Problems | Directory | Problems |
|---|---|---|---|
| `data_structure` | 47 | `enumerative_combinatorics` | 17 |
| `graph` | 38 | `convolution` | 16 |
| `number_theory` | 26 | `string` | 12 |
| `polynomial` | 26 | `geo` | 9 |
| `tree` | 20 | `other` | 7 |
| `linear_algebra` | 18 | `big_integer` | 6 |
| `set_power_series` | 5 | `sample` | 3 |

Two different notions of "category" coexist:

1. **The directory** a problem lives in (`graph/`, `tree/`, …). This is the *path* and is
   painful to change once published (URLs and user CI configurations reference
   `{genre}/{problem_id}`). The directory is found by globbing — `generate.py -p NAME`
   searches `**/NAME/info.toml` — so the directory name itself is not semantically load-
   bearing for tooling, but problem IDs must be **globally unique** across all directories
   (`find_problem_dir` errors out on multiple matches).
2. **`categories.toml`**, which lists problem IDs under display names ("Data Structure",
   "Graph", …) and controls grouping/ordering on the website. **When you add a problem you
   must also add its ID to `categories.toml`**, in a sensible position (the file is
   curated, roughly easy-to-hard / thematic order within each category).

`test/` is excluded from "real" problems everywhere: `generate_test.py` filters
`test/**/info.toml` out, and the README's "generate everything" one-liner does the same
with `find . -name "info.toml" -not -path "./test/*"`.

---

## 3. Anatomy of a Problem

The canonical reference problem is **`sample/aplusb`**. Every file below exists there; read
it side-by-side with this chapter.

```
sample/aplusb/
├── info.toml            # problem metadata: title, timelimit, tests, solutions, params
├── task.md              # statement (en+ja) with @{...} placeholders
├── checker.cpp          # output checker (here: testlib's wcmp token-diff)
├── verifier.cpp         # input validator (testlib validator, may include params.h)
├── hash.json            # sha256 of every generated in/out file — committed, pins the data
├── gen/                 # test-case generators
│   ├── example_00.in    #   handwritten case (".in" generator = literal file)
│   ├── example_01.in
│   └── random.cpp       #   programmatic generator, seeded by argv[1]
├── sol/                 # solutions
│   ├── correct.cpp      #   the reference solution (produces out/ files)
│   ├── wa.cpp           #   intentionally wrong (expect = "WA")
│   └── ac_func.cpp      #   function-style solution linked against grader/
├── grader/              # only for problems with function = true solutions
│   ├── grader.cpp       #   main(): reads input, calls solve(), prints, times it
│   └── solve.hpp        #   the function signature contestants implement
├── (params.h)           # GENERATED from [params] — never commit, never hand-edit
├── (in/)                # GENERATED inputs   — never committed
└── (out/)               # GENERATED expected outputs — never committed
```

### 3.1 The data flow at a glance

```mermaid
flowchart TD
    info["info.toml<br/>[params], [[tests]], [[solutions]]"]
    params["params.h (generated)"]
    gen["gen/*.cpp + gen/*.in"]
    inputs["in/*.in"]
    verifier["verifier.cpp (+ params.h, testlib)"]
    correct["sol/correct.cpp"]
    outputs["out/*.out"]
    checker["checker.cpp (testlib)"]
    sols["sol/*.cpp other solutions"]
    hash["hash.json (committed)"]

    info -->|"param_to_str → #define"| params
    params --> gen
    params --> verifier
    gen -->|"./gen seed_i"| inputs
    inputs --> verifier
    inputs --> correct --> outputs
    inputs --> sols
    outputs --> checker
    sols -->|actual output| checker
    checker -->|"AC/WA vs expect="| verdicts["verdict assertions (--dev/--test)"]
    inputs --> hash
    outputs --> hash
```

### 3.2 File-by-file

**`info.toml`** — the single source of truth for the problem's metadata. Full schema in
[chapter 4](#4-infotoml-reference).

**`task.md`** — the statement. Bilingual via `@{lang.en}` / `@{lang.ja}` / `@{lang.end}`
markers; constraint values are *not* hard-coded but pulled from `[params]` via
`@{param.NAME}` so statement and validator can never drift apart. Details in
[chapter 5](#5-taskmd-and-the-placeholder-language).

**`verifier.cpp`** — a [testlib validator](https://codeforces.com/blog/entry/18426). It
reads a candidate input from stdin with strict format checking (`inf.readInt(lo, hi)`,
`inf.readSpace()`, `inf.readChar('\n')`, `inf.readEof()`) and exits non-zero on any
violation. **It may (and should) `#include "params.h"`** so bounds come from `[params]`.
Run only in `--dev`/`--test` modes — a plain user generation skips validation for speed.

**`checker.cpp`** — a [testlib checker](https://codeforces.com/blog/entry/18431), invoked
as `./checker <input> <contestant_output> <judge_output>`; exit code 0 = AC, 1 = WA,
2 = PE, 3 = Fail (see `docs/checker.md`). For exact-match problems, copy
`sample/aplusb/checker.cpp` (testlib's `wcmp` token comparator). Problems with multiple
valid answers write a real special judge — e.g. `geo/closest_pair/checker.cpp` reads the
judge's pair and the contestant's pair and compares *distances*, not indices. Two
checker-specific landmines, both documented in `docs/guideline.en.md`:

- the checker **cannot** `#include "params.h"` (the judge server compiles checkers
  without the problem dir on the include path — "technical reason, not intended");
- never use `%lld` in `quitf(...)` format strings — MinGW's printf chokes — use testlib's
  `I64` macro instead.

**`gen/`** — generators, two kinds:

- **`.cpp` generators**: compiled and run once per case as `./gen <case_index>`; the case
  index doubles as the random seed (`atoll(argv[1])`, fed to `Random`). One source file
  with `number = N` in `info.toml` yields `name_00.in … name_{N-1}.in`.
- **`.in` literal files**: for small handwritten cases (samples, tricky edge cases). The
  files must already be named with the case suffix (`example_00.in`, `example_01.in`) and
  are copied through `cat` (or `cmd /C type` on native Windows).

Generators may include `params.h` (by relative path, `#include "../params.h"`) and
**must** use `common/random.h` — never `rand()`, `std::shuffle`, or
`uniform_int_distribution`, all of which vary across standard libraries and would break
byte-reproducibility (see [7.2](#72-randomh--deterministic-randomness)).

**`sol/correct.cpp`** — the reference solution; its output *is* the expected output. Rules
(from `docs/guideline.en.md`): plain C++17, no `bits/stdc++.h`, `scanf/printf` or
`common/fastio.h` instead of iostreams (macOS iostream performance is the cited reason),
must compile warning-free under `-Wall -Wextra -Werror -Wno-unused-result`, **must not**
use `params.h` (a solution should solve the problem as stated, not be parameterized by
it), and must avoid environment-dependent constructs.

**`sol/*.cpp` (other solutions)** — every additional file in `sol/` must be registered in
`info.toml` `[[solutions]]`, and vice versa (`check_all_solutions_used` enforces set
equality in `--dev`/`--test`). These encode the problem's *difficulty calibration*: a
brute-force that must TLE proves the constraints are large enough; a plausible-but-wrong
algorithm that must WA proves the tests catch it. CI re-checks these expectations on every
regeneration, so they are living documentation of test strength.

**`grader/`** (optional) — for problems that also expose a *function-style* interface.
A solution marked `function = true` is compiled together with `grader/grader.cpp` and
`-I grader/`; the grader owns `main()`, does I/O via `fastio.h`, calls the `solve(...)`
declared in `solve.hpp`, and reports the pure `solve()` wall time to stderr. Used by
`sample/aplusb` (`sol/ac_func.cpp`) and the convolution problems
(`convolution_mod`, `min_plus_convolution_*`).

**`hash.json`** — committed manifest mapping every `in/*.in` and `out/*.out` filename to
its sha256. This is the contract that makes "generators in git, data reproduced anywhere"
safe: any environment that produces different bytes fails loudly. Only `--dev` rewrites
it; every other mode asserts against it and prints a unified diff on mismatch.

**`params.h`** — generated from `[params]` on every run (even `--clean`). Integers become
`#define NAME (long long)VALUE`, floats and strings pass through. Git-ignored; never edit.

### 3.3 Naming rules

Test case names are `{generator_stem}_{i:02d}` (`casename()` in `generate.py`), and the
full name `random_99.in` must be ≤ 40 characters (`CASENAME_LEN_LIMIT`) — the judge
backend imposes this. Keep generator filenames short and snake_case.

---

## 4. `info.toml` Reference

Everything `generate.py` reads from `info.toml`, with semantics:

```toml
title = 'A + B'            # REQUIRED (health_check warns/errors without it).
                           # Display title, Title Case. The problem ID is the
                           # directory name and is NOT in this file.
timelimit = 2.0            # seconds, used when judging sol/ entries locally and by
                           # the judge. Convention: usually 5.0 (see chapter 9).
forum = "https://github.com/yosupo06/library-checker-problems/issues/32"
                           # link to the proposal/discussion issue; shown on the site.

# --- optional overrides (rarely used; exercised by test/ fixtures) -------------
checker = 'checker_dir/checker.cpp'    # default: checker.cpp in problem root
verifier = 'verifier_dir/verifier.cpp' # default: verifier.cpp in problem root

# --- test case generators ------------------------------------------------------
[[tests]]
    name = "example.in"    # gen/example_00.in, gen/example_01.in must exist
    number = 2
[[tests]]
    name = "random.cpp"    # gen/random.cpp, run with seeds 0..9
    number = 10

# --- non-reference solutions ----------------------------------------------------
[[solutions]]
    name = "wa.cpp"        # file in sol/
    expect = "WA"          # this exact status MUST appear on >=1 case,
                           # and no status outside {AC, expect} may appear
[[solutions]]
    name = "naive.cpp"
    allow_tle = true       # TLE additionally tolerated (it may or may not occur)
[[solutions]]
    name = "ac_func.cpp"
    function = true        # compile with grader/grader.cpp and -I grader/

# --- constraint constants -------------------------------------------------------
[params]
    A_AND_B_MAX = 1_000_000_000   # -> "#define A_AND_B_MAX (long long)1000000000"
    EPS = 1e-9                    # floats and strings also supported
```

### 4.1 Solution verdict semantics (read carefully)

The verdict logic in `Problem.judge()` builds two things per solution:

- `allow_status` = `{AC}` ∪ `{expect}` ∪ `{WA if allow_wa}` ∪ `{RE if allow_re}` ∪
  `{TLE if allow_tle}`;
- after running all cases, it errors if any verdict outside `allow_status` appeared, and
  (when `expect` is set) errors if `expect` **never** appeared.

So:

- `expect = "WA"` means "*at least one* case catches this solution, and nothing worse than
  WA happens". It does **not** require all cases to be WA — AC on easy cases is fine.
- `allow_tle = true` without `expect` means "this may TLE, may also fully AC" — typically
  the *almost-fast-enough* solution documenting where the time limit sits.
- `expect = "TLE"` is the strong form: at least one case **must** TLE. Use this for the
  brute force that justifies the constraints. (In repo practice: `expect=` appears ~90
  times across WA/TLE/RE; `allow_tle` ~68 times.)
- A note from the old schema: docs mention `wrong = true`; current code only reads
  `expect`/`allow_*`. Use `expect = "WA"`.

Timing caveat: local TLE judging uses Python's `subprocess` timeout against
`timelimit` on *your* machine, which is noisy. CI runs the same checks on four platforms,
so leave headroom (see [chapter 9](#9-conventions-and-style)).

### 4.2 `[params]` type mapping

`param_to_str` in `generate.py`:

| TOML type | Emitted line | Note |
|---|---|---|
| integer | `#define K (long long)123` | always `long long` — no overflow surprises in `K*K` |
| float | `#define K 0.5` | |
| string | `#define K "abc"` | naive quoting — no escapes; keep values simple |
| anything else | `RuntimeError` | |

`params.h` is consumed by `verifier.cpp` and generators, **not** by solutions or checkers
(by rule and by build setup respectively).

---

## 5. `task.md` and the Placeholder Language

`task.md` is Markdown plus `@{...}` placeholders **expanded by the frontend**
(`library-checker-frontend`), not by this repo. The vocabulary in active use:

| Placeholder | Meaning |
|---|---|
| `@{lang.en}` … `@{lang.ja}` … `@{lang.end}` | language-selector blocks; en first, ja optional |
| `@{keyword.statement}` / `.constraints` / `.input` / `.output` / `.sample` | localized section headings |
| `@{param.A_AND_B_MAX}` | value from `[params]` in `info.toml` |
| `@{example.example_00}` | renders `in/example_00.in` (+ its output) as a sample block |

Structure of a typical statement (see `sample/aplusb/task.md`):

```markdown
## @{keyword.statement}
@{lang.en} ... english ... @{lang.ja} ... japanese ... @{lang.end}

## @{keyword.constraints}
- $0 \leq A, B \leq @{param.A_AND_B_MAX}$

## @{keyword.input}
``` (input format with $variables$) ```

## @{keyword.sample}
@{example.example_00}
```

Maintainer notes:

- **Never hard-code a constraint number that exists in `[params]`** — use
  `@{param.…}`. This is the mechanism that keeps statement, validator, and generators
  consistent; constraint drift is one of the few unrecoverable embarrassments for a judge.
- Math is LaTeX inside `$...$`; the site renders KaTeX. Beware that some LaTeX constructs
  render differently between forum/markdown previews and the site (a recurring source of
  small PRs, e.g. the recent determinant-statement fix).
- English statement is required; Japanese is welcome but optional
  (`docs/guideline.en.md`).
- New samples = new `[[tests]]` entries named `example.in` + literal files in `gen/`, then
  reference them via `@{example.example_XX}`.

---

## 6. The Generation Pipeline: `generate.py` in Depth

`generate.py` (~640 lines, stdlib + vendored toml + optional colorlog) is the heart of the
repository. Everything else — CI, the judge's data build, contributors' local loops — goes
through it.

### 6.1 CLI

```sh
./generate.py [info.toml paths...] [-p PROBLEM_ID ...] [--dev | --test | --clean]
```

- Positional args are paths to `info.toml` files; `-p` looks a problem ID up by globbing
  `**/{id}/info.toml` from the repo root (erroring on 0 or ≥2 matches — IDs are global).
- `--dev`, `--test`, `--clean` are mutually exclusive.
- `--compile-checker` is deprecated (checker is always compiled now) but **must keep
  working** — external tooling calls it; `generate_test.py::TestCompileChecker` pins this.
- Env knobs: `CXX` (compiler), `CXXFLAGS` (replaces default flags entirely),
  `LOG_LEVEL`.

### 6.2 The four modes

`Problem.Mode` (enum) with four behavior switches:

| | DEFAULT (user) | DEV (`--dev`) | TEST (`--test`) | CLEAN (`--clean`) |
|---|---|---|---|---|
| Purpose | consume test data | author a problem | gate a PR / CI | delete in/, out/ |
| Regenerates even if cached | no | **yes** | **yes** | – |
| Runs verifier on inputs | no | yes | yes | – |
| Runs checker while making outputs | no | yes | yes | – |
| Judges `[[solutions]]`, asserts verdicts | no | yes | yes | – |
| `hash.json` | assert | **rewrite** | assert | – |
| Warnings (no title, unused gen, …) | fatal | **ignored** | fatal | – |

The asymmetry to remember: **`--dev` is permissive and rewrites hashes; `--test` is strict
and asserts them.** The intended authoring loop is "iterate with `--dev`, finish with
`--test`, commit `hash.json`". The README says it directly: run `--test` before sending a
PR.

### 6.3 Control flow of `Problem.generate(mode)`

```mermaid
flowchart TD
    start([generate]) --> hc["health_check()<br/>title present? casenames ≤ 40 chars?<br/>every gen/ file registered in [[tests]]?"]
    hc --> ph["generate_params_h()<br/>[params] → params.h (always rewritten)"]
    ph --> clean{mode == CLEAN?}
    clean -- yes --> rm["delete in/ and out/"] --> done([end])
    clean -- no --> cache["timestamp cache check:<br/>is_testcases_already_generated()<br/>is_checker_already_generated()"]
    cache --> cc{"checker stale<br/>or force?"}
    cc -- yes --> compc["compile checker.cpp"]
    cc -- no --> tc
    compc --> tc{"testcases stale<br/>or force?"}
    tc -- yes --> gen["compile correct.cpp + gen/*.cpp<br/>wipe in/, run each gen with seed i"]
    tc -- no --> ver
    gen --> ver{"mode verifies?<br/>(DEV/TEST)"}
    ver -- yes --> vrun["compile verifier,<br/>run on every in/*.in,<br/>exit(1) on failure"]
    ver -- no --> mo
    vrun --> mo{"testcases stale<br/>or force?"}
    mo -- yes --> outs["wipe out/, run correct.cpp per case;<br/>in DEV/TEST also run checker(out,out)"]
    mo -- no --> judge
    outs --> judge{"mode verifies?"}
    judge -- yes --> jrun["compile all [[solutions]]<br/>(function=true → link grader);<br/>judge each vs expect/allow_*;<br/>check_all_solutions_used()"]
    judge -- no --> hashes
    jrun --> hashes{"mode == DEV?"}
    hashes -- yes --> wh["write_hashes() → hash.json<br/>(warn if changed)"]
    hashes -- no --> ah["assert_hashes()<br/>unified diff + RuntimeError on mismatch"]
    wh --> done
    ah --> done
```

Details worth knowing:

- **`health_check()`** also detects *unused* generator files: every `gen/*.cpp` and
  `gen/*.in` must be referenced from `[[tests]]`. Orphan generators are a fatal error
  outside `--dev` (fixture: `test/unused_gen`). This prevents "I added a generator but
  forgot to register it" — a silent test-weakness bug.
- **Outputs are validated at creation time** in verify modes: the checker is run as
  `checker in expected expected` — a self-check that the reference output at least passes
  its own checker (catches checkers that reject the judge's own answer).
- **Verdict logging** is the `ANS`/`AC`/`WA`/`TLE`/`RE` lines with millisecond timings you
  see in CI logs; `logging_result()` formats them.

### 6.4 The two caching layers

There are **two independent caches**; confusing them causes most "why did/didn't it
regenerate?" questions.

**Layer 1 — local mtime cache (inside `generate.py`).** `is_testcases_already_generated()`
compares the *oldest* `in/`/`out/` file mtime against the *newest* mtime among all
**depending files**. Depending files (`list_depending_files()`) = `generate.py` itself +
everything under the problem dir + everything under `common/`, *excluding* `in/`, `out/`,
compiled binaries (suffix-less files, or `.exe` on Windows), and `params.h`. Touch any
source → next DEFAULT-mode run regenerates. Same logic for the checker binary.

**Layer 2 — content-hash version cache (CI).** `Problem.problem_version()` hashes the
*contents* of every depending file (sha256 of each, sorted, hashed together). CI's
`TestGenerateAll` keeps a `versions.json` (`{problem_id: version}`) in the GitHub Actions
cache and skips problems whose version is unchanged. This is what makes the per-PR CI
"diff only": there is no git-diff cleverness, just content addressing.

Critical implication of "depending files include all of `common/`": **touching
`common/random.h`, `common/fastio.h`, `common/testlib.h`, or `generate.py` invalidates
every problem** — CI will regenerate all 250 problems and assert all hash.jsons. That is
exactly the safety property you want (a PRNG change that alters any byte anywhere gets
caught), but it means such PRs are slow and high-stakes. See [11.3](#113-touching-common-or-generatepy).

### 6.5 Hashing: `hash.json`

- `calc_hashes()`: sha256 per file in `in/` and `out/`, keyed by bare filename.
- `assert_hashes()` (DEFAULT/TEST): raises with a JSON unified diff on any mismatch —
  missing file, extra file, or changed bytes.
- `write_hashes()` (DEV): warns before overwriting a differing manifest, then writes
  sorted, indented JSON. The warning is your last chance to notice an unintended data
  change before committing.

`hash.json` changes in a PR are therefore *semantically meaningful*: they say "the test
data of this problem changed". Review them as such — an info.toml param bump, a generator
tweak, or a correct.cpp fix should change hashes; a statement-only PR must not.

### 6.6 Compilation model

`compile()` in `generate.py`:

- Default flags: `-O2 -std=c++17 -Wall -Wextra -Werror -Wno-unused-result`, plus
  `-I {root}/common` always. `CXXFLAGS` env **replaces** (not appends to) the default.
- `CXX` env selects the compiler (default `g++`; `clang++` on MSYS2-clang).
- Anything `.py` is "compiled" as a no-op and executed with the current Python; `.in`
  is a no-op copied at generation time. (Python generators/solutions are supported by the
  machinery, though the guideline asks for C++.)

### 6.7 Platform support and its scars

`generate.py` runs on Linux, macOS, and Windows (MinGW-w64), and the code carries explicit
workarounds you should not "clean up":

| Platform | Workaround | Where / why |
|---|---|---|
| Linux | `ulimit -s unlimited` required *by the user* (deep recursion in gens/sols) | README, CI scripts |
| WSL | `-fsplit-stack` added (no usable ulimit) | `compile()` |
| macOS | `-Wl,-stack_size,0x10000000` (256 MB) | `compile()` |
| Windows | `-Wl,-stack,0x10000000`; `-D__USE_MINGW_ANSI_STDIO` (so `%lld` works); `-static` (CI DLL issue, see issue #1031) | `compile()` |
| Windows | every produced file is rewritten LF-only | `check_call_to_file()` — hashes must match Linux byte-for-byte |
| Windows | `cmd /C type` instead of `cat` for `.in` generators (native, non-MSYS Python) | `execcmd()` |
| Windows | `SetErrorMode(SEM_NOGPFAULTERRORBOX)` to suppress crash dialogs in CI | `main()` |
| Windows | binaries are `foo.exe`, not `foo` — cache/exec logic special-cases the suffix | throughout |

The CRLF rewrite is the most important one: **byte-identical test data across platforms is
a hard requirement** (hash.json is platform-independent), and Windows text-mode stdout
would silently inject `\r`.

---

## 7. Shared C++ Infrastructure: `common/`

Three headers, included via the always-present `-I common`:

### 7.1 `testlib.h`

Vendored [testlib](https://github.com/MikeMirzayanov/testlib). Used by every
`verifier.cpp` (via `registerValidation()` + `inf.read*`) and every `checker.cpp` (via
`registerTestlibCmd(argc, argv)` + the `inf`/`ouf`/`ans` streams + `quitf(_ok/_wa/...)`).
Upgrading it is a whole-repo event (see 6.4). Checker exit codes: 0 AC, 1 WA, 2 PE,
3 Fail.

### 7.2 `random.h` — deterministic randomness

`struct Random` (xoshiro256\*\*, seeded through splitmix64 from a single `uint64_t`),
plus a `global_gen` instance. API: `uniform<T>(lo, hi)` (inclusive), `uniform_bool()`,
`uniform01()`, `uniform_pair(lo, hi)` (distinct ordered pair), `lower_string(n)`,
`shuffle(first, last)` (hand-rolled Fisher–Yates), `perm<T>(n)`, `choice(n, lo, hi)`
(distinct sorted values via `std::set`).

Why it exists and why it is sacred: the entire reproducibility story
([1](#1-what-this-repository-is), [6.5](#65-hashing-hashjson)) requires every generator to
produce identical bytes on every OS, compiler, and libstdc++/libc++ version. The C++
standard does **not** pin the algorithms of `std::shuffle` or distribution objects, so
those are banned in generators; `rand()` is implementation-defined. Everything here is
implemented from first principles for that reason — `shuffle` included.
**Never change the output sequence of `Random`** — any change to `next()`, `uniform`'s
rejection strategy, `shuffle`'s loop, or `choice`'s set-ordering invalidates the hashes of
nearly all 250 problems at once. Conventions: generators take the case index as `argv[1]`
and use it as the seed → every test file is a pure function of (source code, case index).

### 7.3 `fastio.h`

`namespace library_checker`: a buffered `Scanner`/`Printer` over raw fds with `__int128`
support, used by reference solutions and graders instead of iostreams (macOS `cin/cout`
slowness is the documented motivation, and `scanf` on MinGW has its own `%lld` history).
This header is the only `common/` component with **dedicated unit tests**
(`test/cpp_unittest/fastio_test.cpp`, gtest, built with ASan+UBSan, run in CI) — extend
those tests if you touch it. Remember the cache consequence (6.4) all the same.

---

## 8. Testing and CI

### 8.1 `generate_test.py` — the tool's own tests

Two layers in one file:

1. **Fast unit/integration tests** (always run): each `test/<fixture>` directory is a
   miniature problem exercising one behavior. Fixtures are copied to a temp dir (via
   `git ls-files`, so untracked junk is excluded) before running `generate.py` on them:

   | Fixture | Asserts |
   |---|---|
   | `simple_aplusb` | success in all modes; `--clean`; mtime cache (DEFAULT reuses, DEV regenerates); deprecated `--compile-checker`; running from outside the repo dir |
   | `failed_verify` | bad input passes DEFAULT (no verify) but fails `--dev`/`--test` |
   | `unused_gen` | orphan generator file fatal except in `--dev` |
   | `no_title` | missing title fatal except in `--dev` |
   | `allow_re` / `allow_tle` | verdict-tolerance options accepted under `--test` |
   | `other_checker_place` / `other_verifier_place` | `checker =` / `verifier =` info.toml overrides |
   | (pure functions) | `casename`, `param_to_str`, `list_depending_files` |

2. **`TestGenerateAll`** (skipped unless `ENABLE_GENERATE_TEST=1`): iterates every real
   `info.toml`, and for each problem whose `problem_version()` is not in the
   `versions.json` cache (`VERSIONS_CACHE_PATH`), runs full `--test`-equivalent generation
   (`Mode.TEST`) then `Mode.CLEAN`, and records the version. This is the CI workhorse.

### 8.2 The workflows

```mermaid
flowchart TD
    pr["pull_request / push to master"] --> diff["diff-generate.yml<br/>matrix: ubuntu g++-12, ubuntu-24.04 g++-13,<br/>macos clang++, windows g++"]
    nightly["cron 0 0 * * * (daily)"] --> allgen["all-generate.yml<br/>same matrix, force-generate=true"]
    diff --> reuse["generate.yml (reusable)<br/>restore versions.json from actions/cache<br/>→ python3 generate_test.py TestGenerateAll<br/>→ save versions.json keyed by its hash"]
    allgen --> reuse2["generate.yml<br/>(no cache restore → regenerate everything)"]
    pr --> util["util_test.yml<br/>ruff check --select=FA102 (py38 compat)<br/>+ ./generate_test.py (fast tests)"]
    pr --> cpplib["cpp-lib-test.yml<br/>cmake + gtest + ASan/UBSan on fastio.h"]
    push2master["push to master"] --> deploy["deploy.yml<br/>repository_dispatch → library-checker-judge<br/>event: prod-problems-deploy"]
```

Key behaviors:

- **"Diff only" is achieved by content hashing, not git diff.** `generate.yml` restores
  `versions.json` from the Actions cache (key prefix `{OS}-({cxx})-versions-cache-`,
  restored by prefix match, saved with the file's own hash appended). A PR touching one
  problem regenerates one problem per matrix leg. The cache being per-OS-per-compiler
  means each leg independently verifies hash.json — i.e. cross-platform byte-equality is
  re-proven on every change.
- **The nightly run distrusts the cache.** `all-generate.yml` passes
  `force-generate: true`, skipping the restore so every problem regenerates from scratch
  daily on all four platforms. This catches environmental drift (new compiler point
  releases, OS image changes) within a day even when no PR touched anything.
- **The matrix is the portability contract**: g++-12 and g++-13 on two Ubuntus,
  Apple clang on macOS, MinGW g++ on Windows. A new problem must pass all four; this is
  where non-determinism (banned RNG use, uninitialized memory, iteration-order
  assumptions) is usually caught — as a hash.json mismatch on exactly one OS.
- **`util_test.yml`** also lints with ruff rule `FA102` targeting Python 3.8 — the repo
  promises Python 3.8+ in the README, and FA102 catches `list[str]`-style annotations
  that would crash at *import time* on 3.8 without `from __future__ import annotations`.
- **Required setup for any local/CI run on Linux:** `ulimit -s unlimited` (the workflows
  do it; you must too, or deep-recursion solutions RE).

### 8.3 What CI does *not* test

- It does not run the judge: real submission behavior (sandbox, language toolchains,
  actual server timing) lives in `library-checker-judge`.
- It does not validate `categories.toml` against the problem set (a typo there shows up
  downstream, not in this repo's CI).
- Time limits are only sanity-checked on CI hardware via the `[[solutions]]`
  expectations; real-server timing differs.

---

## 9. Conventions and Style

Distilled from `docs/style.md` (Japanese; normative) and `docs/guideline.en.md`. These are
*conventions with inertia* — the headings below note which decisions are effectively
irreversible once a problem is live.

### 9.1 Choosing a problem and its name

- One concept per problem; keep it minimal. No story, no flavor text.
- **Title = name of the problem, not the algorithm**: *Factorize*, not *Pollard Rho*;
  *Assignment*, not *Hungarian*. Famous abbreviations (LCA, RMQ, SCC, MST, SAT…) are
  acceptable.
- Problem **ID** (directory name): snake_case, **hard to change** after release (URLs,
  user CIs). Title: Title Case, changeable.
- New problems start as a `[Problem proposal]` issue (template provided) covering
  statement, constraints, reference link, and I/O format, then get discussed before any
  PR. The `forum` key in `info.toml` should point back at that issue.

### 9.2 Constraints and limits (hard to change later)

- Default TL **5 s**, with the intended solution around 500–1000 ms. (aplusb's 2 s is a
  noted historical exception.) Prefer *raising TL* over shrinking constraints.
- Modulus: **998244353** unless there is a specific reason.
- Value bounds: `0 ≤ x ≤ 10^9` by default; `|x| ≤ 10^9` when negativity changes the
  algorithm (shortest paths, flows).
- Graphs are only constrained to be *simple* when trivial normalization (drop self-loops,
  keep max-weight parallel edge) wouldn't preserve answers **and** non-simplicity breaks
  output validity. Directed trees: `0 ≤ p_i < i`.
- Size guidance by complexity class: linear / light-log → N up to ~500,000;
  heavy log → ~200,000; log² or √ → ~100,000.

### 9.3 Statement and output conventions

- 0-indexed; half-open intervals `[l, r)`.
- "Construct a tree" → print edge list `(a, b)`; "directed tree" → print each vertex's
  parent. Optimization problems generally require printing *both* the optimum and a
  witness. "No solution" → `-1` (or `INFINITY`/`-INFINITY` when `-1` is ambiguous).
- No trailing spaces on output lines (generators and solutions both).

### 9.4 C++ coding rules (all compiled code)

- C++17, warning-clean under `-Wall -Wextra -Werror -Wno-unused-result`.
- No `bits/stdc++.h`; trim unused template code.
- I/O: `scanf/printf` or `fastio.h`; not bare `cin/cout`.
- Randomness: `common/random.h` only ([7.2](#72-randomh--deterministic-randomness)).
- Checkers: no `params.h`, no `%lld` in `quitf` (use `I64`).
- Solutions: no `params.h` (solve the stated problem, don't read its config).
- Generators: seed from `argv[1]`; `printf` for large outputs; 2–5 cases per random
  generator is plenty (more named *targeted* generators beat more seeds of one generator).

---

## 10. Maintainer Workflows

### 10.1 Reviewing / authoring a new problem

```mermaid
flowchart TD
    a["Issue: [Problem proposal] template<br/>statement, constraints, references"] --> b["Discussion with admin<br/>(style.md fit, ID/title, constraints)"]
    b --> c["Author builds problem dir<br/>(copy sample/aplusb as skeleton)"]
    c --> d["./generate.py -p ID --dev<br/>iterate: gens, verifier, sols"]
    d --> e["./generate.py -p ID --test<br/>must pass cleanly"]
    e --> f["Add ID to categories.toml<br/>commit hash.json"]
    f --> g["PR — admin acts as tester<br/>4-OS CI must pass"]
    g --> h["Merge → deploy.yml → judge ingests<br/>problem appears on site"]
```

Review checklist for a new-problem PR:

- [ ] `info.toml`: title, sensible `timelimit`, `forum` linking the proposal issue.
- [ ] Statement uses `@{param...}` for every bound; English present; samples shown via
      `@{example...}`.
- [ ] `verifier.cpp` checks *everything the statement promises* (bounds via `params.h`,
      exact whitespace, connectivity/simplicity/sortedness claims, `readEof`).
- [ ] Checker correct for the answer space (multiple valid answers ⇒ special judge; the
      special judge itself reviewed against adversarial outputs — judges that *read* the
      contestant's claims must validate them, not trust them).
- [ ] `[[solutions]]` includes at least one `expect = "TLE"` brute force when constraints
      are supposed to exclude a slower complexity class, and `expect = "WA"` solutions for
      the classic wrong approaches.
- [ ] Generators: seeded by `argv[1]`, `random.h` only, targeted adversarial cases
      (max-size, degenerate shapes, anti-hash, etc.), not just `random.cpp`.
- [ ] All gen files registered; all sol files registered (CI enforces, but check intent).
- [ ] `hash.json` committed; `in/`, `out/`, `params.h`, binaries **not** committed.
- [ ] `categories.toml` updated.

### 10.2 Strengthening tests of an existing problem (the most common PR type)

Per `docs/CONTRIBUTING.md`, test-case-addition PRs may skip the issue step.

1. Add a new generator `gen/<descriptive_name>.cpp` (don't grow `number` on `random.cpp`;
   a named generator documents *what attack it encodes*).
2. Register it under `[[tests]]`.
3. If the new cases should kill an existing `sol/*.cpp`, consider tightening its entry to
   `expect = "WA"`/`"TLE"` — that's the regression test that the strengthening *worked*.
4. `./generate.py -p ID --dev` then `--test`; commit the (necessarily changed)
   `hash.json`.

Note: adding cases changes the problem's data version → the judge re-imports it after
merge, and users' cached test data (oj etc.) refreshes via the hash change.

### 10.3 Changing constraints on a live problem

This is the expensive one (style.md marks constraints "変更しんどい" — painful to change):

1. Change `[params]` (one place). The statement updates automatically via `@{param...}`;
   the verifier updates automatically via `params.h`.
2. Audit generators: max-size cases typically read the same param, but check hard-coded
   sizes.
3. Re-evaluate `timelimit` and every `[[solutions]]` expectation — a TLE brute force may
   now AC or vice versa.
4. Regenerate with `--dev`, finish with `--test`, commit the hash.json diff.
5. Announce/justify in the linked forum issue — users' previously-AC libraries may start
   failing, which is the *point*, but should be deliberate.

### 10.4 Day-2 operations

- **A user reports weak tests** (usually via issue or the forum thread): treat as 10.2;
  the reporter's hack case often becomes `gen/<handle>_killer.cpp` or a literal `.in`.
- **CI red on one OS only**: almost always nondeterminism (banned RNG, UB caught by
  different optimizer, locale/CRLF) — reproduce with that compiler; check the hash diff
  CI prints to see *which* case diverged.
- **Nightly `all-generate` red, PRs green**: environment drift (runner image / compiler
  update). Bisect by compiling the affected problem with the new toolchain locally;
  fix the source (often a fresh `-Werror` warning) rather than pinning the image.
- **testlib / common upgrade**: expect a full-repo regeneration in CI; do it in a
  dedicated PR with no other changes so hash diffs (ideally none) are reviewable.

---

## 11. Gotchas and FAQ

### 11.1 "My hash.json differs from CI's"

In order of likelihood: (1) you edited a depending file after generating — rerun `--dev`;
(2) Windows CRLF leaked in — only `check_call_to_file`'s rewrite path protects you, so
don't bypass `generate.py`; (3) your generator uses a banned randomness source or reads
uninitialized memory; (4) you have a locally modified `common/` header. The unified diff
in the error names the exact files — regenerate just that problem and inspect the case.

### 11.2 "DEFAULT mode passed but `--test` fails"

Expected: DEFAULT skips verification, solution judging, and strict warnings entirely
(see the mode table, 6.2). DEFAULT exists for *consumers* of test data. Authors must use
`--dev` / `--test`.

### 11.3 Touching `common/` or `generate.py`

Every problem's `list_depending_files()` includes all of `common/` and `generate.py`
itself, so any such change invalidates all 250 content-hash versions: the next CI run
regenerates everything on four OSes (slow), and any behavioral change in `Random`,
output formatting, or file handling will fail hundreds of `hash.json` assertions.
If hashes legitimately must change repo-wide, that's a coordinated event: regenerate all
(`./generate.py $(find . -name "info.toml" -not -path "./test/*") --dev`), review the
scale of the diff, and expect the judge to re-import everything on merge.

### 11.4 Why can't solutions / checkers use `params.h`?

Solutions: by policy — a reference solution should solve the problem as *stated* for any
valid input, not consult the problem's configuration. Checkers: by infrastructure — the
judge compiles checkers without the problem directory on the include path, so a checker
including `params.h` works locally but breaks in production. The verifier and generators
are the params consumers.

### 11.5 Assorted sharp edges

- **Casename limit**: `{stem}_{NN}.in` ≤ 40 chars; long generator names fail
  `health_check`.
- **Stack**: run `ulimit -s unlimited` on Linux or deep-recursion code REs; macOS/Windows
  get linker-set 256 MB stacks; WSL relies on `-fsplit-stack`.
- **`CXXFLAGS` replaces, not extends** the default flags — if you set it, you lose
  `-O2 -std=c++17 -W...` unless you restate them.
- **`number` in `[[tests]]` for `.in` generators** counts literal files
  (`example_00.in`, `example_01.in` for `number = 2`); the files carry the index in their
  names, unlike `.cpp` generators where the index is the seed.
- **`expect` vs `allow_*`**: `expect` demands the status appear at least once;
  `allow_*` merely tolerates it. Both always tolerate AC.
- **String params** are emitted with naive quoting — no escaping; avoid quotes/backslashes
  in `[params]` strings.
- **`many_aplusb`** exists to test I/O speed itself (and `many_aplusb_128bit` for
  `__int128` I/O); they are the de-facto integration tests for `fastio.h` beyond the
  gtest suite.
- **Python in `sol/`/`gen/`** is technically executed by the tooling but the guideline is
  C++; reach for it only with a strong reason.
- **Don't trust local TLE measurements**: subprocess timing on a dev laptop ≠ judge
  timing. Calibrate with margins; the four-OS CI is the arbiter for `expect = "TLE"`
  stability (flaky TLE expectations are a recurring nightly-CI annoyance — prefer brute
  forces that are *decisively* too slow).

---

## 12. Appendix

### 12.1 `generate.py` quick reference

```sh
# consume: build in/, out/ for one problem (no verification)
./generate.py -p unionfind
./generate.py data_structure/unionfind/info.toml

# author: force-regenerate, verify, judge sols, REWRITE hash.json, lax warnings
./generate.py -p my_problem --dev

# gate: force-regenerate, verify, judge sols, ASSERT hash.json, strict warnings
./generate.py -p my_problem --test

# remove generated data (in/, out/)
./generate.py -p my_problem --clean

# everything (as README suggests)
./generate.py $(find . -name "info.toml" -not -path "./test/*")

# env: CXX=clang++  CXXFLAGS='...'(replaces defaults)  LOG_LEVEL=DEBUG
```

Test tooling:

```sh
./generate_test.py                       # fast unit tests (fixtures in test/)
ENABLE_GENERATE_TEST=1 VERSIONS_CACHE_PATH=versions.json \
  python3 generate_test.py TestGenerateAll   # what CI runs
```

### 12.2 Checker contract (testlib)

```
./checker <input> <contestant_output> <judge_output>
# exit 0 = AC, 1 = WA, 2 = PE, 3 = Fail (judge-side error)
# streams inside checker: inf = input, ouf = contestant, ans = judge
```

### 12.3 Glossary

| Term | Meaning here |
|---|---|
| problem ID | directory name (`unionfind`); globally unique, snake_case, immutable-ish |
| generator | program/file in `gen/` producing one input per case index |
| verifier | testlib validator asserting every generated input meets the stated constraints |
| checker | testlib program comparing contestant output to judge output (special judge when answers aren't unique) |
| grader | `grader/` main() wrapper for `function = true` solutions |
| `hash.json` | committed sha256 manifest of all generated in/out files |
| problem version | sha256 over all source files a problem depends on (drives CI skip cache) |
| depending files | problem dir + `common/` + `generate.py`, minus generated artifacts |
| DEFAULT / DEV / TEST / CLEAN | `generate.py` modes; see 6.2 |
| `versions.json` | CI cache mapping problem ID → problem version |

### 12.4 Pointers

- Site: https://judge.yosupo.jp · Judge: `yosupo06/library-checker-judge` ·
  Frontend: `yosupo06/library-checker-frontend`
- Docs in-repo: `docs/guideline.en.md` (start here), `docs/generator.en.md`,
  `docs/style.md` (ja, normative for conventions), `docs/checker.md` (ja),
  `docs/CONTRIBUTING.md` (ja)
- Community: GitHub issues (preferred), Discord (link in README), `#LibraryChecker` on
  Twitter/X; admin: @yosupot
- Wishlist of future problems: issue #3 ("チェックしたいライブラリ")
