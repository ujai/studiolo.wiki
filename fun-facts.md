# Fun facts

A two-day-old repo does not have much trivia, but Studiolo has a few things worth saying: the
demo content is about the method it runs on, the daily queue script is the largest file in the
repo, and the whole tree has zero unfinished-work comments. Dates and events behind these facts
are in [Lore](lore); counts are in [By the numbers](by-the-numbers).

## The name is a room

`README.md` opens with it: a *studiolo* was a private study room in Renaissance Italy, where a
scholar kept their books, maps, and tools. The repo reads like a small version of that room. The
books are the Markdown files, the map is the topic table in `learner-map.md`, and the tools are
three Python scripts plus one browser app. No server, no account, no build step to keep in the
room.

## The starter set only teaches itself

The only subject content that ships is two topics: 1.1 "How memory works" and 1.2 "How to
practice". Everything is about the learning science the system runs on.

- `practice/questions.js` holds 17 items on those two topics: 8 scenarios, 6 pair drills, 2
  put-in-order drills, and 1 diagram. The count is the same as in the first commit (2026-10-08);
  e13ff42 later made provenance a requirement for every item.
- `anki/starter-deck.csv` holds 13 cards: 6 tagged `studyskills`, 7 tagged `studiolo`.
- `labs/practice-library.md` starts with the same two topics.

So a learner who runs the demo learns the method they are using, which is also the point of the
demo. The answer keys point at real papers rather than the repo's own docs: `practice/questions.js`
cites DOIs for Roediger and Karpicke 2006 (testing effect), Karpicke and Blunt 2011 (retrieval
versus concept mapping), Dunlosky et al. 2013 (study techniques), Cepeda et al. 2006 (spacing),
and Rohrer and Taylor 2007 (interleaving).

## Zero TODO markers

`rg -i "\b(todo|fixme|hack|xxx)\b"` over the repo, excluding `.git`, returns 0 matches as of
2026-10-11. There is no "fix this later" comment anywhere. The repo carries 29 test methods
instead: 12 in `tests/test_queue.py`, 10 in `tests/test_anki.py`, 7 in `tests/test_topics.py`.

## The longest file is the daily driver

The longest tracked source file is `whats_due.py` at 389 lines. It is nearly double the 216
lines the first commit shipped, and it is the file a learner runs every day. Runners-up:
`ai-tutor/prompts.md` (308), `AGENTS.md` (299), `import_anki.py` (267), `practice/review.js`
(200). `docs/screenshot-drill.png` is bigger in bytes (80,020) but it is an image, so a line
count does not mean anything for it.

## One untouched file

The first commit, c18c781, is dated 2026-10-08. HEAD, aa179cc, is dated 2026-10-09. The whole
history is one day apart. Of the 24 files in that first commit, 23 have changed since.
`LICENSE` is the only one that is byte-identical at HEAD, which is a fair summary of a repo
where the docs and the tools keep moving but the MIT terms never did. The queue script grew from
216 to 389 lines in that time; `AGENTS.md` grew from 139 to 299.

## Odds and ends

- `whats_due.py` prints "A backlog is normal after time off. Welcome back — keep today's
  session short." only when more than three reviews are overdue. The script shows the three most
  overdue and moves the rest to tomorrow, so a backlog cannot swallow a session. The line was
  added on 2026-10-08 in ca81d6e, the same commit that stretched reviews to +60 days.
- `docs/screenshot-drill.png` was re-shot twice on 2026-10-08: 59,397 bytes, then 54,228, then
  80,020. The final shot shows the visual drill graded, with a 6/6 result.
- All eight pull requests in the repo were merged on 2026-10-09, including #1, whose commit was
  written the day before.
- The author shows up as "ujai" on the 15 regular commits and "Ujai" on the 8 merges. Two tools
  writing the same person's name, most likely.
- The practice app's six tab names (Exam sprint, Spaced review, Pair picker, Visual drills,
  Flashcard blitz, Progress & export) are unchanged since the first commit, even though the code
  under them was rebuilt from scratch in e13ff42 on 2026-10-08.
