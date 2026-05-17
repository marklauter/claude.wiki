# reviewing-csharp

Pre-commit review of C# diffs against the [writing-csharp](Writing-CSharp) rubric, producing severity-classified findings under `.findings/`. The reviewer judges; the human decides.

## When it activates

Reviewing local C# diffs before commit. Triggers on "review my C# changes," "check this diff," "run the C# review." Run it after staging or before pushing — the workflow runs `build-gate.sh` first and writes findings only against what mechanical checks cannot see.

## What it produces

- One file per finding under `.findings/<slug>.md`. Slug derives from the finding title.
- Each finding carries Severity, Type (`code`), Location (`path:line`), Principle (a `writing-csharp` Philosophy heading), and a one-line summary, plus a body with Observation, Why it matters, and Suggested fix.

## Severity vocabulary

- `important` — correctness defect, security defect, or principle violation with real cost. Blocks the review.
- `nit` — style or judgment call without behavioral consequence. The author may fix or skip.
- `pre-existing` — diff-mode only. Defects adjacent to the diff that the diff did not introduce.

Audit mode skips `pre-existing` because there is no diff to be "outside of."

## Workflow

1. `build-gate.sh` first. A red build means the diff is not ready for review.
2. `changes.sh` picks the scope. No-arg invocation gives the diff against HEAD; `--all [<dir>]` walks a tree; `--paths <p>...` enumerates explicit paths. A clean tree with no args emits a structured hint — the reviewer surfaces it rather than silently switching modes.
3. For each in-scope file, evaluate against `writing-csharp` Philosophy anchors for what mechanical checks miss.
4. `report-finding.sh --type code` writes each finding.
5. `summarize.sh` collapses the directory to counts plus verdict: `review passes`, `review passes; nits optional`, or `review blocked on important findings`.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/reviewing-csharp/SKILL.md) — the canonical workflow and severity definitions.
- [Shared scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts) — `changes.sh`, `report-finding.sh`, `list-findings.sh`, `query.sh`, `summarize.sh`.

## Related

- [writing-csharp](Writing-CSharp) — the rubric this reviewer enforces.
- [triaging-findings](Triaging-Findings) — disposition for the findings this skill writes.
- [Findings pipeline](Findings-Pipeline) — how reviewers compose with the shared scripts.
