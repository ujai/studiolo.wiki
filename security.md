# Security

Studiolo is a personal study repo, not a service. Nothing in it makes a network call, so there is no network attack surface; the real risks are privacy leaks, untrusted content, and data loss. This page maps where learner data lives, which files can run code, and how to report a problem.

## Threat model

The repo holds a learner's personal data by design: levels, weaknesses, and mistakes in `learner-map.md`, `mistake-log.md`, and `daily-tracker.md`. The users are learners and teachers, often non-developers and sometimes minors, and the main editor is an AI agent following `AGENTS.md`. Nothing listens on a port. What can go wrong is that study data becomes public, that a file you load turns out to be code you shouldn't trust, or that a tool touches data it didn't mean to. Every rule and rail below targets one of those three.

The four places data lives, and the only ways it leaves the device:

```mermaid
flowchart TD
    subgraph device["Your device: nothing leaves it on its own"]
        repo["Private git repo"]
        store["Browser localStorage"]
        anki["Anki collection"]
    end
    repo -->|"CSV decks sync in, backup written first"| anki
    repo -->|"you push"| remote["Your private repo on GitHub"]
    repo -->|"you paste"| chat["AI chat or agent: that company now has the text"]
    store -->|"you export"| backup["Backup file, keep it private"]
```

The repo node is `learner-map.md`, `mistake-log.md`, `daily-tracker.md`, and `practice/questions.js`; the browser node holds only the app's progress; the Anki collection is the file `import_anki.py` writes to. The same traps, as a contributor-facing list, are in [background/pitfalls.md](background--pitfalls).

## The privacy model

`README.md` ("What about my data?") and `AGENTS.md` §7 state the same model: no tracking, no network calls, no accounts, no API keys. The practice app saves progress in the browser's localStorage on the device you use, and the Python scripts touch only local files. Data leaves the machine only when you send it: pasted into an AI chat, searched for by your agent, or pushed with the repo.

The rules that follow:

- **Keep your copy private.** `README.md` says to pick **Private** when you use the template, and not to fork: a fork of a public repo is always public. The walkthrough is [overview/getting-started.md](overview--getting-started).
- **Never publish the learner files.** `learner-map.md`, `mistake-log.md`, and `daily-tracker.md` stay private, and `CONTRIBUTING.md` keeps them out of pull requests too, along with your questions, cards, cheat sheets, and notes.
- **Git keeps every version.** Deleting rows later does not remove them from history. A copy is safe to make public only while the learner files are still blank or were never committed, and your commit name and email are public too.
- **Don't ask for other people's data either.** `CODE_OF_CONDUCT.md` says don't ask for a learner map in an issue, don't post your own, and never post anyone else's.

## Data minimization

`AGENTS.md` §7 asks for accommodations, not diagnoses. Record only the exam condition the learner actually gets: extra time, a screen reader, large print, a separate room, and how far ahead it must be booked. If a learner mentions a diagnosis or medical details, they stay out of the map, the logs, and the commits. The map needs the condition, not the reason, so don't ask for one.

- **Minors.** A parent, guardian, or teacher takes part in the setup. Ask only what the map needs, and don't collect details about the learner or anyone else.
- **Classrooms.** A teacher can build one map and share it, but each student's work stays in that student's own private copy. The school's rules on student work and AI tools come first, and `README.md` tells teachers to get sign-off from whoever owns those rules before students paste anything.

## Content trust boundaries

`practice/questions.js` is the one learner-facing file that loads as code. `practice/index.html` pulls it in with a `<script>` tag, so everything in it runs on your machine with the same reach as the rest of the app, including your saved progress. `practice/README.md` states the rule: write your own bank, read one closely before you use it, and never load a file a stranger sent you. The bank format is in [features/practice-app/question-bank.md](features--practice-app--question-bank).

Two rules guard what that code contains:

- **Provenance.** Every item needs a `provenance` block with sources, a `verified_on` date, and a `status` (`AGENTS.md` §4). `practice/core.js` refuses to load an item without one, accepts only HTTP(S) links or repo file paths as sources, and warns on screen about anything marked `needs-check`. `practice/ui.js` runs this check when the app loads, so a made-up fact can't slip into a bank and pass as verified.
- **Originality.** `AGENTS.md` §4 forbids copying real exam questions from NDA-protected, copyrighted, or paywalled banks in any form, even reworded, even if the learner pastes them in. `CODE_OF_CONDUCT.md` extends the ban to issues and everything else in the project.

## Local-data safety rails

`import_anki.py` is the only tool that writes to data the repo doesn't own: the Anki collection. Its rails:

- Preview never opens the live collection. Validation and `--dry-run` work on an isolated SQLite snapshot, and a dry run ends by saying the original was not modified.
- Every real sync writes a timestamped backup (`studiolo-backup-…anki2`) before it opens the collection.
- Pruning is double-gated: `--prune` also requires `--confirm-prune`, because it deletes review history.
- Pruning can only remove notes the script created. Notes it didn't create never get the `studiolo-managed` tag, and pruning keys on that tag, so your own cards are out of reach. `SECURITY.md` still says to back up the collection first anyway.

These rails in practice are in [features/anki-sync.md](features--anki-sync).

The practice app guards its progress the same way. `validateStore` in `practice/core.js` checks the `schemaVersion` plus every attempt, flashcard, and review entry. `practice/app.js` runs it on the restore path and `practice/storage.js` on every read, so a malformed or hand-edited backup is rejected instead of written into your progress. The question bank is checked at load too: `practice/ui.js` validates it, and invalid items are listed at the top of the page instead of failing silently.

CI keeps a narrow profile. `.github/workflows/checks.yml` sets `permissions: contents: read`, checks out with `persist-credentials: false`, and pins both actions to commit SHAs rather than moving tags, so a retargeted tag can't run new code. Dependabot, configured in `.github/dependabot.yml`, opens a PR when a pinned action has a new release.

## AI-chat boundaries

Anything you paste into an AI chat goes to that AI company, and its training and history settings decide what happens afterwards (`AGENTS.md` §7 and the `README.md` FAQ). Paste only what a tutor would need, the way you'd hand a tutor a note rather than your whole file. The agent protocol keeps its own side clean: `AGENTS.md` §6 tells the agent never to state numbers, limits, dates, or facts it is unsure of, and to have the learner verify them in an authoritative source before they reach a card, a cheat sheet, or `practice/questions.js`.

## Reporting a problem

`SECURITY.md` sets the path: use the repo's **Security** tab and click **Report a vulnerability**. That channel is private between you and the maintainer. If you can't use it, open a normal issue that only asks for a private channel, with no details in it. A report is easiest to act on with what can go wrong and who it harms, the file and lines involved, the shortest steps that show the problem, and the commit you tested. This is a one-person project: no bug bounty and no promised response time, but reports get read.

In scope: anything that can run code or leak data through the practice app, including a question bank (`practice/questions.js`) or a CSV deck you load; bugs in the Python scripts that could damage or delete files you didn't mean to touch; and the CI workflow in `.github/workflows/`. Usually not in scope: your own study data becoming public (a privacy mistake rather than a vulnerability), what you paste into an AI chat, a wrong or badly sourced question (a content bug, so a normal issue), and `import_anki.py` changing your collection, since it only deletes notes it created and pruning needs both flags.

Only `main` gets fixes. The repo runs CodeQL on `main` and on pull requests, and Dependabot watches the GitHub Actions it uses. Reporting and conduct in one place: [how-to-contribute/index.md](how-to-contribute).
