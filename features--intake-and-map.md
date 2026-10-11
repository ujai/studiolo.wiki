# Intake and the learner map
Active contributors: ujai

`learner-map.md` is the file that runs the study system. Every session starts by reading it and ends by updating it: the Mapmaker writes the topics, the Examiner writes levels and review dates, the Diagnostician writes root causes. A fresh copy of the template ships with the Intake empty and two starter topics.

## Purpose

The map holds everything the system needs to know, in one Markdown file:

- **Intake**: who the learner is, what they are aiming at, and how they will be tested.
- **Map**: the topics, what each one depends on, the level, and the next review date.
- **Records**: the next six sessions, the open root causes, and one row per review.

There is no database and no server, so the map also is the system's memory. Plain AI chats forget between sessions, which is why `ai-tutor/prompts.md` §0 has the learner paste the Intake, Map, and Root causes at the start of every chat. An agent that reads `AGENTS.md` does that automatically, because the learner workflow says to read `learner-map.md` before anything else.

The template keeps the Intake empty on purpose. Its header still says so: "If you're working on the template itself, leave the Intake below empty." Template maintenance (reviews, debugging, docs, tests) never runs the Interviewer and never writes learner records.

## The interview gate

While the Intake says `Status: not done`, or has empty fields, no other role runs. `AGENTS.md` §0 is blunt about it: do not quiz, explain, or plan a study session, whatever the learner asked for. Run the Interviewer first. This holds even for "just one quick question", which §6 lists as a rule not to skip.

`whats_due.py` enforces the same gate. `parse_intake_done()` reads the `- Status:` line and accepts anything starting with `done`, so `done (2026-10-08)` passes and `not done` does not. When the gate is shut, the script validates the map, prints `>>> INTAKE NOT DONE: run the Interviewer first (ai-tutor/prompts.md §1)`, and stops without printing a queue.

## The Interviewer and the Intake fields

The Interviewer (`ai-tutor/prompts.md` §1) asks one question at a time, at most 12 in total, with the wording adapted to the learner's age, and pushes back on vague answers. It covers the goal and the reason for it, the deadline, the hours the learner can really give it, what they actually know versus what they have only seen, how they will be tested, the exam language and regional variant, any exam accommodations, and what usually makes them fail tests. When it finishes, the agent writes a 12-line summary into Intake and sets `Status: done (YYYY-MM-DD)`.

The Intake fields in `learner-map.md` and what each one is for:

| Field | What it holds |
|-------|---------------|
| Status | `not done` until the interview completes, then `done (date)`. The gate `whats_due.py` reads. |
| Subject / goal | What is being studied and why. Sets what the plan is for. |
| Study jurisdiction / grade or qualification / exam code and version / academic year | The scope of a defined or versioned syllabus. Blank for general study. |
| Official requirements source | Authority, title, version/year, applicable date, official URL, checked date. The citation behind an aligned map. |
| Source status | One of the seven values in [Official source verification](features--intake-and-map--official-sources). |
| Deadline | A real test date, or a target date the learner sets. "Without a date, plans tend to drift." `whats_due.py` reads this line for the countdown. |
| Time budget | Hours per day and per week. |
| How I'm tested | Format, question types, number of questions and time, pass mark, published topic weightings, or "no test, steady learning". |
| Exam language / regional variant | The language the exam is written in, when it differs from the chat language. |
| Accessibility / accommodations | Exam conditions only: extra time, screen reader, large print, a separate room, and how far ahead they must be booked. Never a diagnosis or medical detail (§7). |
| What counts as practice for this subject | Problems, essays, speaking, building. Picks the shape of every task. |
| Strong areas | Where to spend least time. |
| Weak areas | Where the queue leans. |
| Biggest risk / how I usually fail | The failure mode to watch for on test day. |

Two of these fields are machine-read as well as human-read. `parse_intake_done()` reads Status, and `parse_deadline()` reads the Deadline line (or an `- Exam date:` line) for a `YYYY-MM-DD` date. A value containing "none" or "not set" counts as a target, not a booked date, and the queue header then says `TARGET ONLY, NOT COMMITTED`.

## From intake to a map

Three steps run in order, on Day 1 of `study-plan.md`:

1. **Find my level** (the extra prompt in `ai-tutor/prompts.md`, about 5 minutes per area) quizzes easy to hard and stops when the learner starts guessing. The agent writes the starting Levels into the Map.
2. **The Mapmaker** (`ai-tutor/prompts.md` §2) breaks the subject into topics, and for each one states what it depends on, where learners usually get stuck, and whether the level says to study it sooner or later. It writes the Map rows and the **Next up** list, and creates one practice task per topic in `labs/practice-library.md` (Do it, Break it, Socratic seed, Listener topic, Examiner focus).
3. **The commit.** `AGENTS.md` §0 ends with committing `learner-map.md`.

The gate applies to the Mapmaker too. If Intake says the source still needs to be provided, it stops and asks for it, and it does not infer current requirements from memory.

