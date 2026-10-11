# Testing

Studiolo is checked three ways: a Python unit suite, two `--check` gates over the map and the file generated from it, and a manual click-through of the practice app. This page covers what each check pins, how to run them, and how to add a test.

## What CI runs

`.github/workflows/checks.yml` runs on every pull request and every push to `main`, on Python 3.9 and 3.13. The three steps are:

```bash
python3 -m unittest discover -s tests -v
python3 whats_due.py --check
python3 generate_topics.py --check
```

Run the same commands from the repo root before you open a pull request (`CONTRIBUTING.md`). Changes reach `main` only through a pull request, so a red check blocks the merge.

## The Python suite

`tests/` holds one file per tool and uses only `unittest` and the standard library. The suite imports the tools as modules (`import whats_due as q`), so the functions under test are the ones the CLI uses.

### `tests/test_queue.py`

Imports `whats_due as q`. A `topic()` helper builds a Map row as a dict, and the CLI tests write a fake `learner-map.md` into a `tempfile.TemporaryDirectory()` and call `q.main(["--file", str(path)])` directly.

| Test case | What it pins |
|---|---|
| `test_escaped_pipes_and_backslashes` | `q.cells` splits a Markdown row without treating `\|` as a separator and preserves backslashes. |
| `test_map_section_only_and_legacy_rows` | `q.parse_map` reads only the `## Map` section, and an 8-column row (no Times reviewed column) still parses, with `reviews` 0. |
| `test_invalid_levels_and_review_counts` | A non-integer Level raises `ValueError` during parse; `validate_map` flags level 6. |
| `test_missing_duplicate_cycle_and_date` | `validate_map` reports duplicate IDs, a dependency cycle, a missing dependency, and the impossible date `2026-02-30`, all in one call. |
| `test_ties_use_queue_but_not_blocked_dependencies` | `suggest` ranks by level, breaks ties by map order, and skips a topic whose dependency is below level 3. |
| `test_mastery_checks_blocked_topics_too` | `build_queue` reports `mastered: False` while any topic is below level 4, even one blocked by a missing dependency. |
| `test_due_dates_and_fix_drills` | `due` contains only rows with `next_review` on or before today; `fixes` keeps root causes whose Fixed column is not `yes`. |
| `test_review_ladder_and_drop` | `next_review`: a same-level pass moves one rung (+7 at count 2); a level drop resets to count 1 and +1 day; level 3 tops out at +14, level 4 at +30, level 5 at +60. |
| `test_rung_days_caps_by_level` | `rung_days` caps the ladder by level: +14 below level 4, +30 at level 4, +60 at level 5. |
| `test_parse_and_validate_review_history` | History rows parse (blank row skipped), and validation flags an invalid date, an unknown topic, a level outside 0-5, and a result other than `pass`/`drop`. |
| `test_main_caps_backlog_and_reports_pass_rate` | `main` prints `Due reviews (5)`, shows only three rows (`if it holds` appears three times), adds `+2 more waiting` and `first in line tomorrow`, and reports the 30-day pass rate. |
| `test_check_does_not_require_intake_and_study_stops` | `--check` exits 0 and prints `Map valid` even with `Status: not done`; a plain run prints the intake gate and no `Suggested main session`. |

### `tests/test_anki.py`

Imports `import_anki as a`. It defines a fake `Note` and `Collection` (with `SimpleNamespace` for `models`, `tags`, and `decks`) so planning can be tested without Anki installed. The `csv()` helper writes a temp CSV fixture and registers its cleanup with `addCleanup`.

| Test case | What it pins |
|---|---|
| `test_header_words_are_real_cards` | The `#Front,Back,Tags` header is skipped only as the first row; a row whose front is literally `Front` is a real card. |
| `test_reject_duplicate_and_malformed_cards` | Five columns, a duplicate front, a duplicate stable ID, and an ID with bad characters all raise `ValueError`. |
| `test_prune_preserves_unmanaged_and_other_models` | `plan_deck` removes only managed stale notes and leaves the collection untouched; `apply_plan` does the removal. |
| `test_stable_id_rewording_updates_same_note` | A reworded card keeps its stable ID, updates the same note, adds no duplicate, and keeps the learner's own tags. |
| `test_hand_made_note_matched_by_front_is_never_pruned` | A hand-made note matched by front is updated but never gets `studiolo-managed`, so a later prune leaves it alone. |
| `test_planning_is_nonmutating_and_missing_model_fails` | Planning changes nothing on the notes; a missing note type raises `ValueError`. |
| `test_identity_conflicts_rejected` | A stable ID and a front that match different notes raise `ValueError`. |
| `test_prune_requires_explicit_confirmation` | `a.main(["--prune"])` exits with code 2. |
| `test_starter_deck_parses_into_three_columns` | Reads the checked-in `anki/starter-deck.csv`: 13 cards, each tag `studyskills` or `studiolo`, empty stable ID. Adding or removing a starter card fails this test. |
| `test_sqlite_snapshot_includes_wal_data` | `snapshot_collection` copies committed WAL data, which a plain file copy would miss. |

### `tests/test_topics.py`

