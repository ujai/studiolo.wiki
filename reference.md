# Reference

The schemas of every data file in Studiolo, the knobs that change how it behaves, and the rules for adding dependencies. `learner-map.md` is the source of truth for study content; the other formats either derive from it or feed back into it. How the pieces connect at runtime is in [Architecture](overview--architecture).

- [Data models](reference--data-models): field-by-field schemas for `learner-map.md`, `practice/questions.js`, `practice/topics.js`, the browser store, the Anki CSVs, and `mistake-log.md`, accurate to the code that parses them.
- [Configuration](reference--configuration): every knob in one place, meaning the CLI flags of `whats_due.py`, `generate_topics.py`, and `import_anki.py`, the spacing constants in the code, the thresholds a learner sets at intake, the localStorage key scheme, and the default paths.
- [Dependencies](reference--dependencies): the stdlib-only policy, what each script actually imports, the practice app's zero-library setup, the pinned CI actions, and the data dependencies between repo files.

The feature pages that use these formats day to day are [Daily plan](features--daily-plan), [Question bank](features--practice-app--question-bank), [Spaced review and storage](features--practice-app--spaced-review-and-storage), and [Anki sync](features--anki-sync). Why the formats look the way they do is in [Design decisions](background--design-decisions).
