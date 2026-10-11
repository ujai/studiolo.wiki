# How to contribute

Studiolo is a template: the tools, the practice app, and the protocol docs a learner copies into a private repo and then fills in. Contributors maintain the template itself, never a learner's data. This page is the hub; the pages below cover the details.

## What changes are welcome

Anything that maintains the template:

- The Python tools: `whats_due.py`, `generate_topics.py`, and `import_anki.py`.
- The practice app: everything in `practice/` (HTML, CSS, and JS).
- The tests in `tests/`.
- The protocol docs: `AGENTS.md`, `ai-tutor/`, `study-plan.md`, `templates.md`, `exam-day.md`, `resources.md`, `docs/learning-science.md`, and the READMEs (root, `practice/`, `anki/`, `cheatsheets/`).
- The format of `learner-map.md`: its columns and sections, never anyone's rows.
- The starter set: topics 1.1 and 1.2 in `practice/questions.js` and `anki/starter-deck.csv`. Every fact has to be basic textbook learning science, with no made-up numbers.

Four rules shape every change. Keep it generic: the only content that ships is the starter set. Keep it dependency-free: Python 3.9+ with the standard library only, static HTML only, no build steps, servers, accounts, or API keys. Don't make the AI give answers away; a change that makes that easier is a bug. Write so a 12-year-old can follow it.

## What stays out of PRs

Learner data. Your learner map rows, mistake log, daily tracker, generated questions, cards, cheat sheets, and notes are personal, so they stay in your private copy. The issue forms warn about this too, and the bug form makes you confirm it with a required checkbox. If you're unsure whether something counts, leave it out.

## Where to ask or report

- **Bugs and ideas:** open an issue. `.github/ISSUE_TEMPLATE/bug_report.yml` is the bug form; `.github/ISSUE_TEMPLATE/feature_request.yml` is the idea form.
- **Security problems:** don't open a public issue. Follow the private reporting in `SECURITY.md`: the repo's Security tab, then **Report a vulnerability**.
- **Conduct problems:** report privately, as `CODE_OF_CONDUCT.md` describes.

## The definition of done

A change is ready when all of this is true:

1. The three checks pass:

   ```bash
   python3 -m unittest discover -s tests
   python3 whats_due.py --check
   python3 generate_topics.py --check
   ```

2. You opened `practice/index.html` straight from the file and clicked through every tab, and the browser console stayed empty.
3. The change stays generic and adds no dependency, build step, server, or account.
4. Nothing in it makes it easier for the AI to hand the learner an answer.

CI runs the same checks on Python 3.9 and 3.13 for every pull request, but run them locally first: that's quicker than waiting for CI.

## How review works

Changes reach `main` only through pull requests. Keep PRs small: one change, one PR. The template at `.github/pull_request_template.md` gives every PR four sections: **What this changes**, **Why**, **Checks I ran** (the three commands plus the app click-through), and **House rules** (a checklist covering personal data, dependencies, the no-answers rule, question provenance, and generated files). Say in the PR what you tested and how. Commit messages are plain and start with `feat:`, `fix:`, or `docs:`.

## Pages in this section

- [development-workflow.md](how-to-contribute--development-workflow): the branch → code → test → PR → merge loop, step by step.
- [testing.md](how-to-contribute--testing): the three checks and the app click-through in detail.
- [debugging.md](how-to-contribute--debugging): what to do when a check fails or the app misbehaves.
- [patterns-and-conventions.md](how-to-contribute--patterns-and-conventions): the code and writing conventions the repo expects.
- [tooling.md](how-to-contribute--tooling): CI, Dependabot, and the issue and PR templates, plus what the repo leaves out on purpose.

Setting up as a contributor is covered in [../overview/getting-started.md](overview--getting-started), and the app you click through on every PR is described in [../features/practice-app/index.md](features--practice-app). For the project's history and the numbers behind it, see [../lore.md](lore) and [../by-the-numbers.md](by-the-numbers).
