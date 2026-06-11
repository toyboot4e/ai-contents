# Book project: working context

This file is the **resumable state** for writing `./book.md` — a comprehensive book on the
Plover codebase. If you are an agent (or human) resuming this work, read this file first,
then continue from the next unwritten chapter.

## Agreed direction (decided with the user, 2026-06-10)

- **Audience**: future maintainers — an exhaustive internals deep dive.
- **Scope**: everything — core pipeline, GUI, platform layers, plugin system,
  build/packaging/CI, test suite.
- **Length**: comprehensive (~15–20k lines total), written **chapter by chapter across
  multiple sessions** (usage limits make one sitting unrealistic).
- **Output**: single Markdown file `./book.md`, appended to incrementally.
- **Style**: excerpts + walkthroughs — quote key code verbatim with explanation, reference
  `file:line` for the rest. Mermaid diagrams welcome. English. Write for someone who must
  *own* this codebase: explain invariants, threading rules, historical quirks, gotchas.
- The user wants to **review after every couple of chapters** (session 1 stops after
  chapters 1–2).

## Process per chapter

1. Read the relevant source files *in this session* (do not write from memory or summary).
2. Append the chapter to `book.md`.
3. Update the status table + "notes for future chapters" below.
4. Line references in the book are against the current checkout (v5.3.0, branch `main`,
   commit `6b7a014` at start).

## Outline and status

| # | Chapter | Main sources | Status |
|---|---------|--------------|--------|
| — | Front matter (title, how to read this book, TOC) | — | ✅ written |
| 1 | Introduction: Plover and Machine Stenography | README, NEWS.md, `plover/__init__.py`, repo tour | ✅ written |
| 2 | The Big Picture: Architecture of the Steno Pipeline | `engine.py`, `steno.py`, `machine/base.py`, `registry.py`, `oslayer/controller.py`, `scripts/main.py` | ✅ written |
| 3 | Strokes and Steno Systems | `steno.py`, `system/`, `english_stenotype.py`, plover_stroke 1.1.0 sdist | ✅ written |
| 4 | The Machine Layer | `machine/base.py`, `machine/keymap.py`, `machine/keyboard.py`, serial protocols (`stentura.py`, `gemini_pr.py`, `tx_bolt.py`, `passport.py`, `procat.py`), `plover_hid.py` | ✅ written |
| 5 | Dictionaries | `steno_dictionary.py`, `dictionary/` (base, json, rtfcre_dict, rtfcre_parse, loading_manager, helpers), `resource.py` | ✅ written |
| 6 | The Translation Engine | `translation.py`, `macro/`, parts of `engine.py` | ✅ written |
| 7 | Formatting: From Translations to Actions | `formatting.py`, `meta/`, `orthography.py` | ✅ written |
| 8 | The Engine: Orchestration, Threads, and Hooks | `engine.py` (full), `command/`, `suggestions.py` | ✅ written |
| 9 | Output and Keyboard Emulation (cross-platform layer) | `output/`, `key_combo.py`, `misc.py` (surrogate pairs), platform surface table | ✅ written |
| 10 | Platform Deep Dives: Linux, Windows, macOS | `oslayer/linux/` (x11, uinput, wayland_connection, keyboardlayout_wayland, log_dbus, wmctrl), `oslayer/windows/` (keyboardcontrol, keyboardlayout, log, wmctrl), `oslayer/osx/` (keyboardcontrol, keyboardlayout structure, log, wmctrl) | ✅ written |
| 11 | Configuration, Resources, and Logging | `config.py`, `log.py`, `misc.py`, `i18n.py`, `exception.py` | ✅ written |
| 12 | The Plugin System | `registry.py` (2nd pass), `plugins_manager/` (all modules) | ✅ written |
| 13 | The Qt GUI | `gui_qt/` (main_window, tool, utils, trayicon read in full; config_window, dictionaries_widget, dictionary_editor, add_translation_widget, paper_tape, machine_options, plugins_manager skimmed by structure); `plover_build_utils/setup.py` BuildUi + `qt_ui_hooks.py` | ✅ written |
| 14 | Startup, CLI, and Headless Mode | `scripts/send_command.py`, `scripts/dist_main.py`, `gui_none/add_translation.py` | ✅ written |
| 15 | Build, Packaging, and Distribution | `setup.py`, `pyproject.toml`, `tox.ini`, `plover_build_utils/` (setup, install_wheels, functions.sh), platform build scripts (skimmed), `.github/workflows/ci/` (generator + context), reqs/, towncrier config | ✅ written |
| 16 | The Test Suite | `test/conftest.py`, `pytest.ini`, `plover_build_utils/testing/` (all modules), `test_blackbox.py` examples | ✅ written |
| A | Appendix A: Glossary | — | ✅ written |
| B | Appendix B: Maintainer's Field Guide (common tasks, invariants checklist) | — | ✅ written |

