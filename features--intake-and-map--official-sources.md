# Official source verification
Active contributors: ujai

When study follows a defined or periodically updated scope, the tutor has to confirm the current official requirements before it builds anything. `AGENTS.md` §0 sets out the rule, and `learner-map.md` → Intake stores the result: the authority, the document, its version, its applicable date, and the date it was checked. The rest of the map, the practice tasks, and the question bank inherit that source.

## When it applies

The protocol applies to any study tied to a defined or periodically updated scope. `AGENTS.md` §0 names four examples: a school curriculum, a professional certification, a licensing or standardized exam, and a versioned technical specification.

It does not apply in two other cases:

- **General, non-aligned study.** If the learner wants to study a subject without following an official scope, Intake records `not applicable (general study)` and the plan proceeds without claiming alignment to a current scope.
- **Template maintenance.** Work on the repo itself (reviews, fixes, docs, tests) is not a study session. The maintenance workflow never runs the Interviewer and never touches learner records.

## What to establish first

Before building an aligned map, establish:

- jurisdiction,
- issuing authority,
- grade or qualification,
- exam code or version,
- target exam date, when applicable.

Those answers decide which document is the right one. A syllabus for a different jurisdiction or a later exam version is not a substitute.

## The lookup duty

The tutor actively looks up the latest official requirements that will apply to the learner's target date, using available web search or browsing tools. When it can, it goes to the organization that owns the curriculum, certification, or exam. The rule gives two examples: official KPM sources for Malaysian school curricula, and the certifying body's official exam guide and exam page for a professional certification. Announced transitions and future effective dates are checked when they are relevant, since the applicable version can turn over before the target date.

Verification means the official document itself. AI memory, search-result snippets, and third-party summaries do not count.

What gets recorded in Intake, under **Official requirements source**: authority, document title, exam code/version or academic year, official URL, applicable or effective date, and the date checked. With that in place, the status becomes `official source verified (applicable version)`.

## How I'm tested, and what it shapes

When the official source defines the exam format, the same section of Intake records it under **How I'm tested**: question types, number of questions, duration, pass mark, and published topic or domain weightings. Exam language and regional variant go in their own field, and accessibility accommodations go in another, with the lead time each needs. Accommodations are exam conditions only (extra time, a screen reader, large print, a separate room, how far ahead they must be booked). Never a diagnosis or medical detail. `AGENTS.md` §7 holds that rule, and [Security](security) covers the rest of the data boundaries.

Practice is shaped from these facts:

- Study time is weighted toward the officially weighted areas, and a heavily weighted weak area jumps the queue.
- Sparring drills run in the real format and timing, at the pace of test length divided by question count (`ai-tutor/prompts.md` §9).
- Every question is written in the exam language.
- Practice runs under the same accommodation conditions the exam will provide.

Questions in the practice app carry provenance, with the source that backs each answer key. See [Question bank](features--practice-app--question-bank).

## Source statuses

The **Source status** field in Intake holds one of seven values. The state machine below shows how a status changes.

```mermaid
stateDiagram-v2
    state "not checked" as not_checked
    state "official source verified (applicable version)" as verified
    state "learner-provided (currentness unverified)" as learner_provided
    state "conflicting sources, awaiting clarification" as conflicting
    state "unable to verify, awaiting learner source" as unverified
    state "recheck required" as recheck
    state "not applicable (general study)" as general

    [*] --> not_checked
    not_checked --> verified: official document and its applicable version verified
    not_checked --> unverified: lookup attempted, source not verified
    not_checked --> conflicting: official-looking sources conflict
    not_checked --> general: learner wants general study
    unverified --> learner_provided: learner supplies an official document
    learner_provided --> verified: tutor independently verifies currentness
    conflicting --> verified: learner says which document applies
    verified --> recheck: a due recheck cannot be completed
    recheck --> verified: source verified again
    recheck --> learner_provided: learner provides the official material
    verified --> verified: recheck at a trigger, update the checked date and status
```

