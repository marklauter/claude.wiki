# writing-wiki

Pages in a software-project wiki — GitHub wiki, docs site, or any partitioned set of pages organized by a sidebar. Treats sections as the unit that owns audience, tone, and register; pages inherit from their section.

## When it activates

Writing, refactoring, or reviewing pages in a wiki repo. The skill loads alongside [writing-documentation](Writing-Documentation), which owns the universal prose spine. Triggers include "add a page to the wiki," "write the Reference section," "fix this Recipe page."

## What it prescribes

The Philosophy section layers nine wiki-shaped anchors onto the documentation spine:

- Sections own the triple — audience, tone, and register belong to the section, not the wiki. Pages inherit from their section.
- The sidebar is the partition map — `_Sidebar.md` declares which sections exist and which pages belong to each.
- Source code is the accuracy authority — every factual claim grounded in source or a cited external spec.
- Document only what exists — no speculative pages, no stubs.
- Sibling pages teach the register — the most reliable signal for how a page should sound is the other pages in its section.
- Cross-section links don't bleed register — link freely across sections, but write each page in its own section's voice.
- Pages within a section reinforce rather than overlap — two pages teaching the same thing twice is the failure mode.
- Home is the front door, not a duplicate index — `Home.md` routes by reader goal; the sidebar enumerates.
- Usage before internals — Getting Started and Reference precede Architecture and Internals.

Guidance covers section-triple recording, sidebar mechanics, source citation (`path:line`), per-page workflow, and terminology hygiene across pages (one canonical definition per domain term, linked from elsewhere). Validation defines the four-lens self-review (Structure, Line, Copy, Accuracy) and the writing loop.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-wiki/SKILL.md) — the canonical rubric.

## Related

- [writing-documentation](Writing-Documentation) — universal prose spine; load alongside.
- [reviewing-wiki](Reviewing-Wiki) — judges wiki diffs against this rubric layered on writing-documentation.
