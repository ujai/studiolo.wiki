# Glossary

The terms the rest of this wiki uses, in roughly the order you meet them.

## The map and its parts

| Term | Meaning |
|------|---------|
| Learner map | `learner-map.md`. The single source of truth: intake, topics, levels, review dates, root causes, review history. Every session starts by reading it and ends by updating it. |
| Intake | The block of answers the Interviewer records on day 1: goal, deadline, test format, time budget, strong and weak areas. |
| Interview gate | Until Intake says `Status: done`, no quiz, explanation, or study plan happens. `whats_due.py` enforces it and the agent rules in `AGENTS.md` require it. |
| Topic ID | An `area.topic` number (1.1, 2.3, …). One area is one chapter, unit, or theme. IDs are never renumbered, because the practice app and the review schedules key on them. |
| Level (0–5) | The Examiner's grade for a topic: 0 not tested, 1 recognize it, 2 explain it, 3 apply it, 4 solve multi-constraint problems, 5 troubleshoot the unfamiliar and say why the tempting wrong answers are wrong. |
| Next up | The map's queue of the next six sessions, most important first. The Mapmaker rewrites it at the weekly ritual. |
| Root cause | A misunderstanding that keeps coming back (not a one-off slip), logged with evidence and a fix drill. The Diagnostician writes at most three per week. |
| Fix drill | The practice task attached to a root cause. Open fix drills go ahead of new-topic work in the daily plan. |
| Review history | One row per Examiner run: date, topic, level, pass or drop. The receipt trail behind the 30-day pass rate. |

## The 10 roles

The AI's jobs, defined in `ai-tutor/prompts.md`. See [Tutor roles](features--tutor-roles).

| Role | When it runs | What the learner produces |
|------|--------------|---------------------------|
| Interviewer | Day 1, or when lost | Honest answers about goal, level, and test format |
| Mapmaker | Day 1, weekly re-plan | A topic map with dependencies and stuck points |
| Explainer | Stuck on one step | Nothing yet; they redo the task after |
| Socratic questioner | They think they understand it | Answers to "why" and "what if" |
| Examiner | End of every topic session | A level (0–5) from an escalating quiz |
| Checker | They built or wrote something | Their own work, checked step by step |
| Listener | After a task | A voice note, a sketch, and five written lines |
| Diagnostician | Weekly and after every test | The root misunderstanding behind repeats |
| Sparring partner | Timed drills, pressure simulations | Fast answers under time pressure |
| Clerk | End of session | Clean notes and cards from the learner's own words |

## Scheduling

| Term | Meaning |
|------|---------|
| Review ladder | The gap after each consecutive pass. Topics: +1, +3, +7, +14 days, then +30 at level 4 and +60 at level 5 (`REVIEW_STEPS` in `whats_due.py`). A drop resets to +1 day. |
| Rung | The position on the ladder, tracked by the optional "Times reviewed" column in the map. |
| Backlog amnesty | On a backlog day, `whats_due.py` shows only the three most overdue reviews and moves the rest to tomorrow. |
| Due review | A topic whose Next review date is today or earlier; done as a 10-minute Examiner check, not a full session. |
| Spaced review | The practice app tab that resurfaces missed questions on the 1, 3, 7, 14-day ladder; four passes graduates an item. |
| Retention check | An unaided quiz about something learned earlier, done in chat. It advances the same ladder and gets a review-history row. |

## The practice app

| Term | Meaning |
|------|---------|
| Question bank | `practice/questions.js`. Items of four kinds: scenarios (multiple choice), pairs (a clue picks one of two), orders (put steps back in order), diagrams (place parts on an 800×480 canvas). |
| Provenance | Every item's required block: `sources`, `verified_on`, `status`. The app refuses to load an item without it. Sources are https URLs or paths to files in this repo. |
| needs-check | The provenance status for a fact not yet confirmed. The app flags such items on screen until they are verified. |
| Exam sprint | A timed mixed drill in the app, used for weekly mini-tests and the final sprint. |
| Pair picker | A drill on pairs of similar things, one clue at a time. |
| Visual drill | Rebuild a structure on the diagram canvas from memory. |
| Flashcard blitz | Un-timed self-graded flashcard round; excluded from the app's review ladder because Anki schedules those cards. |
| Starter set | The shipped content: topics 1.1 and 1.2 on how memory works and how to practice. It teaches the method by using it. |

## Study workflow

| Term | Meaning |
|------|---------|
| Exam track / steady track | With a real test date (ends in a final sprint) versus no deadline (the weekly ritual is all the structure). |
| Weekly ritual | Every sixth session: Sparring mini-test, Diagnostician, rebuild the weakest task, Clerk cheat sheet, Mapmaker re-map. |
| Final sprint | The last six days before a test: two full practice tests, root-cause fixes, light review. |
| Practice library | `labs/practice-library.md`. One entry per topic: Do it, Break it, Socratic seed, Listener topic, Examiner focus, and for procedures an example ladder. |
| Example ladder | For a new procedure: study a worked example, complete a half-done one, solve a faded one, then solve a fresh variant cold. |
| Pressure simulation | A Sparring drill that simulates real use: timed, unscripted, symptom-first. |
| Wrong-twice rule | Only a mistake made twice becomes a flashcard. The threshold is agreed at intake and can differ. |
| Struggle window | The time to work alone before asking for help. Ten minutes by default, set at intake. |
| Mistake log | `mistake-log.md`. Every miss and why it happened; the source for root causes and cards. |
| Cheat sheet | A one-page summary per area, written by the learner from memory. The Clerk only tidies it. |

## Tools and data

| Term | Meaning |
|------|---------|
| Interview gate output | The 12-line intake summary the Interviewer pastes into the map. |
| Stable ID | The optional fourth column of an Anki CSV. It keeps a reworded card on the same Anki note instead of duplicating it. |
| Dry run | `import_anki.py --dry-run`: reports planned changes without touching the collection. |
| Prune | `import_anki.py --prune --confirm-prune`: deletes notes the script created that are no longer in the CSV. Destroys their review history, so it is double-guarded. |
| schemaVersion | The version number in the app's saved data (currently 2), checked when restoring a backup. |
