# Study session

Active contributors: ujai

Every day runs the same loop: the learner map picks a topic, and you work through four timed blocks that ask you to produce something from memory. The plan never changes between subjects, so the only thing that changes is what "produce" means for yours.

The roles named in each block are described in [Tutor roles](features--tutor-roles). The queue that picks the topic is in [Daily plan](features--daily-plan), and the map and syllabus checks are in [Intake and the learner map](intake-and-map/index.md).

## Two tracks

The session is identical in both tracks. Only the ending differs.

- **Exam track.** You have a real test date, so the plan finishes with a six-day final sprint.
- **Steady track.** No test. You skip the sprint, and the weekly ritual is all the structure you need.

```text
Day 1          Interviewer → Mapmaker → find-my-level          (build the map)
Every day      daily session loop on the topic the map picks   (+ weekly ritual every 6th day)
Exam track     final sprint: practice tests → Diagnostician → targeted fixes → test
```

## Ground rules

- **25-minute blocks.** When the timer goes off, switch. No single activity gets more than 25 minutes.
- **Struggle before you ask.** Work alone for 10 minutes before going to the Explainer. The window is configurable at intake, and only time actually spent working counts (see [Configuration](reference--configuration)).
- **Redo it without help.** Whatever the Explainer helped with, start again from step 1 on your own.
- **Wrong twice, then a flashcard.** The Clerk only makes cards from mistakes you have made twice. A different threshold agreed at intake wins.
- **Check what the AI tells you.** Every number, date, and detail gets looked up in an authoritative source before it goes on a card.
- **Commit the map.** End every session with a `git commit` of `learner-map.md` and the logs.

## Day 1: build the map (60 to 75 minutes)

Four blocks, in this order. The Interviewer always goes first: until `learner-map.md` → Intake says `Status: done`, every study session starts there, whatever the learner asked for.

| Block | Role | What happens | Where it lands |
|-------|------|--------------|----------------|
| 1 (20 min) | Interviewer | Prompt §1, one question at a time. Deadline, real time available, and what the learner knows versus what they have only seen. | `learner-map.md` → Intake |
| 2 (20 min) | Examiner ("find my level") | Run the "Find my level" prompt once per area, about 5 minutes each. | A rough level per topic |
| 3 (15 min) | Mapmaker | Prompt §2 with the intake and the levels: topics, usual stuck points, one practice task per topic. | `learner-map.md` → Map and Next up, `labs/practice-library.md` |
| 4 (10 min) | Setup | Pick **one** main resource and **one** question bank from `resources.md`. Anki only if wanted. | `learner-map.md` → Intake |

Low levels on day 1 are expected. They tell the map where to send the learner next.

## Daily loop (about 80 minutes)

The topic comes from `learner-map.md` → "Picking today's topic", or from `python3 whats_due.py`, which applies those rules for you. Then open that topic's task in `labs/practice-library.md`.

```mermaid
graph TD
  A["Block A · 25 min<br/>spaced review · recall 3 things · first attempt"] --> B["Block B · 25 min<br/>Explainer (stuck step only) · redo from step 1 · Break it"]
  B --> C["Block C · 25 min<br/>Socratic · Listener · blind Examiner"]
  C --> D["Block D · 5 min<br/>mistake log · Clerk cards · tracker · commit"]
```

### Block A: review and first attempt (25 min)

1. **Spaced review (10 min).** Due Anki cards first, if Anki is in use. Then, for any topic whose **Next review** is today or earlier (`whats_due.py` lists them), run a short Examiner quiz (prompt §5), stopping at the first miss, and update the row. If the practice app's **Spaced review** tab has items due, clear those too. Question reviews run on the same 1, 3, 7 and 14 day steps, but for single questions rather than whole topics.
2. **Recall first (2 min).** Write down three things remembered about today's topic, with nothing open.
3. **First attempt (13 min).** Start the task's **Do it** step before reading or watching anything. Getting stuck here is the point.

### Block B: get unstuck, redo, break it (25 min)

4. **Explainer (prompt §3).** Ask about the exact stuck step only. If a whole idea is fuzzy, read one short section of the main resource instead.
5. **Redo from scratch.** Start the task again from step 1, without help.
6. **Break it.** Do the task's **Break it** step: break it on purpose, watch it fail, then fix it.

### Block C: explain and get tested (25 min)

7. **Socratic questioner (prompt §4, 8 min).** Start from the task's **Socratic seed**.
8. **Listener (prompt §7, 8 min).** A 2-minute voice note, a quick sketch, and 5 written lines on the **Listener topic**. All three are graded.
9. **Examiner (prompt §5, 9 min).** A quiz on the **Examiner focus** that gets harder as it goes. Run it in a fresh chat or a subagent that never saw the lesson, and grade against the learner's own written words. Then write the level, today's date, and the next review date into `learner-map.md`, and add one row to its **Review history** table.

If the practice app is in use, finish Block C with one **Pair picker** round on today's topic.

### Block D: wrap up (5 min)

