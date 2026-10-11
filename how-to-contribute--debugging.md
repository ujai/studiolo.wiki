# Debugging

Every failure has a printed message behind it. The three Python tools write `ERROR:` lines to stderr and exit 1; bad flags and deck keys in `import_anki.py` are argparse errors with exit 2. The app reports problems in the browser console, the `#notices` area above the tab bar, and the `#storage-status` bar above that. Run the tools from the repo root so the default paths resolve.

## whats_due.py

`--check` prints `Map valid: N topics, M review-history rows.` on success. A parse error stops the run with one line. After parsing, `validate_map` collects every remaining problem, and `main` prints each prefixed `ERROR: `.

| Message | Cause | Fix |
|---|---|---|
| `ERROR: [Errno 2] No such file or directory: 'learner-map.md'` | Wrong path. | Run from the repo root, or pass `--file`. |
| `No topic rows found in the Map table. Is this a learner-map.md file?` (stdout, exit 1) | Nothing parsed from `## Map`. | Check the heading; rows need 8 columns and an ID like `1.1`. |
| `Topic 1.1: Level must be an integer from 0 to 5.` | Level cell empty or text. | Put 0-5 in column 6. |
| `Topic 1.1: Review count must be a nonnegative integer.` | The 9th column is not a number. | Enter a number or leave it blank. |
| `Topic IDs must be unique.` | Same ID twice. | Keep one row; never renumber. |
| `Topic 1.1: invalid level or review count.` | Level outside 0-5, or a negative count. | Fix the cell. |
| `Topic 1.1: next_review must be a real YYYY-MM-DD date.` | Bad or impossible date. | Write a real ISO date. Same message for `last_tested`. |
| `Topic 1.1: missing dependency 9.9.` | ID not in the map. | Fix the ID or add the row. |
| `Dependency cycle involving 1.1.` | A needs B and B needs A. | Break the loop. |
| `Review history row: 9.9 has an invalid date.` | Bad date; the row is skipped. | Fix the date. |
| `Review history row 2026-10-01: unknown topic 9.9.` | Topic not in the Map. | Use an existing ID. |
| `Review history row 2026-10-01 1.1: level must be 0-5.` | Level not a single digit. | Fix it. |
| `Review history row 2026-10-01 1.1: result must be pass or drop.` | Result is something else. | Write `pass` or `drop`. |
| `Deadline date: invalid date ...` | Bad date on the deadline line. | Write an ISO date, or `none`. |

One output is a gate, not an error. When Intake is not done, a plain run prints:

```
>>> INTAKE NOT DONE: run the Interviewer first (ai-tutor/prompts.md §1),
>>> or just tell your agent "help me study". Nothing else happens until then.
```

It exits 0 and prints no queue. That is the interview gate working as designed (`AGENTS.md` §0). `--check` skips the gate, so a template copy still validates.

## generate_topics.py

| Message | Cause | Fix |
|---|---|---|
| `ERROR: Topic metadata is stale. Run python3 generate_topics.py.` | `practice/topics.js` is missing, or it does not match a fresh render of `learner-map.md`. Stale means the map was edited without regenerating, or the generated file was hand-edited. | Run `python3 generate_topics.py`, then commit the map and the generated file together. |
| `ERROR: No topics found.` | No parseable topic rows. | Fix the `## Map` table. |
| `ERROR: Topic 1.1: missing dependency 9.9.` (and the other map errors) | The same validation as `whats_due.py`, joined with `; ` on one line. | Fix the map, then regenerate. |

`--check` compares text, not structure: it re-renders the file in memory and compares. So the stale message can appear even when the map is valid. Never edit `practice/topics.js` by hand.

## The practice app

`practice/core.js` validates the bank on load. `practice/ui.js` keeps the result in `CONTENT`, and `practice/app.js` renders it into `#notices`. The banner reads `questions.js has N problems.` and lists up to 12 messages.

| Message | Cause | Fix |
|---|---|---|
| `Missing question bank or generated topic metadata.` | `window.PRACTICE_DATA` or the topic metadata did not load. | Check the script tags in `practice/index.html`, then run `python3 generate_topics.py`. |
| `Invalid topic metadata: 1.1.` / `Invalid area metadata: 1.` | `practice/topics.js` is malformed. | Regenerate it. |
| `S001: invalid or duplicate ID.` | Wrong prefix (`S`, `P`, `O`, `V` plus digits), or a repeat. | Give the item a new unique ID; saved stats reference IDs. |
| `S001: topic is absent from learner-map.md. Regenerate topics.js.` | The item's `topic` is not a Map ID, or `topics.js` is stale. | Add the topic to the map and regenerate, or fix the item. |
| `S001: add source URLs or repo file paths, verified_on, and verification status.` | `provenance` is missing or incomplete. | Add `sources`, `verified_on`, and a `status`. |
| `S001: a source must be an https:// URL or a repo file path.` | A source is a bare word or a bad path. | Use an `https://` link or a repo path ending in `.md`, `.csv`, `.js`, `.json`, `.py`, `.txt`, or `.html`. |
| `S001: invalid scenario options or answers.` | Under 2 options, an empty option, an empty or repeated answer list, or a bad index. | Fix the options and answer indices. |
| `S001: invalid pair.` | Missing `clue`, `a`, `b`, or `why`, or a bad `answer`. | Complete the item. |
| `S001: invalid ordered steps.` | Missing `title`, `prompt`, `why`, or an empty `steps` list. | Complete the item. |
| `S001: invalid diagram geometry or missing slot answer in parts.` | Bad box coordinates or `kind`, an arrow without coordinates, a slot outside the 800x480 canvas, or a slot `answer` missing from `parts`. | Fix the coordinates, box kind, or parts list. |
| `scenarios must be an array.` / `Invalid scenarios item.` | A section is missing, or an entry is not an object. | Restore the section. |

