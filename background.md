# Background

Why Studiolo is built the way it is, and the traps its own documentation warns about. Both pages point back to the files that say so instead of restating them from memory.

## What's in this section

- [Design decisions](background--design-decisions): the choices that shape the repo, each with the file and the sentence behind it. Markdown as the database, no dependencies or build, the blind Examiner, the mastery-gated review ladder, the three-review backlog cap, mandatory provenance, classic scripts, and the generated topic list.
- [Pitfalls](background--pitfalls): the traps the repo warns about, from learner data living forever in git to a stale `practice/topics.js` failing CI. Each entry names the fix and the page that documents it.

Both pages quote the repo rather than summarising it. Where a reason is not written down anywhere, the text hedges and says so. That matters here because the design rules double as behaviour rules, and a guessed rationale is worse than none.

## Where to start

If you want the layout first, read [How it fits together](overview--architecture). That page covers the files and how a session moves through them. This section covers why they look that way.

## The research

`docs/learning-science.md` is the source for every study rule in the system, with the papers listed next to each one: retrieval practice (Roediger & Karpicke 2006; Karpicke & Blunt 2011; Dunlosky et al. 2013), spacing (Cepeda et al. 2006), desirable difficulties (Bjork 1994; Richland, Kornell & Kao 2009), explaining (Chi & Wylie 2014), and the example ladder for new procedures (Sweller & Cooper 1985; Kalyuga et al. 2003).

The design pages link to that file rather than re-citing it. It also records what the system refuses to use: learning styles, and made-up numbers.

## The same rules from other angles

- Each decision has a feature page: [Daily plan](features--daily-plan), [Tutor roles](features--tutor-roles), [Question bank](features--practice-app--question-bank), [Anki sync](features--anki-sync).
- [Security](security) covers the trust boundary: which parts run code, and what falls outside a security report.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions) shows the same rules in practice when you change the template.
- [Lore](lore) covers where the project came from.

The pitfalls page assumes you have read the design page, since most of the traps follow from those decisions.
