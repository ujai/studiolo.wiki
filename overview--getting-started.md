# Getting started

There are two entry points: studying in your own copy, or working on the template itself. The setup is the same repo, but the first steps differ.

## Prerequisites

- **To study:** any AI chat (a free plan works) or an AI coding agent that reads `AGENTS.md` (Droid, Claude Code, Cursor, Codex). Python 3.9 or newer for the three scripts. A recent browser (Chrome, Edge, Firefox, Safari) for the practice app. Anki only if you want it.
- **To contribute:** git, Python 3.9+ (ideally also 3.13, which CI tests), and a browser. There is nothing to install: no packages, no node, no virtual environment needed for the core checks.

## Path 1: study in it (about 5 minutes)

1. **Make your own private copy.** Click **Use this template** on GitHub and pick **Private**, or clone into a new private repo. Do not fork it: a fork of a public repo is always public, and your copy will hold your own study data.
2. **Open the folder in an AI coding agent** and say *"Help me study."* The agent starts as the Interviewer (`ai-tutor/prompts.md` §1): up to 12 questions about your subject, deadline, level, and how you will be tested. For a curriculum or certification, it looks up the current official requirements for your test date before building anything. Afterwards it writes your learner map, question bank, and practice tasks.
   - No agent? Fill in `learner-map.md` yourself and paste the role prompts from `ai-tutor/prompts.md` into any AI chat. The map, the daily plan, and the practice app all work without one.
3. **Every day after that**, run `python3 whats_due.py` (or ask your agent) and do what it says. A session takes 30 to 80 minutes. Until the Intake section says `Status: done`, the script only reminds you to run the interview first.

What a session looks like is in [Study session](features--study-session).

## Path 2: work on the template

```bash
git clone git@github.com:ujai/studiolo.git
cd studiolo
python3 -m unittest discover -s tests    # queue, Anki sync, generated topics
python3 whats_due.py --check             # learner-map.md is valid
python3 generate_topics.py --check       # practice/topics.js matches the map
```

Then open `practice/index.html` by double-clicking it and click through every tab. The app has no build step, so opening it straight from the file is the real test.

Before you change anything, read `CONTRIBUTING.md`. The short version:

- Keep the template generic. No subject-specific content ships here; the only built-in content is the starter set (topics 1.1 and 1.2), which teaches the method itself.
- No dependencies. If a change needs npm, a bundler, a server, or an API key, it does not go in.
- Keep PRs small, with plain commit messages (`feat:`, `fix:`, `docs:`), and say what you tested.
- Never put learner data in a PR: map rows, mistake logs, trackers, generated questions, cards.

The full contribution workflow is in [How to contribute](how-to-contribute); the codebase's conventions are in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Common first commands

| Command | What it does |
|---------|--------------|
| `python3 whats_due.py` | Prints today's study queue from `learner-map.md` |
| `python3 whats_due.py --check` | Validates the map without starting a session |
| `python3 generate_topics.py` | Rebuilds `practice/topics.js` after the map changes |
| `python3 import_anki.py --list` | Lists the Anki decks found in `anki/` |
| `python3 -m unittest discover -s tests` | Runs the test suite |

## Troubleshooting

- `whats_due.py` prints `INTAKE NOT DONE`: that is the interview gate, not an error. Run the Interviewer first (see [Intake and the learner map](features--intake-and-map)).
- `generate_topics.py --check` fails with "Topic metadata is stale": you edited the map; run `python3 generate_topics.py` and commit both files.
- The practice app shows warnings at the top of the page: `practice/core.js` found invalid bank items (usually missing provenance). See [Question bank](features--practice-app--question-bank).

More runbooks are in [Debugging](how-to-contribute--debugging).
