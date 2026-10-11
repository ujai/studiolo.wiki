# Spaced review and storage

Active contributors: ujai

`practice/review.js` re-asks the questions a learner missed, on a 1/3/7/14-day ladder, and `practice/storage.js` keeps the result in the browser. The schedule is not stored as its own truth: it is rebuilt from the attempt history by `scheduleFromAttempts` in `practice/core.js`, so a missed question and its return date stay tied to what the learner actually answered.

## Purpose

Two jobs share this page because they are the same mechanism seen from both ends. Every wrong or guessed answer in any drill becomes an attempt; the attempt history replayed through the ladder produces the due list; and the due list is what the Spaced review tab shows. Storage decides where those attempts live and how several open tabs agree on them.

## Key abstractions

| Name | Where | What it is |
|------|-------|------------|
| `REVIEW_LADDER` | `practice/review.js` | `[1, 3, 7, 14]` days. Used for the display and for the "full ladder" message |
| `scheduleFromAttempts` | `practice/core.js` | Replays an attempt list into `review = { itemId: { stage, due } }` |
| `review` map | Inside the store | The current schedule. `stage` is 0–3; `due` is a `YYYY-MM-DD` date |
| `validateStore` | `practice/core.js` | Checks a backup or stored value and normalizes it to `schemaVersion: 2` |
| `merge` | `practice/storage.js` | Combines the base state, every other tab's session key, and this tab's own state |
| Session key | `practice/storage.js` | `studiolo-practice-v2:session:<random id>`, one per open tab |
| Base key | `practice/storage.js` | `studiolo-practice-v2`, written only by a deliberate restore or reset |

## How the review ladder works

