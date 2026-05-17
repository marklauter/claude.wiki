# Installation

Install the `skills` plugin into a Claude Code session by registering the marketplace and then installing the plugin from it. Both steps run from inside Claude Code, not the host shell.

## Prerequisites

- Claude Code with the `/plugin` command available.
- A clone (or eventual GitHub URL) of `msl.armory`. Locate the directory holding [`.claude-plugin/marketplace.json`](https://github.com/marklauter/claude/blob/main/.claude-plugin/marketplace.json) — that path is the marketplace source.

## Install from a local clone

```text
/plugin marketplace add <repo>
/plugin install skills@msl.armory
```

`<repo>` is the absolute path to the clone, for example `D:\claude\claude` on Windows or `/home/user/code/claude` on Linux. The marketplace name `msl.armory` comes from `.claude-plugin/marketplace.json`.

## Install from GitHub

Once the repo is pushed to GitHub:

```text
/plugin marketplace remove msl.armory
/plugin marketplace add <github-user>/<repo-name>
/plugin install skills@msl.armory
```

No restructuring is needed when moving from local to GitHub — the marketplace manifest is the same artifact in both cases. See [Publishing to GitHub](Publishing-to-GitHub) for the publishing flow.

## Apply edits

After editing any `SKILL.md` or shared script, reload the plugin so Claude Code picks up the new version:

```text
/reload-plugins
```

The reload is a cheap no-op when nothing has changed.

## Verify

`/help` lists installed skills in the session. After install, expect to see ten skill entries — five writers, four reviewers, plus `managing-github-issues`. If any are missing, the marketplace path is wrong or a `SKILL.md` failed to parse; check `.claude-plugin/marketplace.json` and re-run `/reload-plugins`.
