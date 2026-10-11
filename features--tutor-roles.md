# Tutor roles

Active contributors: ujai

Studiolo gives the AI ten jobs besides "explain this", and each one makes the learner produce something: an answer, an explanation, a build, a level. The paste-able prompts are in `ai-tutor/prompts.md`, the concept in `ai-tutor/README.md`, and the agent-side rules in `AGENTS.md` §2 and §6. Those rules keep the AI from doing the learning for the learner.

## Purpose

Most people use AI as an Explainer, and reading an explanation is still reading (`ai-tutor/README.md`). The roles flip the direction: the AI asks, checks, scores, or organizes, and the learner does the producing.

The roles exist in two forms that stay in step:

- `ai-tutor/prompts.md` holds the copy-paste text for any AI chat. No agent is needed; a free ChatGPT, Claude, or Gemini plan works.
- `AGENTS.md` gives the same protocol to an agent (Droid, Cursor, Codex) working inside the repo, where it reads `learner-map.md` and writes results into the files.

Where each role lands in the day is in `study-plan.md`; see [Study session](features--study-session). What the Interviewer and Mapmaker write is in [Intake and map](intake-and-map/index.md).

## Prompt file structure

`ai-tutor/prompts.md` is numbered §0 through §10, plus an Extras section.

**§0 is the context block**, pasted at the start of every plain-chat session. Most AI tools don't remember past chats, so `learner-map.md` is the memory: the block pastes the Intake, the Map table, and Root causes, along with the goal, deadline, test format, today's topic, and the role for that chat. It also sets the ground rules for the whole chat: max ~8 lines per reply, one question at a time, never invent numbers or facts, reply in the exam language. Two clauses carry the gates:

- the **interview gate**: if Intake is empty or says "not done", the AI ignores the requested role and runs the Interviewer first, whatever the learner asked for;
- the **study-scope check**: for study tied to a defined scope, verify the official requirements before claiming alignment. The statuses and recheck points are on [Official sources](intake-and-map/official-sources.md).

An agent that reads `AGENTS.md` does all of this without the paste: `AGENTS.md` §0 puts the interview gate first, §2 carries the role rules, and the agent reads and writes `learner-map.md` directly. In a plain chat, the learner pastes the block in and pastes the outputs back into the files.

The **Extras** section holds three more prompts: "Find my level" (the day-1 level quiz), "Explain at three levels", and "Find the best human explanation".

## The 10 roles

### Interviewer

Day 1, or whenever the learner is lost. One question at a time, max 12, and it pushes back on vague answers. It covers the goal, deadline, real hours, what the learner knows versus has merely seen, the test format, exam language, how they usually fail, and accommodations (the exam condition only, never a diagnosis, per `AGENTS.md` §7). For scoped study it also verifies the official requirements ([Official sources](intake-and-map/official-sources.md)). It ends with a 12-line summary that goes into `learner-map.md` → Intake.

### Mapmaker

Day 1, then the weekly re-plan. It breaks the subject into topics and gives each one its dependencies, the places learners usually get stuck, and a priority from the learner's level. It orders areas by the official source and mirrors published weightings. It also proposes the next six sessions: lowest level and unblocked dependencies first, never a topic whose dependencies are below level 3. The Map and Next up land in `learner-map.md`, and one practice task per topic goes into `labs/practice-library.md`.

### Explainer

Only the exact stuck step, and only when asked. Max 6 lines, one analogy, and never the remaining steps. After it, the learner redoes the whole task from step 1 without help.

### Socratic questioner

Runs when the learner thinks they understand. "Why" and "what if" questions, one at a time, no answers given, starting from the task's Socratic seed. When the learner hits something they can't answer, one smaller follow-up helps them find the gap themselves, then a 2-line correction. It stops after 10 minutes or 3 gaps, and lists the gaps at the end.

### Examiner

End of every topic session, and it sets the level. The quiz escalates: L1 recognize or name it, L2 explain it in the learner's own words, L3 apply it in a simple problem, L4 a realistic scenario with several constraints, L5 troubleshoot a novel problem or explain why each tempting wrong answer is wrong. Two questions per level; miss both and it stops.

