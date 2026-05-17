# Adding a skill

A new skill is a directory under `plugins/skills/skills/<skill-name>/` holding a `SKILL.md` and, when needed, `scripts/` and `tests/`. The marketplace manifest does not need updating — the plugin discovers skills under its own `skills/` directory.

## Steps

1. Pick the name. Kebab-case, gerund form — `writing-X`, `reviewing-X`, `triaging-X`. The directory name matches the `name:` field in the frontmatter.
2. Create the directory.
    ```text
    plugins/skills/skills/<skill-name>/
      SKILL.md
    ```
3. Write the frontmatter. The `description:` is the trigger — invest in it.
    ```markdown
    ---
    name: <skill-name>
    description: When this skill should activate. Be specific about trigger phrases and topics.
    ---
    ```
4. Write the body. Three sections — Philosophy (why), Guidance (how), Validation (how to verify). See [Skill anatomy](Skill-Anatomy) for the canonical shape.
5. Add scripts if the skill ships executable behavior.
    - Skill-owned scripts: `plugins/skills/skills/<skill-name>/scripts/`. Reference them as `${CLAUDE_PLUGIN_ROOT}/skills/<skill-name>/scripts/<name>.sh` in `SKILL.md`.
    - Scripts shared across reviewer skills go in `plugins/skills/scripts/`. Reference them as `${CLAUDE_PLUGIN_ROOT}/scripts/<name>.sh`.
    - Skipping the `${CLAUDE_PLUGIN_ROOT}/...` anchor is the script-location trap — see [Skill anatomy](Skill-Anatomy).
6. Add tests. Tests follow the `*_test.sh` convention documented at the top of [`run-tests.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/run-tests.sh). Each `test_*` function runs in a fresh tmpdir under `set -e`. See [Testing](Testing) for the assertion library.
7. Reload Claude Code. Run `/reload-plugins` to pick up the new skill.
8. Test it. Use a prompt that matches the `description:` and confirm the skill activates. If not, the description is too narrow or too vague — tune and reload.
9. Add a wiki page. Update `_Sidebar.md` and write a router-shape page that names the skill, its triggers, what it produces, and links to the canonical `SKILL.md`. See sibling pages in the Writing or Reviewing sections for the template.
10. Commit. Two commits land together — one in the source repo for the skill plus its tests, one in the `.wiki` repo for the new page and sidebar entry. They live in separate repos but should ship as a pair.

## When to add a paired reviewer

If the skill prescribes a domain — like [writing-csharp](Writing-CSharp) — and the project wants pre-commit enforcement, the matching `reviewing-X` skill judges diffs against that rubric. The two skills co-evolve: a reviewer finding that cites a non-canonical principle is a candidate for promotion into the writing skill.

## Related

- [Skill anatomy](Skill-Anatomy) — file layout, frontmatter, body shape, script-location trap.
- [Shared scripts](Shared-Scripts) — the script set new reviewers compose against.
- [Testing](Testing) — runner and assertion library.
- [Publishing to GitHub](Publishing-to-GitHub) — after the local skill works, publish the marketplace.
