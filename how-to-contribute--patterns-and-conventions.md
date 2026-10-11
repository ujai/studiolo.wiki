# Patterns and conventions

The rules that keep the template small, generic, and runnable anywhere. Most of these come from `CONTRIBUTING.md`, `AGENTS.md`, and `practice/README.md`; this page collects them as they apply to writing code.

## No dependencies, no build, no network

This is the constraint the whole codebase bends around. Python 3.9+ with the standard library only; the practice app is static HTML, CSS, and classic scripts. The acceptance test in `CONTRIBUTING.md`: if it will not run on a school laptop over a phone hotspot, it does go in. In practice:

- `whats_due.py`, `generate_topics.py`, and `import_anki.py` import only stdlib modules, plus the optional `anki` package in `import_anki.py`, which is imported lazily and has a helpful error path when missing.
- `practice/index.html` loads every file with a plain `<script src>` tag, not modules, so the app works over `file://`. Any new app file has to be added to that load order.
- Nothing phones home. No analytics, no fetches, no accounts.

## One job per file

The app enforces a strict file layout (see `practice/README.md`):

| File | Its one job |
|------|-------------|
| `practice/core.js` | Pure helpers: dates, option keys, the question checker, content and store validators, and the review schedule builder. No DOM access, no localStorage. |
| `practice/storage.js` | Everything that saves: per-tab localStorage keys, the merge on read, backup and restore, the save-failure warning. |
| `practice/ui.js` | Shared widgets: `el`, `button`, badges, scope pickers, multiple-choice and put-in-order controls. |
| `practice/drills.js` | Exam sprint and Pair picker. |
| `practice/review.js` | Spaced review tab. |
| `practice/visual.js` | Diagram and put-in-order drills. |
| `practice/flash.js` | CSV deck loading and Flashcard blitz. |
| `practice/app.js` | Startup, tab switching, Progress & export, warnings. |

Keep `practice/core.js` pure. It is the part you can reason about and test without a browser; code that touches the page goes in the tab files.

## Markdown is the data format

The map's tables are parsed by `cells()` and `section()` in `whats_due.py`, not by a Markdown library. Conventions that follow from that:

- Table cells are split on unescaped pipes; `\|` writes a literal pipe inside a cell.
- `section(text, heading)` matches the whole heading line, so headings may carry suffixes like `## Map (Mapmaker output; update weekly)`.
- Empty dependency cells use `—` or `-`. Empty cells elsewhere are just empty.
- Dates are ISO `YYYY-MM-DD` strings everywhere, in Python (`datetime.date.fromisoformat`) and in JavaScript (`practice/core.js` `date()`).
- Any parser change has to survive the starter rows in `learner-map.md` and the fixtures in `tests/test_queue.py`.

## Generated files are never hand-edited

`practice/topics.js` is written by `generate_topics.py` and starts with a "do not edit" comment; `__pycache__/` is ignored. The `--check` pattern ties generated files to their source: `python3 generate_topics.py --check` fails if the file on disk differs from what the map would produce, and CI runs it. If you add a generated artifact, add a check.

## Provenance is mandatory for content

Every practice item carries:

```js
provenance: { sources: ["https://doi.org/…", "learner-map.md"],
              verified_on: "YYYY-MM-DD", status: "verified" }
```

`practice/core.js` refuses to load an item without it. Sources are https URLs or paths to files in this repo (the allowed extensions are `.md`, `.csv`, `.js`, `.json`, `.py`, `.txt`, `.html`). Never write `status: "verified"` for a fact you have not checked in an authoritative source; use `needs-check`, and the app flags it on screen. The same rule applies to cards, cheat sheets, and anything numeric: if you are not sure, the answer is "verify it in an authoritative source", not a guess.

## IDs are stable forever

- Question ids are `S`/`P`/`O`/`V` plus a number and are never reused, because saved attempts and review schedules key on them.
- Topic IDs (`1.1`, `2.3`) are never renumbered; `generate_topics.py` and the app key on them.
- Anki CSVs keep an optional fourth ID column so a reworded card updates the same Anki note instead of duplicating it.
- The store has a `schemaVersion` (currently 2) and `validateStore` rejects backups it cannot read.

## Error handling

- Scripts print `ERROR: <reason>` to stderr and exit 1. Validation collects all problems, not just the first: `whats_due.py --check` lists every bad row it found.
- The app never fails silently: `practice/core.js` validation errors are listed at the top of the page so bad bank items are visible instead of hiding the whole drill.
- Destructive operations are guarded. `import_anki.py --prune` refuses to run without `--confirm-prune`, previews run against a SQLite snapshot of the collection, and a timestamped backup is written before any sync.

## The anti-consumption invariant

Any change that makes it easier for the AI to hand over the answer is a bug, not a feature (`CONTRIBUTING.md`). In practice: roles never reveal answers in Socratic, Examiner, or Sparring mode; the Explainer covers only the exact stuck step in six lines or fewer; cards come only from mistakes logged twice, in the learner's own words; the Clerk marks suspicious content `[CHECK]` instead of fixing it. When reviewing a PR to the prompts or the app, ask whether it leaks answers.

## Writing style

Docs and UI copy are written so a 12-year-old can follow them: short sentences, plain words, jargon explained on first use. Commit messages are plain and start with `feat:`, `fix:`, or `docs:` (Dependabot's bumps keep their own message). Code comments explain the why, like the ladder gating in `whats_due.py` (`rung_days`), not the what.

## Privacy defaults in code

Learner rows never belong in a PR. Features that handle learner data follow `AGENTS.md` §7: record exam conditions (extra time, screen reader), never diagnoses; keep everything on-device (git repo, browser localStorage); warn before anything is pasted into an AI chat. See [Security](security).
