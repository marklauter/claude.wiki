# reviewing-documentation

Pre-commit review of markdown diffs through six lenses — Structure, Line, Copy, Accuracy, Coherence, References — producing severity-classified findings under `.findings/` against the [writing-documentation](Writing-Documentation) rubric.

## When it activates

Reviewing local markdown diffs before commit. Triggers on "review this README," "check the docs diff," "run the documentation review." For wiki pages specifically, use [reviewing-wiki](Reviewing-Wiki), which carries the wiki-shaped concerns on top.

## What it produces

- One file per finding under `.findings/<slug>.md`. Slug derives from the title.
- Each finding carries Severity, Type (`documentation`), Lens, Location, Principle, summary, and a body with Observation, Why it matters, and Suggested fix.

## The six lenses

- `Structure` — page shape, lede, section ordering, heading levels.
- `Line` — sentence-level density, hedges, transitions that announce.
- `Copy` — sentence-case, code fences, link mechanics, terminology.
- `Accuracy` — claims grounded in source code or cited external specs.
- `Coherence` — terminology consistency across sibling pages, register fit.
- `References` — link integrity, citations resolve, no dead pointers.

The Coherence and References lenses require reading sibling documents even in diff mode.

## Severity vocabulary

Same as the other reviewers — `important`, `nit`, `pre-existing` (diff mode only).

## Workflow

1. `changes.sh` picks the scope. Default is diff mode; `--all [<dir>]` for whole-corpus audits.
2. Detect the register from sibling documents before judging — a tutorial-friendly opening fits a tutorial folder.
3. Evaluate each in-scope line (diff mode) or page (audit mode) against each lens.
4. `report-finding.sh --type documentation --lens <name>` writes each finding.
5. `summarize.sh` prints counts and verdict.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/reviewing-documentation/SKILL.md) — the canonical workflow.
- [Shared scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts) — `changes.sh`, `report-finding.sh`, `list-findings.sh`, `query.sh`, `summarize.sh`.

## Related

- [writing-documentation](Writing-Documentation) — the rubric this reviewer enforces.
- [reviewing-wiki](Reviewing-Wiki) — wiki-shaped review on top of this spine.
- [triaging-findings](Triaging-Findings) — disposition for the findings this skill writes.
