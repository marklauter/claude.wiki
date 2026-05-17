# Skill anatomy

A skill is a single `SKILL.md` file under `plugins/skills/skills/<skill-name>/`, optionally with sibling `scripts/` and `tests/` directories. Claude Code loads the body when the skill's `description:` matches the user's prompt; the body shapes Claude's behavior for the duration of that task.

## File layout

```text
plugins/skills/skills/<skill-name>/
  SKILL.md             # the skill body — required
  scripts/             # optional, skill-owned executables
  tests/               # optional, *_test.sh files for the bash runner
```

Shared scripts that span multiple skills live one level up at [`plugins/skills/scripts/`](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts). See [Shared scripts](Shared-Scripts) for the inventory.

## SKILL.md frontmatter

```markdown
---
name: <skill-name>
description: When this skill should activate. Be specific about trigger phrases and topics.
---
```

- `name` — kebab-case. Prefer gerund forms when the skill names a recurring activity (`writing-X`, `reviewing-X`, `triaging-X`, `taking-notes`, `journaling`); use a noun-phrase when the skill names a domain rather than an activity (`managing-github-issues`). Matches the directory name.
- `description` — the trigger. Claude reads this to decide whether to load the body. Invest in it; vague descriptions get false positives and false negatives.

## SKILL.md body

The canonical shape is three sections:

```markdown
# <Skill Title>

Brief prose describing what this skill covers.

## Philosophy

The principles behind the domain. Why this works the way it does.

## Guidance

Concrete patterns, idioms, and rules. The dense reference material.

## Validation

How to verify the work meets the philosophy and guidance.
```

Individual skills drift from this template; the canonical reference is [`writing-csharp/SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-csharp/SKILL.md).

## Script-location trap

When `SKILL.md` references a script, anchor the path explicitly. Two locations exist:

- `${CLAUDE_PLUGIN_ROOT}/scripts/` — readers and writers shared across reviewer skills.
- `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/scripts/` — owned by one skill.

A SKILL.md that names a script without anchoring its path leaves the agent looking under the skill dir, finding nothing, and reporting "scripts not installed." Every script reference needs an explicit `${CLAUDE_PLUGIN_ROOT}/...` path.

## Source

- [`README.md`](https://github.com/marklauter/claude/blob/main/README.md) — install and structure overview.
- [`CLAUDE.md`](https://github.com/marklauter/claude/blob/main/CLAUDE.md) — the script-location trap, in the source repo's own words.
- [`writing-csharp/SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-csharp/SKILL.md) — the canonical body shape.

## Related

- [Adding a skill](Adding-a-Skill) — the step-by-step.
- [Shared scripts](Shared-Scripts) — what lives at the plugin-root level.
- [Testing](Testing) — how `*_test.sh` files are discovered and run.
