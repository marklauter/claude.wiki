![MSL Armory](https://raw.githubusercontent.com/marklauter/claude/main/images/msl.armory.small.png "MSL Armory")

# claude plugin

*Another weapon from the MSL Armory.*

A Claude Code marketplace shipping one plugin, `skills`, that bundles ten cooperating skills for writing, reviewing, and tracking software-engineering artifacts. Hosting them in one sibling repo keeps the SKILL.md files in one place instead of copied across consumer repos.

## What you get

- Five writing skills that produce durable artifacts — C# code, documentation, wiki pages, atomic notes, dated journal entries.
- Three reviewing skills that walk a diff and write findings into `.findings/<slug>.md` — one for code, one for documentation, one for wiki pages. Plus `triaging-findings`, which reads the queue and applies dispositions.
- One integration skill, `managing-github-issues`, that fronts the `gh` CLI with dedup and template discipline.
- [Shared scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts) — `changes.sh`, `report-finding.sh`, `list-findings.sh`, `query.sh`, `summarize.sh` — that the reviewer and triage skills compose against.

## Where to go next

- New here? Start with [Installation](Installation), then [Quickstart](Quickstart).
- Picking up an active session? The skill index lives in the sidebar under Writing skills and Reviewing skills.
- Wiring a new skill or extending the shared scripts? [Adding a skill](Adding-a-Skill) and [Skill anatomy](Skill-Anatomy) cover the shape; [Findings pipeline](Findings-Pipeline) covers how the reviewers compose.
- Looking up the head-field schema or the test runner? [Shared scripts](Shared-Scripts) and [Testing](Testing).

## How the wiki cites source

The source of truth is [marklauter/claude](https://github.com/marklauter/claude). Pages link production-code references — `SKILL.md` files, shared scripts, manifests — directly to GitHub. When prose and source disagree, the source wins; open an issue or correct the page in the same change set.
