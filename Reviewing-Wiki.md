# reviewing-wiki

Pre-commit review of wiki diffs through six lenses against the [writing-wiki](Writing-Wiki) rubric layered on [writing-documentation](Writing-Documentation). Self-contained — does not load `reviewing-documentation` at runtime; the per-lens signals cover both wiki-shaped and general prose concerns in one pass.

## When it activates

Reviewing local markdown diffs in a software-project wiki — GitHub wiki, docs site, or any partitioned set of pages organized by a sidebar. Triggers on "review the wiki," "check the new pages," "audit the wiki before publish."

## What it produces

- One file per finding under `.findings/<slug>.md`.
- Type is `wiki`. Lens is one of `Structure | Line | Copy | Accuracy | Coherence | References`.

## Severity vocabulary

- `important` — page contradicts source, breaks a hard editorial rule, or violates a writing-wiki / writing-documentation Philosophy anchor with real cost. Blocks the review.
- `nit` — style or judgment call without behavioral consequence. The author may fix or skip.
- `pre-existing` — diff-mode only. Defects on lines the diff did not touch.

Audit mode skips `pre-existing` because there is no diff to be "outside of."

## Default mode is audit

For wiki review, audit is the default — wikis are commonly reviewed in batches before publishing, independent of any in-progress edit. `changes.sh --all .` enumerates the wiki files. When a fresh diff exists, `changes.sh` with no args produces the diff view instead and the pre-commit gate applies.

## Sibling-clone convention

When CWD is `{project}.wiki/`, the source clone is the sibling directory `{project}/` — strip the `.wiki` suffix from CWD's name. The Accuracy lens cites source as `(source: ../{project}/path/to/file:line)`. When the wiki lives inside the source repo (a `docs/` subdirectory), source paths resolve normally within the repo.

## Workflow

1. Locate the source clone using the sibling-clone convention.
2. `changes.sh` picks the scope. Audit is the default for wiki review.
3. For each in-scope page, open `_Sidebar.md` to confirm which section it belongs to. Read at least two sibling pages to detect the section's triple. A page whose register does not match its section's is itself a finding.
4. Evaluate each page against each lens.
5. `report-finding.sh --type wiki --lens <name>` writes each finding.
6. `summarize.sh` prints counts and verdict.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/reviewing-wiki/SKILL.md) — the canonical workflow.
- [Shared scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts) — `changes.sh`, `report-finding.sh`, `list-findings.sh`, `query.sh`, `summarize.sh`.

## Related

- [writing-wiki](Writing-Wiki), [writing-documentation](Writing-Documentation) — the rubrics this reviewer enforces.
- [triaging-findings](Triaging-Findings) — disposition for the findings this skill writes.
- [Findings pipeline](Findings-Pipeline) — how reviewers compose with the shared scripts.