A warning, not an error, appears for an item marked `needs-check`: `N items still marked needs-check.` plus the item labels. The fact is unverified: check it in an authoritative source before it goes into notes, cards, or `practice/questions.js`. The starter items ship as `verified`; a warning means an item you added.

### Storage problems

Progress lives in `localStorage`, per browser and per device. `practice/storage.js` gives each open tab its own key (`studiolo-practice-v2:session:<id>`) and merges them on read, against a shared baseline under `studiolo-practice-v2` and a legacy `studiolo-practice-v1` key. No tab can erase another tab's attempts.

| Message | Cause | Fix |
|---|---|---|
| `Progress is only in memory: <reason>. Download a backup before closing this page.` | A save failed: private mode, storage disabled, or quota full. | Download a backup before closing, then fix the browser setting. |
| `Stored data is unreadable. It was left untouched; use Backup to recover or explicitly reset it` | A stored key is not valid JSON, or it fails `validateStore`. Nothing was overwritten. | Download raw storage (recovery), then Reset all progress, then restore a good backup. |
| `Another tab restored or reset progress. This page is now read-only. Download a backup, then reload before practicing.` | Another tab ran a restore or a reset. | Download a backup if needed, then reload. |
| `That file isn't a practice-app backup (<reason>).` | Not app JSON. The reason is `Unsupported or malformed backup.`, `Invalid attempt in backup.`, `Invalid flashcard in backup.`, or `Invalid review schedule in backup.` | Pick the right file, or fix the backup. |
| `The restore could not be saved. Download a backup before closing the page.` / `The reset could not be saved. ...` | Storage rejected the write. | Download a backup, fix storage, retry. |

## import_anki.py

| Message | Cause | Fix |
|---|---|---|
| `ERROR: collection not found: <path>` / `Open Anki once, or pass --collection.` | No collection at the default path. | Open Anki desktop once, pass `--collection`, or set `ANKI_COLLECTION`. |
| `ERROR: optional 'anki' Python package missing. Use Anki's File → Import instead,` | The optional `anki` package is missing. | Use Anki's File → Import with the CSV, or install a matching package in a virtual environment (`anki/README.md`). |
| `import_anki.py: error: unknown deck key(s): nosuchdeck. Use --list.` (exit 2) | Key does not match a CSV file stem in `anki/`. | Run `python3 import_anki.py --list` and use a real key. |
| `import_anki.py: error: --prune deletes review history. Preview with --dry-run, then add --confirm-prune.` (exit 2) | `--prune` without `--confirm-prune`. | Preview with `--dry-run`, then add `--confirm-prune`. |
| `No CSV decks found in <dir>. Add one first (see anki/README.md).` (stdout, exit 1) | `anki/` has no `.csv` files. | Add a deck CSV. |
| `ERROR: <path>: expected 2–4 columns, got 5.` | Too many columns, often an unquoted comma in a front. | Quote the field, or fix the row. |
| `ERROR: <path>: duplicate front or stable ID.` | Two rows share a front or a column-4 ID. | Make both unique. |
| `ERROR: <path>: stable IDs use letters, digits, '-' and '_'.` | The column-4 ID has other characters. | Rename it. |
| `ERROR: <path>: identity tags are reserved; use column 4.` | A tag starts with `studiolo-id::`. | Move the identity to column 4. |
| `ERROR: sync failed: <reason>. Keep Anki closed and restore the backup if needed.` | Anki was open, the write failed, or planning refused the deck. | Close Anki, then restore the `studiolo-backup-<timestamp>.anki2` file the run printed. |

Planning failures arrive inside the `sync failed` line: a missing note type, duplicate fronts or incompatible notes, duplicate or multiple stable IDs, a stable ID and a front matching different notes, a changed stable ID, or two rows matching one note.

A dry run opens an isolated snapshot and never touches the real collection, so `--dry-run` is always the safe first step.

## Git and CI pitfalls

- **CI fails on `Learner map is valid`.** A Map row was hand-edited into an invalid shape: a missing column, a bad date, an unknown dependency, or a duplicate ID. Run `python3 whats_due.py --check` locally for the same `ERROR:` lines.
- **CI fails on `practice/topics.js matches learner-map.md`.** The map changed without regenerating. Run `python3 generate_topics.py` and commit both files.
- **CI fails after a starter-deck edit.** `tests/test_anki.py::test_starter_deck_parses_into_three_columns` pins `anki/starter-deck.csv` at 13 cards with tags `studyskills` or `studiolo` and an empty column 4. Update the test with the deck.
- **A broken Map row also breaks the app.** `validateContent` reports an item whose topic left the map as `topic is absent from learner-map.md`.
- **Do not commit `__pycache__/` or hand-edited generated files.** That covers `practice/topics.js` and bytecode caches (`CONTRIBUTING.md`).

## Related pages

- [How to contribute](how-to-contribute)
- [Tooling](how-to-contribute--tooling)
- [Testing](how-to-contribute--testing)
- [Daily plan](features--daily-plan) for the script and its validation
- [Practice app](features--practice-app) and [question bank](features--practice-app--question-bank)
- [Anki sync](features--anki-sync) for the Anki tool
- [Configuration](reference--configuration) for every CLI flag
- [Pitfalls](background--pitfalls) for design-level traps
