# Features

Active contributors: ujai

These pages cover the user-visible capabilities of the study system, one page each. The agent-protocol pages (roles, sessions, exam day) and the tool pages (map, daily queue, app, Anki) cross-reference each other throughout: the protocol says when to reach for a tool, and the tools record what the protocol needs.

- **[Intake and the learner map](intake-and-map/index.md):** the interview gate that every study session starts from, the map's schema (topic IDs, levels 0–5, dependencies, review dates, review history), and how the map drives `whats_due.py`, `generate_topics.py`, and the practice app.
- **[Official source verification](intake-and-map/official-sources.md):** before aligning study to an exam, the agent verifies the current official syllabus or blueprint and records it in Intake with a status, from `not checked` through `official source verified (applicable version)` to `recheck required`, plus what to do when sources conflict or can't be verified.
- **[Daily plan](features--daily-plan):** `whats_due.py` prints the day's queue before anything else, due reviews first, then the next topic by the map's picking rules, plus open root causes, the deadline countdown, and mistake-log counts. Topic reviews follow the +1/+3/+7/+14 ladder, stretching to +30 and +60 days at high levels.
- **[Practice app](practice-app/index.md):** the static drill app in `practice/`, nothing to install and no server: exam sprints, pair pickers, order and diagram drills, a flashcard blitz over the repo's CSV decks, spaced review, and progress with export.
- **[Question bank](practice-app/question-bank.md):** the four item types in `practice/questions.js` (scenarios, pairs, orders, diagrams), the mandatory provenance block, never-reused ids, and the validation the app runs on load.
- **[Spaced review and storage](practice-app/spaced-review-and-storage.md):** a missed question returns after 1, 3, 7 and 14 days until beaten; progress lives in per-tab browser storage with backup and restore, and misses export as mistake-log rows so nothing sits only in a browser.
- **[Tutor roles](features--tutor-roles):** the ten AI roles from `ai-tutor/prompts.md`, each built to make the learner produce. Socratic, Examiner, and Sparring never hand over answers, and the Examiner grades blind.
- **[Study session](features--study-session):** Day 1 runs the interview and builds the map, every later session follows the daily loop, the weekly ritual lands every ~6th session, and the final sprint covers the last days before a test.
- **[Exam day](features--exam-day):** booking early with the name, ID and accommodation rules, the 30-day and 7-day checkpoints where the official source is rechecked, test-day logistics, and why a retake is a new target date that re-arms the countdown.
- **[Anki sync](features--anki-sync):** optional CSV decks in `anki/` that hold only twice-wrong mistakes, a manual File → Import path, and `import_anki.py`, a guarded sync that plans on a snapshot, backs up first, and keeps deletion opt-in. With no Anki installed, the practice app's Flashcard blitz reads the same CSVs.
