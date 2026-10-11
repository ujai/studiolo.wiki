# Exam day

Active contributors: ujai

Booking a real test date turns the plan into an exam track, and the last month adds two official-syllabus checks before the sprint. This page covers booking, the 30-day and 7-day rechecks, what to do on the day itself, and how a retake works.

The final sprint and what is practised in it are in [Study session](features--study-session). How the map records official requirements is in [Official sources](intake-and-map/official-sources.md).

## Book the test this week

Do this early. A booked date beats a target date, because the plan, the countdown, and the sprint all key off it.

- [ ] Find the official booking page for the test: the exam board, certification body, school, or test centre.
- [ ] Check the name and ID rules while booking. The name on the booking has to match the ID exactly, and these rules change, so read the official page rather than a summary somewhere else.
- [ ] Choose how to take it. In person, less can go wrong on the day. Online with a proctor saves travel, but the room and connection checks are strict.
- [ ] Book a date on or near the target. If it differs from the map, update `learner-map.md` → Deadline the same day.
- [ ] Read the cancellation and reschedule policy while booking.
- [ ] If accommodations are needed, ask early: they take time and paperwork. Record them in `learner-map.md` → Accessibility, and practise with the same setup before the day.

### The commit-by nag

`whats_due.py` reads the `- Deadline:` line in `learner-map.md` (it also accepts `- Exam date:`). The header it prints depends on what that line says:

- A date in the right format prints `deadline in N days (YYYY-MM-DD)`, or `deadline was N days ago` once it has passed.
- If the line still says `not booked`, `not committed`, `none`, or `not set`, the header adds `TARGET ONLY, NOT COMMITTED`. With a commit-by date on the line (`book by YYYY-MM-DD` or `commit by YYYY-MM-DD`) it adds `Commit by YYYY-MM-DD (N days left)`, or `COMMIT OVERDUE (YYYY-MM-DD) — commit now` after that day passes. With no commit-by date it says `Set the real date this week`.
- No date on the line at all prints `steady learning — no deadline`.

So a target that never becomes a booking keeps showing up at the top of the queue until it is fixed.

## Recheck the syllabus (last month)

Two checkpoints, both recorded in `learner-map.md` → Intake. The full protocol, including what each source status means, is `AGENTS.md` §0.

- [ ] **30 days before.** Have the tutor check the official syllabus, course outline, or exam guide again, for the actual test date. Update the source version, effective date, checked date, and status in the map.
- [ ] **7 days before.** Run the same check and update the same fields.

What to do with the result:

- **Content changed:** update the affected topics and Map rows, the practice tasks in `labs/practice-library.md`, and any questions in the bank that encode the old content. Never leave stale material in place and call it aligned.
- **Format changed** (question types, number of questions, time, weightings): update **How I'm tested** in the map, then make the last practice tests match the new format.
- **Cannot be confirmed:** give the tutor the latest official material before doing any more exam practice, and set the status to `unable to verify, awaiting learner source` or `recheck required` as `AGENTS.md` §0 describes.

Check sooner than a checkpoint when the test date, exam code or version, or jurisdiction changes, or when the exam provider announces a change.

## Before the test

- In the last 6 days, take two full practice tests in the real format: same question types, same number of questions, same timing. Run the Diagnostician on every miss (`study-plan.md` → final sprint).
- Two days before, review lightly: your own cheat sheets and due flashcards only. No new cards, no new topics.
- On the morning of the test, at most 30 minutes of cheat sheets, then stop. No studying in the last two hours before the test.

## On the day

- Check the ID rules on the official page again. They change, and third-party lists go out of date.
- Online with a proctor: closed door, clear desk, no headphones, no second screen, stable connection. The proctor inspects the room, so log in about 30 minutes early for check-in.
- In person: arrive 15 to 30 minutes early.
- Take nothing that is not needed. Notes and phones stay outside.

## During the test

This is the routine practised in Sparring. It also appears in [Study session](features--study-session).

- Pace yourself: total minutes divided by the number of questions, both taken from the Intake.
- Read every question twice, watching for *best*, *most likely*, *least*, *without*, and *only*.
- Rule out two options first. Flag the unsure ones and move on, but always answer when wrong answers cost no points.
- The usual slip-ups are written in the Intake. Watch for them, and never switch a right answer to a wrong one on a hunch.

## After

- [ ] Write the result and score into `daily-tracker.md` → After action, with the weakest area, the strongest area, and the root cause that mattered most.
- [ ] If the test was passed, close the goal in `learner-map.md`.

## If you need a retake

A retake is not a new plan. The mistake log and the root causes already are one.

- [ ] Run the Diagnostician (prompt §8) on the score report, if there is one, and on the mistake log. Write the root causes into the map with their fix drills first, then run the Mapmaker (prompt §2) around them.
- [ ] Check the official retake rules: waiting period, number of attempts allowed, and fees, on the official page.
- [ ] Book the retake and put the new date in `learner-map.md` → Deadline the same day. That is a new target date, and it re-arms the 30-day and 7-day syllabus checks for it.
- [ ] Have the tutor check the official requirements for the new date. The applicable exam version can change between attempts, because exams get retired or replaced. Update the source status, and update anything that is out of date if the version moved.
- [ ] Keep the levels as they are. What was learned still holds, so keep doing the due reviews while waiting so the hard-won topics do not fade.

## Key source files

| File | What it holds |
|------|---------------|
| `exam-day.md` | The booking checklist, both syllabus recheck checkpoints, day-of logistics, and the retake protocol |
| `AGENTS.md` | §0: the source-status protocol, the recheck triggers, and when new exam-aligned material must stop |
| `study-plan.md` | The final sprint table for the last 6 days, and the day-of-test advice |
| `learner-map.md` | → Deadline, → Accessibility, → How I'm tested, → Intake source fields |
| `whats_due.py` | The deadline header: parses the Deadline line, prints the countdown, and nags about the commit-by date |
| `daily-tracker.md` | The sprint checklist and the → After action result table |
