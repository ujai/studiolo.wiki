# Daily plan

Active contributors: ujai

`whats_due.py` reads `learner-map.md`, checks it, and prints today's plan: due reviews, fix drills, the topic to work on, the deadline countdown, the 30-day pass rate, and mistake-log counts. Every study session starts with it, because the picking rules and the review ladder live in the script rather than in the agent's head.

## Purpose

`AGENTS.md` §1 opens every session with `python3 whats_due.py` (or the agent applying its rules by hand). One run answers what a session would otherwise guess: which reviews are due, which topic is next, which root causes are still open, how far away the deadline is. The script only reads; the Examiner, Clerk, and Mapmaker write through the agent. `generate_topics.py` imports `parse_map` and `validate_map` from it, so the app and the queue share one parser.

## How it works

```mermaid
graph TD
    A["read the map file<br/>--file, default learner-map.md"] --> B["parse_map · parse_deadline<br/>parse_review_history"]
    B --> C["validate_map<br/>all errors printed, exit 1"]
    C -. "--check" .-> J["print 'Map valid'<br/>exit 0"]
    C --> D["parse_mistake_log<br/>sibling mistake-log.md"]
    D --> E{"parse_intake_done?"}
    E -- "no" --> F["print INTAKE NOT DONE<br/>exit 0, study stops"]
    E -- "yes" --> G["parse_next_up · parse_root_causes<br/>build_queue()"]
    G --> H["suggest(): lowest level,<br/>deps at level 3+"]
    H --> I["print the sections:<br/>deadline · due · fix drills · Next up<br/>main session · causes · pass rate · log"]
```

`main()` (line 252) holds all of it. Validation runs first, before even the intake gate, so a malformed map reports its errors instead of a plan.

## The interview gate

`parse_intake_done()` (line 171) takes the first line starting with `- Status:`, splits on the colon, lowercases the value, and returns `value.startswith("done")`. `- Status: done (2026-10-08)` opens the gate; `- Status: not done` closes it.

While it is closed the script prints and stops:

```text
>>> INTAKE NOT DONE: run the Interviewer first (ai-tutor/prompts.md §1),
>>> or just tell your agent "help me study". Nothing else happens until then.
```

A fresh template copy ships with `Status: not done`, so the first run there ends at this line. That is AGENTS.md §0 enforced in code: no quiz and no plan until the Interviewer has filled in the Intake. The exit code stays 0, since nothing failed; study simply has not started. Template maintenance is unaffected, because `--check` and `generate_topics.py` stop before the gate.

## The output, section by section

### Deadline header

```text
=== 2026-10-08 · deadline in 21 days (2026-10-29) — TARGET ONLY, NOT COMMITTED. Commit by 2026-10-15 (7 days left) ===
```

`parse_deadline()` reads the first `- Deadline:` or `- Exam date:` line, takes any `YYYY-MM-DD` in it, and looks for `book by` or `commit by`. A date that is present but unconfirmed (`not booked`, `not committed`, `none`, `not set`) gets the `TARGET ONLY, NOT COMMITTED.` warning. Past the commit date the tail reads `COMMIT OVERDUE (2026-10-15) — commit now`; with no commit date at all, `Set the real date this week.` With no date in the file: `steady learning — no deadline`.

### Due reviews

`build_queue()` takes every topic whose `Next review` is today or earlier, sorted by that date, so the most overdue comes first.

```text
Due reviews (5) — short unaided Examiner checks, prompt §5:
  1.1  How memory works            level 2 · 4 days overdue · +14d if it holds
  1.2  How to practice             level 3 · 2 days overdue · +14d if it holds
  2.1  Operant conditioning        level 1 · today · +3d if it holds
  (+2 more waiting — clear the 3 above first; the rest are first in line tomorrow.)
   A backlog is normal after time off. Welcome back — keep today's session short.
```

The header counts the whole backlog; `main()` shows `due[:3]`. The `+Nd if it holds` tail is `rung_days(t["reviews"] + 1, t["level"])`, the rung this topic moves to if today's check holds. Nothing due prints `Due reviews: none today`.

The cap of three is deliberate. `docs/learning-science.md` says the difficulty has to be survivable, and an hour-long pile is the kind that stops you coming back tomorrow.

### Priority fix drills

Root causes whose `Fixed?` does not start with `yes` are listed before new-topic work:

```text
Priority fix drills (1) — before new-topic work:
  Mixing up negative and positive reinforcement
       fix drill: Re-sort 10 examples, saying out loud which of the four contingencies applies
```

They come after due reviews and before new topics: a stale review costs retention now, a new topic can wait one session.

### Next up queue

`parse_next_up()` collects the numbered items under `## Next up` and prints the first six. An empty queue prints `Next up queue: empty — run the Mapmaker (ai-tutor/prompts.md §2)`.

### Suggested main session

The header names the rules: `Suggested main session (lowest level first, dependencies at level 3+):`. Up to three topics follow, then the count of topics left out:

```text
  1. 1.1  How memory works                        level 0
  2. 1.2  How to practice                         level 0
  (3 topics skipped for now: dependencies still below level 3)
```

When every topic is level 4 or higher the section collapses to `Every topic is at level 4+. The map says: switch to full practice tests + Diagnostician.` With nothing eligible: `No eligible topic. Check dependencies or run the Mapmaker.`

### Root causes, pass rate, mistake log

```text
Root causes: 1 open, 2 fixed

Reviews, last 30 days: 4 logged — 3 passed, 1 drop (75% holding)
Mistake log: 12 rows, 3 wrong twice → flashcard rows due (Clerk §10)
```

The pass rate uses `## Review history` rows dated within 30 days: `pass` holds, anything else is a drop, rounded to a percentage. History with nothing recent prints `Reviews, last 30 days: none logged — every Examiner run adds a row`; no history table at all prints `Reviews: no history yet — one row per Examiner run starts it (learner-map.md → Review history)`.

The log is read from beside the map (`Path(args.file).resolve().parent / "mistake-log.md"`, so `--file /tmp/fake-map.md` looks in `/tmp`). A row counts when it has ten or more cells, a non-empty first cell that is not the `ID` header, and is not a dashes-only placeholder. `wrong twice` counts the rows whose tenth cell (`Seen before?`) starts with `yes`: the wrong-twice rule, counted by machine. A missing file prints `Mistake log: mistake-log.md not found`.

## Picking rules

`suggest()` (line 228) is the whole of the topic choice:

1. Build a level lookup. A dependency absent from the map counts as level 0.
2. Keep the topics whose every dependency is at level 3 or higher. Blocked topics leave the list whatever their own level.
3. Rank the topic IDs mentioned in `Next up`, first mention first. The regex is guarded so `1.1` inside prose matches, but `11.1` does not match as `1.1`.
4. Sort by `(level, rank)`. Lowest level wins; a tie goes to the topic earlier in `Next up`. Unmentioned topics share one rank and keep map order, since the sort is stable.

This is where the Mapmaker's weekly judgement outranks file order. For the map it produces, see [the learner map and its schema](intake-and-map/index.md).

`build_queue()` (line 241) is the pure calculation behind the printout:

```python
{
    "due":      sorted(topics with next_review <= today, by next_review),
    "fixes":    [c for c in causes if not c["fixed"].lower().startswith("yes")],
    "ranked":   suggest(topics, queue),
    "mastered": bool(topics) and all(t["level"] >= 4 for t in topics),
}
```

`mastered` looks at every topic, blocked ones included, and a test pins that: mastery means the map is done, not that today's queue is empty. `today` is passed in rather than read inside, which is what makes the queue testable with fixed dates.

## The review ladder

```python
REVIEW_STEPS = (1, 3, 7, 14, 30, 60)
```

`rung_days(count, level)` (line 151) turns consecutive passes into a gap, clamping `count` to the ladder's length and gating the last two rungs on mastery:

| Passes | Level below 4 | Level 4 | Level 5 |
|--------|---------------|---------|---------|
| 1st | +1 day | +1 day | +1 day |
| 2nd | +3 days | +3 days | +3 days |
| 3rd | +7 days | +7 days | +7 days |
| 4th | +14 days | +14 days | +14 days |
| 5th | +14 days | +30 days | +30 days |
| 6th+ | +14 days | +30 days | +60 days |

`next_review(previous_level, level, review_count, today)` (line 163) returns `(count, date)`. Holding or raising the level increments the count; a drop resets it to 1, landing the topic on tomorrow's list. That reset is the safety mechanism: a topic you just failed comes back while the failure is fresh.