| Status | Set when | What happens in that state |
|--------|----------|----------------------------|
| `not checked` | The template default, before any lookup. | The gate is still in progress; build nothing aligned. |
| `official source verified (applicable version)` | The official document and its applicable version/date are verified. | The map, tasks, and questions may claim alignment to that version. |
| `learner-provided (currentness unverified)` | The learner supplies the syllabus, exam guide, textbook, or course outline after a failed lookup. | It may be the study baseline, but the tutor must say the currentness could not be confirmed. |
| `conflicting sources, awaiting clarification` | Official-looking sources conflict and precedence is not clear. | Both sources are recorded, the learner is told exactly what conflicts and asked which applies. Study only the parts the sources agree on, marked provisional, and claim no alignment to one version. |
| `unable to verify, awaiting learner source` | Browsing is unavailable, or a reasonable search cannot verify the current applicable source. | The tutor says what could not be verified and asks for the official syllabus, exam guide/blueprint, current textbook/course outline, or version-specific documentation. No Intake done, no aligned map, tasks, or questions until a source arrives. The rest of the interview may continue while waiting. |
| `recheck required` | A due recheck could not be completed. | The tutor says what remains unverified and creates no new exam-aligned material until the source is verified or the learner supplies the relevant official material. |
| `not applicable (general study)` | The learner explicitly wants general, non-aligned study. | The plan proceeds without claiming alignment to a current official scope. |

The lookup request comes only after the tutor has tried. Asking the learner for the syllabus without attempting a search first is not the protocol.

## Conflict precedence

When official-looking sources disagree, nothing gets picked silently. Precedence runs in this order:

1. The document issued by the authority that owns the requirement.
2. Among that authority's documents, the one matching the learner's exact exam code or version, jurisdiction, and target date.
3. A specific syllabus or blueprint beats a general overview page.

If precedence is still unclear, both sources go into Intake, the status becomes `conflicting sources, awaiting clarification`, and the learner is asked which document applies. Their teacher or exam provider can settle it.

## Rechecks

A recheck compares the source's version and effective date with the requirements for the target date, then updates the checked date and status. If the requirements changed, the tutor compares them against the map, the practice tasks, and the question bank, revises the affected material, and never presents stale material as aligned to the new scope.

Rechecks are triggered by:

- a change to the learner's target exam date, including a new retake date,
- a change to the exam code, version, or jurisdiction,
- an announcement from the authority,
- the 30-day and 7-day exam countdown checkpoints in [Exam day](features--exam-day).

A booked retake is a new target date. The applicable version can change between attempts, since exams get retired or replaced, so the requirements for the new date are checked again and the countdown checkpoints are re-armed (`exam-day.md` → "If you need a retake").

If a due recheck cannot be completed, the status becomes `recheck required`, the learner is told what remains unverified, and no new exam-aligned material is created until the source is verified or the learner provides the relevant official material.

## Related pages

- [Intake and the learner map](features--intake-and-map) for the Intake fields that store the source.
- [Study session](features--study-session) for the Day 1 order and the daily loop.
- [Tutor roles](features--tutor-roles) for the Interviewer and Mapmaker prompts.
- [Exam day](features--exam-day) for the countdown checkpoints and retakes.

## Key source files

| File | What it holds |
|------|---------------|
| `AGENTS.md` §0 | The whole protocol: lookup duty, what to record, statuses, conflicts, rechecks, retakes. |
| `AGENTS.md` §7 | Accommodations, not diagnoses, plus the other privacy boundaries. |
| `learner-map.md` | Intake fields for the source, source status, "How I'm tested", exam language, accommodations. |
| `ai-tutor/prompts.md` §0, §1, §2 | The context block's study-scope check, and the Interviewer and Mapmaker prompts that repeat the rule. |
| `exam-day.md` | The 30-day and 7-day syllabus checks, the retake section, and the accommodation booking step. |
| `practice/questions.js` | The question bank written from the verified syllabus, with provenance per item. |