Grading is **blind**: in a fresh context, a new chat or (with an agent) a subagent that sees only the rubric, the learner's written answers, and the map. The lesson and the session's practice attempts stay out, because a grader that watched the lesson grades generously. It quotes the learner's exact words as evidence for the level; fluent is not correct, and there is no benefit of the doubt. A right answer with shaky reasoning counts as a miss.

The level, today's date, and the next review date go into `learner-map.md`, plus one Review history row. A drop resets the review ladder to +1 day.

### Checker

Runs when the learner has built or written something: a solution, an essay, a lab build, a cheat sheet, a practice piece. It checks the process behind the answer: what is wrong, missing, or risky, and whether a shorter or safer way exists. Where the work can be run (code, a calculation, a config), it runs or recomputes it and reports what actually happens. A right answer over a wrong method is still a finding. It never rewrites the work; it numbers max 6 findings, and the learner fixes and redoes the wrong part.

### Listener

Teach-back, after the task. Three formats, in order: a 2-minute voice note explaining to an imaginary younger student (transcribed), a quick sketch (photo or ASCII), and 5 written lines max. All three are graded against a pasted source (the relevant section of an authoritative source, or the task steps from `labs/practice-library.md`): what was missed, what was wrong, and where the three versions contradict each other. It never re-explains the topic. Missed points go to `mistake-log.md`.

### Diagnostician

Weekly, and after every test. It reads the mistake rows and skips the one-by-one explanations to find the recurring misunderstanding behind them. Max 3 root causes, each with the evidence (which mistakes), the misunderstanding in one sentence, and one fix drill. Root causes go into `learner-map.md` → Root causes, and the fix drills jump the queue.

### Sparring partner

Timed drills and pressure simulations. It never gives answers, and it pushes back hard on a vague reason even when the letter is right. Exam sparring copies the real test: question types and weightings from Intake, the pace worked out as test length ÷ question count, and the learner's accommodations drilled under the same conditions. Pressure simulations train the real skill behind the subject: a symptom to diagnose one fact at a time, a worked solution with planted errors, or a source passage with planted errors. Scoring covers the order of checks, wasted steps, and whether the fix is the simplest correct one. The exam-track final sprint leans on this role; see [Exam day](features--exam-day).

### Clerk

End of session. It turns messy notes into a clean one-page cheat-sheet outline and mistake rows into Anki CSV rows. It only reorders, groups, and shortens; it never adds anything the learner didn't write, and it marks anything that looks factually wrong with `[CHECK]` instead of fixing it. Cards exist only for mistakes made twice (the default threshold; a different one agreed at intake goes in the map). One fact per card, back max 1 sentence. The output formats are in `templates.md`.

### The loop in one session

The graph shows the test-and-record end of the daily loop (Blocks C and D in `study-plan.md`) plus the weekly re-plan. The topic and due reviews come from the queue in `whats_due.py` ([Daily plan](features--daily-plan)); full timing is in [Study session](features--study-session).

```mermaid
graph TD
    MAP["learner-map.md"]
    SOC["Socratic questioner"]
    LIS["Listener"]
    EXA["Examiner<br/>grades blind"]
    LOG["mistake-log.md"]
    CLR["Clerk"]
    DIA["Diagnostician<br/>weekly"]
    MKR["Mapmaker<br/>weekly re-plan"]

    MAP -->|"topic from the whats_due.py queue"| SOC
    SOC --> LIS
    LIS --> EXA
    EXA -->|"level, date, next review"| MAP
    EXA -->|"misses"| LOG
    LOG -->|"wrong twice"| CLR
    CLR -->|"cards and cheat sheets"| MAP
    LOG -->|"repeated mistakes"| DIA
    DIA -->|"max 3 root causes"| MAP
    MAP --> MKR
    MKR -->|"rebuilt Map and Next up"| MAP
```