A question enters the ladder the first time it is missed or answered with "I guessed", in any drill. That writes an attempt with `correct: false` or `guessed: true`, and the replay sets `stage: 0` with `due` one day later. A correct answer in Exam sprint, Pair picker, Visual drill, or Flashcard blitz neither creates nor advances an entry: only mode `Review` (the app's own review tab) and mode `Retention check` (a delayed chat check an agent can write into a backup) move an item up a rung.

```mermaid
stateDiagram-v2
    [*] --> Unscheduled
    Unscheduled --> Stage0: miss or guess, due in 1 day
    Stage0 --> Stage1: correct in Review mode, due in 3 days
    Stage1 --> Stage2: correct in Review mode, due in 7 days
    Stage2 --> Stage3: correct in Review mode, due in 14 days
    Stage3 --> Graduated: fourth correct Review answer removes it
    Stage0 --> Stage0: miss or guess resets, due in 1 day
    Stage1 --> Stage0: miss or guess resets, due in 1 day
    Stage2 --> Stage0: miss or guess resets, due in 1 day
    Stage3 --> Stage0: miss or guess resets, due in 1 day
    Graduated --> [*]
```

So four correct review answers, spaced 1, 3, 7, and 14 days after the original miss, graduate the item and delete its entry. Any miss or guess in between sends it back to `stage: 0`, due tomorrow. The screen prints the stage one-based ("stage 2 of 4"), so it reads as progress rather than as an index.

Details worth knowing before changing the ladder:

- The day used for arithmetic is `a.day`, the local calendar date stamped by `storage.record`. Attempts from older backups have no `day`, so the replay falls back to `a.at.slice(0, 10)`, the UTC date part of the ISO timestamp.
- The two arrays have to move together. `practice/review.js` holds `REVIEW_LADDER` for display and the round summary, and `practice/core.js` holds the day list inside `scheduleFromAttempts`. Changing one without the other makes the screen disagree with the schedule.
- `Flashcard blitz` attempts are skipped by `scheduleFromAttempts` entirely. `practice/flash.js` says why: Anki owns the scheduling for CSV decks, so the blitz is a speed check and not a second scheduler.
- A scheduled id can point at a scenario, a pair, an order, or a single diagram slot, written as `<diagramId>#<slotNumber>`. `reviewTarget` in `practice/review.js` resolves the id, and each type is answered and recorded by the Review tab in its own format.
- Every record from the Review tab uses `guessed: false`, because the tab asks once and does not offer a guess checkbox. A right-but-guessed answer only reaches the ladder through Exam sprint's "I guessed" checkbox.
- If an id no longer resolves to an item, the entry is an orphan. It can never come due, because nothing can answer it. The Spaced review panel counts the orphans, lists their ids, and offers a confirmed cleanup that writes the pruned store back through `S.replace`.
- The round summary counts correct answers in the round and prints "That was a full ladder of correct answers" when the round had at least four answers and no misses. The per-item graduation is still the schedule's, not the summary's.

## How storage works

Everything is browser `localStorage`. Nothing is uploaded, and no file is written on disk by the app. Progress lives on the device that opened the page.

`practice/storage.js` gives every open tab its own key, `studiolo-practice-v2:session:<random id>`, and writes only that key during normal use. A read merges three sources: the base key (or, if absent, the legacy key `studiolo-practice-v1` from an earlier version), every other tab's session key, and this tab's own state. One tab can therefore never read-modify-write over another tab's attempts.

The merge does the following:

- Attempts are deduplicated by id. An attempt without an id, which means it came from a legacy backup, gets the synthetic id `legacy:<at>:<item>:<index>`. The `exported` flag is true if any copy of the attempt has it.
- Flashcards are deduplicated by card id, last copy wins.
- Attempts are sorted by timestamp, then by id.
- The review schedule starts from the base state's schedule, and only attempts whose ids are not already in the base are replayed. Reloading the same data twice cannot advance a stage twice.

Writes go through three functions: `record` appends one attempt as `{exported: false, guessed: false, ...attempt, id: <random>, at: <ISO UTC>, day: <local date>}` and persists; `updateAttempts` merges attempts by id and persists; `setDecks` keeps loaded flashcard decks in this page's state until a restore or reset. `randomId` uses `crypto.randomUUID` when the page runs in a secure context and falls back to `crypto.getRandomValues` hex, which also works over plain `http`.

When saving fails, the app does not pretend. The failure paths:

| Situation | What the app does |
|-----------|-------------------|
| `localStorage` throws, for example in private mode or when the quota is full | `available` turns false, the tab keeps working from memory, and `#storage-status` shows "Progress is only in memory: <reason>. Download a backup before closing this page." The message is repeated on every later attempt to save |
| Stored JSON is present but does not validate or parse | Nothing is overwritten. The tab stops writing (`blocked`), and the warning says the data "was left untouched; use Backup to recover or explicitly reset it" |
| Another tab restores or resets, which fires the browser `storage` event on the base key | This tab becomes read-only and says "Another tab restored or reset progress. This page is now read-only. Download a backup, then reload before practicing." It also dispatches `studiolo-storage-replaced` so `practice/ui.js` reloads its in-memory state |
| Another tab writes its session key | The app reloads state and dispatches `studiolo-storage-updated`. No warning, because nothing was lost |

`validateStore` is the gate for anything read from disk or storage. It accepts `schemaVersion` 1, 2, or missing, and always returns a normalized `{ schemaVersion: 2, attempts, flashcards, review }`. It throws:

| Error | Meaning |
|-------|---------|
| `Unsupported or malformed backup.` | Not an object, `attempts` missing or not an array, `flashcards` or `review` the wrong type, or an unrecognized `schemaVersion` |
| `Invalid attempt in backup.` | An attempt is missing a non-empty string `item`, `topic`, `mode`, `prompt`, `chosenText`, `correctText`, or `at`, or `at` is not a parsable timestamp, or `correct` is not a boolean, or `guessed`/`exported` are present but not booleans, or `id`/`tags` are present but not strings |
| `Invalid flashcard in backup.` | A card is missing string `id`, `front`, `back`, `tags`, or `source` |
| `Invalid review schedule in backup.` | A schedule entry is not an object, or `stage` is not an integer 0–3, or `due` is not a `YYYY-MM-DD` date |

An empty store is `{ schemaVersion: 2, attempts: [], flashcards: [], review: {} }`.

## Backup, restore, and reset

The Backup card in Progress & export is the only place that touches the base key.

- **Download backup (.json)** writes the merged store to `studiolo-practice-<date>.json`. The note says to keep it with the repo, not on a public share.
- **Restore** takes a `.json` file, runs it through `validateStore`, and asks for confirmation with the number of attempts it will put back. A confirmed restore is a checkpoint: the base key is written, every session key and the legacy key are deleted, and the tab's own state is reset to empty. The other tabs then see the base-key change and go read-only.
- **Download raw storage (recovery)** writes the raw strings of every `studiolo-*` key with no validation. This is the copy to keep when the app calls the stored data unreadable, because the normal backup can only be produced from data the app can parse.
- **Reset all progress** asks for confirmation, then replaces everything with `C.emptyStore()` through the same checkpoint path. It clears attempts, the review schedule, and the loaded decks in that browser.

## Progress & export

The Progress & export tab reads the merged store and never writes to the repo.

- **Per-topic accuracy** counts attempts and accuracy per topic from `topicStats`, where a correct-but-guessed answer counts as wrong. It also shows the last practice date and the earliest scheduled review date per topic. Topics under 70% (`WEAK_THRESHOLD` in `practice/ui.js`) are marked weak and feed the "my weak topics" scope in the other drills. The page states plainly that this is a hint and that levels come from the Examiner.
- **Mistake-log rows** exports only attempts that are not correct (or were guessed) and not yet exported. Each row is the ten-column format from `templates.md` §2 that `mistake-log.md` uses, with the id `app-<itemId>`. Exporting marks the attempts `exported`, so a second click does not duplicate them. The learner fills in Why wrong and Missed clue by hand: writing them is part of the learning, and the Diagnostician reads that column.
- **Anki rows for items missed twice** produces `Front,Back,Tags` CSV lines for every item with two or more wrong attempts, tagged `studiolo <areaTag> practice-app`. The note tells the learner to check each fact against an authoritative source before importing, which is the rule in `AGENTS.md` §4 and `anki/README.md`.
- Both exports are copied to the clipboard when the browser allows it, and always appear in the read-only text area on the page. Nothing is sent anywhere.

Learner data in this app stays in the browser and in the private copy of the repo. The privacy model and the trust boundaries around saved progress and pasted exports are in [Security](security). The store schema is also listed in [Data models](reference--data-models), and the app constants such as the ladder in [Configuration](reference--configuration).

## Key source files

| Path | Why it matters |
|------|----------------|
| `practice/review.js` | The Spaced review tab, `REVIEW_LADDER`, target resolution, orphan cleanup |
| `practice/core.js` | `scheduleFromAttempts`, `emptyStore`, `validateStore`, `addDays`, `localDay` |
| `practice/storage.js` | Session keys, the merge, failure handling, checkpoint, raw backup |
| `practice/app.js` | Progress & export, backup, restore, raw storage, reset |
| `practice/ui.js` | Loads the store at startup, runs `topicStats` and `missCount`, and reloads state on the storage events |
| `practice/flash.js` | Writes Flashcard blitz attempts, which the ladder skips |
| `practice/questions.js` | Holds the ids the schedule points at |
| `learner-map.md` | The topic-level ladder, which is separate and longer, described in [Daily plan](features--daily-plan) |
