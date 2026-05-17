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

## Sibling-clone source layout

The standard layout is sibling clones — when CWD is `{project}.wiki/`, the source repo is the sibling directory `{project}/` (strip the `.wiki` suffix from the wiki repo's name). The wiki at `marklauter/claude.wiki` and the source at `marklauter/claude` follow this convention; on disk they sit side by side as `{parent}/{project}/` and `{parent}/{project}.wiki/`. When neither layout applies and no source location is configured, the skill stops and asks rather than writing from memory.

When the wiki lives inside the source repo instead (a `docs/` subdirectory or a self-hosted wiki engine), source paths resolve normally within the repo. The Accuracy-lens citation form is `(source: ../{project}/path/to/file:line)` for sibling-clone wikis and the bare in-repo `path:line` when wiki and source share a tree.

## GitHub-wiki link mechanics

When the wiki is a GitHub repository wiki (the `{project}.wiki` repo paired with `{project}`), link form follows GitHub's wiki renderer, not general markdown. The skill detects the host from a CWD ending in `.wiki`; wikis published through other engines resolve links differently, and existing pages are the signal.

- Page links omit the `.md` extension: `[text](Page-Name)`, not `[text](Page-Name.md)`. Including `.md` renders as a broken link.
- Page filenames use `Title-Case-With-Hyphens.md`. The link target is the basename without extension.
- Heading anchors follow GitHub's slug transform — lowercase, spaces and punctuation to hyphens, leading hyphens stripped. `## Picking a Strategy` becomes `#picking-a-strategy`. Cross-page form is `[text](Page-Name#picking-a-strategy)`.
- Links into the companion source repository use absolute GitHub URLs: `https://github.com/<owner>/<repo>/blob/<ref>/<path>#L42`. Relative `../` paths from the wiki repo do not resolve at render time. Prefer a tagged release or commit SHA for `<ref>` when stability matters; `main` is acceptable for living references.
- `_Sidebar.md` and `Home.md` follow the same rules — entries are `[Page Name](Page-Name)` with no `.md`.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-wiki/SKILL.md) — the canonical rubric.

## Related

- [writing-documentation](Writing-Documentation) — universal prose spine; load alongside.
- [reviewing-wiki](Reviewing-Wiki) — judges wiki diffs against this rubric layered on writing-documentation.
