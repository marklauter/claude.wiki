# triaging-findings

Walk the `.findings/` queue after a review pass and decide the disposition of each finding — Fix, File, Drop, or Defer. The scan scripts act as a runtime index over the directory; the head fields are the working surface; the steward decides.

## When it activates

Triggers after any review pass produces findings, or on phrases like "triage the findings," "walk the queue," "disposition the review output." Run it once per review pass; chronic deferral is a smell.

## The four dispositions

- `Fix` — address in the current diff. The finding describes a defect the author owns now.
- `File` — open a tracker issue. Use for defects that persist across diffs, deserve a paper trail, or need scheduling. Dedup against existing issues first.
- `Drop` — the finding does not apply, the principle is wrong, or the cost outweighs the value. `drop.sh` deletes the finding; the rationale lives in the conversation, not in a side log.
- `Defer` — keep in the queue for a later pass. Chronic Defer is a smell — a queue that grows is a queue that rots.

## Workflow

1. `summarize.sh` first. Counts per severity per type — the agent learns the queue shape before walking it.
2. `query.sh --severity important` walks the actionable bucket first. Then `--severity nit`. Then `--severity pre-existing`, usually batch-deferred or batch-filed.
3. For each finding, the agent presents the head fields and proposes a disposition with a one-sentence rationale. The steward approves, redirects, or asks to see the body.
4. On approval, the agent runs the mutation script: `drop.sh <slug>` or `file.sh <slug> <template-name>` (the issue body is piped on stdin; `file.sh` extracts the H1 title and forwards to `managing-github-issues/create.sh`). Fix and Defer don't mutate the queue — Fix is performed in the diff, Defer leaves the finding in place.

## The agent surfaces, the steward decides

The agent walks the queue and presents each finding; the steward decides the disposition. The agent never decides Drop or File on its own. The confirmation pause sits between findings.

## Dedup against the tracker before filing

File is a new-issue intent. Run [`managing-github-issues/scripts/query.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/managing-github-issues/scripts/query.sh) against the finding's title and key terms first — a prior issue carries the history of why the problem persisted, and that history is more valuable than a new entry.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/triaging-findings/SKILL.md) — the canonical workflow.
- [`scripts/`](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/triaging-findings/scripts) — [`drop.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/triaging-findings/scripts/drop.sh), [`file.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/triaging-findings/scripts/file.sh).
- [Shared scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts) — `summarize.sh`, `list-findings.sh`, `query.sh`.

## Related

- [Findings pipeline](Findings-Pipeline) — how reviewers, the shared scripts, and triaging compose.
- [managing-github-issues](Managing-GitHub-Issues) — `file.sh` defers to this skill for the actual `gh` call.
