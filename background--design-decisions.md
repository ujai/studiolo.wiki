# Design decisions

Studiolo is built from plain files: Markdown for state, three Python scripts with no packages, and a static JavaScript app. Each choice below traces back to something the repo says. Where the reason is inferred from the code rather than written down, the text says so.

For how the pieces connect, see [How it fits together](overview--architecture). For the research behind the study rules, see `docs/learning-science.md`.

## Quick scan

| Decision | Why | Where it's written |
|---|---|---|
| Markdown holds the learner's state | A human, an agent, and a script can all read and edit it, and git versions it | `learner-map.md`; `CONTRIBUTING.md` |
| No dependencies, no build, no network | It has to run on a school laptop over a phone hotspot | `CONTRIBUTING.md`; `README.md` |
| The AI schedules and quizzes, it does not learn | Handing over the answer removes the work that builds memory | `AGENTS.md` §6; `CONTRIBUTING.md` |
| Long review gaps need mastery | A long gap on shaky knowledge returns nothing | `whats_due.py` (`rung_days`); `docs/learning-science.md` |
| A backlog day shows three reviews | So the learner comes back tomorrow | `whats_due.py` |
| Every question carries `provenance` | A quiz that teaches wrong facts is worse than no quiz | `AGENTS.md` §4; `practice/core.js` |
| Classic scripts, not ES modules | The app must open straight from `file://` | `practice/README.md`; `practice/index.html` |
| `practice/topics.js` is generated | One source of truth for topics, and CI catches drift | `generate_topics.py`; `CONTRIBUTING.md` |
| Topic and question IDs are permanent | Saved stats and schedules key on them | `AGENTS.md` §4; `practice/README.md` |

## Plain Markdown holds the learner's state

`learner-map.md` opens with the reason: "This file runs your study sessions. Every session starts by reading it and ends by updating it." It stores the intake answers, the topic table with levels and review dates, the open root causes, and the review history. It is the source of truth for what to study.

Plain Markdown means any text editor works, and a learner without an agent can fill the file in by hand. `README.md` says the map, the daily plan, and the practice app all work without one. It also means git versions the learner's progress, so levels and mistakes have a history and a diff.

The trade-off is visible in `whats_due.py`. There is no table library, so `cells()` splits a Markdown row by hand while keeping escaped pipes intact, and `section()` finds the body of a `##` heading by matching the whole heading line, as its docstring explains, because headings carry suffixes such as `## Next up (Mapmaker output)`. The parser is part of the maintenance cost of a file a person can read and fix.

## No dependencies, no build, no network

`CONTRIBUTING.md` states the bar: "Python 3.9+ with the standard library only, and static HTML only. No build steps, servers, accounts, or API keys. If it won't run on a school laptop over a phone hotspot, it doesn't go in."

That bar serves the people the repo aims at. `CONTRIBUTING.md` also says to "Write so a 12-year-old can follow it," and notes that "A lot of the people using this aren't developers." `README.md` lists what you need and closes with "That's it. There's no server, account, build step, or API key." `SECURITY.md` adds that "Nothing here sends your data anywhere on its own."

It rules out npm tooling, bundlers, install-heavy test frameworks, and anything needing an API key at run time. In their place the repo checks itself. `python3 whats_due.py --check` validates the map: duplicate IDs, bad levels, missing dependencies, dependency cycles, impossible dates, and broken review-history rows. `python3 generate_topics.py --check` catches a stale generated topic list. `practice/core.js` validates the question bank in the browser and prints what is wrong at the top of the page instead of failing silently. `.github/workflows/checks.yml` runs the same three Python checks on pull requests.

## The AI does the scheduling, quizzing, and record-keeping, not the learning

`AGENTS.md` §6 lists prohibitions, and `CONTRIBUTING.md` treats a violation as a defect: "Don't make the AI give answers away. If a change makes it easier for the AI to just hand over the answer, treat it as a bug."

In the Socratic, Examiner, and Sparring roles the agent never hands over answers. The Examiner grades blind, in "a fresh context (subagent, or a chat that never saw the lesson) with only the rubric, the learner's written answers, and the map," quoting the learner's own words as evidence, because "A grader that watched the lesson grades generously." The Clerk organizes the learner's notes and never adds to them.

