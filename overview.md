# Studiolo overview

Studiolo is a study system in plain Markdown files, for any subject and any age. A learner makes a private copy of the repo, opens it with an AI coding agent (Droid, Claude Code, Cursor, or anything else that reads `AGENTS.md`), and says "help me study". From then on the agent runs the study sessions: it interviews the learner, builds a topic map, and keeps making the learner produce answers, explanations, and builds instead of reading explanations. The name comes from the *studiolo*, the private study room of a Renaissance scholar.

The method is standard learning science: recall beats rereading, spaced reviews beat cramming, and struggling a little before you get help makes the memory stronger. `docs/learning-science.md` lists the research behind each rule. The system's job is to make that method happen every day, with the AI doing the scheduling, quizzing, and record-keeping.

Two kinds of people work in this repo:

- **Learners** copy the template and study in it. Their study data (levels, mistakes, progress) lives in their private copy: `learner-map.md`, `mistake-log.md`, `daily-tracker.md`, the practice app's browser storage, and optional Anki decks. That data is personal and never belongs in a pull request.
- **Contributors** maintain the template itself: the three Python tools, the static practice app, the tutor prompt protocol, and the docs. Template changes must stay generic (no subject-specific content) and dependency-free.

## What's in the repo

| Part | What it does | Key files |
|------|--------------|-----------|
| Learner map | The source of truth: intake answers, topics, levels 0–5, dependencies, review dates, root causes, review history | `learner-map.md` |
| Daily planner | Validates the map and prints today's queue: due reviews, fix drills, the next topic, the deadline countdown, the 30-day pass rate | `whats_due.py` |
| Topic sync | Regenerates `practice/topics.js` from the map so the app and the map always list the same topics | `generate_topics.py` |
| Practice app | Static browser app, no install: timed exam sprints, pair pickers, diagram and order drills, flashcards, spaced review, backup and export | `practice/` |
| Anki sync | Optional: syncs the repo's CSV decks into an Anki collection, with a snapshot preview and a guarded prune | `import_anki.py`, `anki/` |
| Tutor protocol | The 10 AI roles with paste-able prompts, plus the operating rules agents follow | `AGENTS.md`, `ai-tutor/` |
| Session plans | Day 1 setup, the daily 80-minute loop, the weekly ritual, the final sprint, test-day logistics | `study-plan.md`, `labs/practice-library.md`, `templates.md`, `exam-day.md` |
| Research basis | The findings behind every rule, with citations | `docs/learning-science.md` |
| Tests and CI | Unit tests for the queue, Anki sync, and topic generation; the same checks run in CI on Python 3.9 and 3.13 | `tests/`, `.github/workflows/checks.yml` |

## The core loop

One file drives everything. The agent edits `learner-map.md`; the scripts read it; the practice app drills against topics generated from it.

```text
run the Interviewer once  →  build the map
each day: whats_due.py  →  due reviews + today's topic
session: recall → attempt → unstick one step → redo → break it → quiz → log
each miss → mistake log; wrong twice → flashcard
each quiz → a level (0–5) and the next review date
```

## Where to go next

- [Architecture](overview--architecture) — how the files, scripts, app, and agent fit together.
- [Getting started](overview--getting-started) — set up as a learner or as a contributor.
- [Glossary](overview--glossary) — the vocabulary the rest of the wiki uses.
- [By the numbers](by-the-numbers) — size, activity, and complexity snapshot.
- [Features](features) — the study system's capabilities, one page each.
- [Background](background--design-decisions) — why it is built this way.
