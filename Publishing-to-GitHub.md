# Publishing to GitHub

The marketplace works the same whether the source is a local path or a GitHub repo. Publishing is a one-time move from `add <local-path>` to `add <user>/<repo>`; no restructuring is needed.

## Steps

1. Create the GitHub repo. Public or private — Claude Code resolves either.
2. Push the local clone.
    ```text
    git remote add origin https://github.com/<github-user>/<repo-name>.git
    git push -u origin main
    ```
3. Update consumers. Each Claude Code session that installed from the local path runs:
    ```text
    /plugin marketplace remove msl.armory
    /plugin marketplace add <github-user>/<repo-name>
    ```
    The marketplace name `msl.armory` comes from `.claude-plugin/marketplace.json` and does not change.
4. Verify. `/help` shows the same ten skills after the swap. If any are missing, the GitHub remote is wrong or a path inside the manifest broke — check `.claude-plugin/marketplace.json` and re-run `/reload-plugins`.

## What does not change

- The marketplace manifest at [`.claude-plugin/marketplace.json`](https://github.com/marklauter/claude/blob/main/.claude-plugin/marketplace.json) is the same artifact for local and remote.
- The plugin manifest at [`plugins/skills/.claude-plugin/plugin.json`](https://github.com/marklauter/claude/blob/main/plugins/skills/.claude-plugin/plugin.json) is the same artifact.
- All `SKILL.md`, `scripts/`, and `tests/` paths are unchanged.

## What does change

- Updates flow through `git pull` instead of local edits. After a pull, run `/reload-plugins` in any open Claude Code session.
- Issues, PRs, and releases are now first-class. See [managing-github-issues](Managing-GitHub-Issues) for the dedup and triage discipline.

## Related

- [Installation](Installation) — the install flow that consumers run.
- [Adding a skill](Adding-a-Skill) — the local loop before pushing.
