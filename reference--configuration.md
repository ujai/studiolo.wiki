# Configuration

Studiolo has few knobs, and most live in files the learner already edits: flags on three scripts, a handful of constants in the code, thresholds agreed at intake, and one browser storage key scheme. This page lists them all. The schemas the knobs apply to are in [Data models](reference--data-models).

## Command-line flags

### `whats_due.py`

| Flag | Effect |
|------|--------|
| `--file <path>` | The learner map to read. Default: `learner-map.md` next to the script. The mistake log is read from the map's own folder as `mistake-log.md`, so `--file /tmp/fake-map.md` also picks up `/tmp/mistake-log.md` if present. |
| `--check` | Validate the map without starting study: duplicate IDs, bad levels, negative review counts, impossible dates, missing dependencies, cycles, and broken review-history rows. Prints `Map valid: N topics, M review-history rows.` and exits 0, or lists the errors and exits 1. Runs before the intake gate, so it works on a fresh template. |

Without `--check`, the script prints the daily queue: due reviews, fix drills, the Next up list, a suggested main session, the deadline countdown, the 30-day pass rate, and mistake-log counts. If Intake `Status` is not `done`, it prints the interview reminder and stops there.

### `generate_topics.py`

| Flag | Effect |
|------|--------|
| `--file <path>` | The learner map to read. Default: `learner-map.md`. |
| `--output <path>` | The file to write. Default: `practice/topics.js`. |
| `--check` | Exit 1 if `practice/topics.js` is missing or does not match the map, with a message to rerun the generator. Otherwise print `Topic metadata is current.` |

Generation itself validates the map; validation errors or an empty Map stop it.

### `import_anki.py`

| Flag | Effect |
|------|--------|
| `decks` (positional) | Zero or more deck keys, which are the CSV file name stems in `anki/`. Default: all decks. Unknown keys stop with an error pointing at `--list`. |
| `--collection <path>` | Path to `collection.anki2`. Default: the `ANKI_COLLECTION` environment variable, else the first existing default location. |
| `--dry-run` | Plan everything on an isolated SQLite snapshot of the collection and write nothing. A broken CSV cannot damage the collection this way. |
| `--prune` | Also delete managed notes that are no longer in the CSV. Without `--dry-run` it refuses to run unless `--confirm-prune` is also given. |
| `--confirm-prune` | Confirm the deletion. Pruning only ever removes notes tagged `studiolo-managed`, and a timestamped backup of the collection is written first. |
| `--list` | Print each deck key with its Anki deck name, note type, and file name, then exit. |

## Constants in the code

| Constant | Where | Value and effect |
|----------|-------|------------------|
| `REVIEW_STEPS` | `whats_due.py` | `(1, 3, 7, 14, 30, 60)`. Days until the next topic review after each consecutive pass. The +30 and +60 rungs are gated by level: below level 4 the ladder stops at +14 days, level 4 unlocks +30, level 5 unlocks +60. A level drop resets the pass count to 1, so the next review is tomorrow. |
| Question ladder | `practice/core.js` (`scheduleFromAttempts`) | `[1, 3, 7, 14]` days for single questions. A miss, or a correct answer marked guessed, resets a question to stage 0 due tomorrow. Four passes graduate it. Question ladders never stretch with mastery; only topic reviews do. |
| Diagram canvas | `practice/core.js` | 800 by 480. Every diagram slot must have `x` from 0 to 800 and `y` from 0 to 480. |
| Option keys | `practice/core.js` (`optionKey`) | The first 26 options get keys `A` to `Z`; after that the key is the option's position number (`27`, `28`, …). |
| Backlog cap | `whats_due.py` | A backlog day shows the 3 most overdue reviews; the rest are first in line tomorrow. |
| `schemaVersion` | `practice/core.js` (`emptyStore`) | 2. `validateStore` still accepts 1 so older backups restore. |

## Thresholds a learner sets at intake

These are recorded in the Intake section of `learner-map.md` and honored by the agent following `AGENTS.md`. Only Status and Deadline are machine-parsed (see [Data models](reference--data-models)); the rest steer the protocol rather than the scripts.

| Knob | Default | Recorded as | Effect |
|------|---------|-------------|--------|
| Deadline and commit-by date | None | The `Deadline` bullet, with `commit by YYYY-MM-DD` or `book by YYYY-MM-DD` | `whats_due.py` prints the countdown each day; an uncommitted date prints `TARGET ONLY, NOT COMMITTED` and commit-by pressure. |
| Time budget | Blank | The `Time budget` bullet, per day and per week | Shapes how much the agent schedules per session. |
| Struggle window | 10 minutes | Agreed at intake and noted in the map | The learner works alone this long before asking for help. Only time actually working counts. |
| Card threshold | Wrong twice | Agreed at intake and noted in the map | A miss must repeat before the Clerk makes a flashcard. A different threshold is the learner's call. |
| What counts as practice | Blank | The `What counts as practice` bullet | Sets the cold attempt, break it, and sparring formats per subject type. |
| Accommodations | None | The `Accessibility / accommodations` bullet | Exam conditions only, such as extra time or a screen reader. Practice runs under the same conditions. |

## Storage keys

`practice/storage.js` picks its keys per open tab, so two tabs cannot erase each other's attempts:

| Key | Who writes it |
|-----|---------------|
| `studiolo-practice-v2` | The base key. Written only by an explicit restore or reset (checkpoint), never by ordinary practice. |
| `studiolo-practice-v2:session:<uuid>` | One key per open tab. Each tab writes only its own key. The UUID comes from `crypto.randomUUID`, falling back to `crypto.getRandomValues` when `randomUUID` is unavailable, since it needs a secure context. |
| `studiolo-practice-v1` | The legacy v1 key. Read as a fallback baseline and deleted at the next checkpoint. |

On every read, the app loads the baseline (base key, or the legacy key, or an empty store), every other tab's session key, and its own state, then merges. Attempts deduplicate by ID, and attempts saved before IDs existed get a composite key of timestamp, item, and position. The `exported` flag ORs together across copies. Flashcards deduplicate by ID, with later states winning. Review schedules keep the baseline's and replay only attempts that are new relative to it. Attempts sort by timestamp, then ID.

A restore or reset writes the base key, deletes every session key plus the legacy key, and resets the tab's own state. Other tabs see the `storage` event, turn read-only, and tell the learner to reload. If localStorage is unavailable, progress lives only in memory and the app says so; if stored data is unreadable, it is left untouched and the app falls back to a warning. Progress is per browser, per device; the README says to move it with Progress and export, Download backup. Details of the review scheduling built on this are in [Spaced review and storage](features--practice-app--spaced-review-and-storage).

## Default paths

| File | Default location |
|------|------------------|
| `learner-map.md` | Repo root. The default `--file` for both `whats_due.py` and `generate_topics.py`. |
| `practice/topics.js` | The default `--output` for `generate_topics.py`. |
| `mistake-log.md` | The folder of the map being read, not the script's folder. |
| `anki/` | All deck CSVs. The deck key is the file stem; a stem containing `cloze` means the Cloze note type. |
| Anki collection | Linux: `~/.local/share/Anki2/User 1/collection.anki2`. macOS: `~/Library/Application Support/Anki2/User 1/collection.anki2`. Windows: `%APPDATA%/Anki2/User 1/collection.anki2`. Override with `ANKI_COLLECTION` or `--collection`. |

For the storage layer's failure modes and recovery, see [Debugging](how-to-contribute--debugging).
