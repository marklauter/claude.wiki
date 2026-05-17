# taking-notes

Atomic wiki-style notes under `docs/notes/` — one topic per page, titled by identity, always representing the current state of an idea. Git carries the history. The wiki-page counterpart to [journaling](Journaling)'s engineering notebook.

## When it activates

Triggers on phrases like "write this down," "save this for later," "take a note," "record this," "capture an open question." Discoveries and unresolved questions are equally first-class — a note titled with a question is as legitimate as one titled with an answer.

## What it produces

- File: `docs/notes/<slug>.md`. Slug derives from the title — lowercase, non-alphanumerics replaced with dashes.
- Shape: H1 title, body in the present tense representing the current understanding. Observation and interpretation are kept distinct. Speculation is labeled.
- Mutation: totally mutable. The same note evolves as the idea evolves — no `-v2.md` companion files, no "previously we thought X" sections. Revision history lives in git.

## Workflow

The skill ships [scripts](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/taking-notes/scripts) under `plugins/skills/skills/taking-notes/scripts/`:

- [`take-note.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/taking-notes/scripts/take-note.sh) — `take-note.sh [--force] <title> <tags> <summary> < body.md`. Tags are free-form, comma-separated, may be empty (pass `""`).
- [`list-notes.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/taking-notes/scripts/list-notes.sh) — enumerates existing notes by reading their head fields.
- [`query.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/taking-notes/scripts/query.sh) — predicate-driven search over the notes directory.

Before composing, run `list-notes.sh` to find prior notes on the topic. A new file is for a new topic; the same file evolves to reflect the current truth about its own topic.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/taking-notes/SKILL.md) — the canonical rubric.
- [`scripts/`](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/taking-notes/scripts) — `take-note.sh`, `list-notes.sh`, `query.sh`.

## Related

- [journaling](Journaling) — dated, append-only entries that tell the story of how the notes got to their current state.
- [writing-documentation](Writing-Documentation) — the prose spine notes inherit.
