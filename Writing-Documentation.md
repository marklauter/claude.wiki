# writing-documentation

The editorial spine other writer skills compose with — voice, density, structure, and formatting for durable markdown of any kind (wiki, README, ADR, design doc, reference, tutorial, notes). Register is discovered at write-time from the surrounding artifact.

## When it activates

Writing, refactoring, or reviewing durable markdown. Trigger phrases include "write the README," "document this module," "draft an ADR," or any request to compose durable prose. It loads alongside per-artifact skills like [writing-wiki](Writing-Wiki), which layers wiki-shaped concerns on top.

## What it prescribes

The Philosophy section names the universal anchors:

- Source is the authority — the document defers to the system it describes; read source before writing.
- Match the surrounding register — siblings teach the register; the default in their absence is authoritative-declarative-terse.
- Lead with what the reader needs — usage before architecture; conclusion before justification.
- Self-contained pages — link liberally, but include enough context that a reader who follows zero links still understands the page.
- Define by presence — say what something is, then stop.
- State each idea once — every fact has one authoritative location.
- Every word must earn its place — push for density; clarity outranks brevity at the cut-line.
- Examples carry weight — one brief example per rule, only when the rule isn't self-evident.
- Forms are the schema — recurring artifact types have canonical shapes.
- Markdown is the wire format — human-readable in source, LLM-readable without a renderer, diffable in git.
- The first page sets the pattern — invest disproportionate care in the first instance of any new artifact type.

Guidance translates these into concrete mechanics — sentence-case headings, em dashes, no bold, link mechanics, terminology consistency. Validation defines the writing loop and a set of self-review heuristics (read the first paragraph alone, swap-order test on a random paragraph, search for hedges, search for `**` and `|---|`).

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-documentation/SKILL.md) — the canonical rubric.

## Related

- [writing-wiki](Writing-Wiki) — wiki-shaped concerns layered on this spine.
- [reviewing-documentation](Reviewing-Documentation) — judges markdown diffs against this rubric.
- [taking-notes](Taking-Notes), [journaling](Journaling) — artifact-shape skills that compose with this spine.
