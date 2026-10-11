# Development workflow

Every change follows the same loop: branch, code, test, PR, merge. Nothing reaches `main` except through a pull request, so CI sees every change before it lands. This page walks the loop once, end to end, with the commands you run at each step.

```mermaid
graph TD
    A[Clone the repo] --> B[Create a branch]
    B --> C[Make one small generic change]
    C --> D[Run the three checks]
    D --> E[Click through every tab of the app]
    E --> F[Commit the change]
    F --> G[Open a PR against main]
    G --> H[CI reruns the checks on Python 3.9 and 3.13]
    H --> I[The PR is merged]
```

## 1. Clone and branch

```bash
git clone https://github.com/ujai/studiolo.git
cd studiolo
git switch -c fix-diagram-timer
```

Name the branch after the change. One branch per change, and keep the change small: a single fix, a single addition, or a single docs edit. Small PRs are easier to review and safer to merge. If you haven't set up a working copy yet, [../overview/getting-started.md](overview--getting-started) covers that.

## 2. Make one small, generic change

Keep it generic. The template ships no subject-specific content; the only content that ships is the starter set (topics 1.1 and 1.2, about how learning works). If your change adds a practice question, it needs a `provenance` block with real sources and a `verified_on` date, and nothing copied or reworded from a real exam or a paid bank. The conventions for new code and new docs are in [patterns-and-conventions.md](how-to-contribute--patterns-and-conventions).

## 3. Run the three checks

From the repo root:

```bash
python3 -m unittest discover -s tests    # tests for the queue, Anki sync, and generated topics
python3 whats_due.py --check             # learner-map.md parses and is valid
python3 generate_topics.py --check       # practice/topics.js matches learner-map.md
```

CI runs these on your PR anyway, but run them locally first: local failures come back in seconds, and the output is easier to read. What each check actually covers is in [testing.md](how-to-contribute--testing).

## 4. Click through the app

Double-click `practice/index.html` and click through every tab. The app has to work when opened straight from the file, with no server and no build step, and the browser console should stay empty.

Do this for every change, even one that never touches `practice/`. The three checks never open the app, so the click-through is the app's only test. The tabs and their files are described in [../features/practice-app/index.md](features--practice-app).

## 5. Commit

Commit messages are plain and start with `feat:`, `fix:`, or `docs:`. Say what the change does in one line, like `fix: stop the timer when the diagram tab is left`.

One exception: Dependabot's version-bump PRs for the workflow actions keep their own default commit message. That's fine, and you don't need to rewrite them.

## 6. Open a PR

Push the branch and open a PR against `main`. The template at `.github/pull_request_template.md` gives the description four sections:

- **What this changes**: what the PR does.
- **Why**: the problem it fixes or the reason for the addition.
- **Checks I ran**: checkboxes for the three commands, plus "Opened `practice/index.html` from the file and clicked through every tab (if the app changed)". Tick only what you actually ran.
- **House rules**: a checklist. No personal study data in the PR. No new dependencies or build steps, and `practice/index.html` still works from `file://`. Nothing that makes it easier for the AI to hand the learner an answer. Every new question has `provenance` with real sources and a `verified_on` date, with nothing copied from a real exam or a paid bank. Generated files were rebuilt, not hand-edited.

Then add what you tested and how, in your own words. "I ran the three checks, opened the app in Firefox, and clicked through all tabs" tells the maintainer more than "it works".

## 7. CI and merge

CI (`.github/workflows/checks.yml`) runs on every pull request and on every push to `main`, once on Python 3.9 and once on Python 3.13. If it fails, the failing step is named in the run; fix the problem, push to the same branch, and CI reruns.

When the checks pass, the maintainer merges the PR. That merge is the only way a change lands on `main`.

## Rules that come up in practice

- **Rebuild the topics after touching `learner-map.md`.** `practice/topics.js` is generated from the map by `python3 generate_topics.py`, so never edit it by hand. If you forget to rebuild, `python3 generate_topics.py --check` fails ("fail if generated metadata is stale", as its help text puts it), which is how both you and CI catch it.
- **Never commit `__pycache__/`.** It's Python's bytecode cache and appears the first time you run a script. The root `.gitignore` already lists `__pycache__/` and `*.pyc`, so a normal `git add` won't stage them; don't work around that.
- **Keep the app working from `file://`.** The scripts in `practice/index.html` are classic scripts, not modules, so the app works when opened straight from the file. A change that needs `npm`, a bundler, or a server doesn't belong here.
- **Keep study data out of the PR.** Your learner map rows, mistake log, tracker, cards, and notes stay in your private copy.
