# Plover Internals

### A Maintainer's Deep Dive into the Open Steno Project's Stenography Engine

> Written against **Plover v5.3.0** (commit `6b7a014`, branch `main`).
> All file and line references are relative to the repository root at that revision.

---

## About This Book

This book is written for the person who has to *own* the Plover codebase: fix its bugs,
review its pull requests, port it to the next Qt major version, and explain — years from
now — why a particular lock is taken in a particular order. It is not a user manual and
not a plugin-development tutorial (Plover ships one of those in `doc/`); it is a guided
tour of the source code itself, with an emphasis on:

- **Architecture** — how the pieces fit together and *why* they are shaped that way.
- **Invariants** — the unwritten rules (threading, ordering, state) that the code relies
  on and that a careless change will silently break.
- **History and quirks** — workarounds for platform bugs, legacy compatibility shims, and
  naming that only makes sense once you know where it came from.

### How to read this book

- Chapters 1–2 are orientation: read them first, in order. After that, each chapter is
  self-contained enough to be used as a reference, though the core-pipeline chapters
  (3–8) build on each other.
- Code excerpts are quoted verbatim from the source, sometimes trimmed with `...`
  (a trimmed excerpt always says so). Every excerpt is labeled with its origin in the
  form `plover/engine.py:229`. When the text says "the engine", it means the class
  `StenoEngine`; when it says "a machine", it means an instance of a
  `StenotypeBase` subclass — the glossary in Appendix A pins down all such terms.
