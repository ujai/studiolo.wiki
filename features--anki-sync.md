# Anki sync

Active contributors: ujai

Anki is the optional flashcard half of Studiolo. Studiolo decides what to study and which mistakes deserve a card; Anki, when you use it, keeps the scheduling of facts you have already learned. The bridge is a folder of CSV decks in `anki/` plus one guarded script, `import_anki.py`, and both are optional: the practice app's Flashcard blitz reads the same CSVs in the browser, so the decks work with no Anki installed.

## What the bridge is for

The split of work is deliberate. Anki's own scheduler, FSRS included, keeps due dates and intervals; the sync never sets them, it only adds and updates notes (`anki/README.md`). Studiolo keeps the selection job. The only thing that becomes a card is a mistake logged twice, written in the learner's own words, and `anki/README.md` warns against turning a whole chapter into cards: flashcards are the last and smallest part of the system.

CSV is the interchange format because both sides read it with nothing installed:

- Anki imports CSV natively through File → Import.
- The files are plain text in the repo, so they version with everything else.
- `practice/flash.js` parses the same files in the browser. Its `parseCSV` handles quoted fields the way Python's `csv` module does, `cardsFromCSV` drops `#` comment lines and a leading `Front,Back,Tags` or `Text,Extra,Tags` row, and `clozeParts` renders `{{c1::…}}` blanks as a masked front plus the answer and the Extra field.

The blitz is a 25-card speed check on top of the decks. It records every attempt (mode "Flashcard blitz", visible in Progress & export) but schedules nothing: a missed card stays Anki's business, and the app says so on the finish screen. The app's own question ladder is a separate mechanism, covered on the [Spaced review and storage](practice-app/spaced-review-and-storage.md) page.

## The CSV format

From `anki/README.md` and `AGENTS.md` §4:

- Basic decks: a `#Front,Back,Tags` comment header, then one row per card. A fourth column can hold a stable ID.
- Cloze decks (the file name must contain `cloze`): a `#Text,Extra,Tags` header with `{{c1::…}}` blanks.
- Quote any field that contains a comma. IDs use letters, digits, `_` and `-`, and must be unique in the file.
- One fact per card, at most one sentence on the back, and every fact checked in an authoritative source first, because AI makes up details.

The stable ID column is what keeps history intact. The script stores the ID on the note as a `studiolo-id::<id>` tag and matches on it first, so a reworded card updates the same Anki note instead of adding a copy with an empty review history. Identity tags are reserved: writing `studiolo-id::…` into the Tags column is rejected.

`anki/starter-deck.csv` is the 13-card starter deck on the learning science the system is built on, useful whatever the subject.

## Two ways to import

**Manual, the simplest path.** In Anki: File → Import, pick the file, match the columns to Front, Back and Tags, import. Nothing to install, and from then on Anki's scheduler handles the cards (`anki/README.md`, `AGENTS.md` §4).

**Scripted, for repeated syncs.** `import_anki.py` needs the `anki` Python package in the same environment, and Anki desktop must be closed, because the script writes straight into the collection file:

```bash
python3 import_anki.py --list          # deck keys, Anki deck names, note types, file names
python3 import_anki.py --dry-run       # report the plan, write nothing
python3 import_anki.py                 # sync every deck
python3 import_anki.py starter-deck    # sync one deck by its key (the CSV file stem)
python3 import_anki.py --prune --dry-run        # preview deletions
python3 import_anki.py --prune --confirm-prune  # also delete managed notes
```

`discover_decks()` finds every `*.csv` in `anki/`; each becomes a deck named `Studiolo::<file name>`, with the `Cloze` note type when the file name contains `cloze` and `Basic` otherwise. The `anki` package is imported lazily inside `main()`, so `--list`, CSV validation and every other check run without it; a missing package exits 1 with a pointer back to File → Import. The collection is looked up in the standard Linux, macOS and Windows locations, or set with `--collection` or the `ANKI_COLLECTION` environment variable (details on [Configuration](reference--configuration)). Exit codes: 0 on success, 1 for a missing collection, a broken CSV, a missing package or a failed sync, 2 for bad arguments.

## How the sync stays safe

Four guards, in the order the code applies them:

1. **Validate before touching anything.** `read_cards()` rejects rows with more than four columns, duplicate fronts, duplicate or malformed stable IDs, and identity tags typed into the Tags column. Any of these stops the run with exit 1 before the collection is opened.
2. **Preview on a snapshot, never the live file.** `snapshot_collection()` copies the collection with SQLite's backup API through a read-only connection, which includes committed WAL data that a plain file copy would miss. The preview and the dry run both open this isolated copy in a temporary directory, so a broken deck cannot damage the real collection.
3. **Back up before writing.** A real sync first writes a `studiolo-backup-<timestamp>.anki2` copy next to the collection and prints its path. On failure the error message says to keep Anki closed and restore that backup.
4. **Deletion is opt-in and narrow.** `--prune` on its own is an argument error (exit 2); it needs `--prune --confirm-prune`. Even confirmed, pruning only deletes notes that carry the `studiolo-managed` tag, which the script puts only on notes it created itself. Notes are never deleted based on their text: a note you made yourself, matched by its front text, gets its back updated but never gains the managed tag, so pruning cannot touch it. Pruning deletes review history with the note, which is why it asks twice.

These guards are normal operation for this script, not a security boundary. The repo's data rules overall are on [Security](security).

### A guarded sync, step by step

