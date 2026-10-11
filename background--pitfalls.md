# Pitfalls

Studiolo warns about a short list of traps, mostly in `README.md`, `AGENTS.md`, and the READMEs under `practice/` and `anki/`. Each entry below gives the trap, the fix, and the page that documents it. Most are about losing something: learner data, review history, or progress stuck in one browser.

## Learner data in git is forever

Your copy holds levels, weak areas, and mistakes. If you make it public, or fork it somewhere public, that data is public. Deleting the rows later does not help: `README.md` says "Git keeps every old version, so deleting your rows later doesn't remove them from the history," and adds that commit names and emails are public too. `SECURITY.md` lists "Your own study data being public" as a privacy mistake rather than a vulnerability, so there is no maintainer-side fix.

**Fix:** publish a copy only while the learner files are still blank, or if they were never committed. Use **Use this template** and pick Private; `README.md` warns that "a fork of a public repo is always public."

**Where:** `README.md` (Getting started, FAQ), `AGENTS.md` §7, `SECURITY.md`. See [Security](security) for the same rules seen as a trust boundary.

## Anything you paste into an AI chat leaves your machine

`README.md`: "Anything you paste into an AI chat goes to that AI company." `AGENTS.md` §7 spells out the consequence: that company's training and history settings decide what happens next.

**Fix:** paste only what a tutor would need, the way you would hand a tutor a note rather than your whole file. Keep the learner map, mistake log, and tracker out of chats and out of any public place.

**Where:** `README.md` FAQ, `AGENTS.md` §7.

## `practice/questions.js` is code, not data

`practice/index.html` loads the bank with `<script src>`, so everything in it runs on the learner's machine with the app's reach, including saved progress. `SECURITY.md` puts "anything that can run code or leak data through the practice app, including through a question bank (`practice/questions.js`) or a CSV deck you load" in scope for security reports.

**Fix:** write your own bank, or read one closely before you use it, and never load a file a stranger sent you. The originality rule in `AGENTS.md` §4 also forbids copying real exam questions from NDA-protected, copyrighted, or paywalled banks, even if the learner pastes them in.

**Where:** `practice/README.md` (Rules), `SECURITY.md`, `AGENTS.md` §4. See [Question bank](features--practice-app--question-bank).

## Anki prune deletes review history

Pruning removes notes, and Anki's review history for those cards goes with them. `import_anki.py` refuses to prune on its own and exits with "--prune deletes review history. Preview with --dry-run, then add --confirm-prune."

**Fix:** preview with `--prune --dry-run`, then run `--prune --confirm-prune`. Only notes the script created (tagged `studiolo-managed`) can be deleted, so cards you made yourself or imported through Anki's File → Import are safe. Every real write saves `studiolo-backup-<timestamp>.anki2` first. Keep Anki closed while the script runs.

**Where:** `anki/README.md`, `import_anki.py`. See [Anki sync](features--anki-sync).

## Stale `practice/topics.js`

Edit the map, forget to regenerate, and the app still offers the old topics. `practice/core.js` then reports a question whose topic is "absent from learner-map.md."

**Fix:** run `python3 generate_topics.py` after every map edit, then `python3 generate_topics.py --check`. Never edit the generated file by hand.

**Where:** `CONTRIBUTING.md` (checks before a PR), `generate_topics.py`, `practice/README.md`.

## Progress lives in one browser, on one device

The app saves to localStorage. `practice/README.md`: "Each open browser tab saves to its own localStorage key, and they're merged when the app reads them." `README.md` adds: "The practice app saves progress in the browser you use, on that device only." Clearing site data, switching browsers, or switching machines loses it.

**Fix:** use **Progress & export → Download backup**, keep the file private, and restore it on the other device. Export the app's misses into the mistake log as part of the session wrap-up too, as `AGENTS.md` §1 asks, so nothing sits only in a browser. **Reset all progress** clears the browser copy.

**Where:** `practice/README.md`, `practice/storage.js`, `README.md` FAQ, `AGENTS.md` §1.

## `needs-check` facts can reach the screen

An item with `status: "needs-check"` still loads. `practice/core.js` adds a warning, and the app shows it, but the question looks like any other. `AGENTS.md` §4 says never to write `"verified"` for a fact you did not check in an authoritative source.

**Fix:** check the fact against an authoritative source before it goes into notes, a cheat sheet, or a card. `study-plan.md` states the rule for the app: if something is marked `needs-check`, that fact has not been verified yet.

**Where:** `practice/README.md`, `practice/core.js`, `AGENTS.md` §4, `study-plan.md`.

## The interview gate blocks study on purpose

While `learner-map.md` → Intake says `Status: not done`, `whats_due.py` prints the intake notice and returns without a queue. That is the design, not a broken script or an empty map: `AGENTS.md` §0 says not to quiz, explain, or plan before the Interviewer has run.

**Fix:** run the Interviewer (`ai-tutor/prompts.md` §1). It writes the 12-line summary into Intake and sets `Status: done (YYYY-MM-DD)`. Working on the template itself is the exception; `learner-map.md` says to leave the Intake empty in that case.

**Where:** `AGENTS.md` §0, `whats_due.py`, `learner-map.md`.

## Accommodations, never diagnoses

A tutor needs the exam condition, not the reason for it, and the repo must not store the reason. `AGENTS.md` §7: "If the learner mentions a diagnosis, a condition, or medical details, leave them out of `learner-map.md`, the logs, and commits. The map needs the exam condition, not the reason, so don't ask for one." The Intake field in `learner-map.md` says the same and ends with "No diagnosis or medical details".

**Fix:** record only the condition (extra time, a screen reader, large print, a separate room) and how far ahead it has to be booked. Do not ask why. Under 18, keep a parent, guardian, or teacher in the loop.

**Where:** `AGENTS.md` §7, `learner-map.md` (Intake), `README.md` FAQ.

## School rules come first

Pasting schoolwork into a chat may break a school policy, and nothing in the repo can check that for you. `README.md`: "If you're studying for school, your school's rules come first. Ask a teacher, parent, or guardian before you paste schoolwork into a chat." `AGENTS.md` §7 adds that a school policy forbidding it wins.

**Fix:** check the policy before any schoolwork goes into a chat. For a class rollout, check the rules on student data and AI tools, and get sign-off from whoever owns them; `AGENTS.md` §7 notes those rules differ between schools and countries, and that each student's work stays in their own private copy.

**Where:** `AGENTS.md` §7, `README.md` FAQ.