These rules track the science in `docs/learning-science.md`: retrieval practice beats rereading (Roediger & Karpicke 2006; Karpicke & Blunt 2011; Dunlosky et al. 2013), and difficulty you can get through strengthens memory (Bjork 1994). Two smaller rules come from the same place. Cards come only from mistakes made twice, and the learner works alone for ten minutes before asking for help. `docs/learning-science.md` gives the reasoning for the second: "The research says struggle helps. Studiolo picks amounts that are hard enough to help but not so hard that you give up and don't come back tomorrow."

## Long review gaps need mastery

`whats_due.py` keeps the ladder in one constant, `REVIEW_STEPS = (1, 3, 7, 14, 30, 60)`, with a comment above it: "The +30 rung needs a topic at level 4, the +60 rung level 5; rung_days() enforces the caps. Question-level ladders in the practice app stay at 1/3/7/14 — only topic reviews stretch with mastery." The `rung_days()` docstring repeats the limit: "The ladder tops out at +14 below level 4: only proven mastery earns long gaps."

`learner-map.md` explains why in the section that documents the schedule: "The gaps only get long once you've shown you really know a topic." `docs/learning-science.md` has the full version: "If you stretch the gap on something you barely know, you'll come back to it and remember nothing." A dropped level sends the topic back to +1 day, and question-level reviews stay fixed at 1, 3, 7, and 14 days.

## Backlog amnesty caps at three

On a backlog day, `whats_due.py` prints the three most overdue reviews and defers the rest: "clear the 3 above first; the rest are first in line tomorrow." The next line reads: "A backlog is normal after time off. Welcome back — keep today's session short." The comment over that block calls it "backlog amnesty".

The reason appears to be the same calibration as the struggle window. A pile of forty overdue reviews reads as failure, and `docs/learning-science.md` says the struggle amounts are chosen to stay "hard enough to help but not so hard that you give up and don't come back tomorrow."

## Provenance is mandatory

`AGENTS.md` §4 requires a `provenance` block on every practice item: sources, a `verified_on` date, and a status. `practice/core.js` enforces it and refuses an item with the message "add source URLs or repo file paths, verified_on, and verification status." A comment in the same function limits what counts: "A fact may be sourced to the literature (https://…) or to a file in this repo. Nothing else." An item marked `needs-check` still loads, but with a warning on screen.

`AGENTS.md` gives the reason in the strongest terms it uses anywhere: never write `"verified"` for a fact you did not check in an authoritative source. It calls that "the one rule this file cares most about." A quiz that drills a wrong fact trains the error, and the learner has no way to tell. The rule runs through the rest of the repo: `docs/learning-science.md` avoids effect sizes on purpose, `anki/README.md` says to check every fact first, and the starter questions cite the papers they rest on.

## Classic scripts, not modules

`practice/README.md` says the app "has to keep working from `file://` on a school laptop", and names the mechanism: "Every file is a classic script, not a module, so the app works when opened straight from the file (`file://`)." Browsers block module loading over `file://`, so a module-based app would need a server, which `CONTRIBUTING.md` forbids. `practice/index.html` loads ten files with plain `<script src>` tags in dependency order.

The same page keeps one job per file, and asks for `practice/core.js` to stay pure: dates, option letters, the question checker, and rebuilding the review schedule from past attempts, with no DOM access. That is the part you can reason about and test without a browser; page code goes in the tab files.

## The map generates the topic list

`practice/README.md` marks `practice/topics.js` as "**Generated** from `learner-map.md` by `python3 generate_topics.py`. Don't edit it by hand." One source of truth means the app can only offer topics that exist in the map, and `practice/core.js` reports any item whose topic is "absent from learner-map.md."

Drift fails a check rather than surprising the learner later. `generate_topics.py --check` raises "Topic metadata is stale. Run python3 generate_topics.py.", and `CONTRIBUTING.md` lists that check with the other two for every pull request. `AGENTS.md` tells agents to run both the generator and `whats_due.py --check` after editing the map, before committing.

## IDs are never renumbered

Topic IDs are `area.topic` numbers. `AGENTS.md` says "Never renumber existing topics: the practice app and the spaced schedules key on IDs." `practice/README.md` repeats it for question IDs: "Saved stats and the review schedule are tied to question ids," and the app stores attempts per item plus a review stage per item ID. Renumbering or reusing an ID would attach old progress to a different topic or question. Renaming or dropping a topic is fine; its number is permanent.

The rule reaches the app too: `practice/core.js` rejects a duplicate item ID, and the format is documented in `AGENTS.md` §4 with new IDs prefixed `S`, `P`, `O`, or `V`.
