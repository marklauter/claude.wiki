# msl.armory

![MSL Armory](https://raw.githubusercontent.com/marklauter/claude/main/images/msl.armory.small.png "MSL Armory")

A Claude Code marketplace shipping one plugin, `skills`, that bundles ten cooperating skills for writing, reviewing, and tracking software-engineering artifacts. Hosting them in one sibling repo keeps the SKILL.md files in one place instead of copied across consumer repos.

## What you get

- Five writing skills that produce durable artifacts — C# code, documentation, wiki pages, atomic notes, dated journal entries.
- Four reviewing skills that walk a diff and write findings into `.findings/<slug>.md` — one for code, one for documentation, one for wiki pages, and `triaging-findings` for disposition.
- One integration skill, `managing-github-issues`, that fronts the `gh` CLI with dedup and template discipline.
- Shared scripts under `plugins/skills/scripts/` (`changes.sh`, `report-finding.sh`, `list-findings.sh`, `query.sh`, `summarize.sh`) that the reviewer and triage skills compose against.

## Where to go next

- New here? Start with [Installation](Installation), then [Quickstart](Quickstart).
- Picking up an active session? The skill index lives in the sidebar under Writing skills and Reviewing skills.
- Wiring a new skill or extending the shared scripts? [Adding a skill](Adding-a-Skill) and [Skill anatomy](Skill-Anatomy) cover the shape; [Findings pipeline](Findings-Pipeline) covers how the reviewers compose.
- Looking up the head-field schema or the test runner? [Shared scripts](Shared-Scripts) and [Testing](Testing).

## How the wiki cites source

The source of truth is the sibling repo at `D:\claude\claude` (or the GitHub URL once published). Pages cite source as `plugins/skills/.../file:line` — the path is relative to that repo's root. When prose and source disagree, the source wins; open an issue or correct the page in the same change set.