```mermaid
sequenceDiagram
    autonumber
    participant U as You (terminal)
    participant S as import_anki.py
    participant F as anki/*.csv
    participant T as Temp snapshot
    participant C as collection.anki2

    U->>S: python3 import_anki.py (--dry-run / plain / --prune --confirm-prune)
    S->>F: discover_decks(): every *.csv becomes a deck key
    S->>F: read_cards(): validate rows, exit 1 on any bad CSV
    S->>C: snapshot_collection(): SQLite backup API, read-only
    C-->>T: isolated copy in a temp dir, committed WAL data included
    S->>T: plan_deck() per deck: additions, updates, stale
    S-->>U: report: N added, N updated, N stale, N to delete
    alt --dry-run
        S-->>U: exit 0, the anki library never opens the live file
    else real sync
        S->>C: write studiolo-backup-<timestamp>.anki2 beside it
        S->>C: open the live collection (Anki closed)
        S->>C: plan_deck() again, then apply_plan(): add, update, remove
        S-->>U: exit 0
    end
```

## What a sync computes

`plan_deck()` builds a complete plan without modifying a single note, and the tests lock that in. Per deck it:

- checks the note type exists and has exactly two fields, and refuses to plan otherwise;
- reads the deck's own notes (subdecks excluded), skipping notes of other note types;
- matches each CSV row by its stable ID first, then by front text;
- reports **additions** (rows with no matching note), **updates** (matched notes whose front, back, or tags would change; CSV tags merge into the note's own tags, so tags like `weak-topic` and `wrong-twice` are kept), and **stale** (managed notes no row matched). Stale notes are only reported unless `--prune` promotes them to **removed**;
- rejects ambiguity instead of guessing: duplicate fronts in the deck, a stable ID that changed for an existing note, an ID and a front that point at different notes, or two rows matching the same note.

`apply_plan()` then creates the deck if needed, adds each addition as a new note with its tags, updates the matched notes' fields and merged tags in one call, and removes the notes in `removed` (empty unless pruning). A real sync plans twice: once against the snapshot for the printed report, once against the live collection right before applying.

## From mistake log to card

Cards start as rows in `mistake-log.md`. Misses from sessions and drills land there directly; misses made in the practice app come over through Progress & export, "Mistake-log rows" (the app-side export is described with [Spaced review and storage](practice-app/spaced-review-and-storage.md)). Each row has a "Seen before?" column. `parse_mistake_log()` in `whats_due.py` counts the rows and the seen-before ones, and the daily queue prints how many are "wrong twice → flashcard rows due (Clerk §10)".

The wrong-twice rule (`AGENTS.md` §6): a card comes only from a mistake logged twice, in the learner's own words. A one-off miss stays a miss. The Clerk (`ai-tutor/prompts.md` §10) turns the twice-wrong rows into `Front,Back,Tags`: tags like `{subject} {area} mistake`, one fact per card, back of at most one sentence, quotes around fields that contain commas, and nothing added that isn't in the learner's mistakes. The Clerk role as a whole is on [Tutor roles](features--tutor-roles).

The finished rows land in a per-area CSV in `anki/` and flow from there into Anki or the blitz.

## Wrong answers from a full practice test

`anki/practice-test-wrong-answer-log-template.md` is the format for full-length practice tests; misses from short drills go straight into `mistake-log.md`. Log the questions you got wrong and the ones you got right by guessing, then:

1. Give the whole table to the Diagnostician (`ai-tutor/prompts.md` §8). It returns at most 3 root causes, which go into `learner-map.md` → Root causes.
2. Do its fix drills before any new topics.
3. Copy each row into `mistake-log.md` with source role Practice test. Rows marked seen-before become flashcards.

The weekly ritual that consumes this log runs every ~6th session; see [Study session](features--study-session).

## Tests

`tests/test_anki.py` runs without the `anki` package: a small fake `Collection` and `Note` class stand in for the real library, so the planner, the CSV reader, argument handling and the snapshot helper are tested on any machine (how to run them is on [Testing](how-to-contribute--testing)). What the tests lock in:

- A `Front,Back,Tags` row counts as a header only at the top of a file; the same words further down are real cards.
- Five-column rows, duplicate fronts, duplicate IDs, and IDs with invalid characters raise `ValueError`.
- Prune removes only managed notes, skips notes of other note types, and planning alone changes nothing.
- A reworded card with the same stable ID updates the same note and keeps the learner's own tags.
- A hand-made note matched by front text is updated but never gains the managed tag and is never pruned.
- A missing note type fails planning; a stable ID and a front that point at different notes are rejected.
- `--prune` without `--confirm-prune` exits with code 2.
- `anki/starter-deck.csv` parses into 13 cards, all tagged `studyskills` or `studiolo`, with an empty ID column. The test's comment explains why that matters: an unquoted comma in a front would shift the tags into the ID column.
- `snapshot_collection()` includes committed WAL data, which a plain file copy would miss.

## Key source files

| File | Role |
|------|------|
| `import_anki.py` | The sync: deck discovery, CSV validation, planning, snapshot and backup, apply |
| `anki/README.md` | Deck conventions, the CSV format, both import paths, the safety notes |
| `anki/starter-deck.csv` | The 13-card starter deck on the system's learning science |
| `anki/practice-test-wrong-answer-log-template.md` | Wrong-answer log format for full practice tests |
| `practice/flash.js` | In-browser CSV parsing, cloze rendering, the Flashcard blitz |
| `mistake-log.md` | Where misses land; its "Seen before?" column drives card creation |
| `whats_due.py` | Counts mistake rows and wrong-twice rows in the daily queue |
| `tests/test_anki.py` | Unit tests for all of the above, no Anki install needed |

The exact column layouts and the app's store schemas are on [Data models](reference--data-models).
