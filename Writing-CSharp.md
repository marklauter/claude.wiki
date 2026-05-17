# writing-csharp

The C# writing rubric. Type-driven design, immutability, pure functions, Result-based error handling, persistence ignorance, and modern-C# idioms — backed by analyzer-strict build gates.

## When it activates

Writing, refactoring, or reviewing C# or .NET code. Trigger phrases include "write a C# method," "refactor this controller," "review my domain model." Claude Code loads the skill when the user's prompt matches the `description:` line; activation is per-prompt, not per-file.

## What it prescribes

The Philosophy section names thirteen anchors that operationalize the design stance:

- Make invalid states unrepresentable — invariants land at construction; once a value exists it is trustworthy.
- Immutable by default — mutation is a deliberate carve-out.
- Pure functions over procedures — side effects to the boundary.
- Results, not exceptions — domain logic uses `Option`, `Either`, named variants; exceptions are for bugs and infrastructure.
- Fail loud when prevention fails — Armstrong's let-it-crash, at function granularity.
- The domain doesn't know how it's stored — persistence concerns live in their own layer.
- Inference, not annotation — `var` is the default.
- Modern idioms — current language vocabulary is the default.
- Performance where it matters — measure hot paths and optimize them; cold paths stay readable.
- Build gates are signal — warnings, analyzers, nullability, tests are ground truth.
- The first slice sets the pattern — invest disproportionate care in the first instance.
- One source of truth — every fact has one authoritative representation.
- The easy path is the correct path — make the right thing the path of least resistance.

The Guidance section operationalizes each anchor into concrete C# patterns. The Validation section names what the build gate enforces mechanically.

## Build gate

The skill ships [`build-gate.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-csharp/scripts/build-gate.sh) that drives the analyzer pass. The pair skill, [reviewing-csharp](Reviewing-CSharp), runs the gate first and writes findings only against what the gate cannot mechanically catch.

## Source

- [`SKILL.md`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-csharp/SKILL.md) — the canonical rubric.
- [`build-gate.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/skills/writing-csharp/scripts/build-gate.sh) — the analyzer gate.

## Related

- [reviewing-csharp](Reviewing-CSharp) — judges C# diffs against this rubric.
- [Skill anatomy](Skill-Anatomy) — the SKILL.md shape.