Only topic reviews stretch. The app's per-question ladder stays at 1, 3, 7, and 14 days whatever the topic's level, and a miss returns at the first rung. The module docstring states the split: questions test facts, topics test a whole area, and only the second earns a 60-day gap. The app side is in [the app's question-level ladder](practice-app/spaced-review-and-storage.md).

## Validation

`validate_map(topics, deadline, history)` (line 92) returns a list of errors, and `main()` prints every one as `ERROR: ...` on stderr before exiting 1.

- **Unique IDs:** `Topic IDs must be unique.`
- **Levels and counts:** outside 0 to 5, or a negative review count: `Topic 1.1: invalid level or review count.` A non-integer level raises earlier, in `parse_map`.
- **Dates:** `Last tested` and `Next review` must match `YYYY-MM-DD` and be real dates, so `2026-02-30` fails: `Topic 1.1: next_review must be a real YYYY-MM-DD date.`
- **Missing dependencies:** `Topic 1.1: missing dependency 9.9.`
- **Cycles:** the `visit()` DFS (line 113) walks dependencies with a `visiting` and a `visited` set; re-entering a node already on the stack reports `Dependency cycle involving 1.2.` Unknown nodes are skipped rather than followed.
- **Review-history rows:** each needs a real date, a topic present in the map, a level 0 to 5, and `pass` or `drop`. A bad date ends that row's remaining checks.
- **Deadline fields:** `date` and `commit_by` must be real dates.

Errors are deduplicated in first-seen order. With `--check` the run ends at `Map valid: 5 topics, 4 review-history rows.`

## CLI

```text
python3 whats_due.py                          # default: learner-map.md next to the script
python3 whats_due.py --file /tmp/fake-map.md  # plan from another map
python3 whats_due.py --check                  # validate only: no queue, no intake gate
```

The default resolves from the script's own location, so any working directory works. Flags are in [reference/configuration.md](reference--configuration).

## How it's tested

`tests/test_queue.py` calls the script as a library with fixed dates and temporary map files.

| Test | What it pins |
|------|--------------|
| `test_escaped_pipes_and_backslashes` | Escaped pipes and backslashes in a cell do not split the row |
| `test_map_section_only_and_legacy_rows` | Only `## Map` is read; a row without `Times reviewed` parses, at count 0 |
| `test_invalid_levels_and_review_counts` | A non-integer level raises; level 6 is a validation error |
| `test_missing_duplicate_cycle_and_date` | Duplicate IDs, a cycle, a missing dependency, and an impossible date all report |
| `test_ties_use_queue_but_not_blocked_dependencies` | `Next up` breaks a level tie; a blocked topic is skipped |
| `test_mastery_checks_blocked_topics_too` | A level-4 topic plus a blocked topic is not a mastered map |
| `test_due_dates_and_fix_drills` | Only today-or-earlier reviews are due; fixed causes leave the fix list |
| `test_rung_days_caps_by_level` | Every rung and cap in the table above |
| `test_review_ladder_and_drop` | The reset to +1 on a level drop |
| `test_parse_and_validate_review_history` | Rows parse past the header and blank row; bad date, topic, level, and result each report |
| `test_main_caps_backlog_and_reports_pass_rate` | Five overdue reviews print `Due reviews (5)`, three `if it holds` rows, `+2 more waiting`, and `Reviews, last 30 days: 2 logged — 1 passed, 1 drop (50% holding)` |
| `test_check_does_not_require_intake_and_study_stops` | `--check` prints `Map valid` under `Status: not done`; a plain run prints no `Suggested main session` |

Section wording, the backlog cap, the ladder caps, and the gate all have a test behind them. See [../how-to-contribute/testing.md](how-to-contribute--testing) to run the suite.

## Entry points for modification

| To change | Go to |
|-----------|-------|
| The review ladder | `REVIEW_STEPS` (`whats_due.py:25`), then the ladder tables in `learner-map.md` and `docs/learning-science.md` |
| The +30/+60 mastery gates | `rung_days()` (`whats_due.py:151`), `next_review()` (`whats_due.py:163`) |
| The three-review backlog cap | `shown = due[:3]` and the `+N more waiting` line in `main()` (`whats_due.py:311`) |
| How the main topic is picked | `suggest()` (`whats_due.py:228`): the eligibility gate, the `Next up` rank extraction, the sort key |
| The shape of the plan | `build_queue()` (`whats_due.py:241`) |
| How many items show | `queue[:6]` and `ranked[:3]` in `main()` |
| The interview gate | `parse_intake_done()` (`whats_due.py:171`), the gate block at `whats_due.py:280` |
| Printed wording | the `print()` calls in `main()` and their assertions in `tests/test_queue.py` |
| The map's table format | `parse_map()` and `cells()` (`whats_due.py:28`); the schema is in `AGENTS.md` §4 |

Two rules apply. The map stays the only source of truth, so new state goes into `learner-map.md` and then into the parser, never a side file. And a change that makes handing over answers easier is a bug: the script may schedule and count, but it must not do the learning. The edit-run-recheck loop is in [../how-to-contribute/debugging.md](how-to-contribute--debugging); the fields this script consumes are in [reference/data-models.md](reference--data-models).

## Key source files

| File | Role here |
|------|-----------|
| `whats_due.py` | The planner: parsers, `validate_map`, `suggest`, `build_queue`, `main` |
| `learner-map.md` | The input: Intake, Map, Next up, Root causes, Review history |
| `mistake-log.md` | Row and wrong-twice counts for the last two lines |
| `generate_topics.py` | Reuses `parse_map` and `validate_map` for `practice/topics.js` |
| `tests/test_queue.py` | The behavior tests for everything above |
| `.github/workflows/checks.yml` | Runs the tests, `whats_due.py --check`, and `generate_topics.py --check` |
| `study-plan.md` | Where the printed plan becomes a session: block A starts with the due reviews |
| `AGENTS.md` | §0 the interview gate, §1 the session start, §4 the map's schema |
| `ai-tutor/prompts.md` | The role prompts the output refers to (Examiner §5, Mapmaker §2) |
| `practice/review.js` | The app's separate question ladder, 1/3/7/14 |

Where to go next: [the session loop the plan feeds](features--study-session), the [Examiner role that sets levels](features--tutor-roles), the [30/7-day countdown checkpoints](features--exam-day), and the [architecture view](overview--architecture) of how this script sits between the agent and the app.
