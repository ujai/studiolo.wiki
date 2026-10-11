# Data models

Studiolo keeps its data in Markdown a human edits, one generated JavaScript file, and the browser's localStorage. This page gives each format field by field. Every rule below comes from the parser that enforces it. For the constants behind the date columns, see [Configuration](reference--configuration); for the file layout, [Architecture](overview--architecture).

## Markdown parsing rules shared by the tools

`whats_due.py` parses `learner-map.md` and `mistake-log.md`; `generate_topics.py` reuses its map parser. Both go through two helpers:

- A section is found by its `## Heading` text, and the heading may carry a suffix. `## Map (Mapmaker output; update weekly)` is the `Map` section.
- A table row starts with `|`. A literal pipe inside a cell is escaped as `\|` and does not split the cell.
- A row whose first cell is empty or only dashes (`-`) is a placeholder and is skipped.

## `learner-map.md`

The source of truth. `whats_due.py` reads it to build the daily queue, and `generate_topics.py` reads its Map table to write `practice/topics.js`.

### Intake

Bullet lines under `## Intake`. Only two of them are machine-parsed; the rest are read by the agent following `AGENTS.md`.

| Field | Meaning | Parsed by |
|--------|---------|-----------|
| `Status` | `not done`, or `done (YYYY-MM-DD)`. | `whats_due.py` (`parse_intake_done`). Anything not starting with `done` keeps the interview gate closed. |
| `Subject / goal` | What the learner studies and why. | Not parsed. |
| `Study jurisdiction / grade or qualification / exam code and version / academic year (if applicable)` | Which official scope applies. | Not parsed. |
| `Official requirements source` | Authority, title, version/year, applicable/effective date, official URL, and the date it was checked. | Not parsed. |
| `Source status` | One of: `not checked`, `official source verified (applicable version)`, `learner-provided (currentness unverified)`, `conflicting sources, awaiting clarification`, `unable to verify, awaiting learner source`, `recheck required`, `not applicable (general study)`. | Not parsed. |
| `Deadline` | A real test date or a self-set target, optionally with `commit by YYYY-MM-DD` or `book by YYYY-MM-DD`. | `whats_due.py` (`parse_deadline`). Also matches a `- Exam date:` line. A line containing `none`, `not set`, `not booked`, or `not committed` marks the date a target only. |
| `Time budget` | Time per day and per week. | Not parsed. |
| `How I'm tested` | Format, question types, number of questions and time, pass mark, topic weightings, or `no test, steady learning`. | Not parsed. |
| `Exam language / regional variant` | The language the exam is written in, if it differs from the chat language. | Not parsed. |
| `Accessibility / accommodations` | Exam conditions only: extra time, screen reader, large print, a separate room, and how far ahead they must be booked. No diagnoses. | Not parsed. |
| `What counts as practice for this subject` | Problems, essays, speaking, building, and so on. | Not parsed. |
| `Strong areas` | Known strengths. | Not parsed. |
| `Weak areas` | Known gaps. | Not parsed. |
| `Biggest risk / how I usually fail` | The failure mode to watch for. | Not parsed. |

### Map table

Under `## Map`. Nine columns; the ninth is optional. Rows with fewer than eight cells, or whose first cell is not a topic number, are treated as non-topic rows and skipped. A non-integer Level is a hard error that stops the script.

| Column | Type | Rules | Parsed by |
|--------|------|-------|-----------|
| `ID` | Text | An `area.topic` number matching `\d+\.\d+(\.\d+)*`, so `1.1`, `2.3`, and `3.1.2` are all valid. Must be unique. Never renumber: the app and the spaced schedules key on IDs. | `whats_due.py` (`parse_map`), `generate_topics.py` |
| `Topic` | Text | Display name. `generate_topics.py` strips a `*(starter demo)*` suffix. | Both |
| `Depends on` | Comma list | Empty, `—`, or `-` means no dependencies. Otherwise comma-separated topic IDs, each stripped. Every ID must exist in the Map, or validation fails. | `whats_due.py` |
| `Where people get stuck` | Text | Human note about the classic confusion. | Not parsed |
| `Practice task` | Text/link | Usually a link into `labs/practice-library.md`. | Not parsed |
| `Level` | Integer | 0 to 5. Set by the Examiner. | Both |
| `Last tested` | Date | `YYYY-MM-DD`, a real calendar date, or empty. | `whats_due.py` |
| `Next review` | Date | `YYYY-MM-DD`, a real calendar date, or empty. Today or earlier means the topic is due. | `whats_due.py` |
| `Times reviewed` | Integer | Optional, nonnegative. Blank counts as 0. Consecutive passes at the same or higher level; a level drop resets it to 0. Picks the next rung of the review ladder. | `whats_due.py` |

Validation (`validate_map` in `whats_due.py`) rejects duplicate IDs, levels outside 0–5, negative review counts, impossible dates, missing dependencies, and cycles.

### Next up

A numbered list under `## Next up`, up to six items, most important first. `parse_next_up` takes any line matching `N. some text` with non-empty text. A topic ID mentioned in an item gives that topic tie-break priority; otherwise file order breaks ties.

