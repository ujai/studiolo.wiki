# Practice app

Active contributors: ujai

`practice/` is a static browser app for the drills that need a timer, a shuffle, or a score. It opens with a double-click on `practice/index.html` and runs from `file://`: no server, no build step, and no dependencies beyond the browser.

## Purpose

The app is where the learner produces answers under test-like conditions. It holds the question bank, times exam sprints, runs spaced review of missed questions, drills confusable pairs, rebuilds diagrams and step orders, blitzes CSV flashcards, and exports misses for the mistake log. It does not set levels: the accuracy table calls itself "a hint, not your level", and levels come from the AI Examiner in `learner-map.md`.

## Directory layout

| File | Job | Load order |
|------|-----|-----------|
| `practice/index.html` | Page layout, tab buttons, panel sections, and the script order | — |
| `practice/styles.css` | All styling: dark theme, one class per widget | linked in `<head>` |
| `practice/topics.js` | Generated topic metadata from `learner-map.md`. Never edit by hand | 1 |
| `practice/questions.js` | The question bank | 2 |
| `practice/core.js` | Pure helpers: dates, option letters, the content validator, the store validator, and `scheduleFromAttempts` | 3 |
| `practice/storage.js` | All saving: per-tab localStorage keys, the merge on read, backup and restore | 4 |
| `practice/ui.js` | Shared state and widgets: `el`, `button`, badges, scope pickers, multiple-choice and put-in-order controls | 5 |
| `practice/drills.js` | Exam sprint and Pair picker | 6 |
| `practice/review.js` | Spaced review tab | 7 |
| `practice/visual.js` | Diagram and put-in-order drills | 8 |
| `practice/flash.js` | CSV deck loading and Flashcard blitz | 9 |
| `practice/app.js` | Startup, tab switching, Progress & export, notices | 10, last |

Every file is a classic script, not a module, so the app works when opened straight from the file. The order matters: `practice/topics.js` and `practice/questions.js` define the globals `window.STUDIOLO_TOPICS` and `window.PRACTICE_DATA` that `practice/ui.js` reads while it loads. `practice/core.js` and `practice/storage.js` define `window.StudioloCore` and `window.StudioloStorage` for the same reason. The tab files register a renderer on the shared `renderers` object and call helpers from `practice/ui.js`. `practice/app.js` runs last because it renders the validation notices and the first tab immediately on load.

## How it works

Six tab buttons sit in the `<nav class="tabs">` of `practice/index.html`, each with a `data-panel` name that matches a `<section class="panel" id="panel-<name>">`. A click calls `stopTimer()`, clears the current `keyHandler`, increments `runGeneration`, toggles the active classes, and calls `renderers[panel]`.

| Tab label | Renderer | What it runs |
|-----------|----------|--------------|
| Exam sprint | `practice/drills.js` | Scenario questions at test pace. Length 10/20/30/50, scope selector, feedback after each question or exam mode (feedback at the end), timer off or 2:00/3:00/5:00 per question, and an "I guessed" checkbox (`G` key when there are fewer than 7 options). Results show a score and a per-topic table |
| Spaced review | `practice/review.js` | Due items from the miss ladder, one at a time. See [Spaced review and storage](features--practice-app--spaced-review-and-storage) |
| Pair picker | `practice/drills.js` | 15 clues at 10 s, 20 s, or no limit per clue. Answer with `←`/`→` or `1`/`2`. A correct answer auto-advances after 900 ms; a miss waits for Enter |
| Visual drills | `practice/visual.js` | One button per diagram and per ordered-step item in the bank. Diagrams draw an SVG canvas with `box`, `arrow`, and `select` per slot; orders use click-to-place chips |
| Flashcard blitz | `practice/flash.js` | Load one or more CSV decks, filter by tag, run a 25-card blitz. Grade with `1` (Knew it) or `2` (Missed). Anki owns the scheduling, so blitz attempts never enter the app's review ladder |
| Progress & export | `practice/app.js` | Per-topic accuracy, mistake-log rows, Anki rows, backup, restore, raw storage, reset. See [Spaced review and storage](features--practice-app--spaced-review-and-storage) |

