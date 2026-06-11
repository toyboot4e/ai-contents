# book.md — working notes

Goal: a detailed maintainer-oriented book about this repository, written to `./book.md`.

## Research findings (sources read)

- `README.md` — project intro, usage, ecosystem links (judge/frontend repos).
- `generate.py` — full pipeline: Problem class, Mode enum (DEFAULT/DEV/TEST/CLEAN),
  health_check, params.h generation, compile/generate/verify/judge, timestamp cache
  (`is_testcases_already_generated`, `list_depending_files`), `problem_version()` sha256,
  hash.json assert/write, platform workarounds (Windows CRLF, MinGW flags, WSL split-stack,
  mac/Windows stack-size link flags, SEM_NOGPFAULTERRORBOX).
- `generate_test.py` — unittest suite + `TestGenerateAll` (CI, versions.json cache).
- `docs/` — guideline.en.md (problem anatomy, info.toml schema, task.md placeholders),
  generator.en.md (generator rules), checker.md (checker CLI/exit codes), style.md
  (problem-setting conventions, TL/constraint defaults), CONTRIBUTING.md (workflow).
- `common/` — testlib.h (vendored), random.h (xoshiro256**, splitmix64 seeding, uniform/perm/
  choice/shuffle, `global_gen`), fastio.h (`library_checker::Scanner/Printer`, __int128 support).
- `sample/aplusb` — full worked example incl. grader/ (function=true solutions), wa.cpp,
  expect="WA", params, forum link.
- `.github/workflows/` — diff-generate.yml (push/PR, 4-OS matrix), all-generate.yml (nightly
  cron, force-generate), generate.yml (reusable; versions.json actions/cache), util_test.yml
  (ruff FA102 + generate_test.py), cpp-lib-test.yml (gtest+sanitizers for fastio),
  deploy.yml (repository_dispatch → yosupo06/library-checker-judge, prod-problems-deploy).
- `test/` — fixture problems for generate_test.py (simple_aplusb, failed_verify, unused_gen,
  no_title, allow_re, allow_tle, other_checker_place, other_verifier_place, differ_id,
  cpp_unittest with gtest/CMake + ASan/UBSan).
- `categories.toml` — display category list → consumed downstream.
- Stats: 250 info.toml problems (excl. test/); per dir: data_structure 47, graph 38,
  number_theory 26, polynomial 26, tree 20, linear_algebra 18, enumerative_combinatorics 17,
  convolution 16, string 12, geo 9, other 7, big_integer 6, set_power_series 5, sample 3.
- info.toml feature usage: `expect = "WA"/"TLE"/"RE"` widespread; allow_tle ~68 uses,
  allow_re 12; checker=/verifier= overrides only in test/ fixtures; function=true used in
  sample/aplusb + min_plus_convolution_* + convolution_mod (grader-style).
- `toml.py` — vendored uiri/toml (MIT).
- `requirements.txt` — colorlog only.
- Checker CLI: `./checker <in> <contestant_out> <judge_out>`; exit 0 AC / 1 WA / 2 PE / 3 Fail.
- task.md placeholders: @{lang.en/ja/end}, @{keyword.*}, @{param.*}, @{example.*} — rendered
  by the frontend, not by this repo.

## Book outline (as written)

1. What this repository is (ecosystem diagram)
2. Repository map (top-level tour, categories, stats)
3. Anatomy of a problem (file-by-file, aplusb walkthrough)
4. info.toml reference (complete schema incl. solutions options, params, overrides)
5. task.md and the placeholder language
6. The generation pipeline — generate.py in depth (mode table, flowchart, caching, hashing)
7. Shared C++ infrastructure (testlib, random.h, fastio.h, params.h)
8. Testing & CI (generate_test.py, test/ fixtures, all five workflows, deploy chain)
9. Conventions & style (style.md distilled: naming, constraints, TL, output formats)
10. Maintainer workflows (new problem, adding cases, changing constraints, review checklist)
11. Gotchas & FAQ (determinism, hash churn, platform quirks, casename limit, params.h rules)
12. Appendix (CLI reference, checker exit codes, glossary)

## Progress

- [x] Research complete
- [x] book-context.md written
- [x] book.md written (all 12 chapters + appendix, Mermaid diagrams in ch. 1, 6, 8, 10)

Status: DONE (2026-06-12). If revising: keep facts traceable to the sources above;
re-verify generate.py line numbers after upstream changes.
