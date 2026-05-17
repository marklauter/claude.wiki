# Shared scripts

Scripts under [`plugins/skills/scripts/`](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts) are shared across the reviewer and triage skills. Per-skill scripts that aren't shared live under `plugins/skills/skills/<skill>/scripts/`. The split is load-bearing — see the script-location trap in [Skill anatomy](Skill-Anatomy).

## Inventory

| Script | Purpose |
|---|---|
| `_lib.sh` | Sourced helpers — `findings_dir`, `get_field`, `get_summary`. Not executed. |
| `changes.sh` | Picks the scope for a review pass — diff, audit, or paths mode. |
| `report-finding.sh` | Writes a finding to `.findings/<slug>.md` with the canonical head-field shape. |
| `list-findings.sh` | Enumerates findings by reading each file's head fields. |
| `query.sh` | Predicate-driven search over the head fields. |
| `summarize.sh` | Counts per severity per type, plus verdict. |

## changes.sh

Three modes, all emitting `==> files` and (in diff mode) `==> diff` and `==> untracked` sections:

- Diff mode (default) — `changes.sh` produces uncommitted-vs-HEAD; `changes.sh <ref>` diffs against `<ref>`; `changes.sh <ref1> <ref2>` does a three-dot diff.
- Audit mode — `changes.sh --all [<dir>]` walks a tree (defaults to `.`). Respects `.gitignore` when in a git repo, skips hidden directories and symlinks.
- Paths mode — `changes.sh --paths <p>...` enumerates the given paths. Directories expand recursively; files included as-is.

When invoked with no args against a clean tree, the script emits a structured hint to stderr and exits non-zero. The caller surfaces the hint rather than silently switching modes.

## report-finding.sh

Required flags:

- `--type code | documentation | wiki`
- `--lens <name>` — required for `documentation` and `wiki`; forbidden for `code`.

Positional args (after flags): `<title> <severity> <location> <principle> <summary>`. The body is piped on stdin and should hold `## Observation`, `## Why it matters`, `## Suggested fix`.

Success is silent; the artifact at `.findings/<slug>.md` is the deliverable. Slug collisions auto-suffix (`-2`, `-3`, ...). Writes always succeed.

## list-findings.sh

Reads each `.findings/*.md`, parses the head fields by name, and prints one block per finding. Empty or missing `.findings/` prints `no findings`.

## query.sh

Same output shape as `list-findings.sh`, filtered by predicate. Flags:

- `--title PAT` — substring against the H1.
- `--severity LEVEL` / `--xseverity LEVEL` — include / exclude by severity.
- `--type KIND` / `--xtype KIND` — include / exclude by type.
- `--lens NAME` / `--xlens NAME` — include / exclude by lens.
- `--location PAT`, `--principle PAT`, `--summary PAT` — substring matches.

Predicates AND together. Exit code is 0 whether or not there are matches.

## summarize.sh

Output (per type present, then a combined verdict):

```text
code: <i> important, <n> nit, <p> pre-existing
documentation: <i> important, <n> nit, <p> pre-existing
  by lens: <count> Structure, <count> Line, ...
wiki: <i> important, <n> nit, <p> pre-existing
  by lens: <count> Structure, <count> Line, ...
<verdict line>
```

Verdict logic:

- Any `important` → `review blocked on important findings`.
- `important == 0`, `nit > 0` → `review passes; nits optional`.
- `important == 0`, `nit == 0` → `review passes`.
- Any `pre-existing` → appended `; pre-existing triage pending`.

## Source

- [`plugins/skills/scripts/`](https://github.com/marklauter/claude/tree/main/plugins/skills/scripts) — every script listed above.

## Related

- [Findings pipeline](Findings-Pipeline) — how these scripts compose with the reviewer and triage skills.
- [Testing](Testing) — the `*_test.sh` coverage for each script.