10. Add every gap and miss to the mistake log, in the `templates.md` §2 format.
11. **Clerk (prompt §10).** Anything wrong **twice** becomes a flashcard row. The messy notes become an outline for that area's cheat sheet.
12. Export the app's new misses (Practice app → Progress & export → mistake-log rows). Anything the app marks `needs-check` has unverified content: check it in the authoritative source before it reaches notes or cards.
13. Tick the row in `daily-tracker.md`, then commit.

At level 4 or above, the next session picks a new topic. Below 3, the map will likely pick the same topic again, which is fine: the second pass is much faster.

## Short-day fallback (25 min)

Do step 1 of Block A: spaced review plus any due Examiner checks. Then either one timed **Exam sprint** in the practice app (scope "My weak topics") or one Sparring round in a chat (prompt §9). It counts. Mark the row `[~]` in `daily-tracker.md`.

## Weekly ritual (every 6th session, about 100 minutes)

Five blocks, run as one sitting.

| Block | Role | What happens |
|-------|------|--------------|
| 1 (30 min) | Sparring partner | A mini-test on everything studied so far at real test pace: an **Exam sprint** in the practice app, your question bank, or exam sparring (prompt §9). Then one **Visual drill** for this week's area. |
| 2 (15 min) | Diagnostician | Export the app's misses first, then run prompt §8 over this week's mistake log and mini-test misses. Write at most 3 root causes into `learner-map.md`. |
| 3 (25 min) | Rebuild, then Checker | Rebuild the week's weakest task from memory, with no notes and no AI. Give the result to the Checker (prompt §6). |
| 4 (15 min) | Clerk | Turn the week's notes into a one-page cheat sheet for the areas covered (blank templates in `cheatsheets/`). Then verify every `[CHECK]` mark in an authoritative source. |
| 5 (15 min) | Mapmaker | Re-map (prompt §2) with the new levels and root causes. Rewrite **Next up**, with the root-cause fix drills first. |

A pressure simulation on a weak topic (prompt §9) is optional once a week.

## Final sprint (exam track, last 6 days)

| Day | Focus | Roles |
|-----|-------|-------|
| −6 | Full practice test #1 in the real format and time, uninterrupted. Log every wrong answer **and** every lucky guess (`anki/practice-test-wrong-answer-log-template.md`). | Sparring, then Diagnostician on all misses |
| −5 | Fix root cause #1: run the fix drill, redo the matching task, reach level 4. Then 20 questions on the weakest area. | Explainer (only if stuck), Socratic, Examiner |
| −4 | Full practice test #2 with different questions. Compare with #1: do the same root causes appear? | Sparring, then Diagnostician |
| −3 | Fix root cause #2, plus one pressure simulation on the weakest area. | Socratic, Sparring, Examiner |
| −2 | Light review: own cheat sheets and due flashcards only, no new cards. One Exam sprint to stay sharp. | Examiner (due reviews only) |
| −1 | At most 30 minutes of cheat sheets, then stop. | — |

A low score on practice test #1 is normal. It gives the Diagnostician something to work with, and it does not predict the result.

### On the day of the test

- Pace yourself: total minutes divided by number of questions, taken from the Intake. That is the pace practised in Sparring.
- Read each question twice, watching for *best*, *most likely*, *least*, *without*, and *only*.
- Rule out two options first. Flag the unsure ones and move on, but always answer when wrong answers cost nothing.
- The usual slip-ups are written in the Intake. Watch for them, and do not switch a right answer for a wrong one on a hunch.

Full logistics are in [Exam day](features--exam-day).

## Steady track

Same daily loop, same weekly ritual, three differences:

- No final sprint and no countdown. The weekly ritual is the whole structure.
- About every four weeks, run the Mapmaker over the entire map. Drop topics that are no longer needed and add the next part of the subject.
- Progress is measured by levels and cheat sheets, not by scores.

## Where a session writes

- `learner-map.md` — levels, dates, times reviewed, a **Review history** row per Examiner run, plus root causes after a weekly ritual.
- `mistake-log.md` — every miss with its source role, why-wrong tag, and whether it has been seen before.
- `daily-tracker.md` — a ticked row per session, the weekly ritual rows, and the sprint table.
- `labs/practice-library.md` — the task itself, plus new entries when the Mapmaker adds topics.
- `practice/` — the app's exported misses (Progress & export) and its own spaced-review history in the browser.
- `anki/` — new CSV rows for anything wrong twice (see [Anki sync](features--anki-sync)).

## Key source files

| File | What it holds |
|------|---------------|
| `study-plan.md` | The plan itself: ground rules, Day 1, the daily loop, the weekly ritual, the final sprint, the steady-track differences |
| `learner-map.md` | Intake, the map rows, Next up, root causes, review history, and the picking rules |
| `labs/practice-library.md` | One task per topic: Do it, Break it, Socratic seed, Listener topic, Examiner focus |
| `mistake-log.md` | The running log the Diagnostician reads |
| `templates.md` | Session log, mistake log format, listener sheet, weekly ritual sheet, topic page |
| `daily-tracker.md` | Progress ticks, weekly rituals, final sprint, after-action result |
| `whats_due.py` | Prints today's queue: due reviews, unfixed root causes, and the ranked next topic |
| `resources.md` | How to pick one authoritative source and one question bank, and what not to do |
| `cheatsheets/` | Blank one-page templates per area, filled from memory |
