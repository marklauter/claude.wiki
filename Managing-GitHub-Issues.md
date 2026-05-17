# managing-github-issues

Listing, searching, deduplicating, filing, triaging, labeling, closing, and commenting on GitHub issues via the `gh` CLI. Dedup gates run before every file operation; template-driven creation keeps labels and schema consistent.

## When it activates

Triggers on any issue-tracker work — "file a bug," "search for prior issues about X," "close this issue," "comment on #123." Also invoked indirectly by [triaging-findings](Triaging-Findings) when a finding's disposition is File.

## Principles worth lifting

- Search before file — every problem lives in exactly one issue. The dedup gate is non-negotiable.
- The template is the schema — issue templates encode the project's intent; filings conform to their template.
- One issue, one problem — atomic issues are searchable, prioritizable, and closable.
- Concrete references over prose — code references at file and line; repros minimal and self-contained.
- Labels carry meaning — every filing carries at least one label.
- The tracker is the source of truth — status, assignment, and resolution live in GitHub.
- Confirm before mutating — listing and searching are read-only and run freely; mutations pause.
- Triage is decision, not data entry — the agent surfaces candidates and proposes actions; the steward approves; a script applies the mutations one at a time.

## Scripts

The skill ships [consolidated scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/managing-github-issues/scripts) under `plugins/skills/skills/managing-github-issues/scripts/`:

- [`query.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/query.sh) — search open and closed issues; the dedup gate.
- [`list.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/list.sh) — enumerate issues by filter.
- [`triage-list.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/triage-list.sh) — list issues needing triage.
- [`templates.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/templates.sh) — list available issue templates with labels and descriptions.
- [`create.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/create.sh) — file a new issue against a template.
- [`edit.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/edit.sh), [`comment.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/comment.sh), [`close.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/close.sh), [`reopen.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/reopen.sh), [`labels.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/labels.sh) — the mutations.

Each mutation pauses for explicit confirmation; listing and searching run freely.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/SKILL.md) — the canonical workflow.
- [`scripts/`](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/managing-github-issues/scripts) — the consolidated `gh` wrappers.

## Related

- [triaging-findings](Triaging-Findings) — `file.sh` calls into this skill for the actual filing.
