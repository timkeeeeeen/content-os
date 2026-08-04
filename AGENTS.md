# Content OS

This repository is a portable, skills-based content system. Use the smallest relevant workflow and run deterministic operations through `./content-os`.

## Skill routing

Read the matching skill completely before acting:

- Source files, calls, knowledge, voice, examples, or context packs: `skills/organize-context/SKILL.md`
- Social posts and OpenRouter generation: `skills/write-posts/SKILL.md`
- Guides, checklists, worksheets, swipe files, or printable assets: `skills/make-lead-magnets/SKILL.md`
- Opt-in landing pages and thank-you pages: `skills/build-funnel-pages/SKILL.md`
- Signal Scout exports, engager imports, deduplication, or ICP qualification: `skills/qualify-engagers/SKILL.md`

## Invariants

- Preserve exact source snapshots and their hashes. Never silently rewrite admitted evidence.
- Calls, knowledge, research, and offer sources may support factual claims. Voice, examples, templates, and the user's topic may shape writing but do not establish facts.
- Cite factual prose as `[source:SOURCE_ID#Lx-Ly]`.
- Never invent proof, quotations, testimonials, customers, metrics, urgency, scarcity, or guarantees.
- Run `./content-os lint PATH` after generating or revising an asset.
- Keep OpenRouter keys and private engager data out of the repository.