### Root causes

Under `## Root causes`, written by the Diagnostician. Five columns:

| Column | Rules |
|--------|-------|
| `Date found` | When the cause was identified. |
| `Root misunderstanding` | The cause itself. A row only counts when this cell is non-empty. |
| `Evidence (mistake IDs)` | The `mistake-log.md` rows that point to it. |
| `Fix drill` | The drill that jumps the queue. |
| `Fixed?` | Closed when the value starts with `yes` (case-insensitive). Open causes print as priority fix drills, ahead of new-topic work. |

### Review history

Under `## Review history`, one row per Examiner run and per unaided retention check. Four columns:

| Column | Rules |
|--------|-------|
| `Date` | `YYYY-MM-DD`, a real calendar date. |
| `Topic` | Must be a topic ID that exists in the Map. |
| `Level` | One of `0` to `5`. |
| `Result` | `pass` (the level held or rose) or `drop` (it fell). Parsed case-insensitively. |

`whats_due.py` turns these rows into the 30-day pass rate it prints each day. A `drop` also means that topic's next review goes back to +1 day.

## `practice/questions.js`

The question bank, a classic script loaded with a `<script>` tag, so it is code as well as content. `practice/core.js` (`validateContent`) checks it on load. Bad IDs, unknown topics, missing provenance, and malformed geometry are listed at the top of the page instead of failing silently. The structure is `window.PRACTICE_DATA` with four arrays: `scenarios`, `pairs`, `orders`, and `diagrams`.

Fields common to every item:

| Field | Type | Rules |
|--------|------|-------|
| `id` | Text | Scenarios start `S` + digits, pairs `P` + digits, orders `O` + digits, diagrams `V` + digits. Unique across the whole bank, since saved stats reference IDs. Never reuse an ID. |
| `topic` | Text | Must be a topic ID present in `practice/topics.js` (regenerate it after adding Map topics). |
| `provenance` | Object | See below. An item without valid provenance is refused. |

The `provenance` block:

| Field | Type | Rules |
|--------|------|-------|
| `sources` | String array | At least one. Each is an `https://` URL or a path to a file in this repo, relative, with no leading `./`, ending in `.md`, `.csv`, `.js`, `.json`, `.py`, `.txt`, or `.html`. Sources must back the item's answer key, not merely its topic. |
| `verified_on` | Text | `YYYY-MM-DD`, a real calendar date. |
| `status` | Text | `verified` or `needs-check`. A `needs-check` item still loads, but the app flags it on screen. |

Per-type fields:

| Type | Field | Type | Rules |
|------|-------|------|-------|
| `scenarios` | `q` | Text | The question. |
| | `options` | String array | At least two, all non-empty. Any count works. |
| | `answer` | Integer array | Indices into `options`, unique, at least one. Two indices make a "choose 2" question. |
| | `explain` | Text | Shown after answering. |
| `pairs` | `clue` | Text | The clue that picks one of the two. |
| | `a`, `b` | Text | The two similar things. |
| | `answer` | Text | `"a"` or `"b"`. |
| | `why` | Text | Why the answer is the answer. |
| `orders` | `title` | Text | Drill name. |
| | `prompt` | Text | What to put in order. |
| | `steps` | String array | Listed in the CORRECT order; the app shuffles them. All non-empty. |
| | `why` | Text | Why this order. |
| `diagrams` | `title` | Text | Drill name. |
| | `prompt` | Text | What to place where. |
| | `boxes` | Object array | Each has numeric `x`, `y`, `w`, `h` with `w` > 0 and `h` > 0, a non-empty `label`, and a `kind` of `ext`, `region`, `vpc`, `public`, or `private`. |
| | `arrows` | Object array | Each has numeric `x1`, `y1`, `x2`, `y2`. |
| | `slots` | Object array | Each has numeric `x` (0 to 800) and `y` (0 to 480), the canvas being 800 by 480; an optional text `caption`; and an `answer` that must appear in `parts`. Slot order is fixed, because saved reviews key on slot position. |
| | `parts` | String array | Non-empty strings: every slot answer plus distractors to drag. |
| | `why` | Text | Why the layout is right. |

## `practice/topics.js` (generated)

Written by `generate_topics.py` from the Map table in `learner-map.md`; the header comment and `CONTRIBUTING.md` both say do not edit. Its one global:

```js
window.STUDIOLO_TOPICS = {
  "topics": { "1.1": "How memory works", /* topic ID → name */ },
  "areas": { "1": { "name": "Area 1", "tag": "area1" } }
};
```

An area key is the part of the topic ID before the first dot, and each area gets `name` (`"Area N"`) and `tag` (`"areaN"`). Generation fails on validation errors or an empty Map. `python3 generate_topics.py --check` fails when the file is missing or stale relative to the map.

## The browser store

`practice/core.js` defines the shape (`emptyStore`, `validateStore`); `practice/storage.js` writes it. `schemaVersion` is 2; `validateStore` still accepts 1 so older backups restore.

`attempts[]`, one entry per answered question:

