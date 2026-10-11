# Lore

Studiolo's git history is two days long. All 25 commits land on 2026-10-08 and 2026-10-09. One
author built the whole engine on day one, hardened it the same day, and spent day two merging
eight pull requests plus the repo's first two dependabot bumps. Everything before the first
commit is pre-history, and the only written source for it is `README.md`.

Stats for the same period are in [By the numbers](by-the-numbers). The lighter side is in
[Fun facts](fun-facts). The reasoning behind the design is in
[Background: design decisions](background--design-decisions).

## Origins before git (pre-history, no dates)

`README.md` §"Where it came from" says the author (ujai) built Studiolo from a repo they used
every day for several weeks while preparing for the AWS CloudOps Engineer Associate exam, then
generalized it so any subject could use it. Nothing from that earlier repo is in this git
history: the oldest commit is c18c781 (2026-10-08), and `git log --reverse` shows no ancestors,
so its shape can only be inferred from what the first commit already contained.

Three more pre-history details come from the same README section:

- The 10 AI roles come from Nick Saraev's video "AI can teach you almost ANYTHING" (the link is
  in `README.md`).
- The method is standard learning science. `README.md` credits *Make It Stick* by Brown,
  Roediger, and McDaniel, and `docs/learning-science.md` lists the research behind each rule.
- The name is Renaissance Italian: a *studiolo* was a scholar's private study room, which is
  what the repo is meant to be for its user.

Because none of this is dated, treat it as the first commit's stated intent, not a timeline.

## Eras

### 1. The build sprint (2026-10-08, 10 commits)

c18c781 "feat: initial Studiolo engine, starter instance, and docs" is dated 2026-10-08 and ships
everything in one move: 24 files and 2,849 inserted lines. It includes `AGENTS.md` (139 lines),
`ai-tutor/prompts.md` (214 lines, the 10 roles), `learner-map.md` (83 lines), `whats_due.py`
(216 lines), `import_anki.py` (198 lines), `practice/index.html` (916 lines, most of it a single
inline script), the starter Anki deck, the lab and template files, and
`docs/screenshot-drill.png` (59,397 bytes). It also ships two starter topics, 1.1 and 1.2, that
teach the method itself.

The same day, e13ff42 "feat: harden the engine and rebuild the practice app" fixes data-loss and
correctness bugs found in a review, splits the practice app into small classic scripts, and adds
`generate_topics.py` and `tests/`. `practice/index.html` drops from 916 lines to 45. 0af85d9
retakes the screenshot the same day (59,397 to 54,228 bytes), and f2c63e0 retakes it again later
that day (to 80,020 bytes) after redrawing the session-loop diagram.

### 2. Deepening the protocol (2026-10-08, later commits)

Four commits on the same day push the protocol past its first version:

- ca81d6e (2026-10-08) stretches topic reviews to +30 days at level 4 and +60 at level 5, adds
  the blind-Examiner rule, adds the Review history table, and adds `docs/learning-science.md`.
  `whats_due.py` grows to 389 lines.
- eb6141f (2026-10-08) adds official-scope verification and source statuses to the intake gate,
  plus exam edge cases: conflicting sources, format and weightings, exam language,
  accommodations, and retakes. `ai-tutor/prompts.md` grows from 214 to 305 lines.
- 01141cd (2026-10-08) fixes a real bug: two unquoted fronts in `anki/starter-deck.csv` split
  into four CSV columns, so `import_anki.py` rejected the deck.
- 3ef80da (2026-10-08) syncs the docs with the code and adds app backup files to `.gitignore`.

Three more commits written on 2026-10-08 (c183ade, the CI workflow; d313704, the human-voice doc
rewrite; f2c63e0, the diagram fix) were merged on 2026-10-09 as pull requests #1 to #3. That
appears to be the point where the author switched to a branch-and-PR habit.

### 3. Review and bots (2026-10-09, 15 commits)

Day two has 15 commits: eight merges, five commits by ujai, and two by dependabot[bot]. The
work is review, safety, and automation rather than new features:

- 8d2df75 merges PR #1 (2026-10-09): `.github/workflows/checks.yml` runs the unit tests,
  `whats_due.py --check`, and `generate_topics.py --check` on Python 3.9 and 3.13, with a
  read-only token.
- 62e93c1 and f078957 merge PRs #2 and #3 (2026-10-09), the doc rewrite and the diagram fix.
- 1614921 merges PR #4 (2026-10-09), e30cb5b: the README now says to use the template privately
  instead of forking, and `import_anki.py` no longer tags a card it did not create, so `--prune`
  cannot delete a hand-made card.
- 7777bf4 merges PR #5 (2026-10-09), 1c8d7bb: the session key falls back to
  `crypto.getRandomValues`, closing a CodeQL `js/insecure-randomness` finding.
- 196bdc6 merges PR #6 (2026-10-09), three commits: 31d63a8 adds `SECURITY.md`,
  `CODE_OF_CONDUCT.md`, issue forms, and a PR template; e5f4b95 tightens the privacy notes on
  accommodations and study data; 1357abf pins the workflow actions to commits and adds
  `.github/dependabot.yml`.
- 8af1cfc and aa179cc merge PRs #7 and #8 (2026-10-09), the first dependabot bumps:
  `actions/checkout` 4.4.0 to 7.0.1 and `actions/setup-python` 5.6.0 to 7.0.0. The pinned
  commit comments in `.github/workflows/checks.yml` show those versions.

## Longest-standing features

Four things exist from c18c781 and are still in use: `whats_due.py`, `learner-map.md`, the 10
roles in `ai-tutor/prompts.md`, and the practice app's six tabs. All four grew.

| Feature | At c18c781 (2026-10-08) | At HEAD (2026-10-09) |
|---|---|---|
| `whats_due.py` | 216 lines | 389 lines |
| `learner-map.md` | 83 lines | 118 lines |
| `ai-tutor/prompts.md` | 214 lines | 308 lines |
| `AGENTS.md` | 139 lines | 299 lines |
| `practice/index.html` | 916 lines | 45 lines |
| `practice/` files | 2 | 13 |

The app's six tab labels are word for word the same in the first commit and today, even though
the code behind them was rewritten. `LICENSE` is the only file of the initial 24 that is still
byte-identical at HEAD; the other 23 changed at least once.

## Major rewrites

- e13ff42 (2026-10-08) rebuilt the practice app: 884 lines left `practice/index.html`, replaced by
  `practice/core.js`, `practice/storage.js`, `practice/ui.js`, `practice/drills.js`, `practice/review.js`, `practice/visual.js`, `practice/flash.js`,
  `practice/app.js`, and `practice/styles.css`. `import_anki.py` was also largely rewritten in this commit.
- d313704 (2026-10-08) rewrote 16 Markdown files in a plainer voice, +823 and −761 lines, and
  corrected four claims that did not match the code.
- eb6141f (2026-10-08) added 95 lines to `ai-tutor/prompts.md` and 69 to `AGENTS.md` for the
  scope-verification rules.

## Deprecated features

None. `git log --diff-filter=D --summary` and `git log --name-only --diff-filter=D` both return
nothing, and there are no renames. The repo is two days old and has deleted no file. Code has
left a file: the 792-line inline script in `practice/index.html` was replaced by separate files
in e13ff42, which is a rewrite rather than a deprecation.

## Growth trajectory

- 25 commits in two days. 23 are authored by ujai, 2 by dependabot[bot]. There are no tags and no
  branches other than `main`.
- Day one (2026-10-08, 10 commits) built the engine and deepened the protocol. Day two
  (2026-10-09, 15 commits) has 8 merges and only 7 commits of new work, so day two was mostly
  shipping, reviewing, and hardening. Day two looks like cleanup after a burst: catch up, answer
  CodeQL and dependabot, write the security docs.
- The tree has grown from 24 files to 48. The full diff c18c781 to HEAD is 47 files changed,
  3,688 insertions and 1,596 deletions.

Two days is too short to call a trajectory. What it shows is one long burst followed by a
clean-up day, not a steady pace.
