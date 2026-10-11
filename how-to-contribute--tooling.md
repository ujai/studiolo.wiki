# Tooling

The tooling here is thin on purpose. What exists: one CI workflow, one Dependabot config, a PR template, three issue-template files, and three Python scripts you run by hand. What doesn't: any linter, formatter, bundler, or package manager. This page covers each piece and why the gaps are deliberate.

## The CI workflow

`.github/workflows/checks.yml` defines a workflow named `checks`. It runs on two triggers: every pull request, and every push to `main`. Its only permission is `contents: read`, so the token a run gets can't write to the repo.

The first two steps pin their actions to full commit SHAs instead of moving tags: `actions/checkout` at `3d3c42e5aac5ba805825da76410c181273ba90b1` (noted as v7.0.1) and `actions/setup-python` at `5fda3b95a4ea91299a34e894583c3862153e4b97` (noted as v7.0.0). The comment in the file gives the reason: a tag can be changed to point at new code, and a pinned commit can't. Because pinned actions never move on their own, Dependabot is what keeps them current.

The job then runs on a matrix of Python 3.9 and 3.13, with `fail-fast: false` so one failing version doesn't cancel the other. The file's comment on that matrix: 3.9 is the oldest supported version (the README promises 3.9+) and 3.13 is a current release.

The three steps, in order:

1. **Unit tests**: `python -m unittest discover -s tests -v`
2. **Learner map is valid**: `python whats_due.py --check`
3. **practice/topics.js matches learner-map.md**: `python generate_topics.py --check`

These are the same three checks `CONTRIBUTING.md` asks for before every PR. CI just reruns them on both Pythons.

## Dependabot

`.github/dependabot.yml` covers a single ecosystem: `github-actions`, at the repo root. It checks monthly and keeps at most 3 update PRs open at once. The comment in the file explains the scope: the checks workflow pins its actions to commits, so Dependabot is what keeps them current.

Dependabot's bump PRs are the one place where the `feat:`/`fix:`/`docs:` commit convention doesn't apply. `CONTRIBUTING.md` says those PRs keep their own default message, and that's fine.

## Issue and PR templates

`.github/ISSUE_TEMPLATE/` holds three files:

- **`.github/ISSUE_TEMPLATE/bug_report.yml`**: the "Bug report" form. Issues get the `[Bug]` title prefix and the `bug` label. It asks what's broken (a dropdown: the practice app, a Python script, the docs, prompts, or templates, CI, or something else), what happened (required), and optionally the steps to reproduce plus your browser, Python version, and operating system. A required final checkbox confirms you left out your personal study data.
- **`.github/ISSUE_TEMPLATE/feature_request.yml`**: the "Feature or change" form. Issues get the `[Idea]` prefix and the `enhancement` label. It asks what problem the idea would solve (required), what the template should do instead (required), and what you do about the problem today (optional). The intro restates the rules that are on purpose: no dependencies, no build step, it works from a local file, and nothing in it does the learner's work for them.
- **`.github/ISSUE_TEMPLATE/config.yml`**: leaves blank issues enabled and adds three contact links: private reports for security or conduct problems, the README for how to study with this repo, and `CONTRIBUTING.md` for how to send a change.

The PR template at `.github/pull_request_template.md` and its four sections are described in [development-workflow.md](how-to-contribute--development-workflow).

## What deliberately does not exist

No linter. No formatter. No test runner beyond `unittest`. No bundler, no package manager, not even a `requirements.txt`, because the scripts use the standard library only. The line in `CONTRIBUTING.md` is the reason: if it won't run on a school laptop over a phone hotspot, it doesn't go in.

So the writing rules in `CONTRIBUTING.md` (keep it generic, write for a 12-year-old, cite every fact, don't make the AI hand over answers) stand in for a linter. They're enforced in review rather than by a tool.

The app is the same story with no build step at all: plain HTML, CSS, and JS, one job per file. It does ship its own validator, which is the closest thing in the repo to a linter. On load, `practice/core.js` checks the question bank and lists bad IDs, unknown topics, missing provenance, and malformed geometry at the top of the page instead of failing silently, and it won't load a question without sources, a `verified_on` date, and a status in its `provenance` block. The enforcement lives in the app, where every learner gets it with zero setup.

The root `.gitignore` is the other quiet tool. It keeps `__pycache__/`, `*.pyc`, `.DS_Store`, and the practice app's backup JSON files out of the repo, because those backups hold your answer history.

## The dev tools that do exist

- **`whats_due.py --check`**: validates `learner-map.md` without starting a study session.
- **`generate_topics.py --check`**: fails if `practice/topics.js` is stale relative to `learner-map.md`. Running `python3 generate_topics.py` without the flag rebuilds the file.
- **`import_anki.py`**: an optional local tool with no `--check` mode. It syncs `anki/*.csv` into an Anki collection and needs the `anki` Python package, which you install yourself; run it with Anki closed. `--list` shows the deck keys, `--dry-run` reports changes without writing, and pruning needs `--prune --confirm-prune` and only ever deletes notes the script created. Skip the script entirely if you like: Anki's File → Import handles the CSVs on its own.

The two `--check` flags are the pre-commit gates. There's no pre-commit framework; the gates are commands you run by hand before a PR, with CI behind them. The unit tests cover the queue, the Anki sync, and the generated topics.

Every command-line flag for the scripts is collected in [../reference/configuration.md](reference--configuration).

## Python 3.9 is the floor

The README promises Python 3.9 or newer for the three scripts, and the CI matrix is what enforces that promise: code that needs a newer Python fails on the 3.9 leg before it reaches anyone else. Write for 3.9 even if you run something newer locally.