One global `keydown` listener in `practice/ui.js` routes keys. It ignores events aimed at `INPUT`, `TEXTAREA`, or `SELECT`, and ignores Enter/Space on a focused button, because the button already acts on those keys and handling them twice would advance two steps. Each drill installs its own `keyHandler`. Option keys are A–Z through `C.optionKey`, and `prepareQuestion` shuffles option order per attempt, so a "choose 2" answer is graded as a set of options, not positions.

`practice/ui.js` computes `WEAK_THRESHOLD = 0.7` and the "my weak topics" scope from `topicStats`. A correct-but-guessed answer counts as wrong there: a lucky answer is not knowledge.

## Integration points

- Topic IDs flow one way: `learner-map.md` → `python3 generate_topics.py` → `practice/topics.js` → `META`, `TOPICS`, and `AREAS` in `practice/ui.js`. An item whose `topic` is missing from that metadata is reported by `practice/core.js` with the message `topic is absent from learner-map.md. Regenerate topics.js.`
- Misses and guesses flow out: Progress & export produces mistake-log rows for `mistake-log.md` (format in `templates.md` §2) and Anki rows for items missed twice, which the learner can paste into `anki/*.csv` and sync with `python3 import_anki.py`.
- The app never writes to `learner-map.md`. Levels, review dates, and review-history rows come from the Examiner, as described in [Intake and map](features--intake-and-map), [Tutor roles](features--tutor-roles), and [Daily plan](features--daily-plan). Where the app fits into a day's work is in [Study session](features--study-session).
- The tab's export format, storage schema, and CLI flags appear in [Data models](reference--data-models) and [Configuration](reference--configuration). Privacy and trust boundaries are in [Security](security).
- The repo tests Python only. Testing the app means running the three repo checks and clicking through every tab with an empty console. See [Testing](how-to-contribute--testing).

## Entry points for modification

| You want to change | Start here |
|--------------------|-----------|
| Question content | `practice/questions.js` — see [Question bank](features--practice-app--question-bank) |
| Which topics exist | `learner-map.md`, then run `python3 generate_topics.py` |
| One drill's behavior | Its tab file: `practice/drills.js`, `practice/review.js`, `practice/visual.js`, or `practice/flash.js` |
| Add a whole new tab | New file, add a `<script src>` line to `practice/index.html`, register `renderers.<name>`, and add a matching `data-panel` button plus `panel-<name>` section |
| Styling | `practice/styles.css` |
| The review ladder | `practice/core.js` (`scheduleFromAttempts`) and `practice/review.js` (`REVIEW_LADDER`) |
| Saving, merging, backup | `practice/storage.js` |
| Startup, notices, export, reset | `practice/app.js` |
| What the bank validator accepts | `practice/core.js` (`validateContent`) |

Rules from `practice/README.md` that a change has to respect:

- No dependencies and no build step. If a change needs `npm`, a bundler, or a server, it does not belong here.
- Keep `practice/core.js` pure. Code that touches the page goes in the tab files.
- Every question needs a `provenance` block, or the validator refuses it.
- `practice/questions.js` loads as code through a `<script src>` tag. Write your own bank or read one closely before loading it.
- Never reuse a question id. Saved stats and the review schedule key on ids.
- One timer and one key handler at a time. Long drills call `stopTimer()` and check `runGeneration`, so an abandoned round cannot keep running after a tab switch.

## Key source files

| Path | Why it matters |
|------|----------------|
| `practice/index.html` | The whole app page, the tab set, and the script load order |
| `practice/README.md` | The file-by-file layout, the rules, and how to test the app |
| `practice/core.js` | Pure helpers, both validators, and the schedule builder |
| `practice/ui.js` | Shared state, the single key handler, the timer guard, and the question controls |
| `practice/storage.js` | Per-tab saving and the merge on read |
| `practice/app.js` | Startup, notices, Progress & export, backup and reset |
| `practice/questions.js` | The question bank |
| `practice/topics.js` | Generated topic metadata the app keys on |
| `learner-map.md` | Source of the topic IDs in `practice/topics.js` |
| `CONTRIBUTING.md` | The dependency-free and originality rules for the app |
