# By the numbers

Data collected on 2026-10-11, from the checked-out `main` branch.

Studiolo is small by design: a Markdown study template with three stdlib-only Python tools and a static JavaScript practice app that runs without a build step. Everything below is measured, not estimated. There is a single "package" here, the repository itself. No workspaces, no monorepo layout.

## Size

Lines of code by language, counting every tracked text file except the screenshot PNG:

| Language | Files | Lines |
| --- | --- | --- |
| Markdown | 21 | 2,095 |
| JavaScript | 10 | 1,451 |
| Python | 6 | 1,070 |
| YAML | 5 | 137 |
| CSS | 1 | 102 |
| HTML | 1 | 45 |
| CSV | 1 | 14 |
| **Total (text)** | **45** | **4,941** |

```mermaid
xychart-beta horizontal
    title "Lines of code by language"
    x-axis ["Markdown", "JavaScript", "Python", "YAML", "CSS", "HTML", "CSV"]
    y-axis "Lines" 0 --> 2200
    bar [2095, 1451, 1070, 137, 102, 45, 14]
```

Markdown is the largest language because the protocol files (`learner-map.md`, `mistake-log.md`, `study-plan.md`, `ai-tutor/prompts.md`) carry the system's logic. The JavaScript is almost entirely the practice app under `practice/`.

Files by type:

| Type | Count |
| --- | --- |
| Source (Python, JS, HTML, CSS) | 18 |
| Tests (Python, inside `tests/`) | 3 |
| Config (workflow YAML, `.gitignore`) | 6 |
| Docs (Markdown, CSV, PNG, LICENSE) | 24 |
| **Unique files** | **48** |

The three test files are also Python source, so the type counts overlap; the unique total is 48 files (47 text files plus `docs/screenshot-drill.png`). One package, at the repository root.

## Activity

The whole history is two days. All 25 commits landed on 2026-10-08 and 2026-10-09.

| Date | Commits |
| --- | --- |
| 2026-10-08 | 10 |
| 2026-10-09 | 15 |
| **Total** | **25** |

The repository is two days old as of the collection date, so read these as a snapshot of a burst of setup work, not a trend. See [Lore](lore) for what happened across those two days.

Most changed files over the full history, by churn count:

| File | Changes |
| --- | --- |
| `README.md` | 8 |
| `CONTRIBUTING.md` | 7 |
| `AGENTS.md` | 6 |
| `learner-map.md` | 6 |
| `study-plan.md` | 5 |
| `anki/README.md` | 5 |
| `ai-tutor/prompts.md` | 4 |
| `ai-tutor/README.md` | 4 |
| `.github/workflows/checks.yml` | 4 |
| `whats_due.py` | 3 |

Churn by top-level area, same method:

| Area | Changes |
| --- | --- |
| Repository root | 58 |
| `practice/` | 21 |
| `anki/` | 9 |
| `.github/` | 9 |
| `ai-tutor/` | 8 |
| `tests/` | 6 |
| `docs/` | 5 |
| `labs/` | 3 |
| `cheatsheets/` | 2 |

The root dominates because the protocol files the tutor reads live there. `practice/` is second, which fits a two-day build-out of the app.

## Bot-attributed commits

Two of the 25 commits are authored by `dependabot[bot]`, both version bumps of GitHub Actions. That is 8 percent of commits. A scan of every commit body found zero `Co-authored-by` trailers, so no other commit is bot-attributed.

This is a lower bound on AI-assisted work. Inline AI tools, editors, and chat assistants leave no trace in git history, so the real figure is likely higher and cannot be measured from commits alone. The number here counts only what the log shows.

## Complexity

Average file size by directory, in lines per file:

| Directory | Files | Lines | Lines per file |
| --- | --- | --- | --- |
| `ai-tutor/` | 2 | 400 | 200 |
| Root Python tools | 3 | 706 | 235 |
| `practice/` | 13 | 1,650 | 127 |
| `tests/` | 3 | 364 | 121 |

