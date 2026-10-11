# Question bank

Active contributors: ujai

`practice/questions.js` is the app's content: four arrays of items, each item tagged with a topic from `learner-map.md` and carrying a `provenance` block. `practice/core.js` validates the whole file at load and refuses to trust an item without provenance, because a quiz that teaches wrong facts is worse than no quiz.

## Purpose

The bank holds the questions the drills pull from. `practice/drills.js` reads `DATA.scenarios` and `DATA.pairs`, `practice/visual.js` reads `DATA.diagrams` and `DATA.orders`, and `practice/review.js` looks up any of the four by id. The file is plain content, but the browser loads it with a `<script src>` tag, so it also runs as code.

## Key abstractions

| Item type | Array | Id prefix | Fields | Answer key |
|-----------|-------|-----------|--------|------------|
| Scenario | `DATA.scenarios` | `S` | `id, topic, q, options[], answer[], explain, provenance` | `answer` is an array of indices into `options` |
| Pair | `DATA.pairs` | `P` | `id, topic, clue, a, b, answer, why, provenance` | `answer` is `"a"` or `"b"` |
| Order | `DATA.orders` | `O` | `id, topic, title, prompt, steps[], why, provenance` | `steps` is written in the correct order |
| Diagram | `DATA.diagrams` | `V` | `id, topic, title, prompt, boxes[], arrows[], slots[], parts[], why, provenance` | each slot carries its own `answer` |

## How it works

### Scenarios

Multiple choice on an 800-pixel-wide card. `answer: [1]` means choose one; `answer: [0, 2]` means choose two. The app shuffles the options and remaps the indices at run time (`prepareQuestion` in `practice/ui.js`), then shows one radio button per option for a single answer and checkboxes for a multi-answer item. Grading requires exactly `answer.length` selections, all of them correct, so a "choose 2" with one right pick scores zero. Options are not limited to four: any count works, with keys A–Z.

`explain` is the one-line reason shown after the answer is checked. Keep it short and make it say why the tempting wrong options are wrong.

### Pairs

Two similar things and a clue that picks one. The app randomly puts `a` or `b` on the left, so the answer key is a side, never a position. `why` explains the distinction and is shown after every answer, right or wrong. This drives the classic confusions of the subject: two terms the learner keeps swapping.

### Orders

`steps` must be listed in the CORRECT order; the app shuffles them into clickable chips. The learner clicks steps into a list, and the app compares position by position using the step index, so repeated step text stays placeable. If every step text is identical, the app reverses the shuffled list so the puzzle does not start already solved. All steps must be placed before the check runs.

### Diagrams

A diagram places parts on an 800 × 480 canvas drawn as an SVG with `viewBox="0 0 800 480"`.

| Field | Shape |
|-------|-------|
| `boxes[]` | `{ x, y, w, h, label, kind }`. `x`, `y`, `w`, `h` must be numbers, with `w > 0` and `h > 0`. `label` must be non-empty. `kind` is one of `ext`, `region`, `vpc`, `public`, `private` |
| `arrows[]` | `{ x1, y1, x2, y2 }`, all numbers |
| `slots[]` | `{ x, y, caption?, answer }`. `x` must be between 0 and 800, `y` between 0 and 480. `caption` is optional text. `answer` must appear in `parts` |
| `parts[]` | Non-empty list of strings. It has to contain every slot answer plus distractors |

`practice/visual.js` maps the kinds to colours (`region` grey dashed, `vpc` cyan, `public` green, `private` purple, `ext` amber) and draws one `<select>` per slot. Each slot is scored separately: an attempt is recorded with mode `Visual drill` and item id `<diagramId>#<slotNumber>`, so saved reviews and stats key on slot positions. Slot order is fixed. Adding a slot at the end is safe; reordering existing slots silently re-points saved attempts at the wrong slot.

`parts` is shuffled into each select, so a distractor and its answer never sit in a predictable order.

### Provenance

Every item needs this block, or `practice/core.js` reports an error and the app flags the bank at the top of the page:

```js
provenance: { sources: ["https://doi.org/…", "learner-map.md"],
              verified_on: "YYYY-MM-DD", status: "verified" }
```

- `sources` is a non-empty array of non-empty strings. Each entry must be an `https://` (or `http://`) URL, or a path to a file in this repo. Repo paths start with a letter or digit, may contain letters, digits, dots, slashes, underscores, and hyphens, and must end in one of `.md`, `.csv`, `.js`, `.json`, `.py`, `.txt`, or `.html`. A leading `./` is rejected. Sources have to back the item's answer key, not just its topic.
- `verified_on` is a real calendar date in `YYYY-MM-DD`. The validator round-trips it through `Date`, so `2026-02-30` fails.
- `status` is `"verified"` or `"needs-check"`. Anything else is an error. `needs-check` also produces a warning that the app shows on screen.

Never write `"verified"` for a fact you have not checked in an authoritative source. That is the rule this file cares about most.

### What `practice/core.js` rejects and warns

`validateContent(data, metadata)` returns `{ errors, warnings }`. These are the real messages, with what triggers each:

| Message | Trigger |
|---------|---------|
| `Missing question bank or generated topic metadata.` | The bank, the metadata, or `metadata.topics` / `metadata.areas` is not an object. Returned alone: nothing else is checked |
| `Invalid topic metadata: <id>.` | A topic id is not `area.topic` (digits, dots) or its name is empty, or its area is missing from `metadata.areas` |
| `Invalid area metadata: <id>.` | An area entry lacks a string `name` or `tag` |
| `<kind> must be an array.` | One of `scenarios`, `pairs`, `orders`, `diagrams` is not an array |
| `Invalid <kind> item.` | An entry in one of those arrays is not an object |
| `<label>: invalid or duplicate ID.` | The id fails its prefix pattern (`S`/`P`/`O`/`V` plus digits) or repeats anywhere in the bank. `<label>` is the item's id when it is a string, otherwise the array name |
| `<label>: topic is absent from learner-map.md. Regenerate topics.js.` | `item.topic` is not a key in `metadata.topics` |
| `<label>: add source URLs or repo file paths, verified_on, and verification status.` | `provenance` is missing, or `sources` is not a non-empty list of non-empty strings, or `verified_on` is not a valid date, or `status` is not `verified`/`needs-check` |
| `<label>: a source must be an https:// URL or a repo file path.` | A source string matches neither the URL pattern nor the repo-path pattern |
| `<label>: invalid scenario options or answers.` | `q` or `explain` empty, `options` not a list of 2+ non-empty strings, `answer` empty, containing duplicates, or holding a non-integer or out-of-range index |
| `<label>: invalid pair.` | `clue`, `a`, `b`, or `why` empty, or `answer` is neither `"a"` nor `"b"` |
| `<label>: invalid ordered steps.` | `title`, `prompt`, or `why` empty, or `steps` is not a non-empty list of non-empty strings |
| `<label>: invalid diagram geometry or missing slot answer in parts.` | `title`, `prompt`, or `why` empty; `parts` not a non-empty string list; a box missing numeric `x`/`y`/`w`/`h` or with `w`/`h` not positive, an empty `label`, or a `kind` outside the five allowed; an arrow missing numeric coordinates; `slots` empty or a slot missing numeric `x`/`y`, outside the canvas, with an `answer` absent from `parts`, or with a non-string `caption` |

The one warning is `<label>: facts still need verification.`, raised for every item whose `status` is not `"verified"`.

`practice/ui.js` runs the validator once at load and keeps the result in `CONTENT`. `renderNotices()` in `practice/app.js` shows the errors in an alert box at the top of the page (the first 12, then "…and N more.") and the warnings in a status banner. The app still loads and the tabs still render, but `practice/README.md` and `CONTRIBUTING.md` both say to fix what the banner reports before trusting a score.

Note the shape checks: an empty `boxes` or `arrows` array passes, but `slots` must hold at least one entry. A diagram with no boxes is legal and useless.

### The starter set

The top of `practice/questions.js` defines `VERIFIED_ON = "2026-10-08"` and a `SOURCE` object with eight keys the starter items cite:

| Key | Points at |
|-----|-----------|
| `testing` | Roediger & Karpicke 2006, test-enhanced learning (`https://doi.org/10.1111/j.1467-9280.2006.01693.x`) |
| `retrieval` | Karpicke & Blunt 2011, retrieval versus concept mapping (`https://doi.org/10.1126/science.1199327`) |
| `techniques` | Dunlosky et al. 2013, study-technique utility (`https://doi.org/10.1177/1529100612453266`) |
| `spacing` | Cepeda et al. 2006, distributed practice (`https://pubmed.ncbi.nlm.nih.gov/16719566/`) |
| `interleaving` | Rohrer & Taylor 2007, shuffled practice (`https://doi.org/10.1007/s11251-007-9015-8`) |
| `ladder` | `learner-map.md` |
| `rules` | `AGENTS.md` |
| `loop` | `study-plan.md` |

The shipped items cover topics 1.1 and 1.2 only: scenarios `S001`–`S008`, pairs `P001`–`P006`, orders `O001`–`O002`, and one diagram `V001` (six boxes, six slots, nine parts). All are marked `verified`. They teach the method the system runs on, which is why they ship; `CONTRIBUTING.md` collects fixes and additions to them as long as every fact is undisputed textbook learning science with no invented numbers. Everything after intake is meant to be written for the learner's own subject.

## Rules

- Never reuse an id. Saved attempts, per-topic stats, `missCount`, and the review schedule all key on the item id, so a reused id mixes two questions' history. The validator also rejects a duplicate outright.
- Write original items. Never copy real exam questions from NDA-protected, copyrighted, or paywalled banks, never rephrase them one to one, and never store such content in this repo, even if the learner pastes it. Test the same objectives with your own scenarios and wording.
- `practice/questions.js` is code, not data. A `<script src>` tag runs everything in it with the same reach as the rest of the app, including saved progress. Write your own bank or read one closely before loading it, and never load a file a stranger sent you.
- Topic ids must exist in the map. After editing `learner-map.md`, run `python3 generate_topics.py`; `python3 generate_topics.py --check` fails in CI when `practice/topics.js` is stale.
- 10–20 items per topic is plenty. Prioritize what the Diagnostician flagged and the classic confusions of the subject.
- After editing, open the app once and fix what the banner reports. Keep the browser console empty.

## Key source files

| Path | Why it matters |
|------|----------------|
| `practice/questions.js` | The bank itself: `SOURCE`, `VERIFIED_ON`, and the four arrays |
| `practice/core.js` | `validateContent`, the provenance rules, and the exact messages above |
| `practice/ui.js` | `prepareQuestion`, option shuffling, scenario and order controls, `missCount` |
| `practice/drills.js` | Reads `DATA.scenarios` and `DATA.pairs` |
| `practice/visual.js` | Reads `DATA.diagrams` and `DATA.orders`, draws the canvas |
| `practice/review.js` | Resolves a scheduled id back to an item of any type |
| `practice/app.js` | `renderNotices`, which shows the errors and warnings |
| `AGENTS.md` | Section 4 has the authoritative schema this page describes |
| `practice/topics.js` | The generated topic metadata an item's `topic` must match |
