# journaling

Engineering-notebook-style entries under `docs/journal/` — dated, append-only records of what was attempted, what happened, and what was decided. The chronological counterpart to [taking-notes](Taking-Notes).

## When it activates

Triggers on "log this," "journal this," "add a journal entry," "record what we just did," "wrap up the session." The journal captures process — failed attempts, abandoned approaches, hypotheses that did not survive contact with reality.

## What it produces

- File: `docs/journal/YYYY-MM-DD-HHMM-<slug>.md`. The date-and-time prefix gives `ls` chronological order for free and disambiguates same-day entries.
- Shape: H1 title, date/time head, body covering one OODA cycle — one experiment, one session, or one decision.
- Mutation: append-only. Once an entry is written, it is immutable; corrections become new entries that reference the old.

## Principles worth lifting

- Append-only; the past is fixed.
- Time is the spine — entries are ordered by time, topics layered on with tags and cross-references.
- The journey is the artifact — failed attempts belong in the journal.
- Intent before outcome — write the hypothesis before running the experiment.
- One cycle, one entry — two cycles get two entries.
- Link to notes — when an entry causes a note to be created or updated, link to it; the graph between journal and notes is the connective tissue.

## Workflow

[Scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/journaling/scripts) under `plugins/skills/skills/journaling/scripts/`:

- [`journal-entry.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/journaling/scripts/journal-entry.sh) — `journal-entry.sh <title> <tags> <summary> < body.md`. The writer chooses the title; the script chooses the filename. No `--force` — entries are append-only.
- [`list-journal.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/journaling/scripts/list-journal.sh) — enumerates entries chronologically.
- [`query.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/journaling/scripts/query.sh) — predicate-driven search.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/journaling/SKILL.md) — the canonical rubric.
- [`scripts/`](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/journaling/scripts) — `journal-entry.sh`, `list-journal.sh`, `query.sh`.

## Related

- [taking-notes](Taking-Notes) — the wiki-page sibling. Journal records change; notes record state.
- [writing-documentation](Writing-Documentation) — the prose spine entries inherit.
