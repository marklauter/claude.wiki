# Quickstart

Once installed, skills activate from natural-language cues in your prompt. Phrases that match a skill's `description:` line cause Claude Code to load the SKILL.md before responding. You can also invoke a skill explicitly with `/skills:<name>` — the namespace comes from the plugin name in [`plugin.json`](https://github.com/marklauter/claude/blob/main/plugins/skills/.claude-plugin/plugin.json).

## Take a note

Ask Claude to record something:

> Note that the cache TTL is 300 seconds per the prod config.

`taking-notes` activates and writes `docs/notes/cache-ttl-is-300-seconds.md` (or similar). One topic per file, title in the H1, body holds the current state of the idea. See [taking-notes](Taking-Notes) for the page shape and slug rules.

## Wrap up a session in the journal

> Journal what we just did.

`journaling` activates and writes `docs/journal/YYYY-MM-DD-HHMM-<slug>.md`. Append-only — the entry stays frozen after the session ends; corrections become new entries that reference the old. See [journaling](Journaling).

## Review a pending C# diff

Stage your edits, then ask:

> Review the C# changes I've staged.

`reviewing-csharp` activates, runs `changes.sh` to capture the diff, then writes any findings to `.findings/<slug>.md`. After the pass, `summarize.sh` prints a verdict — `review passes`, `review passes; nits optional`, or `review blocked on important findings`. Triage the queue with [triaging-findings](Triaging-Findings).

## Pick the next skill

The sidebar groups skills by purpose. Pages serve as a router — they tell you what the skill produces and when it activates, then send you to the canonical `SKILL.md` for depth.