Imports `generate_topics as t`. Two maps live at module level as strings: `MAP` (three valid topics) and `BROKEN` (a topic depending on `9.9`). A `run()` helper redirects stdout and stderr into a `StringIO` and returns `(exit code, output)`.

| Test case | What it pins |
|---|---|
| `test_metadata_strips_demo_marker_and_groups_areas` | `metadata` strips `*(starter demo)*` from names and builds one area per ID prefix, with tags `area1`, `area2`. |
| `test_render_is_a_plain_script_with_a_do_not_edit_header` | Output starts with `// Generated from learner-map.md`, sets `window.STUDIOLO_TOPICS = {`, and carries no demo marker. |
| `test_metadata_rejects_a_map_with_broken_dependencies` | A broken dependency and a file with no Map table both raise `ValueError`. |
| `test_cli_writes_then_detects_stale_output` | `--file`/`--output` writes the file, `--check` passes on a fresh write, and a hand-edited output exits 1 with `stale` in the message. |
| `test_cli_check_fails_when_output_is_missing` | A missing output file also exits 1 with `stale`. |
| `test_cli_reports_a_broken_map_instead_of_crashing` | A broken map exits 1 with an `ERROR` line instead of a traceback. |
| `test_checked_in_metadata_is_current` | Runs `--check` with no arguments against the real `learner-map.md` and `practice/topics.js`. |

That last case is the one that catches a committed drift between the map and the generated file.

## The two --check gates

`python3 whats_due.py --check` parses `learner-map.md` and runs every map rule: unique IDs, levels 0-5, real dates, known dependencies, no cycles, and valid review-history rows. It prints `Map valid: N topics, M review-history rows.` on success. It does not require a finished Intake, so a template copy passes.

`python3 generate_topics.py --check` re-renders `practice/topics.js` in memory and compares it with the file on disk. Any difference, or a missing file, fails with `ERROR: Topic metadata is stale. Run python3 generate_topics.py.`

Generated-file drift fails CI because `practice/topics.js` is built from `learner-map.md`. Edit the map, forget to regenerate, and the app serves stale topic names. Run `python3 generate_topics.py` and commit both files (`AGENTS.md` §4).

## The app click-through

The practice app has no test runner by design. Its real test is opening `practice/index.html` straight from the file system, with no server and no build, then clicking every tab: Exam sprint, Spaced review, Pair picker, Visual drills, Flashcard blitz, and Progress & export.

A clean run looks like this:

- The browser console stays empty. Errors there mean a broken script, not a broken question.
- The notice area at the top of the page stays empty; validation problems would be listed there.
- Progress & export shows per-topic accuracy and a working Export section.

Validation problems do not fail silently: `practice/core.js` checks the bank on load and `practice/app.js` lists the result in `#notices` as `questions.js has N problems.` plus the first 12 messages. Fix those before trusting any score.

The check is manual because the app is static and dependency-free. Answers from the click-through stay in that browser; Progress & export → Reset all progress clears them.

## What stands in for JS unit tests

The no-dependency rule in `CONTRIBUTING.md` rules out a JS test framework: no `npm`, no bundler, no server, and it has to run from `file://` on a school laptop. Three things carry the weight instead.

- `practice/core.js` holds no DOM code, as its header and `practice/README.md` state. Every helper there (dates, option letters, the content validator, `scheduleFromAttempts`, `validateStore`) is pure, so a reviewer can follow it and a contributor can exercise it from a console without loading the page.
- `python3 generate_topics.py --check` pins the app's one generated file, `practice/topics.js`.
- `validateContent` in `practice/core.js` is a runtime test of the bank. It runs on every page load and reports invalid IDs, unknown topics, missing provenance, bad options and answers, and malformed diagram geometry.

## Adding tests

Follow the patterns already in `tests/`.

- **Fake maps as strings.** `tests/test_topics.py` keeps `MAP` and `BROKEN` at module level and passes them to `t.metadata(...)` or `t.render(...)`. For the CLI, write the string to a temp file and pass `--file` and `--output` (see `test_cli_writes_then_detects_stale_output`).
- **A fake map for the queue.** `tests/test_queue.py` builds rows with `topic()` and calls `q.main(["--file", str(path)])` on a temp map, capturing output with `contextlib.redirect_stdout` (see `test_main_caps_backlog_and_reports_pass_rate`).
- **Temp CSV fixtures.** `tests/test_anki.py` writes CSV text into a `tempfile.TemporaryDirectory()`, registers cleanup with `addCleanup`, then tests `a.read_cards`, `a.plan_deck`, and `a.apply_plan`.
- **A fake collection.** `Collection` and `Note` in `tests/test_anki.py` record what a real collection would do (`added`, `updated`, `removed`), so planning can be asserted without touching one.

## Python versions

CI runs the suite on Python 3.9, the floor the README promises, and on 3.13. Both must pass. A newer syntax or a standard-library call added after 3.9 fails the 3.9 job. Prefer the standard library over anything you would have to install.

## Related pages

- [How to contribute](how-to-contribute)
- [Tooling](how-to-contribute--tooling)
- [Configuration](reference--configuration) for the CLI flags
- [Practice app](features--practice-app) for the app
- [Question bank](features--practice-app--question-bank) for the bank format
- [Pitfalls](background--pitfalls) for design-level traps