**THE BOOK IS COMPLETE** (session 5, 2026-06-11): 16 chapters + 2 appendices,
≈4,650 lines, 8 mermaid diagrams. Future work would be revisions only (e.g. after
upstream changes, re-verify line references against the new revision).

Final review pass (same session) added §A.0 "Terminology collisions" (action,
Translator/translation, registry, output, dictionary — each used with 2–3
unrelated meanings in the codebase) and fixed three verified mismatches:
§13.6 plugins-manager dialog is a per-install *security warning* (not a
"convenience" disclaimer); §13.5 lookup dialog calls `engine.get_suggestions`
(not `lookup_from_all`); §16.4 `plover_build_utils.testing` is shipped in the
wheel but NOT documented in `doc/` (docstrings only). Also fixed
`functions.sh:312`→`:253` for `git_tree_sha1` in §15.6.

Chapter numbering in `book.md` headings: `# Chapter N — Title`. Appendices: `# Appendix A — …`.

## Repo facts (verified this session)

- Plover v5.3.0, Python ≥3.10, GPLv2+, PySide6 GUI. Upstream `openstenoproject/plover`
  (this checkout's GitHub remote is the user's fork `toyboot4e/plover`).
- Hand-written source ≈25k lines (excluding generated `*_ui.py`, `resources_rc.py`);
  tests ≈9.6k lines.
- Biggest modules: `formatting.py` 1039, `engine.py` 784, `gui_qt/config_window.py` 766,
  `dictionaries_widget.py` 753, `oslayer/linux/keyboardcontrol_x11.py` 1362,
  `machine/stentura.py` 685, `config.py` 555, `translation.py` 513.
- All plugin entry points live in `setup.cfg` `[options.entry_points]` — groups:
  `plover.command`, `plover.dictionary`, `plover.gui`, `plover.gui.qt.machine_option`,
  `plover.gui.qt.tool`, `plover.machine`, `plover.macro`, `plover.meta`, `plover.system`.
- Repo-local extras NOT part of upstream Plover (exclude from the book): `claude-mini-plover/`,
  `docs/` (agent docs), `CONTEXT.md`, `CLAUDE.md`, `flake.nix`/`plover.nix`, `.claude/`.
  Note: upstream's Sphinx docs live in `doc/` (singular) — that one IS part of Plover.

## Notes for future chapters (accumulate here as chapters get written)