| Field | Type | Rules |
|--------|------|-------|
| `item` | Text | The question ID. |
| `topic` | Text | The topic ID. |
| `mode` | Text | Free string. Scheduling treats `"Review"` and `"Retention check"` as ladder passes and skips `"Flashcard blitz"`. |
| `prompt` | Text | The question as shown. |
| `chosenText` | Text | What the learner picked. |
| `correctText` | Text | The right answer's text. |
| `at` | Text | ISO timestamp; must parse as a date. |
| `correct` | Boolean | Whether it was right. |
| `guessed` | Boolean, optional | Right but marked as a guess still resets the ladder. |
| `exported` | Boolean, optional | Marks a miss already exported to the mistake log. |
| `id` | Text, optional | Random ID added by `practice/storage.js` on record. |
| `tags` | Text, optional | Free text. |
| `day` | Text | Written by `practice/storage.js` (`localDay`), not checked by `validateStore`: the local `YYYY-MM-DD` used for scheduling, preferred over `at`. |

`flashcards[]`: `id`, `front`, `back`, `tags`, `source`, all text, all required.

`review`: an object mapping a question ID to `{ "stage": 0–3, "due": "YYYY-MM-DD" }`. `scheduleFromAttempts` in `practice/core.js` rebuilds it from attempts: a miss, or a correct answer marked guessed, resets an item to stage 0 due tomorrow; each pass advances a stage (due +1, +3, +7, +14 days); the fourth pass graduates it.

## `anki/*.csv`

One CSV file per deck in `anki/`. A basic deck starts with the comment header `#Front,Back,Tags`, then one row per card, with an optional 4th column holding a stable ID. A cloze deck, which is any file whose name contains `cloze`, uses `#Text,Extra,Tags` with `{{c1::…}}` blanks. The rules `import_anki.py` enforces while reading (`read_cards`):

- Lines starting with `#` are comments. A first row reading `Front,Back,Tags` or `Text,Extra,Tags`, with or without the `#`, is treated as a header and skipped.
- Each row has 2 to 4 columns. Anything else is an error.
- The front (or cloze text) must be non-empty and unique in the file. A duplicate front or duplicate stable ID is an error.
- Stable IDs use letters, digits, `-`, and `_` only.
- The Tags column may not contain `studiolo-id::`; those tags are the sync's identity tags.
- Quote any field containing a comma. Files are read as `utf-8-sig`, so a BOM is fine.

The deck key is the file name stem, and the Anki deck it syncs to is named `Studiolo::<stem>`. The practice app's Flashcard blitz reads the same files, so Anki itself is optional. See [Anki sync](features--anki-sync).

## `mistake-log.md`

One table with ten columns:

| Column | Rules |
|--------|-------|
| `ID` | Row ID, `M1`, `M2`, and so on. |
| `Date` | When the miss happened. |
| `Topic` | The topic it belongs to. |
| `Source role` | Socratic, Listener, Examiner, Sparring, Practice test, Checker, or Practice app (mode), per `templates.md` §2. |
| `What I said / chose` | The wrong answer, in the learner's words. |
| `Correct` | The right answer. |
| `Why wrong` | One of the labels in `templates.md` §2: `concept-gap`, `misread-keyword`, `concept-confusion`, `rushed`, `overthought`, `bad-elimination`, `changed-correct-answer`. |
| `Missed clue` | The cue that would have caught it. |
| `Root?` | Blank until the Diagnostician fills in a root cause ID (`R1`, `R2`, …). |
| `Seen before?` | `yes` means the second miss: the Clerk turns the row into a flashcard. |

`parse_mistake_log` in `whats_due.py` counts rows: a row counts when it has at least ten cells, the first cell is non-empty and does not start with `ID`, and it is not a dash placeholder. Rows whose tenth cell starts with `yes` count as wrong twice, and the daily queue reports them as flashcard rows due. The script finds the file next to the map it was given.

## How the files reference each other

```mermaid
graph TD
    MAP["learner-map.md"] -->|"generate_topics.py writes"| TOPICS["practice/topics.js"]
    QBANK["practice/questions.js"] -->|"every item.topic must exist in"| TOPICS
    QBANK -->|"attempt.item holds the id"| STORE[("browser store")]
    STORE -.->|"misses exported as mistake-log rows"| MLOG["mistake-log.md"]
    MLOG -->|"Seen before? = yes: Clerk writes"| DECKS["anki/*.csv"]
    DECKS -->|"import_anki.py syncs"| ANKI[("Anki collection")]
    WHATSDUE["whats_due.py"] -.->|"reads"| MAP
    WHATSDUE -.->|"counts rows"| MLOG
```

Solid arrows are writes and references; dotted arrows are runtime reads. The loop is deliberate: questions feed attempts, misses become log rows, twice-wrong rows become cards, and cards sync to Anki. Why it looks like this is in [Design decisions](background--design-decisions). For writing items, see [Question bank](features--practice-app--question-bank) and [Patterns and conventions](how-to-contribute--patterns-and-conventions); for parse failures, [Debugging](how-to-contribute--debugging).