Low levels on Day 1 are fine; they tell the map where to send the learner. The two starter topics (1.1 How memory works, 1.2 How to practice) are the demo and teach the method itself. Keep them or replace them, the learner's call. `generate_topics.py` strips the `*(starter demo)*` marker from the generated topic names.

## The Map table

```
| ID | Topic | Depends on | Where people get stuck | Practice task | Level | Last tested | Next review | Times reviewed |
```

- **IDs** are `area.topic` numbers (1.1, 2.3). One area is one chapter, unit, or theme. Never renumber an existing topic: the practice app and the spaced schedules key on IDs.
- **Depends on** is a comma-separated list of topic IDs. `—`, `-`, or an empty cell means no dependencies. `parse_map()` in `whats_due.py` turns it into the `deps` list, and `validate_map()` fails on a dependency that is not in the map and on dependency cycles.
- **Level** is 0 to 5, set by the Examiner (`ai-tutor/prompts.md` §5) and dated. The definitions sit in `learner-map.md` under "How to read the map": 0 not tested yet, 1 recognize or name it, 2 explain it in your own words, 3 apply it in a simple problem, 4 solve realistic problems with several constraints, 5 troubleshoot problems you have not seen and explain why the tempting wrong answers are wrong.
- **Next review** follows the ladder under the map: +1 day after the first pass at a level, then +3, +7, +14, stretching to +30 at level 4 and +60 at level 5, and back to +1 day on a drop. `whats_due.py` has the same table as `REVIEW_STEPS = (1, 3, 7, 14, 30, 60)`, with `rung_days()` capping the long gaps below level 4. The practice app's question reviews stay at 1, 3, 7, and 14 days; only topic reviews stretch. [Daily plan](features--daily-plan) covers the ladder and the queue maths.
- **Times reviewed** is an optional ninth column. It counts reviews passed at the same or a higher level: add 1 on a pass, set it to 0 on a drop. Leave the column out and the ladder still works, but `whats_due.py` cannot show which rung is next.

Level and the two date cells are validated: a level outside 0 to 5, a review count below zero, or a date that is not a real `YYYY-MM-DD` value fails `whats_due.py --check`.

## The other sections

- **Next up** is the next 6 sessions, most important first, rewritten after every weekly ritual. `parse_next_up()` reads the numbered lines, and `suggest()` uses whatever topic IDs appear there to break ties in the daily queue.
- **Root causes** are the misunderstandings that keep coming back, at most 3 per weekly ritual (`AGENTS.md` §5), written by the Diagnostician with the evidence mistake IDs and a fix drill. Their fix drills jump the queue: `build_queue()` lists open causes before new-topic work.
- **Review history** gets one row per Examiner run, and per delayed retention check done unaided in chat: `Date | Topic | Level | Result`, with `pass` (the level held or rose) or `drop` (it fell). Validation rejects a bad date, an unknown topic, a level outside 0 to 5, and a result that is not `pass` or `drop`. The table is the receipt trail: `whats_due.py` reports the last 30 days as a percentage holding.

## How the map reaches the rest of the system

`generate_topics.py` imports `parse_map()` and `validate_map()` from `whats_due.py`, so the app and the map are read through one parser. It writes `practice/topics.js` as `window.STUDIOLO_TOPICS`, holding each topic ID mapped to its name plus a generated area list. `--check` fails when that file is stale. After any map edit, run:

```
python3 generate_topics.py && python3 whats_due.py --check
```

`whats_due.py --check` catches duplicate IDs, bad levels, missing dependencies, cycles, impossible dates, and broken review-history rows. Both run before a commit, per `AGENTS.md` §4.

## Entry points for modification

The map's own columns and sections are template content, so a pull request may change them. Two things to watch:

- **The parser is positional.** `parse_map()` indexes the cells (`c[5]` for level, `c[6]` and `c[7]` for dates, `c[8]` for the review count), and `cells()` splits rows without splitting escaped pipes. A new column has to be added to the table and to `parse_map()` in the same change, with `validate_map()` updated too.
- **Never renumber IDs, and never commit learner rows.** Levels, dates, mistakes, and root causes are one learner's private data. `AGENTS.md` §7 and [Security](security) hold the data rules.

The schemas are documented in `AGENTS.md` §4, so a change to the columns or the review-history row should update that section as well. Field-by-field details are in [Data models](reference--data-models).

## Key source files

| File | What it holds |
|------|---------------|
| `learner-map.md` | Intake, Map table, Next up, Root causes, Review history. The source of truth. |
| `whats_due.py` | `parse_intake_done()`, `parse_map()`, `parse_deadline()`, `parse_next_up()`, `parse_root_causes()`, `parse_review_history()`, `validate_map()`, `rung_days()`, `suggest()`, `build_queue()`. |
| `generate_topics.py` | Reads the map through `parse_map()` and writes `practice/topics.js`; `--check` fails on drift. |
| `AGENTS.md` §0, §4 | The interview gate and the Map/Review-history schemas. |
| `ai-tutor/prompts.md` §1, §2 | The Interviewer and the Mapmaker prompts. |
| `labs/practice-library.md` | One practice task per topic, written by the Mapmaker. |
| `study-plan.md` | The Day 1 blocks and the daily loop that reads the map. |
