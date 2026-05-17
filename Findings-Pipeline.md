# Findings pipeline

The reviewing skills, the shared scripts, and `triaging-findings` compose around one artifact — `.findings/<slug>.md`. Each reviewer writes findings; the readers index the directory at runtime; triage walks the index in severity order.

## The artifact

A finding is a single markdown file with a typed head and a free-form body. Schema:

```markdown
# <title>

Severity: important | nit | pre-existing
Type: code | documentation | wiki
Lens: Structure | Line | Copy | Accuracy | Coherence | References   ← documentation and wiki only
Location: <path:line>[, <path:line>...]
Principle: <writing-X Philosophy heading or free-form>
<one-line summary>

## Observation
...

## Why it matters
...

## Suggested fix
...
```

The head fields are name-indexed — `_lib.sh`'s `get_field` parses by label, not line number — so field order is allowed to drift without breaking the readers. The one positional rule is the summary line, which is read by offset from the `Principle:` line.

## The pipeline

```text
writing-X (the rubric)
   │
   ▼
reviewing-X ── changes.sh ── report-finding.sh ──▶ .findings/<slug>.md
                                                          │
                                                          ▼
                                  list-findings.sh / query.sh / summarize.sh
                                          (the runtime index)
                                                          │
                                                          ▼
                                       triaging-findings ── drop.sh / file.sh
```

1. `writing-X` is the rubric. `reviewing-X` enforces it.
2. `changes.sh` declares scope — diff mode (default), audit mode (`--all`), or paths mode (`--paths`).
3. The reviewer reads each in-scope file and composes findings against the rubric.
4. `report-finding.sh` writes each finding to `.findings/<slug>.md`. Slug collisions auto-suffix; repeated audits accumulate findings rather than silently dropping them.
5. The readers — `list-findings.sh`, `query.sh`, `summarize.sh` — index the directory at runtime by reading the head fields. They never drift from the directory they describe.
6. `triaging-findings` walks the index in severity order. Each finding gets one of four dispositions: Fix, File, Drop, Defer.

## The runtime index pattern

The head-field shape exists so the readers can index it. Triage queries the readers; it does not enumerate `.findings/` files directly or re-implement what the readers already do. The index regenerates on every call, so it cannot drift from the directory.

## Where `.findings/` lives

`findings_dir` in `_lib.sh` anchors at the git repo root, so reviewers get the same target regardless of which subdirectory they invoke from. When the caller is outside a git repo (the test runner, for instance), it falls back to a CWD-relative `.findings`.

## Source

- [`_lib.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/scripts/_lib.sh) — head-field parsers and `findings_dir`.
- [`report-finding.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/scripts/report-finding.sh) — writer; head-field shape lives in its docstring.
- [`list-findings.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/scripts/list-findings.sh), [`query.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/scripts/query.sh), [`summarize.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/scripts/summarize.sh) — readers.
- [`changes.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/scripts/changes.sh) — scope picker.

## Related

- [Shared scripts](Shared-Scripts) — flag-level reference for each script.
- [reviewing-csharp](Reviewing-CSharp), [reviewing-documentation](Reviewing-Documentation), [reviewing-wiki](Reviewing-Wiki) — the producers.
- [triaging-findings](Triaging-Findings) — the consumer.