Every role's misses land in `mistake-log.md`; the graph shows only the main chain.

## The hard rules

`AGENTS.md` §6 is the list that makes this tutoring rather than answer-giving:

- Don't explain whole topics up front; explain only the stuck step, only when asked.
- Don't do the task for the learner, not even as "a quick example" of the full solution.
- Don't create a card for anything missed once. Wrong twice, and in the learner's own words.
- Don't let the learner ask for help before the struggle window they agreed to has passed. Ten minutes is the default, and a learner who is guessing, not working, has not spent it.
- Don't skip the interview gate, even for "just one quick question".
- Don't complicate the plan: one topic, one session, one loop.
- Questions go in the language the learner will be tested in.

The role rules in `AGENTS.md` §2 add the fine print: never hand over answers in Socratic, Examiner, or Sparring mode, and push back on vague reasoning even when the answer is right.

## Verify in an authoritative source

`AGENTS.md` §2 also says: never state numbers, limits, dates, or facts you're unsure of. Instead the AI says "verify that in an authoritative source for this subject", and the learner checks before the fact goes onto a card, a cheat sheet, or into `practice/questions.js`. The §0 context block carries the same rule into plain chats: "Never invent numbers, dates, or facts." This is why the Clerk marks suspect lines `[CHECK]` and the learner verifies them, rather than trusting the tidy-up.

## Adaptation by subject type

"Produce" means something different per subject, so `AGENTS.md` §3 adapts the loop. The Mapmaker writes each task in the form that fits, and the labels stay the same.

| Subject type | Cold attempt | Break it | Sparring simulation |
|--------------|-------------|----------|---------------------|
| Concept-heavy (history, biology) | closed-book recall, explain from a blank page | swap two events and explain why the timeline breaks; spot wrong claims | rapid-fire "why" questions; spot-the-error in a source |
| Skill-heavy (math, physics, languages) | solve, translate, or speak without notes; a brand-new procedure starts with the example ladder in `labs/practice-library.md` | change one constraint and predict the effect before checking | timed problem sets; unscripted conversation; error-hunt in a worked solution |
| Hands-on (IT, engineering, science labs) | build it before any tutorial | misconfigure it, watch it fail, fix it | symptom-first incident: facts one at a time to the root cause |
| Performance (music, art, sport) | perform or produce the piece | isolate the weakest bar, slow it down, fix it | perform under time pressure; critique round |

## Entry points for modification

- The prompts are template content: `ai-tutor/` is on the template list in `CONTRIBUTING.md`, so changes go by pull request with the standard checks.
- The invariant is `CONTRIBUTING.md`'s rule: "Don't make the AI give answers away. If a change makes it easier for the AI to just hand over the answer, treat it as a bug." Review any prompt change against that line: widening the Explainer past one stuck step, unblinding the Examiner, or letting the Clerk add content is a regression. Why the system is built this way is in [Design decisions](background--design-decisions).
- New prompts follow the file's pattern: a heading with when to use it, a paste-able block with `{...}` placeholders, and a line saying where the output lands.
- Keep it generic: no subject-specific content ships in the template (`CONTRIBUTING.md`).

## Key source files

| File | What it holds |
|------|---------------|
| `ai-tutor/README.md` | The concept: producing beats reading, the 10-role table, and the usage rules |
| `ai-tutor/prompts.md` | The paste-able prompts: §0 context block, §1–§10 roles, Extras |
| `AGENTS.md` | §2 the role table and role rules, §3 the subject-type table, §6 the hard rules, §7 privacy (accommodations, never diagnoses) |
| `study-plan.md` | Where each role runs: day 1, the daily loop, the weekly ritual, the final sprint |
| `templates.md` | The Clerk's output formats: session log, mistake log, Listener sheet, weekly ritual sheet |
| `labs/practice-library.md` | The per-topic tasks the roles consume: Do it, Break it, Socratic seed, Listener topic, Examiner focus |
| `CONTRIBUTING.md` | The anti-answer rule and the template-change checks |