- Diagrams use [Mermaid](https://mermaid.js.org/) fenced code blocks; any Markdown
  renderer with Mermaid support (GitHub, most editors) will display them.

### Table of contents

| Part | Chapter |
|------|---------|
| **I — Orientation** | 1. Introduction: Plover and Machine Stenography |
| | 2. The Big Picture: Architecture of the Steno Pipeline |
| **II — The Core Pipeline** | 3. Strokes and Steno Systems |
| | 4. The Machine Layer |
| | 5. Dictionaries |
| | 6. The Translation Engine |
| | 7. Formatting: From Translations to Actions |
| | 8. The Engine: Orchestration, Threads, and Hooks |
| **III — Talking to the Operating System** | 9. Output and Keyboard Emulation |
| | 10. Platform Deep Dives: Linux, Windows, macOS |
| **IV — The Application Shell** | 11. Configuration, Resources, and Logging |
| | 12. The Plugin System |
| | 13. The Qt GUI |
| | 14. Startup, CLI, and Headless Mode |
| **V — The Project Around the Code** | 15. Build, Packaging, and Distribution |
| | 16. The Test Suite |
| **Appendices** | A. Glossary · B. Maintainer's Field Guide |

*(The book is complete: 16 chapters and 2 appendices. The companion file
`book-context.md` documents the writing process and per-chapter source coverage.)*

---

# Chapter 1 — Introduction: Plover and Machine Stenography

You cannot maintain Plover without understanding the problem it solves, because the
problem domain — machine stenography — leaks into every layer of the code. Dictionary
formats carry the baggage of 1980s court-reporting software. The translation algorithm
exists because steno is *chorded* and *ambiguous*. Even the humble `Stroke` class
encodes a century-old key ordering. So before we read any code, this chapter builds the
domain vocabulary, then takes a quick walk around the repository.

## 1.1 Machine stenography in five minutes

A stenotype is a chorded keyboard. Instead of typing one letter at a time, a
stenographer presses *several keys simultaneously* — a **chord**, which Plover calls a
**stroke** — and each stroke produces a whole syllable, word, or phrase. Trained
stenographers reach 200–300 words per minute this way, which is why courtrooms and live
captioning still use the technology.

The standard American stenotype layout has 22 keys plus a number bar:

```text
 ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
 │ #   #   #   #   #   #   #   #   #   # │   ← number bar (one logical key)
 ├───┬───┬───┬───┬───┬───┬───┬───┬───┬───┤
 │ S │ T │ P │ H │ * │ F │ P │ L │ T │ D │
 │   ├───┼───┼───┤   ├───┼───┼───┼───┼───┤
 │   │ K │ W │ R │   │ R │ B │ G │ S │ Z │
 └───┴───┴┬──┴┬──┴───┴┬──┴┬──┴───┴───┴───┘
          │ A │ O │  │ E │ U │              ← thumb (vowel) keys
          └───┴───┘  └───┴───┘
```

Several non-obvious properties of this layout shape Plover's data model:

- **Keys are positional, not alphabetic.** There are two `S` keys, two `R`s, two `T`s,
  two `P`s. The left bank (`S- T- K- P- W- H- R-`) writes the *beginning* of a syllable,
  the thumbs (`A- O- -E -U`) write the vowel, and the right bank
  (`-F -R -P -B -L -G -T -S -D -Z`) writes the *end*. Plover therefore names keys with a
  side marker: `S-` is left-S, `-S` is right-S. You can see the canonical list in the
  default English system, `plover/system/english_stenotype.py:2`:

  ```python
  KEYS = (
      "#",
      "S-", "T-", "K-", "P-", "W-", "H-", "R-",
      "A-", "O-",
      "*",
      "-E", "-U",
      "-F", "-R", "-P", "-B", "-L", "-G", "-T", "-S", "-D", "-Z",
  )
  ```

- **Keys have a fixed order — "steno order".** A stroke is a *set* of keys, but it is
  always written out in the order above: `STKPWHRAO*EUFRPBLGTSDZ`. The notation for a
  stroke containing left-K, left-A and right-T is `KAT`, never `TAK`. A hyphen
  disambiguates sides when no vowel is present: `-T` (right T alone) vs `T-` written as
  `T`. The vowels and `*` are called **implicit hyphen keys** because their presence
  makes the hyphen unnecessary. This is plain **steno notation** (what stenographers
  read off a paper tape). Beware a naming trap in the code: the string form of a
  stroke is stored in attributes called `rtfcre` — "for historical reasons", as the
  `Stroke` docstring admits (`plover/steno.py:24`). **RTF/CRE** (*Rich Text Format
  with Court Reporting Extensions*) is properly the name of a *dictionary file
  format* (Chapter 5), whose spec also describes how outlines are written; early
  Plover borrowed the name for the notation itself and it stuck. This book says
  "steno notation" for the notation and reserves "RTF/CRE" for the file format —
  but expect `rtfcre` as the identifier for steno strings everywhere in the source.

- **Missing sounds are fingerspelled by combinations.** There is no `N` key; `N` at the
  end of a syllable is `-PB`, at the beginning `TPH-`. The mapping from chords to
  sounds is a **steno theory**, and the mapping from chords to *text* is a **dictionary**.

- **Numbers reuse letter keys.** Pressing the number bar (`#`) together with the top-row
  letter keys produces digits (`#S-` → `1-`, `#T-` → `2-`, …), defined by the `NUMBERS`
  table in the system module.

A **dictionary** maps *outlines* — sequences of one or more strokes, written with `/`
separators — to text. A few real entries from Plover's default dictionaries
(`plover/assets/main.json` and `commands.json`):

```json
{
  "KAT": "cat",
  "KAT/HROG": "catalog",
  "PHROFR": "Plover",
  "TKAOEUPB/SAUR": "dinosaur",
  "PHROLG": "{PLOVER:TOGGLE}"
}
```

The crucial subtlety: outlines **overlap ambiguously**. After you stroke `KAT`, Plover
must output "cat" immediately (a realtime system can't wait), but if the *next* stroke
is `HROG`, the right answer retroactively becomes "catalog". Plover handles this by
**emitting corrections**: it deletes "cat" (sends backspaces) and types "catalog".
This need to *revise already-emitted output* is the single most important design force
in the entire codebase — it is why translations carry undo state, why the formatter
computes text deltas, and why the output layer must be able to send backspaces. We will
meet it again and again.

Two more domain terms you will see constantly in the code:

- **Brief** — a memorized, often phonetically arbitrary, short outline for a common word
  or phrase (`PHROFR` → "Plover").
- **Translation** — Plover's term for the *result* of looking up an outline: the pairing
  of strokes with the text (or command) they produce. The class is literally named
  `Translation` (`plover/translation.py:87`).

## 1.2 What Plover is

Plover (rhymes with "lover") is a free, cross-platform (Windows/macOS/Linux/BSD)
desktop application that turns a $0 input device — your existing keyboard, in NKRO mode —
or a hobbyist or professional steno machine into a realtime stenotype for *the whole
operating system*. It runs in the background, captures chorded input, translates it
through user-configurable dictionaries, and emits the resulting text into whatever
application has keyboard focus, by emulating keystrokes.

That last sentence is effectively a requirements document, and it's worth unpacking
because each clause maps to a subsystem:

| Requirement | Subsystem | Where |
|---|---|---|
| "captures chorded input" from many device types | Machine layer | `plover/machine/` |
| "runs in the background", system-wide | OS layer: keyboard hooks, single instance | `plover/oslayer/` |
| "translates through dictionaries" | Steno core: strokes, translator, dictionaries | `plover/steno.py`, `plover/translation.py`, `plover/dictionary/` |
| "user-configurable" | Config, GUI, plugin system | `plover/config.py`, `plover/gui_qt/`, `plover/registry.py` |
| "emits the resulting text" (including *revisions* of it) | Formatter + keyboard emulation | `plover/formatting.py`, `plover/output/`, `plover/oslayer/*/keyboardcontrol*` |

Plover is the flagship software of the **Open Steno Project**, founded by stenographer
Mirabai Knight to break stenography out of the proprietary, multi-thousand-dollar
court-reporting industry. The first developer was Joshua Harlan Lifton (whose 2010–2011
copyright headers still mark the oldest files), followed by Hesky Fisher (most of the
translation/formatting core), Thea Morin, Benoit Pierre (who modernized the
architecture across the 3.x/4.x era — the plugin registry, build system, and much of
the current engine bear his fingerprints), Sammi Ta, and current maintainer Martin
Koerner. The project credits live in code, in `plover/__init__.py:22`.

Licensing is GPLv2-or-later (since version 3.1.0). The version covered by this book is
**5.3.0** (released 2026-04-09 per `NEWS.md`), which requires **Python ≥ 3.10** and uses
**PySide6** (Qt 6) for its GUI.

### What Plover is *not*

It is not a text editor, not a hotkey daemon, and — importantly for understanding many
"won't fix" decisions — not a professional CAT (Computer-Aided Transcription) suite: it
does not produce transcripts, handle audio sync, or do scoping. It is deliberately a
thin, always-on *input method*. The closest analogy in mainstream software is an IME
(input method editor) for CJK languages, except Plover sits *below* applications at the
keyboard-event level rather than integrating with the OS text-services framework. That
choice — emulating a keyboard instead of being an IME — buys universal application
compatibility at the cost of fragile, deeply platform-specific output code (the subject
of Chapters 9 and 10).

## 1.3 One stroke, end to end (preview)

Here is the journey of a single stroke, compressed to a paragraph; Chapter 2 expands it
into diagrams, and Chapters 3–9 expand each step into a chapter.

Suppose Plover is running with the keyboard machine, and you press the keys `H`, `R`,
`O`, `G` together (steno `HROG`), having previously stroked `KAT` (which already output
`cat`):

1. The **machine** plugin (here `plover/machine/keyboard.py`) collects key-down/key-up
   events until the chord is released, maps physical keys through the user's **keymap**
   to steno key names, and fires its stroke callback with
   `['H-', 'R-', 'O-', '-G']` — on a machine-owned thread.
2. The **engine** (`plover/engine.py`) bounces that callback onto its own consumer
   thread via a queue, builds a `Stroke` object, and hands it to the translator.
3. The **translator** (`plover/translation.py`) consults its stroke history, finds that
   `KAT/HROG` is a longer dictionary match than `KAT` alone, and emits: *undo* the
   translation "cat", *do* the translation "catalog".
4. The **formatter** (`plover/formatting.py`) converts that undo/do pair into concrete
   output operations, computing the minimal delta: send 3 backspaces (erasing `cat`),
   then send the string `catalog`.
5. The **keyboard emulation** layer (`plover/oslayer/<platform>/keyboardcontrol*.py`)
   synthesizes those events at the OS level, and `catalog` appears in your focused
   application.
6. Along the way the engine fires **hooks** (`stroked`, `translated`, `send_string`…)
   that the GUI's paper-tape and suggestion windows listen to.

If instead the lookup had produced `=undo` or `{PLOVER:LOOKUP}`, the stroke would have
been routed to a **macro** or **engine command** rather than text output — the same
pipeline carries text, editing operations, and application control.

## 1.4 A tour of the repository

```text
plover/                    The application package (~19k lines hand-written Python)
├── __init__.py            Version, credits, package-level `_` translation function
├── steno.py               Stroke model (thin wrapper over the plover_stroke library)
├── system/                Steno *system* definitions (key layout, English Stenotype)
├── machine/               Machine plugins: keyboard, serial protocols, Plover HID
│   └── keyboard_capture/  Shared helpers for the keyboard machine
├── steno_dictionary.py    StenoDictionary + StenoDictionaryCollection (the stack)
├── dictionary/            Dictionary file formats (JSON, RTF/CRE) + loading manager
├── translation.py         Translator state machine, Translation model, macro dispatch
├── macro/                 Built-in macros: undo, repeat, retro_* space/asterisk
├── formatting.py          Formatter: translations → actions → output deltas
├── meta/                  Built-in metas: case, attach, glue, key_combo, mode, …
├── orthography.py         English suffix-joining rules ("humble"+"ly" → "humbly")
├── engine.py              StenoEngine: the orchestrator (queue, lock, hooks)
├── command/               Built-in engine commands (set_config)
├── registry.py            Plugin registry (entry-point driven)
├── config.py              Typed configuration schema + INI persistence
├── oslayer/               Platform abstraction; per-OS subpackages linux/ osx/ windows/
├── output/                Abstract Output interface for text emission
├── key_combo.py           Parser for key-combination strings ("ctrl(shift(z))")
├── log.py                 Logging setup, stroke/translation log files
├── suggestions.py         Reverse-lookup "how could I have stroked that better"
├── misc.py, resource.py   Small helpers (paths, asset: URI scheme, type coercions)
├── i18n.py                Gettext-based runtime translation support
├── messages/              Compiled translation catalogs (es, fr, it, nl, zh_tw)
├── assets/                Default dictionaries and icons, shipped as package data
├── gui_qt/                The PySide6 GUI (windows, tools, dialogs, generated *_ui.py)
├── gui_none/              Headless "GUI": runs the engine with no UI
├── plugins_manager/       Plugin installer (PyPI index client + pip wrapper)
└── scripts/               Console-script entry points (plover, plover_send_command)

plover_build_utils/        Build/test helpers shared by tox, CI and packaging
test/                      Pytest suite (~9.6k lines); GUI tests under test/gui_qt/
doc/                       Sphinx documentation (API reference, plugin-dev guides)
linux/ osx/ windows/       Per-platform packaging (AppImage, .app/.dmg, installer)
reqs/                      Pinned requirements files, one per concern (dev, test, dist…)
news.d/                    Towncrier changelog fragments (assembled into NEWS.md)
setup.py / setup.cfg       Packaging; setup.cfg also defines ALL plugin entry points
pyproject.toml / tox.ini   Build-system config; tox environments (launch, test, setup)
pytest.ini / MANIFEST.in   Test discovery config; sdist manifest
```

Three structural facts to internalize now, because the rest of the book assumes them:

1. **`setup.cfg` is part of the architecture, not just packaging.** Every machine,
   dictionary format, macro, meta, command, GUI and steno system — *including all the
   built-in ones* — is registered as a setuptools entry point under
   `[options.entry_points]` (`setup.cfg:66`). Plover discovers its own built-ins exactly
   the same way it discovers third-party plugins. Grep `setup.cfg` first when you wonder
   "where is X wired up".

2. **`plover/oslayer/` is the only place allowed to know what OS it runs on.** It
   contains parallel subpackages `linux/`, `osx/`, `windows/`, and a path hack (covered
   in §2.8) makes `from plover.oslayer.keyboardcontrol import ...` resolve to the right
   platform's module at import time.

3. **Generated files live alongside source.** In `plover/gui_qt/`, every `foo_ui.py` is
   generated from the Qt Designer file `foo.ui`, and `resources_rc.py` is generated from
   `resources.qrc`. Never hand-edit those; Chapter 13 covers the regeneration workflow.

> **Note for this particular checkout.** The working tree this book was written in
> contains a few files that are *not* part of upstream Plover (`CLAUDE.md`,
> `CONTEXT.md`, `docs/`, `claude-mini-plover/`, `flake.nix`, `book*.md`). The book
> ignores them. Upstream's own documentation lives in `doc/` (singular).

## 1.5 Building and running from source

The project is orchestrated with **tox** (≥ 4.0); you rarely invoke pip or pytest
directly. The standard bootstrap:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r reqs/dev.txt
pre-commit install            # Ruff formatting on commit
```

Day-to-day commands, all defined in `tox.ini`:

```bash
tox -e launch                 # run Plover from source
tox -e test                   # run the full test suite
tox -e test -- test/test_translation.py   # run a subset
tox -e py310-test             # test under a specific Python
pre-commit run --all-files    # Ruff format/lint everything
```

Platform packages are built through the same front door
(`tox -e setup -- bdist_appimage` / `bdist_app` / `bdist_win`) — Chapter 15 dissects
what those actually do. Two non-obvious details worth knowing on day one:

- All tox environments share one virtualenv (`envdir = {toxworkdir}/dev`,
  `tox.ini:25`), so switching between `launch`, `test` and `setup` doesn't rebuild the
  world.
- Dependency installation goes through a caching wrapper,
  `plover_build_utils.install_wheels` (`tox.ini:12`), which pre-builds and reuses wheels —
  another Chapter 15 topic.

The code style story is short: the codebase is formatted with **Ruff** via pre-commit;
older code predates PEP 8 conventions in places, and `CONTRIBUTING.md` asks only that
*new* code be clean.

## 1.6 The cast of characters

A feel for relative sizes tells you where the complexity lives. The ten largest
hand-written modules:

| Module | Lines | Role |
|---|---:|---|
| `plover/oslayer/linux/keyboardcontrol_x11.py` | 1362 | X11 keyboard capture *and* emulation |
| `plover/formatting.py` | 1039 | Translations → actions → output deltas; meta language |
| `plover/engine.py` | 784 | Orchestrator: threading, hooks, config reconciliation |
| `plover/gui_qt/config_window.py` | 766 | Settings dialog (declarative option widgets) |
| `plover/gui_qt/dictionaries_widget.py` | 753 | Dictionary stack UI (ordering, drag-drop) |
| `plover/machine/stentura.py` | 685 | Stentura serial protocol (the gnarliest machine) |
| `plover/oslayer/windows/keyboardcontrol.py` | 627 | Windows hooks + SendInput emulation |
| `plover/oslayer/osx/keyboardcontrol.py` | 574 | macOS Quartz event taps |
| `plover/config.py` | 555 | Typed config schema, INI round-tripping |
| `plover/translation.py` | 513 | The translator state machine |

Notice the shape: the single biggest concentration of code (and historically, of bugs)
is **talking to the OS about keyboards** — capture and emulation across four platforms
easily exceeds 4,000 lines. The *steno logic itself* (steno + translation + formatting
+ orthography ≈ 1,800 lines) is comparatively small and very stable; it is also the
best-tested part (`test/test_blackbox.py` exercises the whole pipeline end-to-end).

## 1.7 Conventions in the codebase

A few idioms appear everywhere and are worth recognizing before Chapter 2:

- **`_()` for translatable strings.** `plover/__init__.py` exports `_`, a
  gettext-backed `Translator` instance. Any user-visible string is wrapped:
  `STATE_RUNNING = _("connected")` (`plover/machine/base.py:24`). A maintainer gotcha
  follows immediately: *machine state "constants" are localized strings*, so comparing
  them against hard-coded English text is a bug outside the `en` locale.
- **Listener lists, not frameworks.** Pre-Qt core code uses hand-rolled observer
  patterns: `add_listener`/`remove_listener` on the translator,
  `add_stroke_callback` on machines, `hook_connect` on the engine. The Qt layer then
  *bridges* these to signals (§2.4). Core modules never import Qt.
- **Plugins by entry point, resolved through `plover.registry.registry`** — a process
  singleton. `registry.get_plugin("macro", "undo").obj` is the universal lookup shape.
- **Module-global mutable state for the active system.** `plover.system` is a module
  whose globals (`KEYS`, `NUMBERS`, `SUFFIX_KEYS`, …) are *rewritten at runtime* when
  the user switches steno systems (§2.6). Code reads `system.SUFFIX_KEYS` freshly each
  time rather than caching it.
- **Copyright headers date the strata.** `(c) 2010-2011 Joshua Harlan Lifton` marks the
  original core; `(c) 2013 Hesky Fisher` the translation-era rewrite; unheaded files are
  generally from the 4.x/5.x modernization.

With the vocabulary established and the map in hand, we can now look at how the pieces
actually connect.

---
# Chapter 2 — The Big Picture: Architecture of the Steno Pipeline

This chapter is the map that the rest of the book zooms into. It introduces the five
core abstractions, the engine that wires them together, the threading model, the plugin
registry, and the startup sequence. By the end you should be able to answer, for any
line of code in the repository, "which box does this live in, and on which thread does
it run?"

## 2.1 The pipeline at a glance

Plover's runtime is a single pipeline with hooks hanging off the side:

```mermaid
flowchart TB
    HW["stenotype hardware / keyboard"]
    M["machine plugin (plover/machine/*)"]
    KM["Keymap: physical keys to steno keys"]
    Q[("engine queue")]
    ST["Stroke (plover/steno.py)"]
    TR["Translator (plover/translation.py)"]
    FM["Formatter (plover/formatting.py)"]
    SND["engine._send_backspaces / _send_string / _send_key_combination"]
    KE["KeyboardEmulation (plover/oslayer/...)"]
    APP["focused application"]
    HK["engine hooks: GUI tools, extensions, logging"]

    HW -->|"key events, machine thread"| M
    M --> KM
    KM -->|"steno key names"| Q
    Q -->|"engine thread, lock held"| ST
    ST --> TR
    TR -->|"undo / do Translation lists"| FM
    FM -->|"minimal text deltas"| SND
    SND --> KE
    KE -->|"synthetic key events"| APP
    ST -.->|"stroked"| HK
    FM -.->|"translated"| HK
    SND -.->|"send_string, ..."| HK
```

The data is *transformed in type* at each stage, and knowing these types is half of
understanding the architecture:

| Stage | Input type | Output type |
|---|---|---|
| Machine | raw device events | `List[str]` of steno key names (`['H-', 'R-', 'O-', '-G']`) |
| Engine front door | key-name list | `Stroke` (an integer bitmask, §2.2) |
| Translator | one `Stroke` | `(undo, do, prev)` — lists of `Translation` |
| Formatter | translation lists | `_Action` lists, reduced to backspace counts, strings, key combos |
| Output | text deltas | OS-level synthetic keyboard events |

Two flows ride the same pipeline but exit it early:

- **Macros** (`=undo`, `=repeat_last_stroke`, …) are intercepted *inside the
  translator*, before a `Translation` is committed; they manipulate translator state
  directly (Chapter 6).
- **Engine commands** (`{PLOVER:LOOKUP}`, `{PLOVER:TOGGLE}`, …) travel through the
  formatter as actions but are routed by the engine to command handlers instead of the
  keyboard (§2.9).

And one flow runs *backwards*: because a new stroke can retroactively change the
translation of old strokes (the `KAT` → `KAT/HROG` problem from §1.1), the translator
emits **undo lists** and the formatter computes **deltas against previously sent
output**. Output is not append-only; this is the defining feature of the design.

## 2.2 The five core abstractions

### Stroke: a chord is an integer

`plover/steno.py` is only 118 lines because the heavy lifting lives in the external
`plover_stroke` package (also maintained under the Open Steno umbrella). The crucial
fact, visible in every constructor, is that **a `Stroke` is a subclass of `int`**:

```python
# plover/steno.py:50
@classmethod
def from_steno(cls, steno):
    return int.__new__(cls._class, cls._helper.stroke_from_steno(steno))
```

Each steno key of the active system is assigned one bit, in steno order. This single
representation choice ripples pleasantly through the codebase: stroke equality is
integer equality, "does this stroke contain the `-G` key" is a bitwise test
(`suffix_stroke in stroke`), and "remove the suffix key from the chord" is arithmetic
(`strokes[-1] - suffix_stroke` — both used by the translator's suffix lookup,
`plover/translation.py:415`). Sorting strokes into steno order is sorting integers.

A `Stroke` knows its steno-notation form via `.rtfcre` (the historical attribute
name — see §1.1), its key list via
`.steno_keys`, and whether it is the system's undo chord via `.is_correction`
(`plover/steno.py:100`, an integer comparison against `UNDO_STROKE`). Class-level
helpers `normalize_steno` / `normalize_stroke` canonicalize user-written steno
(`"KAT/HROG"` → `("KAT", "HROG")`); dictionaries rely on these to make `"TKOG"` and
malformed-but-recoverable variants compare equal. Chapter 3 dissects the bit layout,
number-key handling, and the curious `cls._class` self-subclassing seen above.

### Machine: a state machine that emits key lists

Every input device driver derives from `StenotypeBase` (`plover/machine/base.py:29`).
The contract is small: `start_capture()` / `stop_capture()`, two observer lists, and a
four-state lifecycle —

```python
# plover/machine/base.py:20 (trimmed)
STATE_STOPPED = _("stopped")
STATE_INITIALIZING = _("initializing")
STATE_RUNNING = _("connected")
STATE_ERROR = _("disconnected")
```

— reported through `add_state_callback`. (Recall from §1.7 that these "constants" are
*localized strings*.) Strokes are reported through `add_stroke_callback` as plain key
lists; before notifying, the base class passes physical key names through the
user-configurable `Keymap` (`_notify_keys`, `plover/machine/base.py:93`), so by the
time the engine sees anything, device-specific names are gone.

Most real machines are `ThreadedStenotypeBase` subclasses: a `threading.Thread` with a
`finished` event, whose `run()` loop does blocking I/O against a serial port, HID
device, or keyboard hook. **Stroke and state callbacks therefore fire on the machine's
own thread** — the origin of the engine's thread-bouncing machinery in §2.3.

### Translation and Translator: the revising state machine

A `Translation` (`plover/translation.py:87`) binds an outline to its dictionary value:

```python
# plover/translation.py:112 (trimmed)
def __init__(self, outline, translation):
    self.strokes = outline
    self.rtfcre = tuple(s.rtfcre for s in outline)
    self.english = translation        # None if the outline isn't in any dictionary
    self.replaced = []                # translations this one displaced
    self.formatting = []              # filled in later by the formatter
```

`replaced` is the undo system in embryo: when `KAT/HROG` displaces `KAT`, the new
translation records the old one, so undoing it can restore what was there before. The
`Translator` (`plover/translation.py:167`) maintains a length-limited history of
emitted translations and, for each incoming stroke, greedily searches for the longest
dictionary match ending at that stroke — possibly *replacing* recent translations — then
emits an `(undo, do, prev)` triple to its listeners. The greedy search, suffix-key
folding, and the empty `PREFIX_STROKE` trick are Chapter 6 material; for now the
architectural point is that **the translator owns all undo state**, packaged in a
`_State` object that the engine can swap in and out wholesale (used to preserve your
history while output is toggled off, §2.9).

### Formatter: translations to output deltas

The `Formatter` (`plover/formatting.py:317`) is the interpreter for Plover's dictionary
mini-language — everything inside `{...}` braces: `{^}` attach, `{-|}` capitalize,
`{#ctrl(z)}` key combos, `{PLOVER:...}` commands, case modes, currency, and so on. Its
docstring states the architectural contract plainly: *"Other than setting the output,
the formatter class is stateless."* All sticky state (pending capitalization, attach
flags, mode) is stored **on the translations themselves** (`t.formatting`), which is
what makes undo workable — restoring old translations restores their formatting state.

Output goes through a four-function namedtuple:

```python
# plover/formatting.py:339
output_type = namedtuple(
    "output",
    ["send_backspaces", "send_string", "send_key_combination", "send_engine_command"],
)
```

The engine plugs its own `_send_*` methods into this; the formatter's `OutputHelper`
diffs old against new actions and calls the minimal sequence of operations. Chapter 7
covers the atom/meta grammar and the delta algorithm.

### Output: four verbs against the OS

The terminal interface is `Output` (`plover/output/__init__.py:1`): `send_backspaces`,
`send_string`, `send_key_combination`, `set_key_press_delay`. Each platform implements
it in `plover/oslayer/<platform>/keyboardcontrol*.py` on top of whatever the OS
provides (XTEST, `uinput`, `SendInput`, Quartz events). The narrowness of this
interface is deliberate: everything above it is portable, everything below it is a
per-OS swamp (Chapters 9–10).

## 2.3 The StenoEngine: one queue, one lock, one thread

`StenoEngine` (`plover/engine.py:125`) is the orchestrator. Its constructor wires the
pipeline together explicitly — this is the architecture in eight lines:

```python
# plover/engine.py:183 (trimmed)
self._formatter = Formatter()
self._formatter.set_output(
    Formatter.output_type(
        self._send_backspaces,
        self._send_string,
        self._send_key_combination,
        self._send_engine_command,
    )
)
self._formatter.add_listener(self._on_translated)
self._translator = Translator()
self._translator.add_listener(log.translation)
self._translator.add_listener(self._formatter.format)
```

Machine → translator → formatter → keyboard emulation, with the engine inserting itself
at each seam to fire hooks and enforce policy (is output enabled? is this a command?).

### The consumer loop

The engine runs an *event-loop-shaped* design without any framework: a `queue.Queue` of
`(func, args, kwargs)` thunks, consumed by one dedicated thread:

```python
# plover/engine.py:229
def run(self) -> None:
    """Starts the steno engine, translating any strokes that are input."""
    while True:
        func, args, kwargs = self._queue.get()
        try:
            with self._lock:
                if func(*args, **kwargs):
                    break
        except Exception:
            log.error("engine %s failed", func.__name__[1:], exc_info=True)
```

Three properties of this loop are load-bearing:

1. **Every queued operation runs under `self._lock`** (an `RLock`). The lock is what
   makes the engine's *synchronous* public API (lookups, config reads) safe to call
   from other threads.
2. **A truthy return value terminates the engine.** Exactly one queued function returns
   `True`: `_quit` (`plover/engine.py:409`). This is the only way the loop ends.
3. **Exceptions are logged, never propagated.** A crashing stroke handler does not kill
   the engine thread.

### Getting onto the engine thread

Work arrives from many threads — machine threads, the IPC controller thread, the Qt
main thread. The funnel is `_same_thread_hook`:

```python
# plover/engine.py:223
def _same_thread_hook(self, func, *args, **kwargs):
    if self._in_engine_thread():
        func(*args, **kwargs)
    else:
        self._queue.put((func, args, kwargs))
```

`_in_engine_thread()` is abstract (`plover/engine.py:213` raises
`NotImplementedError`) because **`StenoEngine` itself doesn't own a thread** — it is
always paired with a concrete threading flavor by multiple inheritance:

- `plover.gui_qt.engine.Engine(StenoEngine, QThread)` — the GUI runs the engine loop
  inside a `QThread`; `_in_engine_thread` compares `self.currentThread()` to `self`
  (`plover/gui_qt/engine.py:44`).
- `plover.gui_none.engine.Engine(StenoEngine, Thread)` — same idea with a plain
  `threading.Thread` (`plover/gui_none/engine.py:8`).
- Tests instantiate fake engines that run everything inline.

Machine callbacks use the funnel immediately on arrival:

```python
# plover/engine.py:430
def _machine_state_callback(self, machine_state):
    self._same_thread_hook(self._on_machine_state_changed, machine_state)

def _machine_stroke_callback(self, steno_keys):
    self._same_thread_hook(self._on_stroked, steno_keys)
```

So a stroke's full journey across threads looks like this:

```mermaid
sequenceDiagram
    participant MT as machine thread
    participant Q as engine._queue
    participant ET as engine thread (run loop)
    participant TR as Translator
    participant FM as Formatter
    participant KE as KeyboardEmulation
    participant GUI as Qt main thread

    MT->>Q: put((_on_stroked, ['H-','R-','O-','-G']))
    ET->>Q: get()
    activate ET
    note over ET: with self._lock
    ET->>TR: translate(Stroke('HROG'))
    TR->>FM: format(undo=[cat], do=[catalog], prev)
    FM->>ET: send_backspaces(3), send_string('catalog')
    ET->>KE: synthetic key events
    ET--)GUI: hooks re-emitted as queued Qt signals
    deactivate ET
```

Note that **keyboard emulation happens on the engine thread**, synchronously inside
stroke processing. A slow or blocked emulation backend (a wedged X server, a modal
permission prompt on macOS) stalls the whole pipeline — a recurring theme in
platform-bug archaeology.

For calls *from* other threads that need a result back (dictionary lookups for the
lookup window, config reads), the engine doesn't queue — it locks. The `with_lock`
decorator (`plover/engine.py:115`) wraps a method in `with self:`, and the engine's
`__enter__`/`__exit__` delegate to the `RLock` (`plover/engine.py:206`). Skim
`engine.py` and you'll see the split clearly: *mutations* go through
`_same_thread_hook` (e.g. the `config` setter, `plover/engine.py:564`), *reads* take
the lock directly (e.g. `lookup`, `plover/engine.py:620`). One deliberate exception:

```python
# plover/engine.py:601 (trimmed)
def quit(self, code: int = 0) -> None:
    # We need to go through the queue, even when already called
    # from the engine thread so _quit's return code does break
    # the thread out of its main loop.
    self._queue.put((self._quit, (code,), {}))
```

`quit()` *always* queues — if it ran `_quit` inline from the engine thread, the `True`
return value would be swallowed by the caller instead of reaching the `run()` loop.
`restart()` is simply `quit(-1)`; we'll see who interprets `-1` in §2.7.

## 2.4 Hooks: the engine's event bus

Outbound notification is a flat, string-keyed observer registry. The complete hook
vocabulary is declared in one place:

```python
# plover/engine.py:155 (trimmed)
HOOKS: List[str] = """
stroked translated machine_state_changed output_changed config_changed
dictionaries_loaded dictionary_state_changed
send_string send_backspaces send_key_combination
add_translation focus configure lookup suggestions quit
""".split()
```

(The real source lists them one per line.) `hook_connect(hook, callback)` appends to a
list; `_trigger_hook` calls each callback, isolating failures:

```python
# plover/engine.py:759
def _trigger_hook(self, hook, *args, **kwargs):
    for callback in self._hooks[hook]:
        try:
            callback(*args, **kwargs)
        except Exception:
            log.error("hook %r callback %r failed", hook, callback, exc_info=True)
```

The hooks fall into three families:

| Family | Hooks | Typical consumers |
|---|---|---|
| Pipeline events | `stroked`, `translated`, `send_*` | paper tape, suggestions, stroke display |
| State changes | `machine_state_changed`, `output_changed`, `config_changed`, `dictionaries_loaded`, `dictionary_state_changed`, `quit` | main window, tray icon, dictionary UI |
| UI requests | `add_translation`, `focus`, `configure`, `lookup`, `suggestions` | main window (these are *commands asking the GUI to open something*, fired by `{PLOVER:...}` strokes or a second Plover instance) |

**Hook callbacks run on the engine thread, while the engine lock is held.** That makes
direct hook consumption unsuitable for GUI code, and the Qt engine subclass exists
almost entirely to solve this: it declares one Qt `Signal` per hook and connects every
hook to the matching signal's `emit` at construction
(`plover/gui_qt/engine.py:35`–`46`). Because cross-thread Qt signal emission is a
queued, thread-safe operation, GUI widgets connect to `engine.signal_stroked` & co. and
receive events safely on the main thread. The convention is mechanical:
hook `foo` ↔ `signal_foo` ↔ `engine.signal_connect("foo", cb)`.

Extensions (background plugins like the `plover_engine_server` websocket bridge)
receive the engine object itself and may use either interface, but anything touching Qt
widgets must go through signals.

## 2.5 Everything is a plugin

Plover's registry (`plover/registry.py`) is small enough to read in one sitting, and it
is the keystone of the project's extensibility story. Ten plugin types exist:

```python
# plover/registry.py:24
PLUGIN_TYPES = (
    "command", "dictionary", "extension", "gui",
    "gui.qt.machine_option", "gui.qt.tool",
    "machine", "macro", "meta", "system",
)
```

| Type | Contract | Built-in examples (all in `setup.cfg:66`) |
|---|---|---|
| `machine` | `StenotypeBase` subclass | Keyboard, Gemini PR, Stentura, TX Bolt, ProCAT, Passport, Plover HID |
| `dictionary` | `StenoDictionary` subclass | `json`, `rtf` |
| `system` | module with `KEYS`, `NUMBERS`, … | `English Stenotype` |
| `macro` | `fn(translator, stroke, cmdline)` | `undo`, `repeat_last_stroke`, `retro_*` |
| `meta` | `fn(ctx, cmdline) -> action` | `case`, `attach`, `glue`, `key_combo`, `mode`, … |
| `command` | `fn(engine, cmdline)` | `set_config` |
| `extension` | class with `start()`/`stop()`, gets engine | (third-party only) |
| `gui` | module with `main(config, controller)` | `qt`, `none` |
| `gui.qt.tool` | `Tool` widget subclass | paper tape, lookup, suggestions, plugins manager, add translation |
| `gui.qt.machine_option` | options widget for a machine | serial / keyboard / HID option panes |

At startup, `registry.update()` (`plover/registry.py:82`) sweeps
`importlib.metadata.entry_points()` for each group `plover.<type>` — *plus* the
platform-scoped variant `plover.<platform>.<type>`, allowing a plugin distribution to
register, say, a Linux-only machine. Two filters apply: if no `plover.gui` entry point
named `qt` exists (a headless install without the `gui_qt` extra), all `gui.qt.*`
plugin types and any entry point declaring the `gui_qt` extra are skipped.

Because built-ins go through the same mechanism, **the engine never special-cases its
own code**: `engine._update` fetches the configured machine with
`registry.get_plugin("machine", machine_params.type).obj`
(`plover/engine.py:332`), the translator resolves macros with
`registry.get_plugin("macro", macro.name).obj` (`plover/translation.py:321`), and the
formatter resolves metas the same way. The price is indirection — "go to definition"
dead-ends at the registry, and you must grep `setup.cfg` to find implementations. The
payoff is that the plugin ecosystem (hundreds of third-party packages) gets exactly the
same power as the core. Chapter 12 covers loading order, error suppression, and the
plugins-manager UI.

Plugin names are looked up case-insensitively (`register_plugin` lowercases keys,
`plover/registry.py:46`), and `registry` itself is a process-wide singleton instantiated
at module import (`plover/registry.py:105`).

## 2.6 Steno systems: pluggable layouts via module mutation

A **system** defines the key layout and language rules: the key list, number mappings,
suffix keys, the undo stroke, orthography rules, default dictionaries, and per-machine
default keymaps. The default is `plover/system/english_stenotype.py`, a *data-only
module* — no classes, just uppercase constants.

The surprising part is how a system becomes active. `plover.system` is a module whose
globals are **rewritten in place**:

```python
# plover/system/__init__.py:74 (trimmed)
def setup(system_name):
    system_symbols = {}
    system_mod = registry.get_plugin("system", system_name).obj
    for symbol, init in _EXPORTS.items():
        system_symbols[symbol] = init(system_mod)
    system_symbols["NAME"] = system_name
    globals().update(system_symbols)
    Stroke.setup(...)
```

After `setup("English Stenotype")`, code anywhere may read `system.KEYS`,
`system.SUFFIX_KEYS`, `system.ORTHOGRAPHY_RULES` (regexes are pre-compiled by the
`_EXPORTS` table), etc. This is global mutable state, with the consequences you'd
expect — and two rules every maintainer must follow:

1. **Never cache `system.*` values across calls.** The user can switch systems at
   runtime (`engine._update` calls `system.setup` when `system_name` changes,
   `plover/engine.py:309`); modules that read the globals lazily (as the translator
   does with `system.SUFFIX_KEYS`, `plover/translation.py:313`) stay correct, modules
   that snapshot them at import would not.
2. **`Stroke` is re-setup along with the system.** `Stroke.setup` re-derives the bit
   layout for the new key set — and creates a *fresh subclass* for the new
   configuration (`cls._class = type(cls.__name__, (cls,), ...)`,
   `plover/steno.py:45`), so `Stroke` instances created under the old system keep their
   old semantics instead of being silently reinterpreted. Chapter 3 examines this
   trick in detail.

`system.NAME` starts as `None` (`plover/system/__init__.py:90`): nothing works until
the engine's first `_update` performs the initial `setup`, an ordering dependency that
occasionally bites test authors (the test suite's `conftest.py` handles it).

## 2.7 Startup: from `plover` to a running engine

The console script `plover` (declared in `setup.cfg:68`) resolves to
`plover.scripts.main:main` (`plover/scripts/main.py:39`). Its job, in order:

```mermaid
flowchart TD
    A["parse args (--gui, --log-level, -s/--script)"] --> B["log.setup_platform_handler()"]
    B --> C["registry.update() - discover all plugins"]
    C --> D{"-s script given?"}
    D -->|yes| E["exec another console script in-process, then os._exit"]
    D -->|no| F["pick GUI plugin: qt(+1) > others(0) > none(-1)"]
    F --> G["Controller(): bind single-instance socket"]
    G --> H{"is_owner?"}
    H -->|yes| I["init_config_dir(); log.setup_logfile(); Config(CONFIG_FILE)"]
    I --> J["code = gui.main(config, controller)"]
    H -->|no| K["send 'focus' to running instance"]
    K -->|connection refused| L["force_cleanup stale socket; code = -1 (restart)"]
    J --> M{"code == -1?"}
    L --> M
    M -->|yes| N["os.execv(self) - restart in place"]
    M -->|no| O["os._exit(code)"]
```

Several pieces deserve a closer look.

**GUI selection is a priority sort, not a hard-coded choice.** With no `--gui` flag,
plugins are ranked `{"qt": 1, "none": -1}` with unknown GUIs at 0
(`plover/scripts/main.py:76`) — so a third-party GUI plugin outranks `none` but not
`qt` unless the user asks for it. The chosen GUI module's `main(config, controller)` is
then responsible for constructing the concrete engine class (§2.3) and running the
process's main loop: `gui_qt.main` builds a `QApplication` and a `MainWindow` around
`Engine(config, controller, KeyboardEmulation())` (`plover/gui_qt/main.py:117`),
while `gui_none.main` just starts the engine and waits on a quit event
(`plover/gui_none/main.py:12`).

**`-s/--script` turns Plover into a launcher.** In frozen distributions (AppImage,
Windows installer, macOS app), there is no usable `pip` or `plover_plugins` on `PATH`;
`plover -s plover_plugins install foo` looks up any installed `console_scripts` entry
point by name and runs it in-process (`plover/scripts/main.py:90`–`135`), giving the
bundled environment a CLI multiplexer.

**Single instance via the `Controller`.** `plover.oslayer.controller.Controller`
(`plover/oslayer/controller.py:11`) wraps `multiprocessing.connection`: a named pipe
`\\.\pipe\plover` on Windows, a Unix socket `<tempdir>/plover_socket` elsewhere, with a
fixed authkey. Whoever successfully binds the listener `is_owner`; a second invocation
fails to bind (`EADDRINUSE` / `PermissionError`) and instead *sends the running
instance a `focus` command*, raising its window — so double-launching Plover focuses it
rather than erroring. If the connection is refused, the previous instance is presumed
dead: the stale socket is unlinked (`force_cleanup`) and the new process restarts
itself.

Once the engine starts, the controller's listener thread feeds inbound messages into
the engine queue:

```python
# plover/engine.py:240
def _on_control_message(self, msg):
    if msg[0] == "command":
        self._same_thread_hook(self._execute_engine_command, *msg[1:], force=True)
```

This is the transport behind the `plover_send_command` CLI (Chapter 14): any shell
script can drive a running Plover (`plover_send_command lookup`, `... toggle`).

**Restart is `exec`, not loop.** When `gui.main` returns `-1` (from
`engine.restart()`, used after e.g. plugin installs), `main` re-executes its own
command line with `os.execv` — or `subprocess.Popen` on Windows, working around a
CPython bug with `execv` on that platform (`plover/scripts/main.py:174`–`187`). Exits
go through `os._exit(code)` after *manually* running `atexit` handlers
(`plover/scripts/main.py:173`) — a hard exit that skips interpreter teardown, chosen
historically to avoid hangs from non-daemon threads (a wedged machine thread cannot
block quitting).

Finally, engine startup proper: `gui.main` calls `engine.load_config()` (falling back
to defaults on a corrupt file) and `engine.start()`, which queues `_start`
(`plover/engine.py:253`):

```python
def _start(self):
    self._set_output(self._config["auto_start"])
    self._update(full=True)
    self._controller.start(self._on_control_message)
```

`_update(full=True)` is the same reconciliation routine used for every later config
change — startup is just "reconcile from nothing" (§2.9).

## 2.8 The OS layer and platform dispatch

`plover/oslayer/config.py` computes the platform tag once, from `sys.platform`:
`"mac"`, `"linux"`, `"win"`, `"bsd"`, or `None`. Everything else keys off this
`PLATFORM` constant.

The clever bit is in the package `__init__` (`plover/oslayer/__init__.py:13`):

```python
PLATFORM_PACKAGE = {
    "bsd": "linux",
    "linux": "linux",
    "mac": "osx",
    "win": "windows",
}

def _add_platform_package_to_path():
    platform_package = PLATFORM_PACKAGE.get(PLATFORM)
    ...
    __path__.insert(0, os.path.join(__path__[0], platform_package))
```

By prepending the platform subdirectory to the package's `__path__`, an import like
`from plover.oslayer.keyboardcontrol import KeyboardEmulation` resolves to
`plover/oslayer/linux/keyboardcontrol.py` on Linux and
`plover/oslayer/windows/keyboardcontrol.py` on Windows — **no conditional imports
anywhere in calling code**. Each platform subpackage provides the same module surface
(`keyboardcontrol`, `log`, `serial`, `wmctrl`, `i18n`), making the platform swap
invisible. BSD rides on the Linux implementation. The cost: static analyzers can't
resolve these imports, and a module missing from one platform's directory becomes an
`ImportError` at runtime only on that platform — Chapter 10 lists the required surface.

`oslayer/config.py` also implements **portable mode**: if a `plover.cfg` exists in the
program's working directory (or, for a macOS app bundle, next to the `.app`), that
directory becomes `CONFIG_DIR` and all state lives there — built for running Plover off
a USB stick. Otherwise the config directory is resolved through `appdirs`, *preferring
an existing* `user_config_dir` or `user_data_dir` before defaulting to the former
(`plover/oslayer/config.py:36`–`50`) — a both-ways-compatible dance resulting from a
historical migration between the two locations.

## 2.9 Configuration flows and the `_update` reconciler

The engine treats configuration the way modern infra tools treat manifests: there is
one routine, `StenoEngine._update` (`plover/engine.py:275`), that diffs desired state
against current state and applies the difference. It is called with `full=True` at
startup and with a partial `config_update` dict whenever anything changes (the `config`
property setter, `reset_machine`, the `set_config` command, the GUI's options dialog
— all funnel here, on the engine thread).

Its responsibilities, in source order:

1. Apply the update to the `Config` object; compute the *effective* changed subset;
   persist to disk if anything changed.
2. Reconfigure logging (stroke/translation log files and toggles).
3. Push formatter options (space placement, start attached/capitalized), translator
   undo depth, and key-press delay into the respective components. (Plus one wart: a
   `hasattr(self._keyboard_emulation, "_update_layout")` duck-type check to forward the
   keyboard-layout option to the Linux uinput backend only, `plover/engine.py:306`.)
4. Switch the steno system if `system_name` changed (§2.6).
5. Reconcile the machine: if the machine *type or options* changed, tear down the old
   instance and instantiate the new one from the registry; if only the *keymap*
   changed, just `set_keymap` — avoiding a disruptive device reconnect
   (`plover/engine.py:313`–`348`).
6. Diff `enabled_extensions` against running extensions; stop the removed, start the
   added.
7. Fire the `config_changed` hook with the changed subset.
8. Reconcile the dictionary stack: recreate missing default dictionaries
   (`copy_default_dictionaries`, e.g. after a user deletes one), drop outdated loader
   entries, then (re)load everything via `DictionaryLoadingManager`.

That last step shows the only other concurrency in the core: each dictionary loads on
its **own short-lived thread** (`DictionaryLoadingOperation` starts a thread in its
constructor, `plover/dictionary/loading_manager.py:70`), with timestamp-based reload
avoidance, and `load()` joins them all — parallel I/O with a synchronous API. Failures
become `ErroredDictionary` placeholders (`plover/engine.py:69`) that stay in the stack,
disabled, so the GUI can show *which* file failed and why instead of silently dropping
it.

### Output enable/disable and engine commands

"Output" (steno mode) is the master switch — the tray icon's red/green state. Two
details make it more interesting than a boolean:

```python
# plover/engine.py:418 (trimmed)
def _set_output(self, enabled):
    self._is_running = enabled
    if enabled:
        self._translator.set_state(self._running_state)
    else:
        self._translator.clear_state()
    if self._machine is not None:
        self._machine.set_suppression(enabled)
    self._trigger_hook("output_changed", enabled)
```

First, the translator's state object is *swapped, not discarded*: `_running_state`
keeps your stroke history while output is off, so resuming restores undo context — but
the active state while disabled is empty, so test strokes don't pollute history.
Second, `set_suppression` matters only for the keyboard machine: when output is off,
your keyboard must work normally (events pass through); when on, Plover swallows them.

Engine commands (`{PLOVER:...}` in dictionary entries) arrive via the formatter's
`send_engine_command` output function. The routing in `_consume_engine_command`
(`plover/engine.py:444`) implements a two-tier permission model: `resume`, `toggle`,
and `quit` always work — otherwise you could never turn output back on by stroke — while
everything else (`suspend`, the UI-opening commands, and registry-resolved `command`
plugins) requires output to be enabled (or `force=True`, used for commands arriving
over IPC). And one last subtlety for the keyboard machine:

```python
# plover/engine.py:510 (trimmed)
def _send_engine_command(self, command):
    suppress = not self._is_running
    suppress &= self._consume_engine_command(command)
    if suppress:
        self._machine.suppress_last_stroke(self._keyboard_emulation.send_backspaces)
```

If output was *off*, the keys you pressed to stroke `{PLOVER:RESUME}` were **not
suppressed** — they leaked into the focused application as garbage characters.
`suppress_last_stroke` erases them after the fact with backspaces. A small method, a
very characteristic Plover problem.

## 2.10 The threading model, summarized

All of the above reduces to a table worth memorizing:

| Thread | Created by | Runs | Talks to the engine via |
|---|---|---|---|
| **Engine thread** | GUI plugin (`QThread` / `Thread` subclass) | `StenoEngine.run()` loop: translation, formatting, output, hooks, config updates | is the engine |
| **Machine thread(s)** | machine's `start_capture` | device I/O loop | `_same_thread_hook` (queue) |
| **Controller thread** | `Controller.start` | accepts IPC connections | `_same_thread_hook` (queue) |
| **Qt main thread** | `QApplication` | all widgets; receives hook events as queued signals | public API: locked reads, queued mutations |
| **Dictionary loader threads** | `DictionaryLoadingOperation.__init__` | parse one dictionary file each | joined by `_update` on the engine thread |

And the invariants — the rules that, when broken, produce the bugs that take a week to
find:

1. **Engine state is touched only on the engine thread or under the engine lock.**
   New public API must follow the existing pattern: reads `@with_lock`, mutations
   `_same_thread_hook`.
2. **Hook callbacks run on the engine thread with the lock held.** They must be fast,
   must not block on the GUI, and must not wait on anything that needs the engine
   lock from another thread. GUI consumers go through Qt signals, never raw hooks.
3. **Machine callbacks may fire at any moment on a foreign thread** — including during
   machine teardown. The engine never calls machine internals from hook context, and
   machines never call engine internals directly.
4. **Keyboard emulation is synchronous on the engine thread.** Anything slow inside
   `send_string`/`send_key_combination` stalls stroking globally.
5. **`quit` must go through the queue** (see §2.3); engine termination is the queued
   thunk returning `True`, nothing else.
6. **`plover.system` globals and `Stroke`'s class configuration change at runtime.**
   Read them fresh; never cache across strokes.

## 2.11 Where to go from here

The next six chapters walk the pipeline in data-flow order, each owning the invariants
of one stage: strokes and systems (3), machines (4), dictionaries (5), translation (6),
formatting (7), and the engine itself (8) — by which point every line of
`plover/engine.py` quoted above will have its full context. Part III then descends
into the platform code that this chapter deliberately treated as a black box, and Part
IV climbs up into the GUI and the application shell around the engine.

---
# Chapter 3 — Strokes and Steno Systems

Everything in Plover ultimately operates on two data types this chapter owns: the
**steno system** — the declarative description of a steno layout and its language rules —
and the **`Stroke`** — the runtime value representing one chord under the active system.
They are two halves of one mechanism: the system supplies the configuration, the stroke
class is reconfigured from it. We cover the system contract first, then descend into
`plover_stroke`'s integer representation, normalization rules, and the subtle
class-swapping trick that makes runtime system switching safe.

## 3.1 The system contract

A system plugin is **a module, not a class** — a bag of uppercase constants. The
authoritative list of what a system must export is the `_EXPORTS` table that
`plover.system.setup` uses to harvest it (`plover/system/__init__.py:47`):

```python
_EXPORTS = {
    "KEYS": lambda mod: mod.KEYS,
    "KEY_ORDER": lambda mod: _key_order(mod.KEYS, mod.NUMBERS),
    "NUMBER_KEY": lambda mod: mod.NUMBER_KEY,
    "NUMBERS": lambda mod: dict(mod.NUMBERS),
    "FERAL_NUMBER_KEY": lambda mod: getattr(mod, "FERAL_NUMBER_KEY", False),
    "SUFFIX_KEYS": lambda mod: _suffix_keys(mod.SUFFIX_KEYS),
    "UNDO_STROKE_STENO": lambda mod: mod.UNDO_STROKE_STENO,
    "IMPLICIT_HYPHEN_KEYS": lambda mod: set(mod.IMPLICIT_HYPHEN_KEYS),
    "IMPLICIT_HYPHENS": lambda mod: {
        key.replace("-", "") for key in mod.IMPLICIT_HYPHEN_KEYS
    },
    "ORTHOGRAPHY_WORDS": lambda mod: _load_wordlist(
        mod.ORTHOGRAPHY_WORDLIST, mod.DICTIONARIES_ROOT
    ),
    "ORTHOGRAPHY_RULES": lambda mod: [
        (re.compile(pattern, re.IGNORECASE), replacement)
        for pattern, replacement in mod.ORTHOGRAPHY_RULES
    ],
    "ORTHOGRAPHY_RULES_ALIASES": lambda mod: dict(mod.ORTHOGRAPHY_RULES_ALIASES),
    "KEYMAPS": lambda mod: mod.KEYMAPS,
    "DICTIONARIES_ROOT": lambda mod: mod.DICTIONARIES_ROOT,
    "DEFAULT_DICTIONARIES": lambda mod: mod.DEFAULT_DICTIONARIES,
}
```

Note the design: each entry is a *transformer*, not a passthrough. The system author
writes plain data; `setup` derives the runtime forms — regexes get compiled (case-
insensitive), the wordlist file is loaded and parsed, `KEY_ORDER` is computed, sets are
materialized. A system module is therefore cheap to import and validate, and all
derived state is rebuilt consistently on every system switch. Walking the exports:

| Export | Meaning | English Stenotype value |
|---|---|---|
| `KEYS` | the key names, **in steno order**; this single tuple defines the system's geometry | `("#", "S-", "T-", …, "-D", "-Z")` — 23 keys |
| `KEY_ORDER` | derived `{key: index}`, *including number aliases* (`"1-"` shares `S-`'s index) | `{"#": 0, "S-": 1, "1-": 1, …}` |
| `NUMBER_KEY` | the modifier key that turns letters into digits; may be `None` for numberless systems | `"#"` |
| `NUMBERS` | `{letter key: digit key}` | `{"S-": "1-", "T-": "2-", …, "-T": "-9"}` |
| `FERAL_NUMBER_KEY` | accept `#` *anywhere* in written steno (`4#6`, `45#`), per the RTF/CRE dictionary spec's rule that "the number sign may be anywhere within the stroke" (quoted at `plover/system/english_stenotype.py:32`) | `True` |
| `SUFFIX_KEYS` | keys that may carry an implicit suffix entry (folded into the previous word by the translator, Chapter 6) | `("-Z", "-D", "-S", "-G")` |
| `UNDO_STROKE_STENO` | the chord that means "undo" when it has no dictionary entry | `"*"` |
| `IMPLICIT_HYPHEN_KEYS` | keys whose presence makes the side hyphen unnecessary in notation | `("A-", "O-", "-E", "-U", "*")` |
| `IMPLICIT_HYPHENS` | derived: same, hyphens stripped | `{"A", "O", "E", "U", "*"}` |
| `ORTHOGRAPHY_*` | suffix-joining spelling rules + exception wordlist (consumed in Chapter 7) | ~40 regex rules, `american_english_words.txt` |
| `KEYMAPS` | default machine keymaps, keyed by machine name | 7 machines (§4.2) |
| `DICTIONARIES_ROOT` | where default dictionaries live; note the `asset:` scheme (Chapter 11) | `"asset:plover:assets"` |
| `DEFAULT_DICTIONARIES` | dictionary stack created for new users, **top-priority first** | `("user.json", "commands.json", "main.json")` |

Two details worth a maintainer's attention:

- **The wordlist is user-overridable.** `_load_wordlist`
  (`plover/system/__init__.py:11`) searches `CONFIG_DIR` *before* the system's asset
  directory — a user can drop their own `american_english_words.txt` into the config
  directory to tune orthography without touching the install. The file format is
  `word count` pairs separated by whitespace, and duplicate words trip an assertion.
- **`SUFFIX_KEYS` order matters.** `_suffix_keys` only asserts it's a `Sequence`
  (`plover/system/__init__.py:42`) — the deliberate point of that otherwise-trivial
  function is that *order is preserved*, because the translator tries suffixes in
  the listed order and first match wins.

The English Stenotype system is the only one shipped (`setup.cfg:120`), but the plugin
ecosystem provides many others (Italian, Japanese, Korean, Melani, Palantype…) — all
just modules exporting these names, registered under the `plover.system` entry-point
group. There is a Sphinx guide for system authors in `doc/system-dev/`.

### Orthography rules, briefly

The `ORTHOGRAPHY_RULES` deserve one glance now even though their consumer lives in
Chapter 7. Each rule is a regex over the string `"<word> ^ <suffix>"` — the ` ^ ` is a
literal separator standing for the attach operator:

```python
# plover/system/english_stenotype.py:46 (excerpt)
# humble + ly = humbly (*humblely)
(r"^(.+[aeioubmnp])le \^ ly$", r"\1ly"),
# cherry + s = cherries (consonant + y pluralization)
(r"^(.+[bcdfghjklmnpqrstvwxz])y \^ s$", r"\1ies"),
# defer + ed = deferred (consonant doubling)
(r"^(.*(?:[bcdfghjklmnprstvwxyz]|qu)[aeiou])([bcdfgklmnprtvz]) \^ ([aeiouy].*)$",
 r"\1\2\2\3"),
```

This is a pile of hand-curated English-spelling heuristics, ordered (first match
wins), with an alias table (`"able"→"ible"`, `"ability"→"ibility"`) so one rule can
serve both spellings. Treat it as data: fixes here are word-list and regex tweaks,
verified by `test/test_orthography.py`.

## 3.2 `system.setup`: module globals as the active configuration

Chapter 2 (§2.6) introduced the mechanism; here is the part that matters when
debugging: `setup` does **two** things, in order
(`plover/system/__init__.py:74`):

```python
def setup(system_name):
    system_symbols = {}
    system_mod = registry.get_plugin("system", system_name).obj
    for symbol, init in _EXPORTS.items():
        system_symbols[symbol] = init(system_mod)
    system_symbols["NAME"] = system_name
    globals().update(system_symbols)
    Stroke.setup(
        system_symbols["KEYS"],
        system_symbols["IMPLICIT_HYPHEN_KEYS"],
        system_symbols["NUMBER_KEY"],
        system_symbols["NUMBERS"],
        system_symbols["FERAL_NUMBER_KEY"],
        system_symbols["UNDO_STROKE_STENO"],
    )
```

First the module globals are replaced wholesale; then `Stroke` is reconfigured to
match. The two must never diverge: any code path that updates one without the other
(say, a test that monkeypatches `system.KEYS`) produces strokes whose notation doesn't
round-trip. Also note the failure mode: if any `_EXPORTS` lambda raises (bad system
module), `globals()` is *not yet updated* — the old system stays fully active, which is
the right behavior for the engine's config reconciler.

Until the first `setup`, `system.NAME` is `None` and `Stroke` has no key layout —
nothing that touches steno works. The engine guarantees ordering (its `_start` runs a
full `_update`, §2.9), but standalone tools and tests must call
`system.setup("English Stenotype")` themselves; the test suite does this in a fixture.

## 3.3 Inside `Stroke`: an integer with opinions

### The division of labor

The `Stroke` class in `plover/steno.py` is a thin, Plover-specific veneer over
`BaseStroke` from the **`plover_stroke`** package (pinned at 1.1.0 in
`reqs/constraints.txt:36`). That package is itself two layers: a pure-Python
`BaseStroke(int)` class, and `_plover_stroke.StrokeHelper`, a C extension that holds
the configured layout and implements every operation. Plover sees only the Python
surface, but performance-sensitive inner loops (dictionary normalization at load time
touches every entry of a 140k-entry dictionary) bottom out in C.

`BaseStroke` is an `int` subclass where **bit *n* (least-significant first) represents
the *n*-th key of the system in steno order**. For English Stenotype:

```text
bit:   0    1    2    3    4    5    6    7    8    9   10   11   12  ...  22
key:   #    S-   T-   K-   P-   W-   H-   R-   A-   O-   *    -E   -U  ...  -Z
```

So `Stroke.from_steno("KAT")` is the integer with bits 3 (`K-`), 8 (`A-`) and 19
(`-T`) set. Every stroke operation is then trivial arithmetic, and `BaseStroke`
exposes them as operators (`plover_stroke.py:35`–`108`, in the package sdist):

| Operation | Meaning |
|---|---|
| `key in stroke`, `s1 in s2` | containment (bitwise AND) |
| `s1 + s2`, `s1 \| s2` | union of chords |
| `s1 - s2` | remove keys |
| `s1 & s2`, `~s` | intersection / complement |
| `len(s)`, `iter(s)`, `s.keys()` | popcount / keys in steno order |
| `s.first()`, `s.last()` | lowest / highest set key |
| `s.has_digit()`, `s.is_number()` | number-bar handling |
| `s.is_prefix(o)`, `s.is_suffix(o)` | all keys strictly before/after the other's |
| `<`, `>`, `==`, hashing | plain integer comparisons |

This is why the translator's suffix-folding (Chapter 6) reads like algebra:
`suffix_stroke in stroke` tests for the `-G` key, `strokes[-1] - suffix_stroke`
peels it off.

### The per-system subclass trick

Plover's `Stroke.setup` adds a twist on top of `BaseStroke.setup`
(`plover/steno.py:31`):

```python
@classmethod
def setup(cls, keys, implicit_hyphen_keys, number_key, numbers,
          feral_number_key, undo_stroke):
    if number_key is None:
        assert not numbers
        numbers = None
    super().setup(keys, implicit_hyphen_keys, number_key, numbers, feral_number_key)
    cls._class = type(cls.__name__, (cls,), {"_helper": cls._helper})
    cls._class._class = cls._class
    cls._class.PREFIX_STROKE = cls.PREFIX_STROKE = cls.from_integer(0)
    cls._class.UNDO_STROKE = cls.UNDO_STROKE = cls.from_steno(undo_stroke)
```

`BaseStroke.setup` creates a fresh `StrokeHelper` and stores it on the class — which
would mean every existing `Stroke` instance silently changes meaning when the system
switches (instances carry no state beyond their integer value; *all* interpretation
lives in the class-level helper). Plover's version therefore mints a **new dynamic
subclass per setup call**, snapshotting the new helper onto it, and every constructor
(`from_steno`, `from_keys`, `__new__`, …) allocates instances of `cls._class` rather
than `cls`. The result:

- Strokes created *before* a system switch keep their old class → old helper → their
  `rtfcre`/`keys()` still render under the layout they were made with. The translator
  history surviving in `engine._running_state` doesn't get corrupted.
- Strokes created *after* the switch get the new behavior.
- `isinstance(s, Stroke)` remains true for both generations, since each dynamic class
  subclasses the previous chain.

The price is the somewhat mind-bending `cls._class._class = cls._class` line (the
dynamic class must also self-reference so *its* constructors allocate itself), and a
gotcha for the unwary: `Stroke is type(some_stroke)` is **never** true. Compare types
by `isinstance`, never identity.

Two class attributes are pinned at setup and used constantly elsewhere:

- `PREFIX_STROKE` — the *empty* stroke, integer `0`. Dictionary outlines can begin with
  an empty stroke (written `"/PRE"`, normalized to `("", "PRE")`) to mean "only match
  at the start of a word"; the translator prepends `PREFIX_STROKE` when probing for
  those (Chapter 6).
- `UNDO_STROKE` — the system's undo chord; `stroke.is_correction` is the integer
  comparison against it (`plover/steno.py:100`).

### Normalization

Dictionary keys and user input arrive as strings in every imaginable shape;
`normalize_steno` canonicalizes an outline string into a tuple of canonical stroke
strings. The behavior is best shown by examples taken directly from `plover_stroke`'s
own test suite (`test/test_stroke.py` in the package sdist):

| Input | Normalized | Rule illustrated |
|---|---|---|
| `"S-"` | `("S",)` | redundant hyphen dropped for left-only keys |
| `"-ES"` | `("ES",)` | implicit-hyphen key makes the hyphen redundant |
| `"RR"` | `("R-R",)` | both `R`s, no vowel → hyphen *inserted* |
| `"S--T"` | `("S-T",)` | double hyphen collapsed |
| `"T-EFT/G"` | `("TEFT", "-G")` | per-stroke normalization across `/` |
| `"#S"` | `("1",)` | number key folded into digit form |
| `"19"` | `("1-9",)` | digits imply the number key; sides disambiguated |
| `"S46"` | `("14-6",)` | digits present → `S` reinterpreted as `1` |
| `"4#6"` | `("4-6",)`-style | accepted only because `FERAL_NUMBER_KEY` is true |
| `"/PRE"` | `("", "PRE")` | leading empty stroke preserved (prefix outlines) |
| `"TEFT/"` | `ValueError` | trailing/doubled separators are invalid |
| `"SRALD/invalid"` | `ValueError` | unparseable stroke |

Plover wraps these helpers with a `strict` flag (`plover/steno.py:62`–`87`):
dictionaries are loaded with `strict=False`, where an unparseable entry falls back to
a dumb `split("/")` (or, for sort keys, a `b"\x00\x00"`-prefixed UTF-8 encoding that
sorts before all valid steno). This is a deliberate robustness choice: **one bad entry
must not prevent a 140k-entry dictionary from loading**, and tools like the dictionary
editor must be able to display (and sort) the bad entry so the user can fix it.

`steno_to_sort_key` exists for exactly one consumer worth knowing about: the
dictionary editor sorts outlines in *steno order* (by key bits), not alphabetically —
`"ST"` sorts before `"K"` alphabetically but after it stenographically.

Module-level aliases (`plover/steno.py:111`) export `normalize_stroke`,
`normalize_steno` and `steno_to_sort_key` as plain functions — they delegate to
*the current* `Stroke` class, one more reason nothing may cache them across a system
switch. The one remaining public function, `sort_steno_strokes`
(`plover/steno.py:116`), orders suggestion candidates by "fewest strokes, then fewest
keys" — the metric the suggestions window uses for "better" outlines.

## 3.4 Numbers: one key, many spellings

The number bar is the messiest part of steno notation, and the `NUMBERS` machinery is
where the mess is contained. The rules, as implemented by the helper and exercised in
the normalization table above:

1. A stroke *containing* `NUMBER_KEY` renders its `NUMBERS`-mapped keys as digits and
   **omits the `#` itself** when at least one digit is present: `#T-` is written `2`,
   not `#2`. The `#` appears explicitly only when no digit key accompanies it (`"#"`,
   `"#K"`).
2. In *parsing*, any digit implies the number key: `"19"` means `#` + `S-`(as 1) +
   `-T`(as 9), and once digits are in play, remaining letter keys that have digit
   aliases are reinterpreted (`"S46"` → `"14-6"`).
3. `FERAL_NUMBER_KEY` (English: `True`) additionally tolerates an explicit `#` mixed
   *anywhere* into a stroke's spelling (`"4#6"`) — required for compatibility with
   dictionaries exported from professional CAT software, per the RTF/CRE spec note
   quoted in the system module.
4. `KEY_ORDER` maps each digit alias to its letter key's position, so steno order is
   preserved in mixed spellings.

`Stroke.has_digit()` and `Stroke.is_number()` answer the rendering-side questions
("does the number key + a numbered key appear?" / "is it digits only?"). When
something looks wrong with number strokes, the bug is almost never in Plover proper:
reproduce it with `plover_stroke` directly and check that package's tests first.

## 3.5 What the rest of the codebase relies on

A checklist of the invariants this chapter establishes, with their downstream
dependents — the things you must not break when touching systems or strokes:

1. **`KEYS` is in steno order and defines bit positions.** Dictionaries (sort keys),
   the translator (stroke arithmetic), the paper tape (column layout), and keymap
   validation all assume it.
2. **`Stroke` equality/hash is integer-based, and `PREFIX_STROKE`/`UNDO_STROKE` are
   per-system singletons** (`from_integer(0)` compares equal across generations only
   within a system). The translator's undo path does `assert t == ...pop()` on
   translation equality, which reduces to stroke-string equality — stable across
   system switches because `Translation.rtfcre` snapshots strings, not strokes.
3. **`normalize_steno(..., strict=False)` never raises.** Dictionary loading depends
   on it (Chapter 5); changing the fallback changes what malformed entries look like
   in the editor.
4. **System switching = `globals().update` + new `Stroke` subclass.** Nothing may
   cache `system.*` values or the `Stroke._class` chain; compare stroke types with
   `isinstance` only.
5. **`DEFAULT_DICTIONARIES` order is priority order** (first wins): `user.json` over
   `commands.json` over `main.json`. The engine recreates missing defaults from
   `DICTIONARIES_ROOT` (§2.9), so renaming any of these is a compatibility event.

---
# Chapter 4 — The Machine Layer

A "machine" in Plover is anything that produces chords: a real stenotype on a serial
port, a hobbyist board speaking a HID protocol, or your laptop's own keyboard pressed
into service. This chapter covers the base-class hierarchy and its threading contract,
the keymap system that translates physical keys into steno actions, and then walks
every shipped machine driver — ending with the two interesting ones, the keyboard
machine (which must *capture and suppress* OS input) and the Stentura (a full
request/response file-transfer protocol from the MS-DOS era).

## 4.1 The hierarchy and the contract

```mermaid
classDiagram
    class StenotypeBase {
        KEYS_LAYOUT
        ACTIONS
        KEYMAP_MACHINE_TYPE
        keymap
        start_capture()
        stop_capture()
        set_suppression(enabled)
        suppress_last_stroke(send_backspaces)
        add_stroke_callback(cb)
        add_state_callback(cb)
        get_option_info()
    }
    class ThreadedStenotypeBase {
        finished : Event
        run()
    }
    class SerialStenotypeBase {
        SERIAL_PARAMS
        serial_port
        _iter_packets(size)
    }
    StenotypeBase <|-- Keyboard
    StenotypeBase <|-- ThreadedStenotypeBase
    ThreadedStenotypeBase <|-- PloverHid
    ThreadedStenotypeBase <|-- SerialStenotypeBase
    SerialStenotypeBase <|-- GeminiPr
    SerialStenotypeBase <|-- TxBolt
    SerialStenotypeBase <|-- ProCat
    SerialStenotypeBase <|-- Passport
    SerialStenotypeBase <|-- Stentura
```

`StenotypeBase` (`plover/machine/base.py:29`) defines the full surface the engine
relies on. The class-level declarations:

- **`KEYS_LAYOUT`** — a whitespace-separated string of the machine's *physical* key
  names. Despite the careful visual arrangement in every driver, only
  `KEYS_LAYOUT.split()` is ever consumed (`get_keys()`,
  `plover/machine/base.py:140`); the 2-D layout is documentation for humans. These
  names are the *keys* side of the keymap.
- **`ACTIONS`** — extra non-steno actions the machine supports beyond the system's
  keys; only the keyboard uses it (`("arpeggiate",)`).
- **`KEYMAP_MACHINE_TYPE`** — a fallback machine name to borrow a keymap from when the
  system has none for this machine (§4.2).

And the lifecycle: machines are **disposable**. The engine constructs a fresh instance
(passing the machine-specific options dict), registers callbacks, calls
`start_capture()`; on any config change affecting the machine it calls
`stop_capture()` and throws the instance away (§2.9). Drivers can therefore keep
per-connection state in `__init__` without reset logic.

State reporting is a four-state machine, surfaced in the GUI's connection indicator:

```mermaid
stateDiagram-v2
    [*] --> stopped
    stopped --> initializing : start_capture()
    initializing --> connected : _ready()
    initializing --> disconnected : _error()
    connected --> disconnected : I/O failure
    connected --> stopped : stop_capture()
    disconnected --> initializing : reconnect / reset
```

(Remember from §1.7 that the state values are *localized strings* — `STATE_RUNNING`
is `_("connected")`.) Stroke delivery has two helpers that are easy to confuse:

```python
# plover/machine/base.py:88
def _notify(self, steno_keys):
    """Invoke the callback of each subscriber with the given argument."""
    for callback in self.stroke_subscribers:
        callback(steno_keys)

def _notify_keys(self, steno_keys):
    steno_keys = self.keymap.keys_to_actions(steno_keys)
    if steno_keys:
        self._notify(steno_keys)
```

`_notify_keys` takes *physical key names* and applies the keymap; `_notify` takes
*already-mapped steno actions*. Drivers split about evenly: Gemini PR, ProCAT,
Stentura and Passport report raw keys via `_notify_keys`; TX Bolt, Plover HID and the
keyboard apply the keymap themselves (they need per-key knowledge for their chord
logic) and call `_notify`. Either way, what crosses into the engine is a list of
system key names — and an empty post-keymap chord (all keys bound to `no-op`) is
dropped before notification.

`set_suppression` / `suppress_last_stroke` are no-ops for everything except the
keyboard machine (§4.5) — they exist on the base class so the engine can call them
unconditionally.

### Threads and the excepthook trick

`ThreadedStenotypeBase` *is* a `threading.Thread` (the instance, not a member — one
more reason machines are disposable: a `Thread` can only be started once). Its
`start_capture` flips state to `initializing` and starts the thread; subclasses
override `run()` with a blocking I/O loop that polls `self.finished` (an `Event`) to
exit. `stop_capture` sets the event, `join()`s, and reports `stopped`.

Error handling rides on a CPython internal
(`plover/machine/base.py:163`):

```python
def _on_unhandled_exception(self, action):
    super_invoke_excepthook = self._invoke_excepthook

    def invoke_excepthook(self):
        action()
        super_invoke_excepthook(self)

    self._invoke_excepthook = invoke_excepthook
```

`Thread._invoke_excepthook` is the (undocumented) per-thread hook behind
`threading.excepthook` (Python ≥3.8). Wrapping it means *any* uncaught exception in a
machine thread first runs `action` — the base registers `self._error` (UI shows
"disconnected"), and `SerialStenotypeBase` layers `self._handle_disconnect` (close
the port) on top, so the chain on a crash is: close port → report error → default
traceback logging. It's compact and effective, but it is also the kind of code that
breaks on a CPython upgrade — if machine threads ever start dying silently after a
Python bump, look here first.

### Serial plumbing

`SerialStenotypeBase` owns a `serial.Serial` (pyserial) configured from the
machine-options dict — the options are literally `serial.Serial` keyword arguments,
with defaults in `SERIAL_PARAMS` and per-option types declared via `get_option_info`
(`plover/machine/base.py:255`), which the GUI's serial-options widget renders.
`start_capture` opens the port *before* starting the thread, so port errors surface
immediately as `disconnected` rather than asynchronously.

The one piece of real logic is `_iter_packets`
(`plover/machine/base.py:277`), the shared read loop for fixed-size-packet protocols
(Gemini PR, ProCAT). Its docstring records a war story worth keeping: the Toshiba
Bluetooth stack on Windows returns immediately from reads when *any* data is
available, ignoring the timeout — so the loop reconfigures the effective timeout to
`timeout/packet_size`, accumulates partial reads, and only discards an incomplete
packet when a read returns *nothing* (true timeout), not on a short read. Packet
alignment recovery is delegated to the per-protocol framing checks.

## 4.2 Keymaps: keys ↔ actions

`Keymap` (`plover/machine/keymap.py:23`) is the bridge between a machine's physical
key names and the active system's steno keys ("actions"). The module docstring fixes
the vocabulary: a key is *bound* to one action; an action is *mapped* to one or more
keys. Both directions are stored (`_bindings` dict, `_mappings` ordered dict), and
the runtime hot path is `keys_to_actions` (`plover/machine/keymap.py:155`), which
drops `no-op` actions and asserts on unknown keys.

Two pseudo-actions extend the system's key list: **`no-op`** (key is captured —
and, on the keyboard, *suppressed* — but contributes nothing; used to deaden keys
adjacent to the steno block against mis-strokes) and **`arpeggiate`** (keyboard only,
§4.5). Validation in `set_mappings` is deliberately non-fatal: unbound actions,
unknown keys, double-bound keys all produce a single consolidated
`log.warning("Keymap is invalid, behavior undefined…")` rather than an exception —
a user with a half-configured keymap still gets a running Plover.

Where a keymap comes from is a chain of fallbacks, implemented in the config layer
(`plover/config.py:285`, `system_keymap_option`):

1. The user's saved keymap for this (system, machine) pair — stored in the config
   file as JSON, in the compact `[[action, [keys…]], …]` form that `Keymap.__str__`
   emits.
2. Else the system's default: `system.KEYMAPS[machine_type]` — the English system
   ships defaults for seven machines (`plover/system/english_stenotype.py:160`),
   including `"Treal"`, a machine whose *driver* left core long ago (it lives on as a
   plugin) while its keymap stayed: keymaps are data keyed by machine *name*, so
   orphaned entries are harmless.
3. Else the machine's `KEYMAP_MACHINE_TYPE` recursion — ProCAT declares
   `KEYMAP_MACHINE_TYPE = "TX Bolt"` (`plover/machine/procat.py`), so a system that
   only defines a TX Bolt keymap automatically covers ProCAT (their key names
   coincide).
4. Else an empty keymap — and that consolidated warning.

Note the shape of step 2's data: a mapping may bind several physical keys to one
action (`"S-": ("S1-", "S2-")` for Gemini's two S levers; the keyboard maps twelve
number-row keys to `"#"`), which is the whole reason `Keymap` is mappings-first
rather than bindings-first.

## 4.3 The keyboard machine

`Keyboard` (`plover/machine/keyboard.py:19`) is the default machine and the only one
that isn't a thread — its events arrive from the platform's `KeyboardCapture`
(resolved through the oslayer import trick, §2.8), which runs its own capture
mechanism and calls `key_down`/`key_up` callbacks. The abstract capture interface is
tiny (`plover/machine/keyboard_capture/__init__.py`): `start()`, `cancel()`,
`suppress(keys)`, and the two callbacks. Everything hard about it — global key hooks,
event injection filtering — is platform code (Chapters 9–10).

What remains here is the **chord state machine**. The default mode: accumulate keys
while any key is held; when the *last* key comes up, the union of everything pressed
since the chord began is the stroke:

```python
# plover/machine/keyboard.py:133 (trimmed)
def _key_up(self, key):
    self._down_keys.discard(key)
    ...
    if (self._down_keys or not self._stroke_keys or ...):
        return
    ...
    steno_keys = {self._bindings.get(k) for k in self._stroke_keys}
    self._stroke_keys.clear()
    steno_keys -= {None}
    if steno_keys:
        self._notify(steno_keys)
```

Two alternative modes, mutually exclusive (the constructor raises if both are set —
and the options widget greys one out when the other is checked):

- **Arpeggiate** (`arpeggiate=True`): for keyboards without N-key rollover. Keys are
  collected across *multiple* presses and the chord is sent only when the dedicated
  `arpeggiate` key (space, by default binding) participates. Slow, but works on any
  hardware.
- **First-up chord send** (`first_up_chord_send=True`): the stroke fires on the
  *first* key release (taking the currently-down set plus the released key) instead
  of the last, and `_chord_already_sent` suppresses the remaining releases. This
  trades a little chord-overlap tolerance for substantially faster repeat stroking —
  the same option exists in Plover HID (§4.6), where the equivalent logic is done on
  bitmasks.

Suppression is binding-driven: `_update_bindings`
(`plover/machine/keyboard.py:71`) snapshots `keymap.get_bindings()`, converts
`no-op` bindings to `None` (captured-and-dropped), removes the arpeggiate key from
the map entirely when arpeggiate mode is off (so the key *isn't* suppressed and types
normally), and tells the capture layer exactly which keys to swallow — but only while
the engine has output enabled (`set_suppression`, called from
`engine._set_output`). This is also where `suppress_last_stroke` finally connects to
§2.9's loose end: the machine counts key-*down* events per stroke
(`_stroke_key_down_count`), and when the engine determines after the fact that a
stroke was a command typed while output was off, it erases exactly that many leaked
characters with backspaces.

One platform tendril has leaked into this otherwise-portable file: it imports
`DISPLAY_SERVER` from `plover.oslayer.linux.display_server` *unconditionally*
(`plover/machine/keyboard.py:12`) to pass a Wayland-only `keyboard_selection` option
(which physical evdev device to grab) to the capture layer. That import is safe
everywhere only because `display_server.py` is one line of `os.environ.get
("XDG_SESSION_TYPE")` with no Linux-only dependencies — bear it in mind before adding
anything heavier to that module.

## 4.4 The serial protocol gallery

Four of the five serial drivers are small decoders over `SerialStenotypeBase`; they
differ only in framing. In ascending order of trickiness:

**Gemini PR** (`plover/machine/gemini_pr.py`) — fixed six-byte packets; the MSB of
each byte is a framing flag (set on the first byte only), leaving 6×7 = 42 bits, one
per lever, decoded through a 42-entry `STENO_KEY_CHART`. Validation is exactly the
MSB pattern; bad packets are logged and skipped. Note the physical-key vocabulary:
`S1-`/`S2-`, `*1`–`*4`, `#1`–`#C`, plus `Fn`/`pwr`/`res1`/`res2` — which the default
keymap maps onto the system's logical keys (the four `*` levers all bind to `*`, the
extras to `no-op`).

**TX Bolt** (`plover/machine/tx_bolt.py`) — variable-length packets of one to four
bytes; the top two bits of each byte identify which of four key groups it carries,
and bytes arrive in group order. Stroke boundary detection is therefore *ordering-
based*: seeing a group ≤ the previous one means a new stroke began. Because the
protocol is "send only what changed", the driver also flushes the pending stroke on a
0.1 s read timeout (it rewrites the port's settings at thread start for that), and
the machine's periodic zero byte acts as a keepalive flush. This is the only protocol
where a *partial* stroke can sit buffered in the driver.

**ProCAT** (`plover/machine/procat.py`) — four-byte packets, last byte always
`0xFF`, 24 lever bits in the first three bytes (MSB must be 0). Contributed
relatively recently; note it reuses TX Bolt's keymap via `KEYMAP_MACHINE_TYPE`.

**Passport** (`plover/machine/passport.py`) — the odd one out: an *ASCII* protocol at
38400 baud. Packets are `<...>`-terminated; the payload between `/` separators is a
sequence of `(key, shadow)` character pairs where the shadow is a hex "pressure"
digit — `int(shadow, 16) >= 8` counts as pressed. The Passport's physical key names
are bare letters (`S`, `C`, `T`, `K`…, `~`, `!`, `^`, `+`) rather than sided steno
names; its default keymap does all the renaming.

### Stentura: a file-transfer protocol abused for realtime

The Stentura driver (`plover/machine/stentura.py`, 685 lines) is the repository's
best example of protocol archaeology, and its 140-line module docstring (starting
`plover/machine/stentura.py:16`) is required reading before touching it — it
documents, with explicit "Unknown"s and "I'm told"s, a reverse-engineered protocol
("Many thanks to a steno geek for help with the protocol").

The model: the machine is a tiny file server. Requests and responses are CRC-checked
packets (CRC-16, the classic reflected 0x8005 polynomial, table-driven at
`plover/machine/stentura.py:192`) with mod-256 sequence numbers. Strokes accumulate
in a special file `REALTIME.000`; reading it returns *strokes since the last read*.
So the driver's `_loop` (`plover/machine/stentura.py:610`):

1. `OPEN` drive `A`, file `REALTIME.000`.
2. **Read the entire file once and discard it** — the only reliable way to seek to
   "now", per the docstring; on a long-used machine this start-up read is why the
   Stentura takes a moment to reach `connected`.
3. Loop: `READC` (up to 512 bytes), parse each four-byte stroke record
   (`11^#STKP 11WHRAO* 11EUFRPB 11LGTSDZ` — two framing bits per byte, plus `^`, the
   "stenomark" bit nobody has identified), `_notify_keys`, repeat. An empty read just
   loops; the request/response cycle doubles as the keepalive.

Control flow is exception-based: `_StopException` (the `finished` event observed
mid-read), `_TimeoutException` (retry the request, same sequence number logic —
`_send_receive` tolerates mismatched-sequence responses by reading again, and gives
up after three sends with `_ConnectionLostException`), `_ProtocolViolationException`
(corrupt response). All buffers are preallocated 1 KiB `bytearray`s manipulated
through a `memoryview`-based `buffer()` shim kept from the Python 2 port — functional,
but the first thing to modernize if this file is ever touched seriously.

The pure-function decomposition (`_make_request`, `_validate_response`,
`_read_packet`, `_send_receive`, `_read`, `_loop` — all module-level, taking the port
and the stop event as arguments) makes this driver the *most testable* machine:
`test/test_stentura.py` exercises the protocol against a fake port, no hardware
needed. New protocol drivers should copy this shape.

## 4.5 Plover HID

`PloverHid` (`plover/machine/plover_hid.py`) implements the community-designed
**Plover HID** protocol — the modern, configuration-free way hobbyist machines talk
to Plover (originating in dnaq's `plover-machine-hid` plugin, merged into core; the
header documents the lineage). Devices advertise vendor usage page `0xFF50`, usage
`0x4C56` (`"PV"` backwards: "PLoVer"); reports are a report ID byte `0x50` (`'P'`)
followed by a 64-bit big-endian bitmask of up to 64 levers (`STENO_KEY_CHART` names
them: the standard layout plus `X1`–`X26` user-assignable extras, all defaulting to
`no-op` in the system keymap).

Architecturally this is the most concurrent driver in the tree:

- a **scanner thread** re-enumerates HID devices every `device_scan_interval_ms`,
  giving hotplug support — unplugging your machine shows `disconnected`, replugging
  reconnects without touching the GUI (contrast the serial drivers, which require a
  manual reconnect);
- one **reader thread per device** does blocking reads and pushes raw reports onto a
  queue — yes, *multiple simultaneous devices* feed one machine;
- the machine's own `run()` thread consumes the queue and runs the chord logic.

The chord logic mirrors the keyboard machine's modes, implemented on bitmasks:
default mode ORs reports together and fires when the state returns to zero;
`first_up_chord_send` fires on the first cleared bit. Two extras have no keyboard
equivalent: `double_tap_repeat` re-sends the held chord on a timer (press, release,
press-and-hold to autorepeat — the timing is the queue-read timeout doubling as the
repeat tick), and the report queue decouples lever timing from processing.

One workaround to know about: on macOS, `hidapi` opens devices *exclusively* by
default, which would steal the device from other software; a `ctypes` call into the
`hidapi` C library disables that at import time
(`plover/machine/plover_hid.py:25`), pending a proper API upstream
(`cython-hidapi` issue #178). If HID devices misbehave after a dependency bump,
check whether that symbol still exists.

## 4.6 Adding a machine: the checklist

The pieces a new machine driver must touch, in dependency order:

1. **The driver** in `plover/machine/<name>.py`: subclass the right base, declare
   `KEYS_LAYOUT` (physical names), implement the capture loop, call `_notify_keys`
   (raw keys) or `keys_to_actions` + `_notify` (if you need per-key logic), report
   state transitions faithfully — the GUI's indicator is only as honest as your
   `_ready()`/`_error()` calls.
2. **Options**: implement `get_option_info()` (defaults + coercion functions; reuse
   `SerialStenotypeBase`'s if serial). If the options need a custom pane, register a
   `gui.qt.machine_option` plugin (`setup.cfg:79`); serial machines get the standard
   serial widget for free via the `SerialStenotypeBase` mapping there.
3. **Keymaps**: either add a default keymap to the system module's `KEYMAPS` (for
   in-core machines), or set `KEYMAP_MACHINE_TYPE` to piggyback on a compatible one.
   Without either, users start from an empty keymap and a warning.
4. **Registration**: an entry point under `plover.machine` in `setup.cfg` (display
   name = entry point name; the `Plover HID` line at `setup.cfg:93` is indented with
   spaces among tabs — cosmetic, but a reminder this file is hand-maintained).
5. **Tests** in `test/test_<name>.py`: fake the transport (see `test_stentura.py`
   for serial, `test_keyboard.py` for capture-based) and keep protocol decoding in
   pure functions so the fake stays small.

---
# Chapter 5 — Dictionaries

Plover's dictionaries answer one question — *what does this outline mean?* — but they
answer it under awkward constraints: files come from a 1990s court-reporting
interchange format as often as from JSON; the main English dictionary has ~140,000
entries and must load fast; users edit files behind Plover's back; several
dictionaries are active at once with priority semantics; and a single malformed entry
must never take down the stack. This chapter covers the in-memory model
(`StenoDictionary`), the priority stack (`StenoDictionaryCollection`), the format
plugins (JSON and RTF/CRE), and the loading/saving machinery around them.

## 5.1 `StenoDictionary`: a dict with three indexes

A loaded dictionary (`plover/steno_dictionary.py:21`) is a wrapper around a plain
`dict` whose keys are **normalized outline tuples** (`("KAT", "HROG")`) and whose
values are translation strings. Around that core it maintains, incrementally and in
lockstep:

- `reverse` — `{translation: [outlines…]}`, for "how do I stroke X?" queries
  (suggestions, the lookup window);
- `casereverse` — `{translation.lower(): [translations…]}`, mapping a
  case-insensitive form to the *actual spellings* present (note the asymmetry: it
  recovers spellings, not outlines — callers chain it into `reverse`);
- `_longest_key` — the length (in strokes) of the longest outline.

`longest_key` is not a statistic; it is **the translator's search horizon**. The
greedy matcher buffers at most `longest_key` strokes of history (Chapter 6), so this
one integer couples dictionary content to translator behavior and even to undo depth
(`Translator._resize_translations` takes the max of it and the configured undo
levels). Maintaining it on deletion is the one non-trivial bit of bookkeeping: when
the longest entry is removed, a full `max()` rescan happens
(`plover/steno_dictionary.py:157`).

`update()` (bulk load) has a fast path worth knowing about
(`plover/steno_dictionary.py:115`): when the dictionary is empty — i.e. during file
loading — it builds the underlying `dict` in one constructor call and fills the
indexes in a single loop, rather than going through `__setitem__`'s
check-delete-insert dance per entry. With 140k entries, this is the difference that
keeps startup tolerable; don't "simplify" it away.

Mutability is governed by a `readonly` flag computed at load time
(`plover/steno_dictionary.py:63`): a dictionary is read-only if its class says so, if
it came from an `asset:` resource (bundled with a package), or if the file isn't
writable. Every mutator `assert`s on it — the GUI is expected to check first.

### Saving: atomic, and off-thread

`save()` writes to a temp file in the same directory, then `shutil.move`s it over the
original — the standard atomic-replace pattern, packaged as the `resource_update`
context manager (`plover/resource.py:44`). Same-directory matters: it keeps the
rename on one filesystem *and* inherits the directory's permissions.

But notice what `load_dictionary` does to the instance
(`plover/dictionary/base.py:66`):

```python
d = _get_dictionary_class(resource).load(resource)
if not d.readonly and threaded_save:
    d.save = _threaded(_locked(d.save))
```

The bound `save` method is *replaced on the instance* with a wrapper that runs it on
a *new thread*, serialized by a per-instance lock. So every dictionary save in a
running Plover is asynchronous and the engine doesn't stall while 140k entries
re-serialize — at the cost that `save()` returning does **not** mean the file is
written, and a save error surfaces in the log (via `threading.excepthook`), not in
the caller. The module's own TODO calls the structure "odd and awkward"; it is, and
the monkeypatched bound method has confused more than one debugging session — if a
breakpoint in `_save` doesn't fire on the calling thread, this is why.

After a save, `self.timestamp` is refreshed. The timestamp is the *change-detection
token* for the loading manager (§5.4): it is set from the file's mtime at load,
compared on every config reconciliation, and bumped after our own writes so we don't
reload our own saves.

## 5.2 `StenoDictionaryCollection`: the stack

The engine holds one `StenoDictionaryCollection`
(`plover/steno_dictionary.py:173`) — the ordered dictionary stack, **highest priority
first** (index 0 wins; the GUI's dictionary list shows it top-first the same way).
Lookup is a linear scan over enabled dictionaries with two cheap rejections
(outline longer than the collection's `longest_key`, or than the dictionary's own),
returning the first hit.

Three orthogonal mechanisms refine that simple rule, and all three are easy to get
wrong:

**Filters.** A collection-level list of `f(key, value) -> bool` predicates; a lookup
*skips* any entry a filter matches (the entry is treated as nonexistent in *that*
dictionary, so the search continues downward). The engine exposes
`add_dictionary_filter`/`remove_dictionary_filter`, and the flagship user is the
"add translation" dialog: while you're typing in it, a filter hides your in-progress
entry so the preview shows what the outline meant *before*. `raw_lookup` bypasses
filters.

**`{plover:deleted}` tombstones.** `_lookup` (`plover/steno_dictionary.py:208`)
treats a resolved value of `"{plover:deleted}"` (case-insensitive) as "not mapped at
all". Because resolution stops at the *first* dictionary containing the key, a
tombstone in a high-priority writable dictionary *masks* an entry in a read-only one
below it — this is how you "delete" an entry from the bundled `main.json` you cannot
write to. The internal variant `_lookup_keep_deleted` exists precisely so reverse
lookup can see tombstones (below), and `lookup_from_all` keeps them visible for the
dictionary editor.

**Priority-aware reverse lookup.** `reverse_lookup`
(`plover/steno_dictionary.py:260`) must not suggest an outline whose forward meaning
is overridden: for each candidate outline found in dictionary *n*, it checks that no
dictionary *above* `n` maps that outline to something else (or to a tombstone) —
`self._lookup_keep_deleted(k, dicts=self.dicts[:n])` must come back `None`. Without
this, the suggestions window would happily recommend an outline that actually
produces a different word. (Case-insensitive reverse lookup skips this check — it
feeds fuzzy suggestion matching where false positives are tolerable.)

The collection is also path-indexed (`collection["foo.json"]`, iteration yields
paths), which is what the engine's reconciler and the GUI use to correlate config
entries with loaded dictionaries. `first_writable()` backs the default target of the
add-translation flow; with the stock setup that's `user.json` — the reason new
entries land there.

## 5.3 The format plugins

A dictionary *format* is a `StenoDictionary` subclass registered under the
`plover.dictionary` entry-point group, where **the entry-point name is the file
extension** (`setup.cfg:73`): `json = …JsonDictionary`, `rtf = …RtfDictionary`.
Dispatch is nothing more than `splitext(filename)[1]` into a registry lookup
(`plover/dictionary/base.py:17`), so third-party formats (Python `.py`
dictionaries, Excel, SQLite…) are trivially pluggable. Subclasses implement `_load`
and `_save`; everything else is inherited.

Both built-in formats funnel entry keys through `StenoNormalizer`
(`plover/dictionary/helpers.py`) — the `strict=False` story from §3.3 in context-
manager form: invalid steno falls back to `split("/")`, errors are *counted*, and one
summary warning per file is logged on exit ("dictionary `…` loaded with N invalid
steno errors") instead of 5,000 individual ones.

### JSON

`JsonDictionary` (`plover/dictionary/json_dict.py`) is forty lines and almost
self-explanatory; its three quirks are compatibility decisions:

- **Encoding sniffing**: try UTF-8, fall back to Latin-1 (which cannot fail — every
  byte sequence decodes), so pre-Unicode-era files load; only a truly undecodable
  file raises.
- **`simplejson` if available**: a startup-time import preference
  (it was historically faster; stock `json` is the fallback).
- **Deterministic output**: `_save` sorts entries by *steno sort key* (§3.3) and
  writes `indent=0` (one entry per line), UTF-8, `ensure_ascii=False`, `\n` newlines.
  Diff-friendliness is a feature: dictionaries live in users' git repos, and a save
  that reordered 140k lines would make version control useless.

### RTF/CRE

This is the dictionary *file format* whose name the steno notation borrowed (§1.1).
RTF/CRE is RTF with court-reporting control words — `{\*\cxs KAT}cat` is an entry —
specified in a LegalXML spec (archived link in the module header,
`plover/dictionary/rtfcre_dict.py:10`) and emitted by every professional CAT
package, each with its own deviations. Plover's implementation is split:

**Parsing** (`plover/dictionary/rtfcre_parse.py`) is a hand-written, single-pass,
group-stack parser over a token stream from the external `rtf_tokenize` package,
structured as a generator yielding `(steno, translation)` pairs. Its job is
translating RTF/CRE constructs into *Plover's* dictionary mini-language — the parser
is, in effect, a compiler from CAT-isms to `{...}` metas:

| RTF/CRE | Plover translation |
|---|---|
| `{\cxp. }` (punctuation group) | `{.}` |
| `\cxds` / `\cxds text\cxds` | `{^}` / `{^text^}` (attach forms, incl. prefix/suffix detection by peeking at the next token) |
| `\cxfc` / `\cxfl` | `{-|}` / `{>}` (force case) |
| `{\cxfing s}` | `{&s}` (glue/fingerspelling) |
| `\cxdstroke` | `=undo` |
| `\~` / `\_` | `{^ ^}` / `{^-^}` (hard space / non-breaking hyphen) |
| `{\*\cxplovermacro x}` / `{\*\cxplovermeta x}` | `=x` / `{x}` (Plover's own round-trip extensions) |

The parser is also a museum of vendor workarounds, each tagged in the source:
caseCATalyst leaves bare punctuation outside `\cxp` (`finalize_translation`,
`rtfcre_parse.py:22`, re-wraps it) and declares styles without a preceding `\par`
(`rtfcre_parse.py:276`); Stenovations hides capitalization flags in a
`\cxsvatdictflags` group; "Contin"-prefixed paragraph styles get indented as
continuation lines. Error recovery is the same philosophy as everywhere in the
dictionary layer: with `skip_errors=True` (the default), structural errors — an
unterminated entry when the next `{\*\cxs …}` starts, unexpected EOF — are logged and
the parser *resynchronizes* (it literally rewinds simulated `}` tokens to close the
dangling group) rather than aborting the file.

**Writing** (`RtfDictionary._save` plus `TranslationFormatter`,
`rtfcre_dict.py:69`) runs the table in reverse: each translation is split into atoms
using the *formatter's* own `ATOM_RE` (a rare cross-module import from
`plover/formatting.py` — the dictionary language has exactly one tokenizer), each
atom is pattern-matched against an ordered spec list and rewritten into RTF, with
anything unrecognized escaped and emitted as `{\*\cxplovermeta …}` so a Plover →
RTF → Plover round trip is lossless. Files are read and written as **cp1252** with
CRLF endings — fidelity to what CAT software expects beats Unicode hygiene here
(converting non-ASCII to proper RTF escapes is still an open TODO in the header).

The `RegexFormatter` helper compiles the whole spec list into one alternation and
recovers which branch matched via `m.lastindex` — the same trick the formatter's meta
parser uses (`_build_metas_parser`, Chapter 7); recognizing the idiom once helps
twice.

One more testing affordance: `rtfcre_parse.py` has a `__main__` block
(`python -m plover.dictionary.rtfcre_parse dump_parse foo.rtf`) for inspecting how a
problematic vendor file tokenizes and parses — the first tool to reach for on any
"my RTF dictionary loads wrong" issue.

## 5.4 Loading: threads, timestamps, and errored placeholders

Chapter 2 (§2.9) placed `DictionaryLoadingManager` in the engine's reconciler; here
is the full picture of its lifecycle
(`plover/dictionary/loading_manager.py`):

```mermaid
sequenceDiagram
    participant E as engine._update (engine thread)
    participant M as DictionaryLoadingManager
    participant T1 as loader thread (per file)
    E->>M: unload_outdated()
    note over M: drop ops whose file timestamp changed
    E->>M: load([paths…])
    M->>T1: DictionaryLoadingOperation(path) — thread starts in __init__
    T1->>T1: load_dictionary(path) or ErroredDictionary
    T1--)E: state_change_callback → 'dictionary_state_changed' hook
    M->>T1: get() — join
    M-->>E: results, in config order
```

Key behaviors, each a deliberate trade:

- **Caching by timestamp.** `start_loading` reuses the existing operation unless
  `needs_reloading()` — a careful mtime comparison
  (`loading_manager.py:75`) that also handles the file *disappearing* (reload to
  surface the error to the user) and *reappearing*. Config reconciliations are
  frequent and reloading 140k entries on every options-dialog OK would be brutal.
- **Parallel load, ordered result.** All operations run concurrently on their own
  threads; `load()` joins them in the caller's (config) order, so the stack's
  priority order never depends on I/O timing. Plus the startup log line everyone
  eventually greps for: `loaded N dictionaries in X.XXXs`.
- **Errors become values.** A failed load is not an exception but an
  `ErroredDictionary` (defined in `plover/engine.py:69` — a disabled, read-only
  placeholder carrying the exception; the import in `loading_manager.py:104` is
  deferred to dodge the circular dependency). It occupies the file's slot in the
  stack so the GUI can mark it red with a tooltip, and its `__eq__` compares
  `(path, exception)` so the engine logs each distinct failure only once (§2.9).
- **Per-dictionary progress.** Each completed load fires the
  `dictionary_state_changed` hook with `(filename, result)`; the Qt dictionaries
  widget uses it to flip per-row loading indicators while big files are still
  parsing.

The combination yields Plover's editing model: change a dictionary in any external
editor, save, and the *next* config touch reloads just that file — there is **no
filesystem watcher**; detection is opportunistic, piggybacking on reconciliation. The
in-GUI editor avoids the round trip entirely by mutating the loaded
`StenoDictionary` and calling `save()`.

## 5.5 `asset:` resources

The resource layer (`plover/resource.py`, 57 lines) exists for one reason: default
dictionaries ship *inside the `plover` package*, and config files need a stable way
to refer to them that survives reinstalls, wheels, and frozen bundles. The syntax is
`asset:<package>:<relative/path>` — `system.DICTIONARIES_ROOT` is
`"asset:plover:assets"` — resolved through `importlib.util.find_spec` to the
package's on-disk location, with directory-traversal guards (no absolute paths, no
leading slashes; note the comment about Windows' `os.path.isabs` quirk with
single-slash paths, `resource.py:17`).

Assets are read-only by construction: `resource_update` refuses them, `load`
forces `readonly=True` for them (§5.1), and `copy_default_dictionaries`
(§2.9) materializes *copies* into the user's config directory rather than ever
pointing the config at the asset itself. When you see a path-like string in
dictionary code, assume it might be an `asset:` URI and route it through
`resource_filename` — passing one to `open()` raw is a recurring plugin bug.

## 5.6 Maintainer notes

1. **Outline keys are normalized tuples; values are uninterpreted strings.** No
   dictionary code parses `{...}` metas (the RTF writer tokenizes them, but only to
   re-encode). Meaning is assigned later, by the translator and formatter. Resist
   adding semantics at this layer.
2. **`longest_key` drives the translator.** A format plugin that mis-maintains it
   (e.g. by touching `_dict` directly) breaks multi-stroke matching in ways that
   look like translator bugs.
3. **Order is priority, in both senses**: collection index 0 wins lookups, and
   `DEFAULT_DICTIONARIES` is written top-priority-first. The GUI, config file and
   collection all agree on this orientation — keep it that way.
4. **Never assume `save()` is synchronous** (it's a threaded monkeypatch), and never
   bypass `resource_update` when writing — partial dictionary files from a crashed
   save are unrecoverable for users without version control.
5. **Both parsers prefer recovery over rejection.** Malformed steno → fallback key +
   counted warning; malformed RTF → log + resync. If you add a format, match this
   philosophy: the user's data is irreplaceable, the parse is best-effort.
6. The test files to know: `test/test_steno_dictionary.py` (model + collection),
   `test/test_json_dict.py`, `test/test_rtfcre_dict.py` (a long table of vendor
   constructs — extend it with any new workaround), `test/test_loading_manager.py`.

---
# Chapter 6 — The Translation Engine

`plover/translation.py` is the intellectual core of Plover: 513 lines that turn a
stream of strokes into a *revisable* stream of translations. Everything difficult
about it follows from the two constraints set out in Chapter 1 — output must be
immediate, yet a later stroke can change the meaning of earlier ones. This chapter
walks the `Translator`'s greedy matching algorithm, its undo bookkeeping, the macro
escape hatch, and the four built-in macros that manipulate translator state directly.

## 6.1 `Translation`, revisited

Chapter 2 introduced the data model; two attributes now need their full meaning:

- **`replaced`** — the translations this one displaced. When stroke `HROG` upgrades
  `KAT` → `KAT/HROG`, the new `Translation` carries the old one in `replaced`. This
  is not just undo metadata: it is *the* mechanism by which every revision —
  multi-stroke matches, `*` undo, retro macros — is expressed. There is exactly one
  way to change history, and it is "new translation that replaces old ones".
- **`formatting`** — the list of formatter actions this translation produced, written
  back onto the translation by the formatter (Chapter 7). The translator itself never
  reads its contents except through two narrow predicates: `has_undo()` and
  `word_is_finished` (both below). This is the seam between the two modules: state
  the formatter needs across strokes lives *on translations*, so replaying or undoing
  translations replays or undoes formatter state too.

Equality is deliberately shallow (`plover/translation.py:129`): two translations are
equal iff their `rtfcre` outline strings and `english` match — `replaced` and
`formatting` are excluded. The undo machinery depends on this (§6.4).

`Translation.rtfcre` snapshots the outline as *strings* at construction. Strokes are
system-dependent integers (§3.3); strings are stable. Dictionary lookups all go
through the string form.

## 6.2 The translator's state

```python
# plover/translation.py:474 (trimmed)
class _State:
    def __init__(self):
        self.translations = []
        self.tail = None
```

`translations` is the undoable history, newest last; `tail` is the most recent
translation that has *fallen off* the history but is remembered as context.
`restrict_size(n)` (`plover/translation.py:501`) trims the list from the front,
keeping at least `n` *strokes'* worth of translations (counting strokes, not
translations — a 4-stroke translation counts as 4), and parks the last trimmed
translation in `tail`.

The horizon `n` is `max(dictionary.longest_key, undo_levels)`
(`_resize_translations`, `plover/translation.py:273`): history must be deep enough
for the longest possible dictionary match *and* for the user's configured undo
depth. This is the coupling noted in §5.1 — load a dictionary with a 10-stroke entry
and the translator quietly starts buffering 10 strokes of context.

Why keep `tail` at all? Because listeners receive, with every batch, the *previous
translation context* (`prev`) — the formatter needs the last formatted action before
the new ones to decide spacing and capitalization. When the entire history was just
flushed (e.g. everything undone), `tail` is the only context left
(`_State.prev`, `plover/translation.py:489`).

The engine swaps whole `_State` objects to implement output toggling (§2.9) and
exposes them via `engine.translator_state` — the paper-tape "clear translator state"
button and tests go through that.

## 6.3 One stroke through `translate_stroke`

```python
# plover/translation.py:288 (trimmed)
def translate_stroke(self, stroke):
    max_len = self._dictionary.longest_key
    mapping = self._lookup_with_prefix(max_len, self._state.translations, [stroke])
    macro = _mapping_to_macro(mapping, stroke)
    if macro is not None:
        self.translate_macro(macro)
        return
    t = (
        # No prefix lookups (note we avoid looking up [stroke] again).
        self._find_longest_match(2, max_len, stroke)
        or
        # Return [stroke] result if mapped.
        (mapping is not None and Translation([stroke], mapping))
        or
        # No direct match, try with suffixes.
        self._find_longest_match(1, max_len, stroke, system.SUFFIX_KEYS)
        or
        # Fallback to untranslate.
        Translation([stroke], None)
    )
    self.translate_translation(t)
```

An `or`-chain encodes the priority order. In words:

1. **Macro check.** Look the bare stroke up first. If the mapping is a macro
   (`=name`, a legacy alias, or an unmapped undo stroke — §6.5), dispatch to the
   macro and stop: macros bypass the matching pipeline entirely.
2. **Multi-stroke match** (`min_len=2`): the greedy search for a longer dictionary
   entry ending in this stroke. Note it deliberately *excludes* single-stroke
   matches — those were already resolved by step 0's lookup, and re-finding them
   would double the dictionary hit.
3. **Single-stroke match**: the mapping from step 0, if any.
4. **Suffix-key match** (`min_len=1`, with `system.SUFFIX_KEYS`): no direct entry
   exists, but maybe the stroke carries a folded suffix key (§6.3.2).
5. **Untranslated**: a `Translation` with `english=None` — the formatter will render
   the raw steno, and the paper tape shows the miss.

```mermaid
flowchart TD
    A["stroke arrives"] --> B{"bare-stroke mapping is a macro? (or unmapped undo stroke)"}
    B -->|yes| M["run macro fn(translator, stroke, cmdline)"]
    B -->|no| C{"multi-stroke match ending here? (min 2 strokes)"}
    C -->|yes| T["Translation w/ replaced = displaced translations"]
    C -->|no| D{"bare-stroke mapping exists?"}
    D -->|yes| T2["single-stroke Translation"]
    D -->|no| E{"suffix-key fold matches?"}
    E -->|yes| T3["folded Translation"]
    E -->|no| U["untranslated Translation (english=None)"]
```

### The greedy matcher

`_find_longest_match` (`plover/translation.py:344`) first establishes the
*replacement window*: walking history backwards, it gathers as many recent
translations as fit within `max_len - 1` strokes (the incoming stroke takes one
slot). Then it tries candidates **longest first**:

```python
# plover/translation.py:378 (trimmed)
for i in range(len(translations) + 1):
    replaced = translations[i:]
    strokes = [s for t in replaced for s in t.strokes]
    strokes.append(stroke)
    ...
    mapping = self._lookup_with_prefix(max_len, translations[:i], strokes, suffixes)
    if mapping is not None:
        t = Translation(strokes, mapping)
        t.replaced = replaced
        return t
```

`i=0` means "replace the whole window"; each increment gives up the oldest
translation in the window; the last iteration (`replaced=[]`) is the plain
new-translation case. The first hit wins — *longest match*, by construction. Note
what is **not** here: no backtracking past the window, no reconsidering choices made
more than `longest_key` strokes ago. The greed is per-stroke and bounded; that is
what keeps stroking O(window) per stroke regardless of session length.

A subtle consequence the docstring spells out
(`plover/translation.py:179`): corrections only happen when a *prefix* of a longer
entry is itself a valid entry. `KAT` emits "cat" because `KAT` is mapped; if it
weren't, the first stroke would emit untranslated steno and *still* be upgraded by
`KAT/HROG` a stroke later — untranslated translations are replaceable like any
other.

### Word-boundary ("prefix-stroke") lookups

Every lookup in the chain goes through `_lookup_with_prefix`
(`plover/translation.py:460`): when the previous word is *finished* and there's room,
it first probes the dictionary for the outline **with the empty `PREFIX_STROKE`
prepended** — the `("", "PRE")` entries from §3.3, written `"/PRE"` in a dictionary.
Such entries match only at word starts; "finished" is delegated to the last
formatter action's `word_is_finished` flag (`_previous_word_is_finished`,
`plover/translation.py:451` — another read through the `formatting` seam, this one
mediated by the `{$}` / word-end meta machinery in Chapter 7). The prefix probe
takes precedence over the plain lookup. This feature is what lets a system define
spelling-variant entries that don't fire mid-word.

### Suffix folding

When `TRAEULG` isn't in the dictionary but `TRAEUL` ("trail") and `-G` (`{^ing}`)
are, step 3 decomposes the stroke
(`_lookup_involved_suffixes` + `_lookup_with_suffix`,
`plover/translation.py:402`–`440`):

1. For each system suffix key (English: `-Z -D -S -G`, *in that order* — §3.1)
   present in the stroke (`suffix_stroke in stroke`, integer containment), check the
   suffix key alone is mapped. Those are the *candidate* suffixes.
2. For each candidate, look up the outline with the suffix key *removed from the
   last stroke* (`strokes[-1] - suffix_stroke`, integer subtraction). First hit
   wins.
3. The result is plain string concatenation: `main_mapping + " " + suffix_mapping`,
   e.g. `"trail {^ing}"`. No spelling intelligence here — the orthography rules
   (§3.1) apply later, when the formatter processes the `{^ing}` attach.

The folding also participates in the multi-stroke matcher (the `suffixes` parameter
threads through), so `TKEPB/TKEPBG`-style folds across replacement windows work.
`Translator.lookup` (`plover/translation.py:442`) packages the same logic for
external callers — the retro macros and the GUI's lookups use it.

## 6.4 Do/undo bookkeeping and `flush`

All history mutation funnels through two primitives
(`plover/translation.py:332`):

```python
def _undo(self, *translations):
    for t in reversed(translations):
        assert t == self._state.translations.pop()
        if self._to_do:
            self._to_do -= 1
        else:
            self._to_undo.insert(0, t)

def _do(self, *translations):
    self._state.translations.extend(translations)
    self._to_do += len(translations)
```

`translate_translation(t)` is `_undo(*t.replaced)` then `_do(t)`;
`untranslate_translation(t)` is the inverse. The `assert t == ...pop()` is where
`Translation.__eq__`'s shallowness earns its keep: macros reconstruct
translations (e.g. `toggle_asterisk` re-translates a modified stroke), and equality
by outline+text is exactly the invariant that matters.

The `_to_do`/`_to_undo` pair implements **batching with cancellation**: an undo of a
translation that was done *in the same batch* simply decrements the do-counter —
it never reaches the listeners. Only net changes survive to `flush`
(`plover/translation.py:245`), which assembles the listener call:

- `undo` — translations the outside world has already seen that must be reverted;
- `do` — the last `_to_do` entries of the history (plus optional
  `extra_translations`, see the undo macro below);
- `prev` — the history *before* the new entries (or `[tail]`), the formatter's
  context.

then resets the counters and calls `_resize_translations()`. The public
`translate(stroke)` is just `translate_stroke` + `flush` — but macros may call
`translate_stroke`/`translate_translation` several times before their implicit
flush, and the batching guarantees the formatter sees one coherent delta.

## 6.5 Macros

A mapping is recognized as a macro by `_mapping_to_macro`
(`plover/translation.py:70`):

- `=name` or `=name:cmdline` — the modern syntax (regex `=\w+(:|$)`);
- one of four legacy aliases kept for old dictionaries: `{*}` →
  `retro_toggle_asterisk`, `{*!}` → `retro_delete_space`, `{*?}` →
  `retro_insert_space`, `{*+}` → `repeat_last_stroke`;
- **no mapping at all, but the stroke is the system's undo stroke** — this is why a
  bare `*` undoes by default, and why mapping `*` to something in a dictionary
  *disables* undo for it (the mapping wins).

Dispatch is one registry call: `registry.get_plugin("macro", name).obj(translator,
stroke, cmdline)` (`plover/translation.py:320`). The contract is maximally
powerful and maximally trusting: a macro receives the live translator and may do
anything to it. The four built-ins (all in `plover/macro/`, registered at
`setup.cfg:97` — note `retro_*` and `retrospective_*` are double-registered aliases)
are best read as worked examples of the state API:

**`undo`** (`plover/macro/undo.py`) — pop translations with
`untranslate_translation` until one with `has_undo()` true has been reverted
(translations whose actions produced no text — pure mode changes, say — are skipped
through). When history is *empty*, it emits, via `flush`'s `extra_translations`
parameter, a translation mapping to `{#Control_L(BackSpace)}{^}` (`Alt` on macOS) —
i.e. "delete previous word" as a key combo, so undo keeps "working" past the
buffer's edge, deleting text Plover didn't write. `extra_translations` exist
precisely so this synthetic translation is *rendered but never stored*: it must not
itself become undoable history.

**`repeat_last_stroke`** (`plover/macro/repeat.py`) — rebuild the last stroke from
its key list and feed it back through `translate_stroke`, exactly as if the user had
stroked it again (so it can extend matches, fold suffixes, etc.).

**`retro_toggle_asterisk`** (`plover/macro/retro.py`) — untranslate the last
translation, flip `*` in its final stroke's key set, re-translate. Note it operates
on *keys*, not integers, so it predates and ignores the stroke-arithmetic niceties.

**`retro_delete_space` / `retro_insert_space`** — the most instructive pair: they
build a *synthetic* translation whose `english` is computed from the previous
translations' texts (joined with `{^~|^}` — attach with carry-capitalization — to
delete the space; re-split with a real space to insert one), set `replaced` to the
originals, and push it with `translate_translation`. Two guards matter:
`is_retrospective_command` on the replaced translation prevents these macros from
compounding on their own output, and `delete_space` special-cases bare digits into
glue (`{&5}`) so "1 2" collapses to "12" rather than "1 2" verbatim
(`plover/macro/retro.py:36`).

The lesson for plugin authors (and reviewers of macro plugins): a macro that
forgets to set `replaced`, or that mutates `state.translations` directly instead of
going through `translate_translation`/`untranslate_translation`, will corrupt the
undo ledger — the symptom is the `assert` in `_undo` firing strokes later, far from
the cause.

## 6.6 Invariants

1. **All history mutation goes through `_do`/`_undo`** (via
   `translate_translation` / `untranslate_translation`). The assert in `_undo` is
   the tripwire; treat its failure as "someone edited history out of band".
2. **Listeners see net deltas only**, as `(undo, do, prev)` — and the formatter
   *writes back* into `do`'s translations. Calling `flush` twice for one logical
   change, or reordering `_undo`/`_do`, breaks the formatter's diffing.
3. **`longest_key` bounds everything**: the replacement window, the history size,
   and (with `undo_levels`) the retention policy. `longest_key == 0` (no enabled
   dictionaries) degrades gracefully: every stroke is untranslated.
4. **Macros run inside stroke processing** — engine thread, lock held, mid-batch.
   They must be synchronous and must not call engine APIs.
5. **`Translation.__eq__` is outline+text by design.** Don't "fix" it to include
   `replaced`/`formatting`; §6.4's assert and the blackbox tests rely on the
   shallow semantics.
6. The regression suites: `test/test_translation.py` (unit-level, including the
   matcher's window arithmetic) and `test/test_blackbox.py` (stroke-in/text-out
   scenarios for the whole pipeline — add one for any translator bug you fix).

---
# Chapter 7 — Formatting: From Translations to Actions

`plover/formatting.py` is the largest core module (1,039 lines) because it owns two
hard jobs at once: it is the **interpreter for the dictionary mini-language** — every
`{^}`, `{-|}`, `{MODE:CAPS}` a dictionary author can write — and it is the **diff
engine** that turns revisable translation history into the minimal sequence of
backspaces and keystrokes. The two jobs meet in a single data structure, `_Action`,
which this chapter examines first; then the meta plugins, the orthography engine, and
finally the output-diffing path.

## 7.1 Atoms and the meta grammar

A translation string is tokenized into **atoms**: maximal runs of plain text, or a
single brace-enclosed **meta**, with `\{` and `\}` as escapes. The tokenizer is one
regex, `ATOM_RE` (`plover/formatting.py:136`), kept in a deliberately readable
commented form right below it:

```python
# plover/formatting.py:167 (comment in source)
# re.compile(r"""(?:\\{|\\}|[^{}])+   # anything other than unescaped { or }
#                                   |
#              {(?:\\{|\\}|[^{}])*}   # anything of the form {X}
#             """, re.VERBOSE)
```

So `"{^in^}fix {PLOVER:LOOKUP}"` becomes `["{^in^}", "fix ", "{PLOVER:LOOKUP}"]`.
(The same regex serves the RTF writer, §5.3 — the language has exactly one
tokenizer.)

What's *inside* the braces is classified by `_parse_meta`, built by
`_build_metas_parser` (`plover/formatting.py:50`) from an ordered spec table
(`plover/formatting.py:96`). The builder concatenates all patterns into one
alternation and recovers the winning branch from `match.lastindex` — the same
compiled-dispatch idiom as the RTF writer's `RegexFormatter`. Its header warns
`# Note: declaration order matters!`, and it does: `{*-|}` must hit `retro_case`
before `{*…}` patterns could be misread, and the catch-all attach patterns sit
last. The outcome is a `(meta_name, meta_arg)` pair; the name is then — no surprise
by now — a **registry lookup** (`_meta_to_action`, `plover/formatting.py:851`):
metas are plugins under the `plover.meta` entry-point group, and the built-in
language is implemented in `plover/meta/` exactly as a third-party extension would
be.

The built-in vocabulary, by syntax:

| Syntax | Meta plugin | Effect (summary) |
|---|---|---|
| `{^}`, `{^text^}`, `{^text}`, `{text^}` | `attach` | suppress space; apply orthography on suffix join |
| `{~\|text}` (± `^`) | `carry_capitalize` | attach, but *forward* a pending capitalization |
| `{&x}` | `glue` | attach to adjacent glue actions (fingerspelling, digits) |
| `{-\|}` / `{>}` / `{<}` | `case` | capitalize / lowercase / uppercase the *next* word |
| `{*-\|}` / `{*>}` / `{*<}` | `retro_case` | same, applied *retroactively* to the last word |
| `{.}` `{!}` `{?}` | `stop` | attach punctuation + capitalize next |
| `{,}` `{:}` `{;}` | `comma` | attach punctuation |
| `{MODE:CAPS}` etc. | `mode` | persistent output modes (§7.4) |
| `{$}` | `word_end` | mark the word finished (feeds §6.3's prefix lookups) |
| `{*($c)}`-style | `retro_currency` | reformat the last number as currency |
| `{PLOVER:cmd}` | `command` | engine command (§2.9) |
| `{#combo}` | `key_combo` | key combination (Chapter 9) |
| `{=regex/yes/no}` | `if_next_matches` | look-ahead conditional (§7.5) |
| `{:name:arg}` | *(any)* | generic invocation of a meta plugin by name |

The generic `{:name:arg}` form is first in the spec table: every shorthand above is
sugar for it, and new meta plugins are reachable without new syntax.

## 7.2 `_Action`: instruction and state in one object

```python
# plover/formatting.py:619 (docstring)
"""A hybrid class that stores instructions and resulting state. ..."""
```

Each translation formats into a list of `_Action`s, and each action carries two
kinds of field (the constructor groups them with comments,
`plover/formatting.py:628`):

- **Instructions** — what to emit *now*: `text`, `prev_replace` (text to delete
  first), `combo`, `command`.
- **State** — context for *future* actions: `prev_attach`/`next_attach` (spacing),
  `next_case` (pending capitalization), `glue`, `word` (the current root word, for
  orthography), `upper_carry`, `orthography` (whether suffix rules apply), `case` +
  `space_char` (the persistent output mode), `trailing_space`, `word_is_finished`.

Two constructors-from-context encode the state-flow rules
(`plover/formatting.py:716`): `copy_last_action()` clones the full state (used by
metas that *modify* ongoing state — mode, case, combos), while `new_action()`
carries over only the *persistent* trio — `space_char`, `case`, `trailing_space` —
plus the spacing link (`prev_attach = last.next_attach`). Plain text atoms use
`new_action()`: a new word inherits the output mode but not, say, glue-ness.

Equality is whole-`__dict__` (`plover/formatting.py:746`) — this is load-bearing for
the diffing in §7.6: "the action didn't change" means *nothing* about it changed,
state included. And because actions are stored on translations
(`t.formatting`, the seam described in §6.1), all of this state is automatically
versioned by the translator's undo machinery: undoing a translation rewinds the
formatter to exactly the state its predecessor's last action encodes. The formatter
itself stays stateless, as its docstring promises — with precisely three exceptions
(start-attached, start-capitalized, space placement) which exist only as *defaults
for the very first action* (`Formatter.last_action`, `plover/formatting.py:389`).

## 7.3 Compiling a translation

`_translation_to_actions` (`plover/formatting.py:789`) is small: split into atoms,
`_atom_to_action` each, register each with the context. Three special cases:

- A translation that is *only digits* is wrapped as glue (`"42"` → `{&42}`) so
  consecutive number strokes concatenate.
- An *empty* atom list (the translation was e.g. `" "`) still produces one
  state-carrying action — every translation must own at least one action, or undo
  bookkeeping would skip it.
- Untranslated strokes go through `_raw_to_actions`
  (`plover/formatting.py:821`): digit-only raw steno (a number-bar stroke like
  `1-9`) is *also* glued — stroking numbers without dictionary entries still
  produces `19` — while anything else is emitted verbatim as a word.

`_atom_to_action` routes brace-atoms to their meta plugin and bare text to
`new_action()`; both paths then pass through `_finalize_action`
(`plover/formatting.py:886`), the one place where pending state is *applied* to
text:

1. **Word tracking** — `action.word` becomes the rightmost word of (glued prefix +)
   text; this is what the attach meta will later run orthography against.
2. **Pending case** — the *previous* action's `next_case` is applied
   (`apply_case`), with `upper_carry` propagating `{<}`'s ALL-CAPS across attached
   pieces until a word boundary appears.
3. **Output mode** — `apply_mode` (`plover/formatting.py:928`) applies the
   persistent `case` (CAPS/TITLE/LOWER) and substitutes `space_char` — including
   the subtle interaction where title-case is *not* applied to text being appended
   to an existing word, and where camel mode's pending `LOWER_FIRST_CHAR` must
   still lower the first character of title-cased text.
4. **`trailing_space`** is precomputed for the space-after rendering path.

## 7.4 The metas worth reading twice

All of `plover/meta/` is short, but four modules carry real semantics:

**`attach`** (`plover/meta/attach.py`) is where orthography happens. For a suffix
attachment (`{^ing}` after "trail"), it calls `add_suffix(last_word, meta)` and
then computes the *minimal edit*: the common prefix of old and new word stays, the
differing tail of the old word becomes `prev_replace` (fetched via
`ctx.last_text()` so it matches what was actually rendered, case included), and the
new tail becomes the action's text. "trail" + `{^ing}` replaces nothing and appends
"ing"; "baby" + `{^s}` replaces "y" and appends "ies". Two escape hatches: a bare
`{^}` sets `orthography=False` on the action — the documented way to *suppress*
auto-correction for the next join — and an attach ending in `^` (an infix/prefix)
marks `word_is_finished=False`, which is how §6.3's word-boundary lookups know a
word is still under construction.

**`mode`** (`plover/meta/mode.py`) implements `{MODE:…}`: CAPS, LOWER, TITLE,
SNAKE (space→underscore), CAMEL (title + empty space + lower-first-char pending),
SET_SPACE:xy, and the RESET family. Note these are all just edits to the persistent
`case`/`space_char` carried by `copy_last_action()` — mode is not a formatter
switch, it's action state, so undo rewinds modes too.

**`if_next_matches`** (`plover/meta/conditional.py`) returns a
`_LookAheadAction` (`plover/formatting.py:767`) — an action whose identity is
*deferred*: it holds a regex and two candidate actions and proxies attribute access
to whichever the *next* translation's text selects. `{=[AEIOUaeiou]/an/a}` is the
canonical "a/an" entry. How an already-emitted choice gets revised belongs to the
format loop, below.

**`retro_case` / `retro_currency`** show the retro pattern at the formatting level
(distinct from retro *macros*, §6.5): use the context's history iterators to find
the last word, set `prev_replace` to it, and emit the transformed version —
`{*-|}` re-capitalizes the previous word, `{*($c)}` turns "1234" into "$1,234".

The history iterators live in `RetroFormatter` (`plover/formatting.py:180`): given
previous translations, it can iterate *backwards* over actions, whitespace-delimited
**fragments**, regex-defined **words**, or raw characters — while correctly
*un-applying* `prev_replace`s along the way (text that a later action deleted is
never yielded). `_Context` subclasses it so the same queries seamlessly span
actions translated earlier in the *current* batch plus committed history. Meta
plugins receive this context object as their first argument; its query API
(`last_words`, `last_text`, `last_fragments`) is effectively the public SDK for
retro-style plugins.

## 7.5 Orthography

`plover/orthography.py` is sixty lines wrapping one decision procedure,
`add_suffix(word, suffix)` — candidates are generated and the *best* one wins:

1. Apply each `ORTHOGRAPHY_RULES` regex (§3.1) to `"word ^ suffix"`, keeping
   expansions that appear in `ORTHOGRAPHY_WORDS` — the bundled wordlist mapping
   ~340k words to a *commonness tier* (10 = common … 80 = obscure; lower is
   better).
2. Add the naive join, if it's a known word.
3. Repeat rule application for the suffix's alias (`able`→`ible` …).
4. Pick the candidate with the lowest tier (stable sort preserves generation order
   on ties).
5. If *no* candidate is a known word: first rule match wins; failing that, naive
   join.

The wordlist tie-break is the clever part — both "carries" (rule: y→ies) and
"carrys" (naive join) are *generatable*, but only one is a word; and where both
candidates are words, frequency decides. Since the wordlist is loaded with a
user-overridable search path (§3.1), a user can fix a bad join by editing a text
file. The function handles only the *first* space-separated token of the suffix
(`add_suffix` splits and re-appends the rest) because translator suffix folding
(§6.3) produces values like `"trail {^ing}"` whose attach meta arrives in one piece.

## 7.6 `Formatter.format`: diffing actions

Now the engine room (`plover/formatting.py:398`). On each `(undo, do, prev)` batch
from the translator:

1. **Compile** each `do` translation into actions (writing `t.formatting`), seeding
   the context from `prev`'s last action — or, at the very start of input, from the
   configured start-attached/start-capitalized defaults.
2. **Collect** `old` = all actions of the undone translations.
3. **Re-evaluate look-aheads** (`plover/formatting.py:433`): walk backwards through
   `prev`'s actions; for each `_LookAheadAction` whose choice would change given the
   new upcoming text, prepend its old form to `old` and its new form to `new` —
   so the already-typed "a" physically becomes "an" when "apple" arrives. The walk
   continues through *empty*-text actions (kept in `tail`) and chains across
   consecutive look-aheads, stopping at the first real text.
4. **Optimize the common prefix** (`plover/formatting.py:461`): leading actions
   *equal in both lists* (by full-state equality, §7.2) are dropped from both, and
   the last optimized-away action becomes the rendering context. This fires when a
   revision re-emits some of what it replaced unchanged — a retro macro rebuilding
   several translations, a look-ahead update where only the later action differs —
   so unchanged actions are neither backspaced nor retyped *nor reported to
   listeners*. (Be careful not to credit it for too much: in the `KAT`→`KAT/HROG`
   upgrade, the "cat" and "catalog" actions are *not* equal, so nothing is dropped
   here — it is the *character-level* common-prefix diff in `OutputHelper.flush`,
   §7.6 below, that avoids retyping the letters `cat`.)
5. **Notify listeners** with `(old, new)` — this is the engine's `_on_translated`,
   i.e. the `translated` hook: GUI consumers receive *action* deltas, not text.
6. **Render** via `OutputHelper`.

### OutputHelper and TextFormatter: from actions to keystrokes

`OutputHelper.render` (`plover/formatting.py:557`) plays the `old` and `new` action
lists through two `TextFormatter`s — *before* and *after* — each of which simulates
the text the respective action list produces: appended text, text it replaced from
prior context, and the trailing space (for space-after mode). `flush()` then aligns
the two simulations (extending the shorter `replaced_text` so both start from the
same point), takes the **common prefix**, and emits exactly
`len(before) - common` backspaces plus the differing suffix of `after`. Non-text
actions (combos, commands) interleave correctly because rendering `new` *flushes
text first*, then fires the combo/command — so `"foo{#Return}bar"` types `foo`,
hits Return, types `bar`, in order.

Space placement ("before output" vs "after output") is almost entirely contained
here and in `_Action.trailing_space`: in after-mode, each text render strips the
previous trailing space, appends `space_char + text`, and re-appends a trailing
space unless attached. The formatter records `last_output_spaces_after`
(`plover/formatting.py:492`) so the *before* simulation uses the placement that was
active when the old text was emitted — switching the setting mid-session doesn't
corrupt the diff.

A `FIXME` at `plover/formatting.py:571` marks the known soft spot: backspace
counting is in code points, so grapheme clusters (emoji ZWJ sequences, combining
characters) can require more "backspaces" than the user expects; platforms whose
emulation operates in UTF-16 add their own wrinkle (Chapter 9 returns to this).

## 7.7 Invariants

1. **Action equality must stay total-state.** The common-prefix optimization and
   look-ahead re-evaluation both compare actions wholesale; adding a field that
   shouldn't participate in equality requires excluding it deliberately (none do
   today).
2. **All sticky state lives on actions, never on the Formatter.** Anything you're
   tempted to store on `self` will not survive undo. The three start-* options are
   defaults, not state.
3. **Metas are pure functions** `(ctx, arg) → action`: they may *read* history via
   the context but mutate nothing; `_finalize_action` is the only place pending
   state is applied to text. A meta plugin that mutates `ctx.last_action` corrupts
   committed history.
4. **`prev_replace` must match rendered text exactly** (the attach meta asserts
   case-insensitive agreement, `plover/meta/attach.py:45`); compute it with
   `ctx.last_text()`, never from the un-cased `word`.
5. **`word_is_finished` is the contract with the translator** (§6.3); attach metas
   that open a word must clear it, `{$}` sets it.
6. Tests: `test/test_formatting.py` is the unit suite (atom → action tables);
   `test/test_blackbox.py` covers the diff/output end; `test/test_orthography.py`
   pins the suffix engine. The blackbox DSL (Chapter 16) makes adding a
   reproduction for any formatting bug a three-line affair.

---
# Chapter 8 — The Engine: Orchestration, Threads, and Hooks

Chapter 2 covered `StenoEngine`'s skeleton: the queue, the lock, `_same_thread_hook`,
and the `_update` reconciler. This chapter completes the picture from the
perspective of the engine's *clients* — GUI code, extensions, command plugins, and
remote controllers — for whom the engine is an API surface: sixteen hooks, a few
dozen public methods, and a handful of lifecycle rules. It also collects the
remaining odds and ends that live in `plover/engine.py`'s orbit: command plugins,
the suggestions helper, and the engine's failure modes.

## 8.1 The hook reference

Every hook, with its callback signature and firing site — worth keeping at arm's
reach, since the docs in `doc/api/engine.rst` mirror this table:

| Hook | Signature | Fired from | Notes |
|---|---|---|---|
| `stroked` | `(stroke: Stroke)` | `_on_stroked`, after translation | paper tape's feed |
| `translated` | `(old: [_Action], new: [_Action])` | formatter listener | *action* deltas, post-prefix-optimization (§7.6) |
| `machine_state_changed` | `(machine_type: str, state: str)` | machine state callback | `state` is one of the four (localized!) strings, §4.1 |
| `output_changed` | `(enabled: bool)` | `_set_output` | tray icon color |
| `config_changed` | `(update: dict)` | `_update` | only the *changed* subset; full config on startup |
| `dictionaries_loaded` | `(collection: StenoDictionaryCollection)` | `_set_dictionaries` | a *fresh* collection of the new stack |
| `dictionary_state_changed` | `(path: str, d: StenoDictionary)` | loader threads (§5.4) | ⚠ the one hook **not** fired on the engine thread |
| `send_string` | `(s: str)` | `_send_string` | after emulation ran |
| `send_backspaces` | `(n: int)` | `_send_backspaces` | |
| `send_key_combination` | `(c: str)` | `_send_key_combination` | |
| `add_translation`, `focus`, `configure`, `lookup`, `suggestions` | `()` | `_consume_engine_command` | UI requests: "open this window" |
| `quit` | `()` | `_quit` | last hook ever fired |

Three fine points. First, the `send_*` hooks fire *after* the keyboard-emulation
call returns — listeners observe what was sent, they cannot veto it. Second,
`dictionaries_loaded` receives a *new* `StenoDictionaryCollection` wrapping the same
dictionaries (`plover/engine.py:271`) — a defensive copy so listeners iterating it
race-free; the engine's own `self._dictionaries` is a *different*, long-lived object
(it's the translator's). Third, the exception to the threading rule:
`dictionary_state_changed` is wired directly to the loading manager
(`functools.partial(self._trigger_hook, …)`, `plover/engine.py:197`) and therefore
fires **on loader threads** — the Qt bridge makes this safe for GUI consumers
(signal emission is thread-safe), but a non-Qt extension hooking it must do its own
synchronization. Every other hook fires on the engine thread with the lock held.

## 8.2 The public API, by consumer

Grouping `StenoEngine`'s public surface by who calls it clarifies the design:

**The GUI shell** (main window, tray): `start()`, `quit(code)`, `restart()`,
`join()`, `load_config()`, the `output` property and `toggle_output()`/
`set_output()`, `machine_state`, `reset_machine()`, and the `config` property —
read returns a *plain dict copy* (`config.as_dict()`), write merges a partial dict
through the reconciler. `engine["option"]` / `engine["option"] = x` sugar wraps
the same (`plover/engine.py:568`).

**Tools** (lookup window, suggestions, dictionary editor, add-translation):
the lookup family — `lookup`, `raw_lookup`, `lookup_from_all`, `raw_lookup_from_all`,
`reverse_lookup`, `casereverse_lookup` — plus `get_suggestions`,
`add_dictionary_filter`/`remove_dictionary_filter`, `add_translation(strokes, text,
dictionary_path=None)` (sets *and saves*, defaulting to the first writable
dictionary, §5.2), and the `dictionaries` property. All of these are `@with_lock`
synchronous reads — safe from any thread, including the Qt main thread, *because*
every mutation path holds the same lock.

**State surgery** (add-translation dialog, tests): `translator_state`
(get/set), `clear_translator_state(undo=False)` — with `undo=True` it first formats
the entire remaining history as an undo batch (`plover/engine.py:690`), physically
backspacing everything Plover wrote; this is "revert all output" in one call — and
`starting_stroke_state` (a `StartingStrokeState` namedtuple of the formatter's
start-attached/capitalized/space-char defaults). The add-translation dialog uses
these to give its preview field a pristine translator without disturbing yours: save
state, swap in a blank one, restore on close.

**Extensions and remote control**: `hook_connect`/`hook_disconnect`, and
`send_engine_command` — wait, there is no public `send_engine_command`; commands
arrive either as strokes (via the formatter's output function,
`_send_engine_command`, §2.9) or via IPC (`_on_control_message` → forced
execution). An extension wanting to run a command calls the private method or, more
properly, manipulates config/output through the public API.

## 8.3 Command plugins

The `{PLOVER:…}` namespace splits in two at `_consume_engine_command`
(`plover/engine.py:444`): the built-ins handled inline (`resume`, `toggle`,
`quit`, `suspend`, and the five UI-request hooks), and *everything else*, which is a
registry dispatch to a `command` plugin: `fn(engine, cmdline)`.

The one shipped command is a good template — `set_config`
(`plover/command/set_config.py`):

```python
def set_config(engine, cmdline):
    engine.config = _cmdline_to_dict(cmdline)
```

with `_cmdline_to_dict` parsing the cmdline as a **Python dict literal** via
`ast.literal_eval("{" + cmdline + "}")`. So
`{PLOVER:SET_CONFIG:'start_attached':True,'start_capitalized':True}` is a stroke
that reconfigures the engine — the docstring warns about the quote-nesting dance
with JSON dictionaries (single quotes inside, double outside). `ast.literal_eval`
is the safety boundary: literals only, no expressions.

Command plugins run on the engine thread, lock held (they're invoked from stroke
processing), so the rule from §6.6 applies to them too: synchronous, quick, no
blocking on the GUI. Note that calling `engine.config = …` from inside a command
works *despite* the lock being held — the config setter goes through
`_same_thread_hook`, which executes inline when already on the engine thread, and
the lock is an `RLock`.

## 8.4 Suggestions

`plover/suggestions.py` is the "how could I have stroked that better" engine behind
the suggestions window. `Suggestions.find(translation)` fans the looked-up text out
into a set of *candidate spellings* — as-typed, space-stripped, lowercased, and
every same-case-insensitive spelling found via `casereverse_lookup` — then probes
each through nine *wrappings*:

```python
# plover/suggestions.py:16
mods = [
    "%s",        # Same
    "{^%s}", "{^}%s", "{^%s^}", "{^}%s{^}", "{%s^}", "%s{^}",  # affix forms
    "{&%s}",     # Fingerspell
    "{#%s}",     # Command
]
```

— because the dictionary entry for "ing" is `{^ing}`, not `ing`: a reverse lookup
that didn't try the affix wrappings would miss every prefix/suffix entry. Results
come back as `Suggestion(text, steno_list)` namedtuples with outlines ordered by
`sort_steno_strokes` (§3.3: fewest strokes, then fewest keys). The
priority-respecting `reverse_lookup` (§5.2) guarantees nothing shadowed is
suggested. The engine wraps this as `get_suggestions` under the lock; the GUI's
suggestion window calls it on every `translated` hook batch with the last few
emitted words.

## 8.5 Lifecycle edges and failure modes

A collection of behaviors that only matter when things go wrong — i.e., the
section to reread while debugging:

- **Engine thread death.** The `run()` loop catches everything per-iteration
  (§2.3), so only a failure *in the loop machinery itself* can kill the thread. If
  the engine thread dies, the queue grows unboundedly and the UI freezes in
  whatever state it had — there is no watchdog. (This has historically been the
  signature of bugs in `_update` reached through paths that bypass its
  try/except-per-item protection — there are none known today.)
- **`engine.code` exists only after `_quit` ran** (`plover/engine.py:411`). `join()`
  returns it; calling `join()` without `quit()` raises `AttributeError`. The GUI
  flavors call `join()` only after their event loop exits, which only happens after
  `quit` — keep that ordering if you embed the engine (the `gui_none` main,
  fifteen lines, is the reference embedding).
- **`restart()` is `quit(-1)`** and the `-1` is interpreted by
  `scripts/main.py`'s exec dance (§2.7) — an embedded engine that doesn't implement
  the restart contract will just exit with code `-1`.
- **Machine teardown is best-effort.** `_stop` (`plover/engine.py:246`) stops the
  controller, extensions, then the machine. A machine thread wedged in a blocking
  read without honoring `finished` will hang `stop_capture`'s `join()` — which is
  why serial drivers set read timeouts and why `os._exit` backstops process exit
  (§2.7).
- **Extension failures are contained at start, not at runtime.**
  `_start_extensions` (`plover/engine.py:385`) catches and logs exceptions from
  `extension.start()` (the extension is then *not* registered as running), and a
  `KeyError` from the registry (plugin uninstalled but still enabled in config) is
  silently skipped. But once running, an extension's hook callbacks are only
  protected by `_trigger_hook`'s per-callback catch; an extension thread of its own
  is entirely on its own.
- **Stroke/translation logging is a hook consumer too, conceptually**: `log.stroke`
  and `log.translation` (called directly in `_on_stroked` and as a translator
  listener) write the opt-in `strokes.log` with rotating handlers; the toggles and
  filename flow through `_update` step 2 (§2.9). Chapter 11 covers the log module;
  the point here is that stroke logging happens **before** the `stroked` hook, so
  the log preserves order even when a hook callback throws.

## 8.6 The three engines, and writing a fourth

The concrete engine classes are intentionally thin:

| Class | Thread flavor | `_in_engine_thread` | Extras |
|---|---|---|---|
| `gui_qt.engine.Engine` | `QThread` | `currentThread() == self` | one Qt signal per hook; `signal_connect`; macOS App-Nap suppression in `run()` |
| `gui_none.engine.Engine` | `threading.Thread` | `current_thread() == self` | constructs the console add-translation tool |
| test fakes (`test/test_engine.py`) | none | `True` | run queue items inline for determinism |

A fourth flavor (an asyncio embedding, say) needs exactly: multiple-inherit
`StenoEngine` with your runner, implement `_in_engine_thread`, ensure `run()`
executes on the thread you claim, and call `start()`/`quit()`/`join()` in that
order. Everything else — including the GUI-facing signal bridge — is optional
decoration. The hard-won rule encoded by the Qt subclass: **never make GUI code a
direct hook consumer**; re-emit into your framework's event loop and keep hook
callbacks O(1).

With Part II complete, the pipeline is fully accounted for: strokes (3) from
machines (4), through dictionaries (5), the translator (6), and the formatter (7),
orchestrated by the engine (8). What remains below the line is the platform layer
the formatter's output lands on — Part III — and the application shell above it —
Part IV.

---
# Chapter 9 — Output and Keyboard Emulation

Part III descends below the portable line. This chapter covers the *shared* half of
the OS keyboard story: the interfaces every platform must implement, the key-combo
mini-language and its parser, the text-encoding traps, and a comparative map of how
the four capture/emulation backends solve the same five problems. Chapter 10 then
walks each backend in detail.

## 9.1 The platform surface

Recall the import trick from §2.8: `plover.oslayer.<module>` resolves to the active
platform's subpackage. That works only because the three subpackages export the
same module surface — the implicit interface a new platform port must fill in:

| Module | Must provide | Consumed by |
|---|---|---|
| `keyboardcontrol` | `KeyboardCapture` (a `Capture`, §4.3), `KeyboardEmulation` (an `Output`) | keyboard machine; engine |
| `log` | `NotificationHandler` (a `logging.Handler`) | `log.setup_platform_handler` (Ch. 11) |
| `i18n` | `get_system_language()` | `plover.i18n` |
| `serial` | `patch_ports_info(port_list)` | serial port enumeration in the GUI |
| `wmctrl` | `GetForegroundWindow()`, `SetForegroundWindow(w)` | main window focus/restore |
| `config` *(shared)* | `PLATFORM`, `CONFIG_DIR`, … (§2.8) | everyone |

On the Linux side `keyboardcontrol` and `wmctrl` are themselves one-line
dispatchers on the display server
(`plover/oslayer/linux/keyboardcontrol.py`):

```python
if DISPLAY_SERVER == "x11":
    from .keyboardcontrol_x11 import KeyboardCapture, KeyboardEmulation
else:
    from .keyboardcontrol_uinput import KeyboardCapture, KeyboardEmulation
```

`DISPLAY_SERVER` is simply `os.environ.get("XDG_SESSION_TYPE")`
(`display_server.py`), so Wayland *and* bare TTYs take the uinput path, and X11 the
classic path — four real backends total: **X11**, **uinput/Wayland**, **Windows**,
**macOS**. On Wayland, `wmctrl` degrades to no-ops (there is no portable way to
focus a foreign window), which is exactly the v5.3.0 fix that made `wmctrl`
optional (#1832, `NEWS.md`).

## 9.2 `GenericKeyboardEmulation`: the pacing layer

All four emulation classes derive from `GenericKeyboardEmulation`
(`plover/output/keyboard.py`), which adds exactly one concern to the abstract
`Output`: **pacing**. The engine pushes the configured
`time_between_key_presses` here (§2.9), and backends consume it through three
helpers — `delay()`, `half_delay()`, and the idiom you'll see in every backend's
send loop:

```python
def with_delay(self, iterable):
    for item in iterable:
        yield item
        self.delay()
```

The delay exists because real applications — terminals, games, remote desktops,
Electron apps — drop or reorder synthetic events arriving at full speed. Zero by
default; the first knob to turn when a user reports "Plover types garbage into
application X". Note that the delays run *on the engine thread* (§2.10's invariant
4): a large delay setting visibly stalls stroke processing, by design.

## 9.3 The key-combo language

`{#...}` metas and machine-suppression bookkeeping both speak Plover's **key-combo
language**: whitespace-separated key names, with parentheses meaning "hold while
pressing what's inside":

```text
ctrl_l(shift(z) a)   →  ctrl_l↓ shift↓ z↓ z↑ shift↑ a↓ a↑ ctrl_l↑
```

The parser, `parse_key_combo` (`plover/key_combo.py:137`), is a small token loop
over one regex; it returns a flat list of `(key_code, is_press)` events. Its
design choices matter to backend authors:

- **Backends inject name resolution.** The optional `key_name_to_key_code`
  callable maps names to whatever the platform wants — X11 keycodes, Windows
  virtual keys, mac keycodes, or (uinput) names resolved later. Unknown keys are
  *errors*, not silently dropped, and error messages bracket the offending token
  in context (`'unknown key in "ctrl([foo])"'`).
- **No duplicate holds.** Pressing a key already held is a `ValueError`;
  unbalanced parens are `SyntaxError`s. Dictionary authors get told, loudly.
- **Key names are X11 keysym names, everywhere.** The canonical vocabulary
  (`KEYNAME_TO_CHAR`, `plover/key_combo.py:8` — note the generation script kept in
  the comment) is derived from X11's keysym list and used as the *portable* naming
  layer: the Windows and macOS backends translate from these names, so a
  dictionary writing `{#exclam}` or `{#Return}` works on all platforms.
- **Modifier aliases are centralized.** `add_modifiers_aliases`
  (`plover/key_combo.py:204`) adds `control`/`shift`/`super`/`alt` for the `_l`
  variants plus `command`, `windows`, `option` — every backend calls it on its
  name table. (The v5.3.0 Wayland fix #1838 was precisely a missing call-site of
  this in the new keymap generator.)

One subtlety: combos are *not* filtered through the user's keymap or layout
semantics — `z` means "the key that produces z in the active layout" on
Windows/macOS/X11 (resolved via layout introspection, Chapter 10), and "the
physical Z position" only in fixed-layout uinput modes.

## 9.4 Encodings: where backspaces lie

Three layers disagree about what a "character" is, and the resulting bugs are
recurring enough to deserve their own section:

1. **The formatter counts code points** (§7.6's `FIXME`): `send_backspaces(n)`
   means "delete *n* Python characters".
2. **Windows and macOS deal in UTF-16.** Both inject text by code *units*:
   Windows' `KEYEVENTF_UNICODE` events take one 16-bit unit each — hence
   `to_surrogate_pair` (`plover/misc.py:73`), which manually splits astral
   code points into surrogate pairs — and macOS counts UTF-16 units explicitly
   (`len(s.encode("utf-16-le")) // 2`, `oslayer/osx/keyboardcontrol.py:512`).
   *Output* is handled correctly; the asymmetry is on *deletion*: whether one
   backspace removes an astral character or half of it is up to the receiving
   application.
3. **Applications think in grapheme clusters.** An emoji ZWJ family or a
   combining-accent sequence is one "character" to the user, several code points
   to the formatter. Deleting "é" typed as `e` + U+0301 takes two formatter
   backspaces but one keyboard backspace in most editors.

In practice this stays tolerable because steno dictionaries overwhelmingly emit
ASCII, and because the formatter's deltas usually erase exactly what Plover itself
just typed (same encoding both ways). But any "undo deletes too much/too little
with emoji/CJK/IME" issue starts here, not in the translator.

## 9.5 Four backends, five problems

Every backend answers the same five questions; the matrix is the chapter-10 map:

| Problem | X11 | uinput (Wayland/TTY) | Windows | macOS |
|---|---|---|---|---|
| **Capture** | XInput2 raw events from all slave keyboards | `evdev` grab of every keyboard device | low-level hook (`WH_KEYBOARD_LL`) in a **separate process** | Quartz event tap + dispatch thread |
| **Suppression** | per-key XInput2 grabs | grab *everything*, re-inject non-steno keys via virtual device | shared-memory scancode bitmask, hook returns 1 | tap callback returns `None` for suppressed keys |
| **Don't capture own output** | XTEST virtual device excluded from device list | virtual `py-evdev-uinput` device filtered out | `LLKHF_INJECTED` flag check | events with modifier flags passed through; output via distinct event source |
| **Layout discovery** | X keymap introspection (+ on-the-fly remapping) | static xkb layouts or live Wayland keymap fetch | `MapVirtualKeyEx`/`ToUnicodeEx` probing per foreground window | Carbon TIS layout data, hand-parsed `uchr` format + change watcher |
| **Text injection** | XTEST fake events; unmapped chars get *temporary keycodes* | virtual key events; unmapped chars via IME hex input | `SendInput` scancodes; unmapped chars via `KEYEVENTF_UNICODE` | `CGEventPost`; unmapped chars via `CGEventKeyboardSetUnicodeString` |

Two cross-cutting themes to read the table by:

**Feedback prevention.** Capture and emulation run in the same process; without
the third row, Plover would stroke on its own output. Each platform marks or
segregates injected events differently, and each mechanism has failure modes
(e.g. *other* software whose events carry `LLKHF_INJECTED` becomes invisible to
Plover on Windows).

**Modifier passthrough.** When suppression is on, the user's `Ctrl+C` must still
work even though `c` is a steno key. All four backends therefore exempt
modified key presses from steno handling: X11 ignores presses with effective
modifiers (`keyboardcontrol_x11.py:250`), uinput tracks held modifiers and passes
modified chords through (with careful key-*up* bookkeeping so keys don't stick,
`keyboardcontrol_uinput.py:352`), Windows tracks `PASSTHROUGH_KEYS`
(`keyboardcontrol.py:422`), and macOS passes any event carrying
non-Fn/non-NumPad flags (`keyboardcontrol.py:365`). The keyboard machine never
sees these events at all — a fact worth remembering when a user reports "steno
keys do nothing": check their modifier state (sticky keys, a wedged remote
session) before the machine code.

## 9.6 Invariants

1. **The platform surface is the contract** (§9.1's table) — a new module used
   from portable code must exist in all three subpackages, even if as a stub
   (the Wayland `wmctrl` no-ops are the model).
2. **Emulation calls must be synchronous and complete**: when `send_string`
   returns, the events must be queued to the OS in order. The formatter's diff
   correctness (§7.6) assumes ordering between backspaces, strings, and combos.
3. **Suppression sets are exact**: `suppress(keys)` replaces, not accumulates
   (every backend implements set-difference semantics); and suppression must be
   *off* before capture teardown — the X11 backend's `cancel()` explicitly
   un-suppresses first, and so should any new backend.
4. **Key names crossing the combo parser are X11-keysym-flavored**; extend
   `KEYNAME_TO_CHAR`/aliases centrally in `key_combo.py`, never per-backend.
5. **Pacing goes through `with_delay`** so the user's delay option applies
   uniformly — raw `sleep` calls in backends should be the rare, documented
   exception (macOS has one, §10.4).

---
# Chapter 10 — Platform Deep Dives: Linux, Windows, macOS

This is the chapter for the days when "it types fine on my machine" — a guided tour
of the four keyboard backends plus the smaller per-platform modules (notifications,
window control, serial). The code here is the least testable in the repository (CI
has no display server, no event-tap permissions, no real HID stack), so the working
knowledge lives in comments, commit messages, and now this chapter.

## 10.1 Linux / X11 (`keyboardcontrol_x11.py`, 1362 lines)

The oldest backend (2010 copyright), and — once you subtract its ~700 lines of
keysym↔Unicode tables — a sophisticated piece of X11 systems programming.

### The event loop

`XEventLoop` (`keyboardcontrol_x11.py:148`) wraps a python-xlib `Display` with the
classic *select-on-two-fds* pattern: a thread blocks in `select()` on the X
connection fd plus a self-pipe; writing `b"quit"` to the pipe is the shutdown
signal. The subtle part is the lock: python-xlib connections are not thread-safe,
and *both* the event thread and callers (suppression changes from the engine
thread) need the display — so the loop object is itself a context manager
(`with self._event_loop as display:`) that takes the lock and syncs the display on
exit. Forgetting that idiom when extending this file produces classic
X-protocol-corruption crashes (`Xlib.error.*` from deep inside unrelated calls).

### Capture: XInput2, raw and surgical

`KeyboardCapture.start` enumerates XInput2 devices and selects key events from
every enabled **slave keyboard** — plus slave *pointers*, because some NKRO
keyboards (the comment names the VicTop gaming board) expose a second
pointer-typed device carrying key events (`keyboardcontrol_x11.py:208`). The XTEST
virtual keyboard ("Virtual core XTEST keyboard") is excluded — that's where
Plover's own output comes from (§9.5's feedback rule). Events with any effective
modifier (NumLock masked out: `& ~0b10000`) are ignored on key-*down*, implementing
modifier passthrough.

Suppression is the elegant bit: instead of intercept-everything, the backend places
**per-keycode XInput2 grabs** (`xinput_grab_keycode`, with and without `Mod2Mask`
so NumLock doesn't defeat them) for exactly the bound keys, and removes grabs by
set-difference when the suppression set changes. Unsuppressed keys never even
detour through Plover. The capture keymap is the *hard-coded* QWERTY-position table
`KEYCODE_TO_KEY` (`keyboardcontrol_x11.py:62`) — physical positions, deliberately
layout-independent: Plover's keymap (§4.2) maps positions to steno, the user's xkb
layout is irrelevant on the capture side.

### Emulation: stealing keycodes from X

Output is XTEST fake events, but the interesting machinery is layout handling.
`_update_keymap` (`keyboardcontrol_x11.py:1162`) reads the server's entire
keycode→keysym table, recording for each keysym the cheapest (fewest-modifiers)
way to produce it among shift levels 0, 1 (Shift), 4, 5 (AltGr — `Mod5Mask`).
`send_string` then converts each character to a keysym (`uchr_to_keysym`:
Latin-1 maps 1:1; a 700-line `keysym2ucs` table imported from xterm covers legacy
keysyms; anything else uses the X11 Unicode convention `0x01000000 | codepoint`)
and types the mapped keycode, *transitioning* modifier state between characters
rather than re-pressing modifiers per character.

When a keysym has **no keycode at all** (emoji, CJK, anything beyond the layout),
the backend does something audacious: it **rewrites the X keyboard mapping at
runtime**. During startup it queued every unused keycode (and keycodes it
previously owned) as "custom mappings", each marked by a sentinel third keysym
`PLOVER_MAPPING_KEYSYM = 0x01FFFFFF`. `_get_mapping(…, automatically_map=True)`
(`keyboardcontrol_x11.py:1317`) pops the least-recently-used one, calls
`change_keyboard_mapping` to bind the needed keysym to it, types it, and re-queues
it at the back so it isn't reused too soon. Consequences every maintainer should
know: *every X client sees the keymap change* (keymap-watching tools go wild during
heavy Unicode output); a crash can leave stray Plover mappings behind (cleaned up
at next start by the sentinel detection); and on layouts with no free keycodes the
queue is empty and unmapped characters are silently skipped
(`send_string`'s `continue`). The backspace mapping is asserted to be *real*, not
custom — if your layout has no `BackSpace` keysym, Plover will not start outputting.

## 10.2 Linux / uinput + Wayland (`keyboardcontrol_uinput.py`, `keyboardlayout_wayland.py`, `wayland_connection.py`)

The newest backend (the reason for v5.3.0's flurry of Wayland fixes), with a
fundamentally different philosophy: **pretend to be a physical keyboard**.

### Capture: grab everything, re-emit the rest

There is no per-key grab in evdev. `KeyboardCapture` therefore takes an
*exclusive* grab (`EVIOCGRAB`) on **every keyboard-looking input device** — filtered
by `filter_devices` (`keyboardcontrol_uinput.py:53`), which requires common keys
(Esc/Space/Enter/LeftShift) and excludes the `py-evdev-uinput` virtual device to
avoid the feedback loop — and re-injects every event Plover doesn't want through a
virtual `UInput` keyboard. Suppression is thus *inverted* relative to X11: with no
suppression, everything passes through (but key events are still *reported* to
Plover so `{PLOVER:TOGGLE}` strokes work while output is off —
`keyboardcontrol_uinput.py:337`); with suppression, bound keys are consumed and
everything else is forwarded with "a little bit of delay".

Two pieces of hard-won bookkeeping:

- **Grab timing** (`_grab_devices`, `keyboardcontrol_uinput.py:249`): grabbing
  while a key is physically down leaves that key logically stuck (the release
  event goes to the grab, the press predates it — see the StackOverflow link in
  the docstring). So each device is watched until `active_keys()` is empty before
  grabbing. The Enter you pressed to launch Plover is the classic trigger.
- **Modifier chord passthrough**: a key pressed *while a modifier is held* is
  passed through, and crucially its *key-up* is passed through too even if the
  modifier was released first (`keys_pressed_with_modifier`), otherwise the
  re-injected key auto-repeats forever.

The `keyboard_selection` machine option (the Linux device-picker from #1815) simply
narrows the grabbed-device list to one name — useful when you steno on one keyboard
and type normally on another.

### Emulation: a virtual keyboard needs to know the software layout

A uinput device emits *positions*; the compositor applies the user's xkb layout to
them. So unlike every other backend, this one must know the layout **to pick which
position produces each character** — the `keyboard_layout` option forwarded by the
engine's duck-typed `_update_layout` call (§2.9's wart, now explained). Options:

- **Static layouts** — `qwerty`, `qwertz`, `dvorak`, `colemak`, `colemak-dh` — are
  generated *at import time* by running `xkbcommon` over the corresponding xkb
  definitions (`keyboardlayout_wayland.py:299`) into `{plover key name:
  KeyCodeInfo(keycode, modifiers)}` tables.
- **`wayland-auto`** fetches the *actual* current keymap from the compositor. And
  because no suitable client library dependency was acceptable, Plover speaks the
  **raw Wayland wire protocol** over the Unix socket itself
  (`wayland_connection.py` — object IDs and opcodes hard-coded, messages packed
  with `struct`, the keymap arriving as an fd over `SCM_RIGHTS` ancillary data,
  then `mmap`ed and handed to `xkbcommon`). The sequence — `get_registry`, bind
  `wl_seat`, `get_keyboard`, await `wl_keyboard::keymap` — is ~120 lines and a
  five-second timeout guard (a thread calling `connection.shutdown()`, which
  writes to a self-pipe the receive loop selects on). It's the most exotic code in
  the repository; the docstrings link wayland-book.com for the next person.

Modifier *derivation* is equally first-principles: `get_modifier_keycodes`
(`keyboardlayout_wayland.py:70`) finds modifier keys by **simulating a press of
every key** in an `xkbcommon` keyboard state and checking whether a (non-locked,
non-latched) modifier becomes depressed. Characters reachable on no level fall
back to **IME Unicode input**: `Ctrl+Shift+U`, hex digits, space — the iBus/fcitx5
convention (a startup `psutil` scan warns if neither daemon is running,
`keyboardcontrol_uinput.py:79`; a guard verifies the trigger combo itself is
mappable to avoid infinite recursion; and the comment dryly records that kitty
implements the same shortcut but can't keep up with the speed).

## 10.3 Windows (`windows/keyboardcontrol.py`, `windows/keyboardlayout.py`)

### Capture: a hook in its own process

Windows' `WH_KEYBOARD_LL` hook has a brutal constraint: the hook procedure must
return within `LowLevelHooksTimeout` milliseconds or — on Windows 7+ — the hook is
**silently removed** (the MSDN quote is preserved at
`keyboardcontrol.py:352`). A Python hook in the main process would miss that
deadline whenever the GIL is busy or a dictionary loads. Plover's answer is unique
among the backends: the hook runs in a **separate `multiprocessing.Process`**
(`KeyboardCaptureProcess`), whose only jobs are the hook callback and a Win32
message pump. Around it:

- The parent raises the timeout itself, writing `LowLevelHooksTimeout = 5000` to
  `HKCU\Control Panel\Desktop` (warning that a reboot is needed —
  `keyboardcontrol.py:351`).
- Key events cross back via a `multiprocessing.Queue`; the **suppression set
  crosses forward as a shared-memory scancode bitmask**
  (`multiprocessing.Array(c_uint64, …)`, `keyboardcontrol.py:343`) so the hook
  never blocks on IPC when deciding "suppress or not".
- A `HeartBeat` thread in the child polls `pid_exists(parent)` (hand-rolled via
  `OpenProcess`/`GetExitCodeProcess`, since psutil isn't a hard dependency there)
  and posts itself `WM_QUIT` if Plover died — no orphaned hooks eating keyboards.
- The hook ignores extended keys (`LLKHF_EXTENDED` — numpad/nav cluster),
  **injected** events (`LLKHF_INJECTED` — its own emulation), and key-downs while
  a modifier VK is held (`PASSTHROUGH_KEYS`).

Like X11, capture speaks *scan codes* (positions) via a hard-coded
`SCANCODE_TO_KEY` table — layout-independent by construction.

### Emulation: probing the layout with `ToUnicodeEx`

`KeyboardLayout` (`keyboardlayout.py:371`) builds, at construction, the full
character map of a Windows layout by brute force: for every scan code and every
shift state (Base/Shift/Ctrl/AltGr combinations; bare Alt states skipped as
non-functional), call `ToUnicodeEx` and record what comes out. Dead keys announce
themselves as a negative return — the prober then flushes the dead-key state by
translating a space, and files the result under a `dead_*` key name. Each
character keeps its *cheapest* `(virtual key, shift state)` (fewest modifiers, via
`popcount_8`), and `ss_to_vks` maps shift states back to modifier VK sequences for
replay.

Two operational details: the relevant layout is that of the **foreground window's
thread** (`current_layout_id`, `keyboardlayout.py:493` — layouts are per-window on
Windows!), so `send_string`/`send_key_combination` re-check it on every call and
rebuild the table when it changed; and any character the layout can't produce is
sent as `KEYEVENTF_UNICODE` input — code *units*, hence `to_surrogate_pair`
(§9.4). Combos resolve names through the standard alias table onto virtual keys,
with a few Windows-specific extras (`break`, `kp_enter`, …).

## 10.4 macOS (`osx/keyboardcontrol.py`, `osx/keyboardlayout.py`)

### Capture: the event tap that must not stall

Capture is a Quartz **event tap** on key-down/key-up at the session level; creating
it fails without Accessibility ("assistive devices") permission — the raised
exception's message is what users see in that case
(`osx/keyboardcontrol.py:295`). macOS shares Windows' impatience: a tap whose
callback dawdles is disabled (the docstring cites issue #484's "ignored forever
after"), so the callback does the minimum — classify, enqueue, return — with a
separate thread draining the queue into `key_down`/`key_up`. The OS still
occasionally disables the tap under load; the callback receives
`kCGEventTapDisabledByTimeout` as a meta-event and re-enables itself with a logged
warning (`osx/keyboardcontrol.py:357`). Events carrying any modifier flags beyond
Fn/NumPad pass through untouched.

### Emulation: key plans and manual modifier state

Output happens through `CGEventPost`, with the layout resolved by
`osx/keyboardlayout.py` — which loads the Carbon framework via raw ctypes, fetches
the current input source's `kTISPropertyUnicodeKeyLayoutData` blob, and then
**hand-parses the binary `uchr` keyboard-layout format** with `struct.unpack`
(`_parse_layout`, `osx/keyboardlayout.py:269` — key tables, modifier tables and
dead-key sequences alike), rather than calling Apple's `UCKeyTranslate`. An AppKit
distributed-notification observer (`LayoutWatchingCallback`,
`osx/keyboardlayout.py:135`) rebuilds the table when the user switches input
sources, so unlike Windows there's no per-send re-check.
`send_string` compiles the string into a **key plan** first
(`osx/keyboardcontrol.py:421`): consecutive characters sharing a modifier state
are batched into one raw-keycode sequence (press modifiers once, type, release),
and characters the layout can't type become `STRING_PRESS` entries sent as
keyboard events with an attached Unicode string
(`CGEventKeyboardSetUnicodeString` — the UTF-16-unit count from §9.4).

`_send_sequence` (`osx/keyboardcontrol.py:531`) is a museum-quality workaround: the
comment links the CGEventPost modifier-inconsistency bug, and the code maintains
its own `mods_flags` state, explicitly *setting* each event's flags rather than
trusting the system to track held modifiers. Three embedded rules: arrow/function
keys need `kCGEventFlagMaskSecondaryFn` ("As of Sierra we *require* secondary fn"),
key-downs of non-modifiers get a hard-coded **0.5 ms sleep** (the one raw `sleep`
exempted in §9.6), and media keys (volume, brightness, eject…) aren't CGEvents at
all but `NSSystemDefined` NSEvents built from a Gist-credited incantation
(`_get_media_event`, `osx/keyboardcontrol.py:524`), addressed via an
`NX_KEY_OFFSET` namespace in the keycode table.

## 10.5 The supporting cast

**Notifications** (`log` → `NotificationHandler`, all WARNING-and-up): Linux
implements the freedesktop Notifications D-Bus API by loading `libdbus` with
**raw ctypes** (`log_dbus.py` — 233 lines of struct definitions and message-iter
calls, to avoid a Python D-Bus dependency); Windows delegates to `plyer` with
title/body truncation tuned to `NOTIFYICONDATAW` limits (`windows/log.py`); macOS
uses `NSUserNotification` with a delegate that forces banners even when Plover is
frontmost (`osx/log.py`). When no platform handler is available, the Qt GUI
falls back to tray-icon balloons (`use_qt_notifications`, §2.7).

**Window control** (`wmctrl`): X11 sends EWMH `_NET_ACTIVE_WINDOW` /
`_NET_CURRENT_DESKTOP` client messages (switching desktops first so focus actually
lands — `wmctrl_x11.py:43`); Windows is two `user32` calls; macOS activates the
`NSRunningApplication` by pid; Wayland no-ops. This is what the `focus` command
and "second instance focuses the first" (§2.7) ultimately call.

**Serial** (`serial.patch_ports_info`): on Linux, rewrites enumerated device paths
to stable `/dev/serial/by-id` symlinks so a machine keeps its configured port
across replugs; the other platforms pass through.

**i18n** (`get_system_language`): `LC_ALL`/`LC_MESSAGES`/`LANG` on Linux; the
other platforms query their native locale APIs. Consumed by Chapter 11's
translation setup.

## 10.6 Maintainer notes

1. **None of this is covered by CI.** There is no display server, tap permission,
   or hook in the test environment; `test/` exercises the portable layers only.
   Changes here need the manual matrix: each backend × suppression on/off ×
   `{#combo}` output × non-ASCII output × toggling while keys are held.
2. **Respect the latency budgets**: the Windows hook and macOS tap callbacks are
   under OS deadlines — never add logging, allocation-heavy work, or lock
   acquisition inside them. The existing queue-and-return shape is the law.
3. **The feedback-loop filters are load-bearing** (§9.5). If emulation gains a
   new output path, it must remain invisible to the local capture: X11 via the
   XTEST device, uinput via the virtual device name, Windows via
   `LLKHF_INJECTED`, macOS via the modifier/source rules.
4. **X11 keymap mutation is global state**; prefer extending the LRU queue logic
   over "simpler" schemes that hold keycodes longer — other applications share
   that table.
5. **The Wayland code intentionally has no Wayland dependency** — if you're
   tempted to add one for a feature, know that the hand-rolled connection was a
   deliberate packaging decision (AppImage size and distro compatibility), and
   the protocol surface it implements is frozen and tiny.
6. Reference checklists when porting: §9.1's module surface, §9.5's five
   problems, and `gui_qt`'s assumption (Chapter 13) that `wmctrl` may be a no-op.

---
# Chapter 11 — Configuration, Resources, and Logging

Part IV climbs back above the engine into the application shell. This chapter
covers the three quiet infrastructure modules everything else leans on: the typed
configuration system (`plover/config.py`), the path/resource conventions
(`plover/misc.py`, revisiting §5.5's `resource.py`), and logging and
internationalization (`plover/log.py`, `plover/i18n.py`).

## 11.1 The configuration system

Plover's config file is an INI file (`plover.cfg`, in `CONFIG_DIR` — §2.8), but
`plover/config.py` is *not* a thin `configparser` wrapper: it is a declarative,
per-option schema with typed validation, computed defaults, parameterized keys, and
a cache. Understanding the `ConfigOption` shape unlocks the whole module:

```python
# plover/config.py:80
ConfigOption = namedtuple("ConfigOption", """
    name default
    getter setter
    validate full_key
""")
```

- **`getter`/`setter`** translate between the raw INI representation and Python —
  where the option lives (section/option name) and how it's serialized (raw
  string, `str()`, JSON…). Note `getter` returns the *raw* value.
- **`validate`** converts and checks the raw value, raising `InvalidConfigOption`
  — which *carries a `fixed_value`* (`plover/config.py:90`): validation failures
  are not fatal; `__getitem__` logs the error and falls back
  (`plover/config.py:522`). A corrupt option costs you that option, never the
  whole config — the same data-is-sacred philosophy as the dictionary parsers
  (§5.6).
- **`default`** is a *callable* `(config, key) → value`, because several defaults
  are computed: the default keymap is built from the system + machine (§4.2's
  fallback chain lives here, `system_keymap_option`, `plover/config.py:285`),
  default machine options come from the machine class's `get_option_info`, and
  default dictionaries from the system module.
- **`full_key`** is the most unusual member: it makes an option
  **parameterized**. `system_keymap` is not one value but one *per (system,
  machine) pair*; `full_key` expands the plain name into a tuple key —
  `("system_keymap", "English Stenotype", "Keyboard")` — using the *current*
  values of the options it depends on. Reading `config["system_keymap"]` thus
  transparently means "the keymap for the active system and machine", while the
  GUI's keymap editor can address a specific pair with a tuple key. The same
  trick parameterizes `machine_specific_options` (per machine) and
  `dictionaries` (per system — switching steno systems switches dictionary
  stacks, a fact users discover with surprise).

Options are built by a small zoo of factories (`raw_option`, `int_option` with
bounds, `boolean_option` via `misc.boolean`'s permissive `"1"/"yes"/"true"/"on"`
parsing, `choice_option` where the first choice is the default, `plugin_option`
which validates against the registry *and canonicalizes case*, `json_option`,
`path_option`) and registered in one ordered table, `Config._OPTIONS`
(`plover/config.py:433`). The comment above it states a real invariant: **order
matters** — `machine_type` must precede `machine_specific_options` and
`system_keymap` because their `full_key`/defaults read it. The table is also the
de-facto documentation of every option, its section, INI name, and default; when
adding an option, this is the only mandatory edit (the GUI's options dialog picks
some options up declaratively, Chapter 13).

Three behaviors of the `Config` class itself deserve attention:

**The cache is the source of truth once warm.** `__getitem__` memoizes validated
values per full key (`plover/config.py:511`); `__setitem__` and `update()` write
through both the INI model and the cache. Nothing invalidates the cache except
`clear()`/`load()` — which is fine because *all* mutation goes through this class,
but it means hand-editing `plover.cfg` while Plover runs does nothing until
restart (unlike dictionaries, there is no timestamp reloading for config).

**`update()` validates against a hypothetical config.**
(`plover/config.py:541`) When the GUI applies several changed options at once,
later options' `full_key`/validation must see the *new* values of earlier ones
(change machine type and machine options together, and the options must validate
against the new machine). The implementation chains a scratch dict over `self`
with `ChainMap`, validates everything first, then commits — a small two-phase
commit. This is the path `engine._update` calls (§2.9), so it runs on the engine
thread.

**Legacy migration is built into the getters.** The dictionaries option reads the
modern per-system JSON list, but falls back to parsing the pre-4.0
`[Dictionary Configuration]` section with its `dictionary_fileN` options —
*in reversed order*, because the legacy convention was lowest-priority-first
(`legacy_getter`, `plover/config.py:351`); the first modern *write* deletes the
legacy section. Config files from 2015 still load.

### Paths: `expand_path` / `shorten_path`

All path-valued config goes through `plover/misc.py`'s pair: on the way in,
relative paths are resolved against `CONFIG_DIR` (not the CWD!) and `~` expanded;
on the way out, paths under `CONFIG_DIR` are stored relative and paths under home
become `~/…`. This is why a config directory can be copied between machines and
*portable mode* (§2.8) works from a USB stick: the config file never contains an
absolute path it could avoid. `asset:` URIs (§5.5) pass through both functions
untouched, and `normalize_path` case-folds on Windows so path comparisons behave.
`DictionaryConfig` (`plover/config.py:42`) bakes the convention in: it expands on
construction and shortens in `to_dict`/`repr`.

## 11.2 Logging

`plover/log.py` wraps stdlib `logging` in a module-level singleton with a
function-based API (`log.info(…)`, `log.error(…)` — the aliases at
`plover/log.py:181`). The structure:

- **Main logger** (`"plover"`): a stderr handler at WARNING; plus, once
  `setup_logfile()` is called during startup (§2.7 — after the config dir
  exists), a rotating `plover.log` in `CONFIG_DIR` (10 MB × 9 backups) at INFO;
  plus, optionally, the **platform notification handler** (§10.5), attached by
  `setup_platform_handler()` with double exception-guarding — a platform whose
  notification stack is broken degrades to no toasts, not no Plover.
  `NoExceptionTracebackFormatter` (`plover/log.py:25`) exists for those handlers:
  a notification balloon should say `error: foo failed`, not carry a 40-line
  traceback (note the dance around CPython's `exc_text` caching, with the bug
  link).
- **Stroke logger** (`"plover-strokes"`): an entirely separate logger for the
  user-facing stroke/translation log (the paper-trail feature), driven by the
  three config options the engine pushes in `_update` step 2 (§2.9):
  `log_file_name`, `enable_stroke_logging`, `enable_translation_logging`.
  `_setup_stroke_logging` (`plover/log.py:108`) reconciles handler state against
  those — including tearing down and recreating the handler when the *filename*
  changes. One assert worth knowing: the stroke log filename must not equal the
  main `plover.log` (`plover/log.py:139`), a footgun users actually hit.

The engine calls `log.stroke(stroke)` from `_on_stroked` and registers
`log.translation` as a translator listener (§2.3) — that's the whole integration
surface. The `TODO: Figure out what to actually log here` on translations
(`plover/log.py:166`) has been there since 2013; undos are logged with a `*`
prefix.

A detail that pays off when reading logs: `LOG_FORMAT` includes `%(threadName)s`,
and Plover names its threads (`…-machine`, §4.1; `KeyboardCapture`;
`…-engine`) — a `plover.log` excerpt therefore shows you the threading story of
§2.10 in action, and a message from an unexpected thread is itself a clue.

## 11.3 Internationalization

`plover/i18n.py` is a gettext wrapper with two Plover-specific twists. Language
selection (`get_language`) tries `LANGUAGE`, then the platform's
`get_system_language()` (§9.1's surface table), then English. Catalog location
(`get_locale_dir`) checks **`CONFIG_DIR/messages` first** and falls back to the
package's bundled `messages/` via an `asset:` URI — so users can drop in their own
`.mo` files to test or override translations, the same override pattern as the
orthography wordlist (§3.1).

The package-level `_` set up in `plover/__init__.py` (§1.7) is a `Translator`
instance for the `plover` domain. Two usage idioms from §1.7 get their mechanism
here: `Translator.__call__` translates, while `Translator._` is an *identity*
function — the `_._("Keyboard")` call in the keyboard machine
(`plover/machine/keyboard.py:16`) marks a string for catalog *extraction* without
translating at import time (the GUI translates plugin names at display time).
Shipped catalogs live in `plover/messages/<lang>/LC_MESSAGES/plover.mo` (Spanish,
French, Italian, Dutch, Traditional Chinese), compiled at build time from the
`.po` sources by `plover_build_utils` (Chapter 15); the GUI additionally loads
Qt's own `qtbase_<lang>` catalog for stock-widget strings (§2.7).

The translation-catalog pitfall fixed in v5.3.0 (#1824, "Fix translation catalog
generation") is a useful cautionary tale: the extraction tooling must see every
`_(...)` call site, so translatable strings should use the canonical import
(`from plover import _`) rather than aliases the extractor won't recognize.

## 11.4 Maintainer notes

1. **Adding a config option** = one entry in `Config._OPTIONS`, positioned after
   anything its `full_key`/default reads. Pick the narrowest factory; never parse
   in the getter (that's `validate`'s job, so fallbacks work).
2. **Never bypass `Config.__setitem__`/`update`** — writing to `_config` directly
   desynchronizes the cache, and the bug will surface later as "the options
   dialog shows stale values".
3. **All user-facing paths through `expand_path`/`shorten_path`**, all bundled
   files through `asset:`. A literal absolute path in `plover.cfg` is a bug
   report waiting to happen.
4. **Config saves are atomic** (`resource_update`, same as dictionaries §5.1)
   but *synchronous* — they're small. Dictionary saves are the threaded ones.
5. **Don't log from latency-critical paths** (§10.6's rule 2); and anything
   logged at WARNING+ may become a desktop notification — write messages for
   users, not developers, at those levels.
6. Tests: `test/test_config.py` covers the option machinery (including the
   ChainMap update semantics and legacy migration), `test/test_misc.py` the path
   helpers, `test/test_log.py` the stroke-log reconciliation.

---
# Chapter 12 — The Plugin System

Chapter 2 (§2.5) introduced the runtime registry; this chapter completes the plugin
story: the loading rules and their edge cases, what it takes to *ship* a plugin, and
the `plover/plugins_manager/` package — the machinery that discovers, installs and
updates plugins from PyPI, both as a CLI and behind the GUI's Plugins Manager tool.

## 12.1 The runtime registry, in full

A second pass over `plover/registry.py` with maintainer eyes, picking up what §2.5
skipped:

**Loading order and collisions.** `registry.update()` walks the ten plugin types
in `PLUGIN_TYPES` order, and for each type all entry points in the `plover.<type>`
group, then all in the platform-scoped `plover.<platform>.<type>` group. Names are
lowercased on registration (`plover/registry.py:46`), and a later registration
**silently replaces** an earlier one with the same name. Two consequences: plugin
lookups are case-insensitive everywhere (config values, dictionary commands), and
a third-party package *can* shadow a built-in — `importlib.metadata` yields the
`plover` distribution's own entry points along with everyone else's, with no
guaranteed ordering between distributions. Shadowing is occasionally used
deliberately (replacing the `english_stenotype` system); mostly it's a support
mystery ("my machine plugin is being ignored") — `plover.log` records every
registration (`register_plugin_from_entrypoint` logs type, name and group), so the
last line for a given name wins.

**Error suppression.** A plugin whose import crashes is logged and skipped
(`suppress_errors=True` on the singleton); the rest of the registry loads. The
flag exists because the constructor is also used with `suppress_errors=False` in
build tooling, where a broken entry point should fail the build, not limp along.

**The `gui_qt` extra gate.** Entry points declaring the `gui_qt` extra, and the
whole `gui.qt.*` plugin types, are skipped when the Qt GUI isn't installed
(§2.5) — this is how one plugin distribution can ship both an engine extension and
its optional Qt tool without breaking headless installs.

**A migration artifact to be aware of.** `register_plugin_from_entrypoint` claims
to "keep track of distributions providing plugins", but what it actually keys
`PluginDistribution` records by is `entrypoint.group` — the entry-point *group
name*, not the providing distribution (`plover/registry.py:66`; modern
`importlib.metadata` entry points don't carry their distribution as conveniently
as the old `pkg_resources` API did). `list_distributions()` therefore returns
plugins grouped by *type group*, and nothing in core currently depends on it being
anything else. If you ever need true per-distribution attribution (e.g. "disable
everything from package X"), this is the first thing to fix — and the
plugins-manager side (§12.3) already does real distribution-level bookkeeping
independently.

## 12.2 Shipping a plugin

From the ecosystem's perspective, a Plover plugin is just a Python distribution
that (a) declares entry points in `plover.*` groups, and (b) is discoverable. The
full checklist, condensed from `doc/plugin-dev/` (the Sphinx guide):

1. **Entry points** in the appropriate group(s) — same syntax as Plover's own
   `setup.cfg:66` block, which doubles as the best example file. The entry-point
   *name* is the user-visible plugin name (machine names in the config dialog,
   meta names in dictionary entries).
2. **The `plover_plugin` keyword** in package metadata. The global registry
   check (`plover/plugins_manager/package_index.py:50`) requires it: a release
   without the keyword is invisible to the Plugins Manager even if listed.
3. **Registration in the
   [`plover_plugins_registry`](https://github.com/openstenoproject/plover_plugins_registry)
   repository** — `registry.json` is a curated list of PyPI package names, and it
   is the *seed* of plugin discovery (§12.3). Publication to PyPI alone is not
   enough; a PR against that repo is the actual "publish to the Plover ecosystem"
   step.
4. **Version metadata that `packaging.version.parse` accepts** — ordering,
   update detection and display all run through `parsed_version`
   (`plugin_metadata.py:30`).

There is also a *kill switch*: `unsupported.json` in the same registry repo maps
plugin names to the Plover major version they break under. The runtime check
(`plover/plugins_manager/registry.py:96`) compares majors — a plugin marked
unsupported from major N shows as `unsupported` in the manager UI for Plover ≥ N
(unless already installed). This is the community's mechanism for soft-deprecating
plugins that broke across the 4→5 transition without yanking them from PyPI.

## 12.3 `plover/plugins_manager/`: discovery and installation

The package has a clean three-layer structure: two *sources of truth*, a *merge*,
and an *installer*.

### Sources: local and global

`local_registry.list_plugins()` (`local_registry.py:11`) answers "what plugin
distributions are installed?" by scanning `importlib.metadata.distributions()` for
any distribution with at least one `plover.*` entry-point group — excluding Plover
itself — and parsing each one's `METADATA`/`PKG-INFO` into a `PluginMetadata`
namedtuple (author, summary, version, description…). Note the defensive skip of
distributions with unreadable metadata (half-uninstalled packages are a real
phenomenon on user machines).

`global_registry.list_plugins()` answers "what exists?" by way of
`find_plover_plugins_releases` (`package_index.py:13`): fetch `registry.json`,
then fan out **concurrent** PyPI JSON-API requests — a `requests_futures` session
with four workers wrapped in a ten-minute in-memory `requests_cache`
(`requests.py`) — filtering each release by the `plover_plugin` keyword. Both URLs
are overridable via `PYPI_URL`/`REGISTRY_URL` environment variables (used by tests
and mirrors), and a `capture=` parameter can dump the raw responses to JSON — the
fixture-generation mechanism for the manager's tests.

One asymmetry worth knowing when names misbehave: the local side keys packages by
`name.lower()`, the global side by `packaging.utils.canonicalize_name` (which also
folds `_`/`-`/`.` runs). A package whose name needs real canonicalization can
therefore appear twice in the merged view — harmless so far, but it's the first
suspect for any "shows as not installed although it is" report.

### Merge: `PackageState`

`plugins_manager.registry.Registry` (not to be confused with the runtime
registry!) merges the two into `PackageState` objects
(`plugins_manager/registry.py:9`) carrying `installed` and `available` version
lists and a display status: `""`/`installed` initially, then `outdated` (installed
< latest), `updated`/`removed` (after a manager action this session — note the
`current` *setter* appends to history rather than replacing), or `unsupported`
(§12.2). `__getattr__` delegates everything else to the best metadata available
(current, else latest), which is what lets the GUI treat installed and
not-installed packages uniformly.

### Installer: pip in a subprocess, via a wrapper

Actual (un)installation is delegated to **pip running in a subprocess** —
`plugins_manager.__main__.pip()` builds the command. Three accumulated subtleties:

- The subprocess does not run `pip` directly but
  `python -m plover.plugins_manager.pip_wrapper` (`pip_wrapper.py`) — a ten-line
  shim that locates pip's `console_scripts` entry point and execs it in-process.
  The wrapper exists for frozen/bundled environments where no `pip` executable is
  on `PATH` but the module is importable, and adds a Windows `Ctrl+C` handler
  reset so installs are interruptible.
- **Where plugins go**: inside a virtualenv, the venv; otherwise `--user`
  (the user site directory) — and since the user site may be *disabled* in the
  running interpreter (frozen builds again), the parent prepends
  `site.USER_SITE` to the subprocess's `PYTHONPATH` so pip can see already
  user-installed packages (`__main__.py:21`). The
  `running_under_virtualenv` check covers both venv and legacy virtualenv
  (`utils.py:35`).
- Installs use `--upgrade-strategy=only-if-needed` to avoid pip "helpfully"
  upgrading Plover's own pinned dependencies out from under it.

The console script `plover_plugins` (`setup.cfg:70`) exposes this as a CLI —
`install`/`uninstall`/`list`/`check` proxy to pip, `list_plugins [--freeze]`
prints the merged view — and in bundled distributions it's reached as
`plover -s plover_plugins …` (§2.7's script multiplexer; this is *the* documented
way to install plugins on a frozen install without the GUI).

After any install/uninstall, **a restart is required** — entry points are scanned
once at startup (§2.7), and Python can't reliably un-import a package. The GUI
wires this through `engine.restart()` and the `-1` exec dance (§8.5); the CLI just
tells you. `utils.description_to_html` rounds out the package: it renders a
plugin's long description (Markdown/reST/plain, via `readme_renderer` — the same
library PyPI uses) with Pygments CSS for the manager's detail pane (Chapter 13).

## 12.4 Maintainer notes

1. **Two registries, two vocabularies.** `plover.registry` deals in *plugins*
   (entry points, loaded objects); `plover.plugins_manager` deals in *packages*
   (distributions, versions). A package provides many plugins; keep the terms
   straight in code review and the UI.
2. **The ecosystem's integrity rests on `registry.json` + the keyword check.**
   Both are allow-lists; neither validates code. The manager runs `pip install`
   on whatever the registry lists — curation of that repo *is* the security
   model, so treat additions to it accordingly.
3. **Network code must degrade.** `Registry.update()` already catches fetch
   failures (offline users get their installed list and no update badges); keep
   that property for any new network feature, and keep it *off the engine
   thread* (the GUI runs it in the background, Chapter 13).
4. **Case-insensitivity is layered**, not global: runtime plugin names are
   lowercased at registration; package names are lowercased locally and
   canonicalized globally. When matching across layers, canonicalize explicitly.
5. **There is no test coverage for `plover/plugins_manager/` at all** — the
   `# TODO add tests for this method` at `plugins_manager/registry.py:78` is the
   code's own acknowledgment, and nothing in `test/` touches the package.
   Changes here need manual verification (ideally offline *and* online); the
   `capture=` parameter of `find_plover_plugins_releases` exists precisely to
   snapshot real PyPI responses if you want to start building fixtures.

---
# Chapter 13 — The Qt GUI

`plover/gui_qt/` is the largest subpackage (~4,800 hand-written lines plus as much
again generated), yet architecturally it is deliberately shallow: every window is a
thin Qt view over the engine's public API and signals (Chapter 8), with no business
logic of its own. This chapter covers the package's anatomy and code-generation
pipeline, the main window as wiring hub, the declarative options dialog, the
dictionary UIs, the steno tools, and the Plugins Manager front-end.

## 13.1 Anatomy and the UI build pipeline

Three kinds of file live side by side (§1.4's rule 3):

- **Hand-written widgets** — everything discussed below.
- **`foo_ui.py`, generated from `foo.ui`** (Qt Designer XML). Generation is a
  custom setuptools command in `plover_build_utils/setup.py:101`: it runs
  `pyside6-uic --from-imports`, then post-processes the output through two hooks
  (`plover_build_utils/qt_ui_hooks.py`):
  - `convert_ui_translations` rewrites every
    `QCoreApplication.translate("Ctx", "Msg")` into Plover's gettext `_("Msg")`,
    *injecting an `i18n:` comment* naming the widget and field above each call —
    that's how Designer strings end up in the same translation catalog as code
    strings (§11.3), with context for translators.
  - `remove_ui_autoconnection` strips `connectSlotsByName`, so there are **no
    implicit name-based signal connections** anywhere — every connection is
    either declared in the `.ui` file or made explicitly in code. When a slot
    isn't firing, you never have to wonder about the naming convention.

  Generation is mtime-skipped, so editing a `.ui` file and rebuilding (the
  build_py dependency chain runs it automatically under tox; Chapter 15)
  refreshes only what changed. **Never edit a `_ui.py` by hand** — the next build
  silently overwrites it.
- **`resources_rc.py`, generated from `resources.qrc`** by `pyside6-rcc` — icons
  addressed as `":/resources/foo.svg"` throughout.

Supporting singletons: `appearance.py` (the light/dark/system mode applied from
config), `log_qt.py` (a `logging.Handler` that re-emits records as a Qt signal —
the thread-safety trick again — feeding the tray icon's balloon messages when no
platform notification handler exists, §10.5), and `steno_validator.py` (a
`QValidator` over `Stroke.normalize_steno`, used by every steno input field).

## 13.2 `MainWindow`: the wiring hub

`MainWindow.__init__` (`plover/gui_qt/main_window.py:31`) is 130 lines of pure
composition, and reading it top to bottom is the best tour of how GUI pieces meet
the engine. The highlights, in order:

**Tools are plugins.** The Tools menu, toolbar, and toolbar context menu are all
populated from `registry.list_plugins("gui.qt.tool")`
(`main_window.py:91`): each tool class contributes `TITLE`, optional `ICON` and
`SHORTCUT` class attributes, and — a nice touch — its *docstring* becomes the
toolbar tooltip. The base class `Tool` (`tool.py`) is just
`QDialog + WindowStateMixin` with a title convention; a third-party tool plugin
needs nothing else.

**Dialogs are per-name singletons.** `_activate_dialog`
(`main_window.py:175`) keeps one live instance per name in `_active_dialogs`;
re-activation raises the existing window. The `manage_windows=True` variant — used
for dialogs opened *by stroke* (`{PLOVER:LOOKUP}` etc., wired from the §8.1
UI-request signals a few lines below) — snapshots the foreground window via
`oslayer.wmctrl` first and **restores focus to it when the dialog closes**: you
stroke `{PLOVER:ADD_TRANSLATION}` from your editor, define a word, and land back
in the editor. (On Wayland both halves degrade gracefully: `wmctrl` no-ops, and
`activateWindow()` is skipped — `utils.is_wayland()` — because Wayland forbids
self-activation.)

**Close ≠ quit.** `closeEvent` (`main_window.py:304`) hides to the tray instead
of quitting (with a one-time "Application is still running" balloon), unless no
system tray exists, in which case closing quits for real. Actual shutdown is
driven by the engine's `quit` signal → `quit_application`, which closes dialogs,
saves window state and stops the Qt event loop; `Application.run` then `join()`s
the engine (§2.7).

**Window state is `QSettings`, not `plover.cfg`.** `WindowStateMixin`
(`utils.py:52`) persists geometry (and `QMainWindow` state, and per-window
extras like hidden toolbar buttons) under each window's `ROLE` key, via Qt's
native settings store. Config holds *behavior*; QSettings holds *layout* — two
stores, deliberately.

**Config failure handling**: if `engine.load_config()` fails, the options dialog
is opened immediately (`main_window.py:141`) — the GUI equivalent of
§8.2's reset-to-defaults contract. And note the very last line: the engine is
started only *after* the window exists and events have been processed, so early
hooks have a connected UI.

`TrayIcon` (`trayicon.py`) reduces engine state to three icons — `disconnected`
(machine not running), `disabled`/`enabled` (machine up, output off/on) — with a
click toggling output. Display-time translation happens here: machine *names* are
registered untranslated and wrapped in `_()` only when shown (the
`_._("Keyboard")` extraction-marker idiom from §11.3 exists precisely for this).

## 13.3 The declarative options dialog

`ConfigWindow` (`config_window.py:342`) is the GUI mirror of §11.1's option
schema: a literal data table of tabs × `ConfigOption(label, option_name,
widget_class, tooltip)` rows, rendered into a form. The widget classes
(`BooleanOption`, `IntOption`, `ChoiceOption` with display-label dicts,
`FileOption`, `KeymapOption`, `MultipleChoicesOption`…) share a tiny duck-typed
contract: a `valueChanged` signal and a `setValue` method. Edits accumulate in a
`ChainMap` scratch layer over the engine's config and are committed wholesale on
OK/Apply through `engine.config = …` — one reconciliation, one
`config_changed` hook (§2.9).

Two mechanisms make it more than a form generator:

- **Dependent options.** `machine_specific_options` and `system_keymap` declare
  dependencies on `machine_type`/`system_name`; when the user changes the
  machine, `on_option_changed` (`config_window.py:751`) recomputes the dependent
  option's value against the *pending* selection, discards its unsaved edits,
  and **rebuilds its widget in place** — the GUI twin of `Config.update`'s
  ChainMap validation (§11.1).
- **Machine-options widgets are plugins resolved by class.** The
  `gui.qt.machine_option` entry-point names are *class paths*
  (`plover.machine.base:SerialStenotypeBase = …SerialOption`, `setup.cfg:79`),
  and the lookup walks the machine class's MRO — so any third-party machine
  deriving from `SerialStenotypeBase` automatically gets the serial port widget
  (with its port-scanning combo box using `serial.patch_ports_info`, §10.5),
  while `KeyboardOption` and `PloverHidOption` provide bespoke panes (including
  the arpeggiate/first-up mutual exclusion from §4.3 and the Wayland keyboard
  picker from §10.2). `NopeOption` — a label saying *"Nothing to see here!"* — is
  the fallback for machines with no options.

## 13.4 Dictionaries: the widget and the editor

`DictionariesWidget` (`dictionaries_widget.py`) — the main window's central
widget — is built around `DictionariesModel`, a `QAbstractListModel` whose rows
*are* the config's `dictionaries` list (§11.1) joined with the engine's loaded
state. Everything the user does — drag-and-drop reorder, drag-in files, add/new
(via the format registry's extensions, §5.3), enable/disable checkboxes,
remove — becomes a new config list published through `engine.config`, with the
model keeping its own bounded **undo stack** (20 entries) of config snapshots.
Loaded-state decorations ride the §8.1 hooks: `dictionary_state_changed` flips
per-row loading/error icons (an `ErroredDictionary`'s exception becomes the
tooltip — §5.4's payoff), and the "favorite" marker tracks the first writable
dictionary, i.e. where `add_translation` will write (§5.2). The
`classic_dictionaries_display_order` option only reverses the *view*: the model
internally stays in priority order, and the widget's edit menu is exported
wholesale into the main window's Edit menu (`main_window.py:47`).

`DictionaryEditor` (`dictionary_editor.py`) is a `QAbstractTableModel` over the
*entries* of the selected dictionaries: steno, translation, and source
dictionary columns, with regex-ish filtering, in-place editing (writes go to the
owning `StenoDictionary`, marked modified, saved on dialog accept), its own
operation-based undo, and — the §3.3 payoff — sorting by
`steno_to_sort_key`, so outlines order stenographically with unparseable entries
sorting first (where the user can see and fix them). New-entry steno input is
validated by `StenoValidator`.

## 13.5 The steno tools

**Paper tape** (`paper_tape.py`): a list model fed by the `stroked` signal with
two render styles — *Paper* (one column per key in steno order, the classic
stenotype tape, computed from `system.KEYS`/`KEY_ORDER`) and *Raw* (the steno
string) — plus clipboard/drag support and save-to-file.

**Suggestions** (`suggestions_dialog.py`/`suggestions_widget.py`): listens to
`translated`, reconstructs the last few emitted words from the new actions, and
displays `engine.get_suggestions` results (§8.4) — formatted via the shared
widget also reused by the lookup dialog.

**Lookup** (`lookup_dialog.py`): fifty lines; a text field feeding
`engine.get_suggestions` (§8.4) — so "lookup" is really *reverse* lookup with
the affix-wrapping probes, displayed through the same suggestions widget.

**Add translation** (`add_translation_dialog.py` + `add_translation_widget.py`)
is the deepest tool, because it must let you *stroke into a dialog* without
corrupting your real translator state. Its `_set_engine_state`
(`add_translation_widget.py:117`) is the canonical client of §8.2's
state-surgery API — inside one `with engine:` lock scope it swaps
`translator_state` and `starting_stroke_state`, and installs the
dictionary-filter that hides "normal" entries so the strokes field shows raw
steno (the filter deliberately lets `=undo`, `{#…}` and `{PLOVER:…}` mappings
through — you can still undo and toggle while the dialog is open,
`add_translation_widget.py:129`). Focus switches between the strokes and
translation fields swap between a pristine state and your saved one via a Qt
event filter; closing restores everything. The `translation_frame_opacity`
option exists for this dialog (so you can see the text under it), and the
`gui_none` headless flavor implements the same flow in console form.

## 13.6 The Plugins Manager front-end

`gui_qt/plugins_manager.py` puts a face on Chapter 12: the package list is a
**class-level** `Registry` instance (state survives reopening the dialog —
`plugins_manager.py:30`), refreshed on a plain background `Thread` (network I/O
off both the GUI *and* engine threads) signaling back via `_packages_updated`.
Install/uninstall runs the §12.3 pip subprocess with its output streamed live
into a `RunDialog`; completed operations flip `PackageState` statuses, enabling
the **Restart** button — which is just `engine.restart()`, triggering the §2.7
exec dance. The detail pane renders `description_to_html` output in an
`InfoBrowser` (a `QTextBrowser` that opens links externally). Every install is
gated by a security warning — *"Installing plugins is a security risk. A plugin
can contain virus/malware…"* — with **No** as the default button
(`plugins_manager.py:202`): the §12.4 observation that registry curation is the
only security model, surfaced verbatim to the user.

## 13.7 Maintainer notes

1. **All engine access from widgets is signals in, public API out** (§2.4's
   rule). The few synchronous calls (`lookup`, `get_suggestions`,
   `dictionaries`) are `@with_lock` reads — fast. Never call a queued mutation
   and immediately read it back; reconcile on `config_changed` instead (that's
   why every widget that *writes* config also *listens* to it).
2. **GUI tests are thin** (`test/gui_qt/`: the dictionaries-widget model, the
   steno validator, and an i18n file check). Treat model classes
   (`DictionariesModel`, `DictionaryItemModel`, `TapeModel`) as the testable
   surface and keep logic in them, not in the widgets.
3. **Adding an option to the config dialog** = a row in the `ConfigWindow`
   mappings table (after the `Config._OPTIONS` entry, §11.4); adding a tool = a
   `Tool` subclass + a `gui.qt.tool` entry point — no main-window edits needed.
4. **Respect the two-store split**: behavior in `plover.cfg`, geometry in
   `QSettings`. Users *will* sync the former between machines.
5. The `.ui` workflow: edit in Qt Designer, rebuild, and let
   `convert_ui_translations` worry about i18n — but write any *dynamic* strings
   with explicit `_(…)` + an `# i18n:` comment, or translators get no context
   (the catalog-generation fix #1824 was exactly this class of problem).

---
# Chapter 14 — Startup, CLI, and Headless Mode

The shortest chapter of Part IV ties off the application shell: the four
console entry points, the frozen-distribution launcher, the remote-control CLI,
and `gui_none` — which doubles as the reference example of driving the engine
without Qt.

## 14.1 The entry points

`setup.cfg:67` declares three console scripts; frozen bundles add a fourth path:

| Command | Target | Role |
|---|---|---|
| `plover` | `plover.scripts.main:main` | the application (§2.7's walkthrough) |
| `plover_send_command` | `plover.scripts.send_command:main` | remote-control a running instance |
| `plover_plugins` | `plover.plugins_manager.__main__:main` | plugin CLI (§12.3) |
| *(bundled builds)* | `plover.scripts.dist_main:main` | wrapper that re-execs `plover` with a configured environment |

One §2.7 leftover worth pinning down: `plover --log-level debug` only raises the
*stderr and file handler* verbosity (`log.set_level`, §11.2) — stroke logging is a
separate, config-driven mechanism.

## 14.2 `dist_main`: how frozen builds launch

The AppImage/installer/app-bundle executables don't run `scripts.main` directly;
they run `dist_main` (`plover/scripts/dist_main.py`), which re-execs
`python -m plover.scripts.main --gui qt` after preparing the environment. Its
twelve lines encode two distribution policies:

- **User plugins live inside the config tree.** `PYTHONUSERBASE` is pointed at
  `CONFIG_DIR/plugins/<platform>` before exec — so `pip install --user` from the
  Plugins Manager (§12.3) lands there, surviving application upgrades (the
  bundle is replaced, the config dir isn't), separated per platform tag.
- **`--no-user-plugins` is implemented as Python's own `-s` flag**: the option is
  removed from Plover's argv and `-s` (don't add the user site directory) is
  inserted into the *interpreter's* arguments
  (`dist_main.py:12`) — making the plugin directory simply non-importable. This
  is the standard first step when debugging a crash-on-startup that might be a
  broken plugin: launch with `--no-user-plugins` and see if it persists.

The Windows branch repeats §2.7's `subprocess.Popen`-instead-of-`execv`
workaround (CPython issue 19066: `execv` on Windows detaches the console
incorrectly).

## 14.3 `plover_send_command`: the remote control

`send_command.py` is a Controller *client* (§2.7): it constructs the same
`Controller`, and the polarity check reads inverted at first glance —

```python
# plover/scripts/send_command.py:25
with Controller() as controller:
    if controller.is_owner:
        log.error("sending command failed: no running instance found")
        sys.exit(1)
    controller.send_command(args.command)
```

— if we managed to *bind* the socket, no Plover was running (and our exit
releases it again). Otherwise the command string travels as a
`("command", "name:args")` tuple to `engine._on_control_message`, which executes
it with `force=True` (§2.9) — so `plover_send_command toggle` works even while
output is disabled, exactly like the built-in `{PLOVER:…}` permission table
promises. Typical uses are window-manager keybindings (`… lookup`,
`… toggle`) and scripted workflows (`… set_config:'system_name':'…'`). The same
transport is reachable from any language: connect to the §2.7 socket/pipe with
`multiprocessing.connection.Client` and the fixed `b"plover"` authkey. (That
authkey is an integrity check, not a secret — on multi-user systems the real
access control is the socket's file permissions in the temp directory.)

## 14.4 `gui_none`: the engine with no GUI

Selected with `plover --gui none` (or by priority when Qt isn't installed,
§2.7), `gui_none.main` is the **reference embedding** — quoted in full back in
§2.3's discussion, it amounts to: build
`Engine(config, controller, KeyboardEmulation())`, `load_config()`, hook `quit`
to an `Event`, `start()`, wait, `join()`. Anyone writing a custom front-end
(a daemon, an asyncio service, a test harness) should start from these fifteen
lines plus the §8.6 checklist.

Its one feature beyond running the pipeline is the console add-translation flow,
`gui_none/add_translation.py` — and it earns a close reading as **the purest
example of an engine client**, using nothing but public API and hooks. It's a
three-state machine driven entirely by repeated `{PLOVER:ADD_TRANSLATION}`
strokes:

1. **First trigger**: push the current `(translator_state,
   starting_stroke_state)` onto a stack, clear to pristine, and install a
   dictionary filter hiding everything except the trigger stroke itself — from
   now on, strokes emit raw steno (the headless equivalent of the Qt dialog's
   strokes field, §13.5).
2. **Second trigger**: the outline is read straight out of the translator's
   state — `state.translations[:-1]` (everything but the trigger stroke),
   flattened to steno strings. Then `clear_translator_state(undo=True)`
   physically erases the typed steno (§8.2), and the *translation* phase begins:
   the object connects itself to the **`send_string` and `send_backspaces`
   hooks and reconstructs the translation text from Plover's own output**
   (`send_string` appends, `send_backspaces` truncates,
   `add_translation.py:36`). No text widget — the user's editor is the text
   widget, and the hook stream is the model.
3. **Third trigger**: disconnect the hooks, `engine.add_translation(strokes,
   translation.strip())` (which also saves the dictionary, §8.2), undo the
   typed-out translation, and pop the saved state.

A one-stroke abort is built in: if the second trigger arrives with nothing but
the trigger stroke in history, the flow unwinds. The same state-stack discipline
as the Qt dialog (§13.5), implemented in eighty lines with zero UI dependencies —
when designing a new engine-facing feature, sketch it against this API surface
first; if it can't be done here, it probably needs a new hook or engine method,
not a GUI workaround.

## 14.5 Startup paths, consolidated

With every piece now covered, the full launch decision tree fits in one place:

```mermaid
flowchart TD
    A["plover / dist_main"] --> B{"-s script?"}
    B -->|yes| C["run other console script in-process (§2.7)"]
    B -->|no| D["registry.update()"]
    D --> E{"Controller bind?"}
    E -->|owner| F{"--gui / priority"}
    E -->|in use| G["send 'focus' to running instance; cleanup+restart if stale"]
    F --> H["gui_qt.main: QApplication + MainWindow + Engine(QThread)"]
    F --> I["gui_none.main: Engine(Thread) + Event"]
    H & I --> J["engine.start() → _start: output, _update(full), controller listener"]
    J --> K{"exit code"}
    K -->|-1| L["os.execv: restart (plugin installs, engine.restart)"]
    K -->|else| M["os._exit after manual atexit"]
```

Cross-references for each edge: the script multiplexer and restart dance (§2.7),
`_start`'s reconciliation (§2.9), the Qt application shell (§13.2), the headless
shell (§14.4), and the second-instance behavior (§2.7, §14.3).

---
# Chapter 15 — Build, Packaging, and Distribution

Plover ships as wheels and sdists for Python users, and as a Linux AppImage, a
Windows portable/installer, and a macOS app/DMG for everyone else — built from one
repository by a stack of small, composable pieces: setuptools custom commands,
`plover_build_utils`, tox as the single front door, and a *generated* GitHub
Actions workflow. This chapter maps the stack top to bottom, then walks the
release process.

## 15.1 The layers

| Layer | File(s) | Role |
|---|---|---|
| PEP 517/518 | `pyproject.toml` | build backend (`setuptools.build_meta`) + build requirements (note **PySide6 is a build dependency** — UI generation needs `pyside6-uic`); also hosts the towncrier config (§15.7) |
| Metadata & plugins | `setup.cfg` | §1.4's "part of the architecture" file: package list, entry points, extras |
| Custom commands | `setup.py` | ~400 lines registering platform `bdist_*`, `launch`, `patch_version`, and wiring the build chain |
| Shared tooling | `plover_build_utils/` | importable helpers used by setup.py, tox, CI and the platform scripts |
| Front door | `tox.ini` | every developer/CI action is a tox environment |
| Automation | `.github/workflows/ci.yml` | generated from a template + context (§15.6) |

Version metadata is *stored in code* (`plover/__init__.py:18`'s `__version__`) and
extracted by `setup.py` with an `exec` (its own `TODO` admits this is inelegant,
`setup.py:18`). Between releases, `setup.py patch_version` stamps a PEP 440 local
version derived from `git describe` (`5.3.0+12.gabcdef` style, `setup.py:48`) into
`plover/__init__.py`, `doc/conf.py`, and every translation catalog's header — CI
runs this so artifacts from `main` self-identify.

## 15.2 The command chain

`setup.py` assembles a dependency chain around the standard commands
(`setup.py:31`, `:373`):

```text
develop ──▶ build_py ──▶ build_ui          (pyside6-uic + hooks, §13.1)
                    └──▶ compile_catalog   (babel: .po → .mo)
```

So `pip install -e .` (which tox's `usedevelop` environments use) and every wheel
build regenerate stale `_ui.py`/`resources_rc.py`/`.mo` files automatically —
the reason generated files can live in-tree without a separate "codegen" step.
Babel's four catalog commands (`extract_messages`, `init_catalog`,
`update_catalog`, `compile_catalog`) are configured by
`babel_options` in `plover_build_utils/setup.py`, including the custom extraction
comment tags that pair with the UI hook's `i18n:` comments (§13.1).

The per-platform binary commands are thin wrappers that build a wheel first and
hand it to a shell script: `bdist_win` → `windows/dist_build.sh`, `bdist_app` /
`bdist_dmg` / `notarize_{app,dmg}` → `osx/*.sh`, `bdist_appimage` →
`linux/appimage/build.sh` (each registered only on its own platform —
`tox -e setup -- bdist_appimage` simply has no such command on macOS). `launch`
(behind `tox -e launch`) runs `plover.scripts.main` from the source tree with
the project prepended to `PYTHONPATH` — and once more the Windows
`Popen`-not-`execv` workaround makes its third appearance (§2.7, §14.2).

## 15.3 Dependencies: the `reqs/` scheme

Requirements are split by concern, one file each, combined per use case:

- `dist.txt` — runtime dependencies, heavily annotated with **environment
  markers** (`python-xlib; "linux" in sys_platform…`): one file serves all
  platforms. Extras live in `dist_extra_gui_qt.txt` (PySide6) and
  `dist_extra_log.txt` (platform notification deps) — this is what makes the
  headless install (§12.1's `gui_qt` gate) possible.
- `constraints.txt` — the *pins*, applied with `-c` everywhere (it's where
  `plover-stroke==1.1.0` and `xkbcommon<1.1` live); requirement files state
  *what*, constraints state *which version*.
- `bootstrap/build/setup/test/ci/packaging/release/code_quality.txt` — tooling
  per task; `dev.txt` is the kitchen-sink aggregate (`-r` includes) you
  installed in §1.5.

Installation in tox goes through
`plover_build_utils.install_wheels` (`tox.ini:12`): everything is first built
into wheels cached under `.cache/wheels`, then installed from that cache —
repeat environment creation becomes seconds instead of minutes, and CI shares
the same cache. The module whitelists which pip options it forwards
(`install_wheels.py:19`) so it can split arguments between the `pip wheel` and
`pip install` phases. `check_requirements.py` closes the loop in CI by verifying
installed versions actually satisfy the requirement files.

## 15.4 The tox environments

All but the version-matrix environments share one virtualenv
(`envdir = {toxworkdir}/dev`, §1.5), so switching tasks is cheap. The cast
(`tox.ini:50` onward):

| Env | What it does | Notes |
|---|---|---|
| `test` (default) | `pytest` | sets `QT_QPA_PLATFORM=offscreen` — GUI tests run without a display |
| `py310`–`py313` | per-version pytest | own envdirs, lighter deps |
| `launch` | run from source | `usedevelop`, passes `DISPLAY`/`XDG_RUNTIME_DIR` through |
| `setup` | arbitrary `setup.py` command | passes the macOS signing/notarization secrets through |
| `packaging_checks` | `python -m build` + `twine check --strict` + `check-manifest` | the pre-release sanity gate |
| `plugins_install` | install plugins into the dev env | for hacking on plugins against source Plover |
| `release_prepare` / `release_finalize` | §15.7 | thin wrappers over `functions.sh` |

`functions.sh` is the bash counterpart of `plover_build_utils` — option parsing,
logged `run` wrappers, and the bigger orchestration functions
(`packaging_checks`, `release_*`, `osx_standalone_python`, `bootstrap_dist`)
shared between tox and the platform scripts.

## 15.5 Platform packaging

All three platform builds follow the same recipe — *assemble a standalone Python,
install the Plover wheel plus dependencies into it, prune, wrap in the native
format* — with per-platform variation in each step:

**Linux AppImage** (`linux/appimage/build.sh`): builds (or reuses, with
`--docker`, a container for maximum-compatibility glibc) a relocatable Python,
installs the wheel, prunes via `blacklist.txt`, and packs with `appimagetool`;
`apprun.sh` is the entry shim. The result is the distribution channel for every
Linux user not on a distro package.

**Windows** (`windows/dist_build.sh` — run *through bash* even on Windows, which
is why `bdist_win` has a `--bash` option): downloads the embeddable Python
matching `dist_deps.sh`, installs the wheel, then optionally `--trim`s
(`plover_build_utils/trim.py` deleting `dist_blacklist.txt` patterns +
`source_less.py` replacing `.py` sources with compiled `.pyc` to halve the
size), `--zipdir`s into the portable zip, and `--installer` compiles
`installer.nsi` with NSIS. The v5.3.0 installer fix (#1842 in `NEWS.md`) lives
in that `.nsi` file — the installer is code too, and it regularly has bugs.

**macOS** (`osx/make_app.sh` + `make_dmg.sh`): `osx_standalone_python` (in
`functions.sh`) assembles a relocatable framework Python; the app bundle gets
the §2.8-relevant directory layout (remember `oslayer/config.py`'s `.app`
special case), is code-signed (`MACOS_CODESIGN_IDENTITY`), notarized via the
`notarize_*.sh` scripts (Apple's `notarytool`, credentials from the
`MACOS_NOTARIZE_*` secrets — the passenv list in `tox.ini`'s setup env), and
wrapped in a themed DMG. `check_universal.sh`/`find_non_universal_wheels.py`
police architecture coverage for universal2 builds.

Shared utilities round it out: `download.py` (fetch-with-checksum into
`.cache/`, used for Python runtimes and AppImage tools), `zipdir.py`,
`tree.py` (debug listings), `get_pip.py`.

## 15.6 CI: a generated workflow

`.github/workflows/ci.yml` is 1,450 lines and **must not be edited by hand**:
it is rendered by `.github/workflows/ci/workflow_generate.py` from
`workflow_template.yml` (Jinja2, with custom `<% %>` delimiters so the template
remains valid-ish YAML) and `workflow_context.yml` (job definitions using YAML
anchors — which the generator *expands*, since its custom loader rejects
anchors in the output precisely because GitHub Actions doesn't support them).
Edit the template/context, re-run the generator, commit both.

The job graph, from `workflow_context.yml:35`: an **Analyze** job computes
*skip caches*; then platform tests (Linux/macOS/Windows), a Python version
matrix (3.10–latest), a separate **Qt GUI** test job (the only one that runs
`test/gui_qt`; the platform jobs pass `-p no:pytest-qt --ignore=test/gui_qt`),
**Packaging** (the `packaging_checks` env) and **Code Quality**; then the three
platform **builds** gated on their platform's tests, with macOS adding
notarize jobs for app and DMG.

The skip-cache mechanism is the clever part: for each job, `git_tree_sha1`
(`functions.sh:253`) hashes the git tree *minus* per-job skiplists
(`skiplist_job_test.txt`, `skiplist_os_linux.txt`, …) — so a docs-only change,
or a Windows-only change, produces the same tree hash for the Linux test job as
the previous run, hits the `actions/cache` entry, and the job short-circuits.
Maintaining the skiplists *is* maintaining CI cost: when adding a top-level
file or directory, decide which jobs' results it can't affect and list it.

## 15.7 Releases and the changelog

The changelog is **towncrier**-managed: contributors add a fragment file under
`news.d/<section>/<id>.<type>.md` (sections `feature`/`bugfix`/`api`; types
`core`, `dict`, `ui`, `linux`, `osx`, `windows` — and `break`/`dnr`/`new` for
the API section; configured in `pyproject.toml`), and `NEWS.md` is assembled at
release time. PR review should insist on a fragment for anything user-visible —
it's the only changelog there is.

The release itself is two tox invocations
(`functions.sh:300`):

1. `tox -e release_prepare -- X.Y.Z` — `patch_version X.Y.Z`, regenerate and
   stage the translation template and catalogs (`extract_messages` +
   `update_catalog`), and `towncrier build` (which consumes the fragments and
   rewrites `NEWS.md`).
2. `tox -e release_finalize` — commit (`Release version X.Y.Z`), tag `vX.Y.Z`,
   and *print* the push instructions rather than pushing: the human pushes the
   commit, waits for CI to go green, then pushes the tag — tag push is what
   triggers the artifact-publishing CI path. The deliberate pause between the
   two pushes is the last quality gate.

## 15.8 Maintainer notes

1. **Wheel-first**: every binary package embeds the *wheel*, so anything wrong
   in a frozen build that also exists in `pip install plover` is not a
   packaging bug. Bisect by testing the wheel directly first.
2. **Generated artifacts have single sources of truth**: `ci.yml` ← template +
   context; `NEWS.md` ← `news.d/`; `_ui.py`/`_rc.py`/`.mo` ← build chain;
   `__version__` ← `patch_version`. Hand-edits to any of them will be
   overwritten without warning.
3. **Adding a runtime dependency** touches at least: `reqs/dist*.txt` (with
   markers), `reqs/constraints.txt` (pin), and — for frozen builds — possibly
   the platform blacklists (so the new package isn't trimmed away) and the
   AppImage/macOS dependency scripts. Forgetting the last group ships broken
   binaries while CI tests pass; the packaging job does not catch it.
4. **The build requires Qt**: even sdist→wheel builds need `pyside6-uic`. Keep
   the `pyproject.toml` build requirements in sync with whatever
   `plover_build_utils/setup.py` invokes.
5. The shell layer (`functions.sh`, platform scripts) is tested by *being run
   in CI*, nothing else — change it in small commits and watch the build jobs,
   not just the test jobs.

---
# Chapter 16 — The Test Suite

Plover's tests (~9,600 lines under `test/`) punch above their line count because
of three purpose-built harnesses in `plover_build_utils/testing/`: a
`parametrize` helper that keeps table-driven tests readable, a **blackbox DSL**
that expresses whole-pipeline scenarios as docstrings, and a `dictionary_test`
class decorator that gives any dictionary format a full conformance suite. This
chapter covers the fixtures, the three harnesses, and — just as important — the
map of what is *not* tested.

## 16.1 Layout and fixtures

`pytest.ini` points at `test/`, defines the `gui_qt` marker, and that's all the
configuration there is. The real setup lives in `test/conftest.py` (quoted in
full — it's short):

```python
os.environ["LANGUAGE"] = "C"          # before any plover import!

@pytest.fixture(scope="session", autouse=True)
def setup_plover():
    registry.update()
    system.setup(DEFAULT_SYSTEM_NAME)

pytest.register_assert_rewrite("plover_build_utils.testing")

def pytest_collection_modifyitems(items):
    for item in items:    # mark everything under test/gui_qt/
        ...item.add_marker(pytest.mark.gui_qt)
```

Four lines, four lessons. `LANGUAGE=C` neutralizes i18n *before* `plover` is
imported (§1.7's localized "constants" — `STATE_RUNNING` etc. — would otherwise
make assertions locale-dependent on translated systems). The autouse session
fixture performs the §3.2 ordering requirement — registry, then system — once
for the whole run; any test that switches systems is responsible for switching
back (the blackbox fixtures in `test/test_blackbox.py:12` show the pattern:
register fake systems on a *scratch* `Registry`, monkeypatch it in, restore the
old system on teardown). The assert-rewrite registration makes pytest's
introspected assertion messages work *inside* the shared harness module. And
the collection hook is how CI splits GUI tests into their own job (§15.6) —
platform test jobs run with `--ignore=test/gui_qt`.

GUI tests additionally rely on `pytest-qt` and the
`QT_QPA_PLATFORM=offscreen` environment set by the tox env (§15.4): widgets are
real, rendering is not.

## 16.2 `parametrize`: tables with line numbers

The house style for table-driven tests
(`plover_build_utils/testing/parametrize.py`):

```python
@parametrize([
    lambda: ("TEFT", ("TEFT",)),
    lambda: ("TEFT/-G", ("TEFT", "-G")),
])
def test_normalize(steno, expected): ...
```

Each row is a **lambda**, for one reason: `inspect.getsourcelines` recovers each
lambda's *line number*, and the generated test IDs are `"<n>:<line>"` — so
`pytest -k 2:118` addresses a row, and a failing row's ID points at the exact
file line to edit. The parametrized argument names are inferred from the
function's trailing parameters. Most core test files (`test_steno.py`,
`test_formatting.py`, `test_translation.py`, `test_rtfcre_dict.py`…) are large
tables in this style — extending coverage usually means adding one lambda, not
writing a test.

## 16.3 The blackbox DSL

`test_blackbox.py` exercises the full translator→formatter→output pipeline as
*scenarios*, written in docstrings (`@blackbox_test` on the class wraps every
`test_*` method — `plover_build_utils/testing/blackbox.py:110`):

```python
def test_bug471(self):
    # Repeat-last-stroke after typing two numbers outputs the numbers
    # reversed for some combos.
    r"""
    "R*S": "{*+}",

    12/R*S  " 1212"
    """
```

The format: a block of **dictionary entries** (Python-literal pairs), a blank
line, then **instruction lines** — steno to stroke, whitespace, then the
*entire expected output text so far* as a string literal (or
`raise SomeError`). Lines starting with `:` are directives, on either side of
the blank line: `:spaces_after`, `:start_attached`,
`:system <name>` — switching settings or even steno systems mid-scenario.

The implementation (`blackbox_replay`, `blackbox.py:37`) builds the §6/§7
pipeline with a `CaptureOutput` (an `Output` that maintains the resulting text
by *applying* backspaces and strings — `output.py`; note its
`assert n <= len(self.text)`, which catches over-deletion bugs as a side
effect), feeds each line's strokes through `translator.translate`, and asserts
on the accumulated text. Failure messages re-print the whole scenario with a
`>` marker on the failing line — the test *is* the reproduction recipe, which
is why fixed bugs get a `test_bugNNN` scenario here (`test_bug471`,
`test_bug535`, …) and why Chapters 6–7 kept saying "add a blackbox test": for
any wrong-output report, the three-line docstring above is the entire cost of
a permanent regression test.

What blackbox tests do *not* cover: the engine (no hooks, no threading — the
harness drives the translator directly), keyboard emulation (CaptureOutput
replaces it), and §7.6's `OutputHelper` interaction with
`last_output_spaces_after` across batches is only covered as far as the
formatter drives it.

## 16.4 `dictionary_test`: a conformance suite per format

`plover_build_utils/testing/steno_dictionary.py` (489 lines) is a suite-in-a-box
for `StenoDictionary` implementations. Usage, from its own docstring:

```python
@dictionary_test
class TestMyDictionary:
    DICT_CLASS = MyDictionary
    DICT_EXTENSION = "dict"
    DICT_SAMPLE = b"..."
    DICT_LOAD_TESTS = (lambda: (b"contents", "'STENO': 'translation'"), ...)
    DICT_SAVE_TESTS = (...)
```

The decorator composes the right mixins by inspecting `DICT_CLASS.readonly`:
everyone gets the read-only semantics tests (writable file vs read-only file vs
`asset:` resource — the §5.1 rules, including the Windows chmod-restore dance),
the entry-point registration check, and load tables; writable formats
additionally get save/round-trip tables plus the *model* tests (`longest_key`
maintenance, `casereverse` deletion, the `update()` fast path — §5.1's
invariants, verified against every format, not just the base class).
`test_json_dict.py` and `test_rtfcre_dict.py` are then mostly data:
`DICT_LOAD_TESTS` lambdas pairing raw file bytes with expected entries —
including the encoding-sniffing and vendor-workaround cases from §5.3. A
third-party format plugin can (and should) reuse the decorator unchanged:
`plover_build_utils.testing` ships in the wheel (it's in `setup.cfg`'s package
list) precisely so plugins can import it — though note it is *not* covered by
the Sphinx docs in `doc/`; its docstrings are the only documentation.

`make_dict` (`dict.py`) is the small enabler: a context manager materializing
dictionary bytes as a temp file with the right extension, so format dispatch
(§5.3's extension lookup) is exercised too.

## 16.5 What the suite covers — and doesn't

The honest coverage map, assembled from the parts already flagged in earlier
chapters:

| Area | Coverage |
|---|---|
| steno/translation/formatting/orthography | strong: unit tables + blackbox scenarios |
| dictionaries (model, JSON, RTF/CRE, loading manager) | strong: conformance suites |
| config, misc, log, key_combo, resources | good unit coverage |
| engine | moderate (`test_engine.py`: fake-threaded engine, §8.6) |
| machines | protocol decoders only (`test_stentura.py`, `test_passport.py`, `test_keyboard.py` with a fake capture; the TODO at `machine/base.py:4` — "add tests for all machines" — remains) |
| GUI | thin: three files (dictionaries model, steno validator, i18n file check) |
| `oslayer/` platform backends | **none** (§10.6 — no display/hook/tap in CI) |
| `plugins_manager/` | **none** (§12.4) |
| packaging/shell scripts | only by CI executing them (§15.8) |

The pattern behind the gaps: code is tested exactly to the extent it was
*designed for fakes* — module-level protocol functions (Stentura), injected
transports, model/view separation. The corollary is the standing design
guidance from §4.6 and §13.7: keep new logic in pure functions and models, and
the harnesses above make testing it nearly free; let it live in callbacks,
widgets, or platform glue, and it joins the untested column.

## 16.6 Maintainer notes

1. **Every pipeline bugfix ships with a blackbox scenario** (`test_bugNNN`
   naming); every dictionary-format workaround with a `DICT_LOAD_TESTS` row.
   These are the cheapest regression tests in the repository — there is no
   excuse to skip them.
2. **Mind the session-scoped system.** Tests that call `system.setup` or
   `Stroke.setup` must restore state (fixture-finally), or they poison
   subsequent tests in ways that only reproduce in full-suite runs.
3. **Don't import Qt at module level in non-GUI test files** — the platform
   test jobs run without `pytest-qt` and with `gui_qt` ignored; a stray import
   breaks the lightweight matrix jobs (§15.4's `py3*` envs install fewer
   extras).
4. **Use the harness, not ad-hoc setup**: `blackbox_setup` wires the §6/§7
   stack correctly (including `set_min_undo_length` — forgetting it makes undo
   tests pass vacuously); hand-rolled copies drift.
5. Run a subset fast: `tox -e test -- test/test_translation.py -k 3:120`
   (file → row), or `-m 'not gui_qt'` to mirror what CI's platform jobs see.

---
# Appendix A — Glossary

Steno domain terms and Plover-specific vocabulary, with the section that defines
each in depth.

## A.0 Terminology collisions

Before the alphabetical list: five words the codebase uses with **two or more
unrelated meanings**. Reviewers and documentation writers trip over these
constantly; when in doubt, qualify.

- **action** — (1) *keymap sense*: what a physical key is bound to — a steno key
  name, `no-op`, or `arpeggiate` (`Keymap`'s docstring vocabulary, §4.2);
  (2) *formatter sense*: an `_Action` instruction/state object (§7.2). The two
  meet nowhere in code; this book says "steno action" only in the keymap
  context and reserves bare "action" for `_Action`.
- **Translator / translation** — (1) `plover.translation.Translator`, the steno
  state machine (Chapter 6), producing `Translation` objects; (2)
  `plover.i18n.Translator`, the gettext wrapper behind `_` (§11.3), producing
  *localized strings*. Both class names are identical; imports disambiguate.
  (The v5.3.0 changelog entry "Fix translation catalog generation" is about
  sense 2, not sense 1.)
- **registry** — (1) the runtime plugin table `plover.registry.registry`
  (§2.5, §12.1); (2) `plover.plugins_manager.registry.Registry`, the
  installed/available *package* merger (§12.3); (3) the
  `plover_plugins_registry` GitHub repository seeding PyPI discovery (§12.2).
- **output** — (1) the `Output` interface (four emission verbs, §2.2); (2)
  "output" as the engine's master enable, a.k.a. steno mode
  (`engine.output`, `output_changed`, §2.9). "Output is disabled" means sense
  2; the sense-1 object still exists and is simply not called.
- **dictionary** — (1) a steno dictionary (`StenoDictionary`, Chapter 5); (2) a
  Python `dict`. Core code says `d`/`dictionary` for both; the type
  annotations and `.lookup` vs `[]` access patterns are the tell.

| Term | Meaning | See |
|---|---|---|
| **action** (`_Action`) | hybrid instruction+state object a translation formats into; the unit the output diff operates on (see also §A.0) | §7.2 |
| **arpeggiate** | keyboard-machine mode for non-NKRO keyboards: build the chord over several presses, fire on the arpeggiate key | §4.3 |
| **asset (`asset:` URI)** | reference to a file shipped inside a Python package; always read-only | §5.5 |
| **atom** | irreducible piece of a translation string: plain text or one `{…}` meta | §7.1 |
| **attach** | suppress the space between two outputs (`{^}` and variants); triggers orthography on suffix joins | §7.4 |
| **blackbox test** | docstring-DSL scenario exercising translator→formatter→output | §16.3 |
| **brief** | short, often arbitrary outline memorized for a common word | §1.1 |
| **chord / stroke** | set of keys pressed simultaneously; Plover's `Stroke` is an `int` bitmask of them | §1.1, §3.3 |
| **command (engine command)** | `{PLOVER:…}` mapping routed to the engine instead of the keyboard; also a plugin type | §2.9, §8.3 |
| **dictionary stack** | the ordered `StenoDictionaryCollection`; index 0 wins lookups | §5.2 |
| **engine** | `StenoEngine`: queue + lock + hooks orchestrator around the pipeline | §2.3, ch. 8 |
| **extension** | background plugin with `start()`/`stop()`, given the engine object | §2.5, §8.1 |
| **feral number key** | accepting `#` anywhere within written steno (`4#6`) | §3.4 |
| **fold (suffix folding)** | matching `TRAEULG` as `TRAEUL` + `-G` when no direct entry exists | §6.3 |
| **glue** | `{&x}` — attach to adjacent glue actions (fingerspelling, digits) | §7.4 |
| **hook** | named engine event (`stroked`, `translated`, …); callbacks run on the engine thread | §2.4, §8.1 |
| **implicit hyphen keys** | keys whose presence makes the side hyphen unnecessary in notation | §1.1, §3.1 |
| **keymap** | bidirectional binding between a machine's physical keys and a system's actions | §4.2 |
| **longest key** | length (strokes) of a dictionary's longest outline; the translator's search horizon | §5.1, §6.2 |
| **machine** | input-device driver (`StenotypeBase` subclass) emitting steno key lists | ch. 4 |
| **macro** | `=name` mapping that manipulates translator state directly (`undo`, retro\_\*) | §6.5 |
| **meta** | `{…}` element of the dictionary language, implemented as a plugin | §7.1, §7.4 |
| **NKRO** | n-key rollover: a keyboard that reports arbitrarily many simultaneous keys — required for the keyboard machine without arpeggiate | §1.2 |
| **orthography** | spelling rules applied when attaching suffixes ("baby"+"s"→"babies") | §7.5, §3.1 |
| **outline** | sequence of strokes forming a dictionary key, written with `/` | §1.1 |
| **output (steno mode)** | the engine's master enable; toggling swaps translator state and machine suppression | §2.9 |
| **paper tape** | per-stroke key display, after the printout of hardware stenotypes | §13.5 |
| **portable mode** | all state beside the executable when `plover.cfg` is in the program directory | §2.8 |
| **prefix stroke** | the empty stroke (`PREFIX_STROKE`, integer 0); `"/PRE"` outlines match only at word starts | §3.3, §6.3 |
| **registry (runtime)** | the entry-point-driven plugin table (`plover.registry.registry`) | §2.5, §12.1 |
| **registry (plugins)** | the curated `plover_plugins_registry` repo seeding PyPI discovery | §12.2 |
| **retro(spective)** | operating on already-emitted translations (`retro_case`, `retro_insert_space`, …) | §6.5, §7.4 |
| **`rtfcre` (attribute)** | historical name for a stroke's steno-notation string | §1.1 |
| **RTF/CRE (format)** | the court-reporting dictionary *file* format | §5.3 |
| **steno order** | the fixed key ordering (`#STKPWHRAO*EUFRPBLGTSDZ`); defines `Stroke` bit positions | §1.1, §3.3 |
| **suppression** | preventing captured keyboard events from reaching applications while output is on | §4.3, §9.5 |
| **system** | pluggable steno layout + language rules module; active one lives in `plover.system` globals | §2.6, §3.1 |
| **theory** | a school of chord-to-sound mapping conventions; Plover-the-code is theory-agnostic, dictionaries embody one | §1.1 |
| **tombstone** | `{plover:deleted}` mapping masking a lower-priority entry | §5.2 |
| **translation** | pairing of an outline with its text/command; carries `replaced` (undo) and `formatting` (actions) | §6.1 |
| **translator** | the greedy, revising stroke→translation state machine | ch. 6 |
| **undo stroke** | the system chord (`*`) that triggers the undo macro when unmapped | §3.1, §6.5 |

# Appendix B — Maintainer's Field Guide

The book's contents reorganized by task: where to start when you have a thing to
do, and the invariants you must not break while doing it.

## B.1 "I want to add a…"

| Task | Recipe | Chapters |
|---|---|---|
| machine driver | subclass the right base; `KEYS_LAYOUT`; entry point; keymap default or `KEYMAP_MACHINE_TYPE`; option widget; tests against a fake transport | §4.6 |
| dictionary format | `StenoDictionary` subclass with `_load`/`_save`; entry point named after the extension; `@dictionary_test` suite | §5.3, §16.4 |
| meta | pure function `(ctx, arg) → action` under `plover.meta`; reachable immediately as `{:name:arg}` | §7.4 |
| macro | `fn(translator, stroke, cmdline)` under `plover.macro`; mutate history **only** via `translate_translation`/`untranslate_translation`, set `replaced` | §6.5 |
| engine command | `fn(engine, cmdline)` under `plover.command`; runs on the engine thread, lock held | §8.3 |
| config option | one entry in `Config._OPTIONS` (ordered after its dependencies) + a row in `ConfigWindow`'s table | §11.1, §13.3 |
| GUI tool | `Tool` subclass + `gui.qt.tool` entry point; engine via signals in, locked reads out | §13.2, §13.7 |
| steno system | data-only module exporting the §3.1 names; entry point under `plover.system` | §3.1 |
| extension plugin | class with `start`/`stop` taking the engine; hooks for events, public API for actions | §8.1–8.2 |

## B.2 "Something is broken" — first hypotheses

- **Wrong text output** (spacing, casing, suffixes): reproduce as a blackbox
  docstring first (§16.3). Spacing/case → formatter state flow (§7.2–7.3);
  suffix spelling → orthography rules/wordlist (§7.5); wrong *revision*
  (too many/few backspaces) → `OutputHelper` diff and `prev_replace`
  bookkeeping (§7.6).
- **Wrong translation chosen**: longest-match window and `longest_key`
  coupling (§6.2–6.3); check for a dictionary with an absurdly long outline
  silently widening the window.
- **Undo misbehaves / assertion in `_undo`**: something edited history out of
  band — usually a macro plugin not setting `replaced` (§6.4, §6.6).
- **Steno keys do nothing**: modifier passthrough — a held/stuck modifier makes
  all backends ignore steno keys (§9.5); on Wayland, check device grab and
  `keyboard_selection` (§10.2).
- **Output types garbage in one application**: pacing — raise
  `time_between_key_presses` (§9.2); on uinput, the IME hex-input speed caveat
  (§10.2).
- **Plover types its own strokes / infinite loop**: a feedback filter broke
  (§9.5 row three; §10.6 rule 3).
- **Keys stuck down after start/stop**: uinput grab timing (§10.2) or
  suppression not cleared before teardown (§9.6 rule 3).
- **Hook consumer freezes the UI**: it ran blocking work on the engine thread —
  move it behind a Qt signal (§2.4) and re-read §2.10's invariants.
- **Dictionary edits don't appear**: no file watcher — reloads piggyback on
  config reconciliation, keyed by mtime (§5.4).
- **Crash on startup, frozen build**: `--no-user-plugins` to rule out user
  plugins (§14.2); then `plover.log` for the registry's per-plugin load errors
  (§12.1).
- **Config option mysteriously reset**: validation fell back to default — the
  log has an `invalid value for …` line (§11.1).
- **Silent hook removal on Windows / dead tap on macOS**: deadline overrun in
  the capture callback — look for added work inside it (§10.3–10.4, §10.6).

## B.3 The invariants, in one place

The numbered lists at chapter ends, condensed to the fifteen rules most worth
re-reading before a risky change:

1. Engine state: engine thread or engine lock — reads `@with_lock`, mutations
   `_same_thread_hook`; `quit` always queues (§2.3, §2.10).
2. Hook callbacks: engine thread, lock held, must be fast; GUI via Qt signals
   only; `dictionary_state_changed` fires on loader threads (§2.4, §8.1).
3. `plover.system` globals and `Stroke`'s class are runtime-mutable: never
   cache; `isinstance`, never type identity (§2.6, §3.3).
4. `KEYS` is steno order is bit order; `longest_key` drives the translator
   window and history depth (§3.1, §5.1, §6.2).
5. Dictionary parsing recovers, never rejects; `normalize_steno(strict=False)`
   never raises; saves are atomic and *asynchronous* (§5.1, §5.6).
6. History mutations only through the do/undo ledger; listeners see net deltas;
   `Translation.__eq__` stays shallow (§6.4, §6.6).
7. Formatter sticky state lives on actions, never on the `Formatter`; metas are
   pure; action equality stays total-state (§7.7).
8. Emulation is synchronous, ordered, and paced via `with_delay`; suppression
   sets are exact and cleared before teardown (§9.6).
9. Injected-output filtering and modifier passthrough are load-bearing in every
   backend; capture callbacks run under OS deadlines (§9.5, §10.6).
10. The oslayer module surface must stay platform-complete — stub, don't omit
    (§9.1).
11. Config mutation only through `Config.__setitem__`/`update`; option order in
    `_OPTIONS` matters; paths through `expand/shorten_path` (§11.4).
12. Entry points are scanned once at startup; plugin changes require restart;
    name collisions are silent, last-wins (§12.1).
13. Behavior in `plover.cfg`, window geometry in `QSettings` (§13.2).
14. Generated files (`ci.yml`, `NEWS.md`, `_ui.py`, `_rc.py`, `.mo`,
    `__version__`) are never hand-edited (§15.8).
15. Every pipeline fix ships a blackbox scenario; every format workaround a
    load-table row; tests restore any system/state they switch (§16.6).

## B.4 Release checklist

1. Fragments present in `news.d/` for everything user-visible (§15.7).
2. `tox -e packaging_checks` green locally; CI green on `main`.
3. `tox -e release_prepare -- X.Y.Z` → review the regenerated `NEWS.md` and
   catalogs.
4. `tox -e release_finalize` → push the commit; **wait for CI**; push the tag.
5. Artifacts: AppImage, Windows zip + installer, macOS DMG (notarized), wheel +
   sdist — spot-check at least one frozen build's plugin install path
   (`plover -s plover_plugins …`, §14.2), since nothing automated covers it.

---

*— End of book. Generated against Plover v5.3.0; see `book-context.md` for the
writing process and per-chapter source coverage.*