Largest source files:

| File | Lines |
| --- | --- |
| `whats_due.py` | 389 |
| `import_anki.py` | 267 |
| `practice/review.js` | 200 |
| `practice/drills.js` | 196 |
| `practice/app.js` | 186 |
| `practice/ui.js` | 182 |
| `practice/questions.js` | 161 |
| `practice/flash.js` | 141 |
| `practice/storage.js` | 140 |
| `tests/test_anki.py` | 137 |

No source file reaches 400 lines. The heavy lifting is spread across many medium files rather than concentrated in one.

### Dependency chains

The Python side is shallow. `whats_due.py` imports only the standard library (`argparse`, `datetime`, `re`, `sys`, `pathlib`). `generate_topics.py` imports the standard library plus `parse_map` and `validate_map` from `whats_due`, the deepest chain at two hops. `import_anki.py` imports the standard library and pulls in the optional `anki.collection` package at runtime only, failing with a message if it is missing. See [Reference](reference--dependencies) for the full picture.

The practice app has no imports at all. Its ten scripts are classic `<script>` tags loaded in the order fixed by `practice/index.html`:

```
topics.js -> questions.js -> core.js -> storage.js -> ui.js
          -> drills.js -> review.js -> visual.js -> flash.js -> app.js
```

That load order is the app's dependency graph. Early files define the globals later files read. `practice/ui.js` depends on `practice/core.js`, `practice/storage.js`, `practice/questions.js`, and `practice/topics.js` being present first; the tab files depend on `practice/ui.js` for the shared `renderers` object and its helpers.

Exported symbols per file, counting the globals each file actually creates:

| File | Symbol | Roughly |
| --- | --- | --- |
| `practice/core.js` | `window.StudioloCore` | 10 methods |
| `practice/storage.js` | `window.StudioloStorage` | 8 methods |
| `practice/questions.js` | `window.PRACTICE_DATA` | 17 items across 4 arrays |
| `practice/topics.js` | `window.STUDIOLO_TOPICS` | 2 topics, 1 area |
| `practice/ui.js` | `renderers` object | shared helpers |
| `practice/drills.js` | adds to `renderers` | 2 tab entries (`sprint`, `picker`) |
| `practice/review.js` | adds to `renderers` | 1 tab entry (`review`) |
| `practice/visual.js` | adds to `renderers` | 1 tab entry (`visual`) |
| `practice/flash.js` | adds to `renderers` | 1 tab entry (`flash`) |
| `practice/app.js` | adds to `renderers` | 1 tab entry (`progress`) |

`StudioloCore` carries the validation and scheduling logic. `StudioloStorage` handles persistence, export, and backup. `practice/questions.js` holds 8 scenarios, 6 pairs, 2 orders, and 1 diagram. The six tab renderers are attached one or two per file, so no single file owns the UI. [Architecture](overview--architecture) maps how these pieces fit together.

## How these were computed

- **Lines by language**: `find` over the repo excluding `.git`, `__pycache__`, and `droid-wiki`, then `wc -l` grouped by extension. The PNG is excluded from line counts because binary bytes inflate `wc`; the 4,941 text total excludes it.
- **Files by type**: the same `find` output counted by extension and grouped into source, test, config, and docs.
- **Commits per day**: `git log --format=%ad --date=short | sort | uniq -c`.
- **Churn**: `git log --name-only --format= | sort | uniq -c`, top rows for files and a filename-prefix split for directories.
- **Bot commits**: `git log --format='%an' | sort | uniq -c` for authorship, plus a grep for `Co-authored-by` across all commit bodies.
- **Lines per directory**: `wc -l` per directory divided by file count.
- **Load order**: read directly from the `<script>` tags in `practice/index.html`.
- **Exported symbols**: read from the `window.*` assignments and the `renderers` entries in each `practice/*.js` file.