- Session 4 (2026-06-11) wrote ch11–14 (Part IV complete, book.md ≈4060 lines).
  Established: ConfigOption schema/full_key parameterization + ChainMap two-phase
  update (§11.1); expand/shorten_path conventions (§11.1); Logger structure + stroke
  logger (§11.2); i18n Translator + `_._()` extraction idiom + CONFIG_DIR overrides
  (§11.3); registry collision/shadowing rules + PluginDistribution-keyed-by-group
  artifact (§12.1); plugin shipping checklist + plover_plugins_registry repo +
  unsupported.json (§12.2); local/global package registries + PackageState + pip
  subprocess via pip_wrapper + --user/PYTHONUSERBASE handling (§12.3); UI build
  pipeline (pyside6-uic + convert_ui_translations/remove_ui_autoconnection hooks)
  (§13.1); MainWindow wiring/dialog singletons/manage_windows focus restore (§13.2);
  declarative ConfigWindow + dependents + MRO-resolved machine_option plugins
  (§13.3); DictionariesModel/editor (§13.4); add-translation state swap (§13.5);
  plugins manager GUI (§13.6); dist_main PYTHONUSERBASE + `-s` trick, send_command
  polarity, gui_none AddTranslation 3-state machine (§14). Found & noted in ch12:
  plugins_manager has NO tests at all (don't claim otherwise).
- Remaining: ch15 (build/packaging: setup.py cmdclass, plover_build_utils remaining
  modules — install_wheels, download, source_less, trim, zipdir, tree, functions.sh,
  check_requirements —, tox envs, reqs/ layout, linux/osx/windows packaging dirs,
  .github workflows, news.d/towncrier), ch16 (test suite: conftest, pytest.ini,
  plover_build_utils/testing — parametrize DSL, blackbox, steno_dictionary helpers),
  Appendix A glossary, Appendix B field guide.

- **Terminology (user correction, 2026-06-10): do NOT call the steno notation
  "RTF/CRE".** The notation is "steno notation"; RTF/CRE is the *dictionary file
  format*. The `rtfcre` identifier in code is a historical borrow (see steno.py
  docstring). Ch1 §1.1 explains this; later chapters must use "steno notation".

- Ch 2 introduced these recurring concepts; later chapters can assume them and should
  deepen, not re-introduce: `StenoEngine` consumer-thread model + `_same_thread` /
  `with engine:` locking idiom; hook list `StenoEngine.HOOKS`; `Stroke`/`steno.py`
  normalization; `StenotypeBase` state machine + `MachineParams`; registry dict of
  `PluginDistribution`-less simple `Plugin` namedtuple-ish objects; output flow
  Formatter→OutputHelper→keyboard emulation; `plover.oslayer` platform dispatch via
  `PLATFORM` + `sys.platform` mapping in `oslayer/__init__.py`.
- Ch 2 deliberately deferred: full undo/`Translator` state internals (ch 6), atom/meta
  grammar (ch 7), keymap details (ch 4), config option machinery (ch 11), Qt signal
  bridge details (ch 13).
- `engine.py` quirk worth revisiting in ch 8: `StenoEngine.run()` vs Qt subclass
  (`gui_qt/engine.py` runs engine in a `QThread` and re-emits hooks as Qt signals);
  `gui_none/engine.py` is the trivial variant.
- Mermaid: book uses `flowchart`, `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`.
  Keep node labels ASCII-quoted to avoid renderer issues.
- Session 2 (2026-06-10) wrote ch3–8 (Part II complete, book.md ≈2890 lines). Concepts
  now established that later chapters can reference by section: Stroke=int bitmask +
  per-system subclass trick (§3.3); keymap bindings/mappings + fallback chain (§4.2);
  `_iter_packets` Toshiba workaround (§4.1); threaded monkeypatched dictionary `save`
  (§5.1); `{plover:deleted}` tombstones + priority-aware reverse lookup (§5.2);
  `asset:` scheme (§5.5); translator do/undo ledger + `extra_translations` (§6.4);
  macros list (§6.5); `_Action` state-vs-instruction split + `copy_state`/`new_state`
  (§7.2); RetroFormatter/_Context (§7.4); orthography candidate ranking by wordlist
  tier (§7.5); OutputHelper before/after diff (§7.6); full hook table w/ signatures +
  the `dictionary_state_changed` loader-thread exception (§8.1).
- plover_stroke 1.1.0 sdist was downloaded to /tmp/ps (may be gone next session;
  re-fetch from PyPI if bit-level questions come up again).
- Session 3 (2026-06-10) wrote ch9–10 (Part III complete, book.md ≈3350 lines) and
  applied corrections: ch4 typo; wordlist size 120k→340k (§7.5); ch7 §7.6 step 4
  rewritten (action-prefix optimization ≠ the character-level OutputHelper diff —
  don't credit the former for KAT→KAT/HROG); ch10 macOS layout is hand-parsed
  `uchr` data via Carbon TIS ctypes, NOT UCKeyTranslate.
- Concepts established in ch9–10 that later chapters can reference: platform module
  surface table (§9.1); with_delay pacing (§9.2); combo language & X11-keysym naming
  + add_modifiers_aliases (§9.3); UTF-16/grapheme caveats (§9.4); five-problems
  backend matrix + feedback-prevention & modifier-passthrough themes (§9.5); X11
  keycode-stealing custom mappings (§10.1); uinput grab-all/re-inject + raw Wayland
  wire protocol + IME unicode fallback (§10.2); Windows hook-in-subprocess +
  LowLevelHooksTimeout registry + ToUnicodeEx probing (§10.3); macOS event tap
  deadline + key plans + manual mods_flags (§10.4); notifications/wmctrl/serial per
  platform (§10.5). Ch13 should cross-ref §10.5 for tray-balloon fallback; ch11's
  log chapter should cross-ref NotificationHandler surface (§10.5) and not repeat it.
