# Architecture

Studiolo has no server, no database, and no package dependencies. One Markdown file, `learner-map.md`, is the database. Three Python scripts from the standard library read it, a static web app renders drills in the browser, and the AI agent is the only active component: it follows the protocol in `AGENTS.md` and `ai-tutor/prompts.md` and edits the Markdown. Everything must run on a school laptop over a phone hotspot, opened straight from the filesystem.

## Component map

```mermaid
graph TD
    AGENT["AI agent (reads AGENTS.md)"]
    LM["learner-map.md<br/>intake · topics · levels · reviews · root causes"]
    WD["whats_due.py<br/>validate + today's queue"]
    GT["generate_topics.py"]
    TJ["practice/topics.js<br/>(generated)"]
    QJ["practice/questions.js<br/>question bank + provenance"]
    APP["practice app<br/>index.html in a browser"]
    STORE[("browser localStorage<br/>one key per open tab")]
    ML["mistake-log.md"]
    CSV["anki/*.csv decks"]
    IA["import_anki.py"]
    ANKI[("Anki collection")]

    AGENT -- "interviews, quizzes, logs" --> LM
    LM -- "parse + validate" --> WD
    WD -- "daily plan output" --> AGENT
    LM -- "topic IDs + names" --> GT
    GT -- "writes" --> TJ
    TJ -- "script tag" --> APP
    QJ -- "script tag" --> APP
    APP -- "attempts" --> STORE
    APP -- "Progress and export:<br/>misses" --> ML
    AGENT -- "wrong twice → card" --> CSV
    CSV -- "optional sync" --> IA
    IA -- "snapshot, backup, write" --> ANKI
```

## The pieces

| Piece | Role | Where |
|-------|------|-------|
| Learner map | Single source of truth. Markdown tables for the topic map, review history, root causes, and next-up queue; a bullet list for intake. Parsed by `cells()` and `section()` in `whats_due.py`. | `learner-map.md` |
| Daily planner | Parses and validates the map, applies the review ladder and the topic-picking rules, prints today's plan. Refuses to plan while intake is not done (the interview gate). | `whats_due.py` |
| Topic sync | Reads the map through the same parser, writes `practice/topics.js`. `--check` fails in CI if the generated file is stale. | `generate_topics.py` |
| Practice app | Static HTML/CSS/JS, classic scripts, no build step, works from `file://`. One job per file; `practice/core.js` stays free of DOM code so the content validators can be reasoned about without a browser. | `practice/` |
| Anki sync | Optional bridge to Anki. Works on a SQLite snapshot for previews, backs up the collection before writing, and only ever prunes notes it created. | `import_anki.py` |
| Tutor protocol | The 10 roles and the rules that keep the AI from handing over answers. This is the part that makes the system a tutor rather than an explainer. | `AGENTS.md`, `ai-tutor/prompts.md` |

## Data flow of one study session

1. The learner (or the agent) runs `python3 whats_due.py`. It reads `learner-map.md`, validates it, and prints due reviews first, then open root-cause fix drills, then the suggested main topic: the lowest-level topic whose dependencies are all at level 3 or higher.
2. The agent runs the session loop from `study-plan.md` using the role prompts in `ai-tutor/prompts.md`: recall, first attempt, one stuck step explained, redo, break it, Socratic questions, teach-back, and a blind Examiner quiz.
3. The Examiner result updates the map row: a level 0–5, today's date, and the next review date from the ladder in `whats_due.py` (`REVIEW_STEPS = (1, 3, 7, 14, 30, 60)`, with the +30 and +60 rungs gated on levels 4 and 5).
4. Misses go to `mistake-log.md`. Anything wrong twice becomes a flashcard row in an `anki/*.csv` deck; `import_anki.py` can sync it into Anki.
5. The app side runs in parallel: `generate_topics.py` keeps `practice/topics.js` in step with the map, and the app's missed items resurface on the 1, 3, 7, 14-day ladder in `practice/review.js`.

For the workflow a human follows, see [Study session](features--study-session). For the queue math, see [Daily plan](features--daily-plan).

## Languages and size

The protocol and the records are the biggest part of the repo, which fits the design: the system is mostly agreements written down.

| Language | Approx. lines | What it holds |
|----------|---------------|---------------|
| Markdown | ~2,100 | The map, the plans, the prompts, the docs, the records |
| JavaScript | ~1,450 | The practice app (12 files, no framework) |
| Python | ~1,070 | The three tools plus the test suite (standard library only) |
| CSS | ~100 | App styling |
| HTML | ~45 | App shell and script load order |
| CSV | ~15 | Anki decks |

Exact numbers, churn, and per-directory complexity are in [By the numbers](by-the-numbers).

## Design constraints

Three constraints shape most of the code:

- **No dependencies, no build, no network.** Python 3.9+ standard library only; the app is plain classic scripts loaded by `practice/index.html`, so it works from `file://` with no bundler.
- **The map is the only source of truth.** `practice/topics.js` is generated, never hand-edited; CI fails if it drifts from `learner-map.md`.
- **The AI must not do the learning for the learner.** Roles never hand over answers, the Explainer covers only one stuck step, and cards only come from mistakes made twice. A change that makes answer-giving easier is treated as a bug (`CONTRIBUTING.md`).

Why these constraints exist is covered in [Design decisions](background--design-decisions). Privacy boundaries are in [Security](security).
