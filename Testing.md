# Testing

A minimal bash test runner at [`plugins/skills/tests/run-tests.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/run-tests.sh) covers the shared scripts and any per-skill scripts. Tests live in `*_test.sh` files anywhere under the plugin; each `test_*` function runs in a fresh tmpdir under `set -e`.

## Running tests

```bash
plugins/skills/tests/run-tests.sh                     # discover and run every *_test.sh
plugins/skills/tests/run-tests.sh <path>...           # run tests in the given files or directories
NO_COLOR=1 plugins/skills/tests/run-tests.sh          # disable ANSI colors
```

The runner exports `$PLUGIN_ROOT` so tests can reference scripts under test by absolute path.

## Test file convention

- File names end in `_test.sh`.
- Each test is a function named `test_<something>`.
- Optional `setup()` runs before each test; `teardown()` runs after.
- Each test runs in a subshell with cwd set to a fresh tmpdir.
- A test fails if any command exits non-zero — the test runs with `set -e`.

## Assertion library

Built-in assertions, all returning non-zero on failure (which aborts the test under `set -e`):

- `assert_equal <expected> <actual> [<msg>]`
- `assert_contains <haystack> <needle> [<msg>]`
- `assert_not_contains <haystack> <needle> [<msg>]`
- `assert_match <string> <regex> [<msg>]`
- `assert_exit_code <expected> <actual> [<msg>]`
- `assert_file_exists <path> [<msg>]`
- `assert_file_not_exists <path> [<msg>]`

The assertion library is documented inline at the top of `run-tests.sh`.

## Coverage

Shared-script tests live under [`plugins/skills/tests/`](https://github.com/marklauter/claude/tree/main/plugins/skills/tests):

- [`report-finding_test.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/report-finding_test.sh) — writer behavior, slug collisions, type/severity/lens validation.
- [`list-findings_test.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/list-findings_test.sh) — reader output shape, missing-dir case.
- [`query_test.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/query_test.sh) — predicate combinations.
- [`summarize_test.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/summarize_test.sh) — counts, verdicts, lens breakdown.
- [`drop_test.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/drop_test.sh), [`file_test.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/file_test.sh) — triage mutations.

Per-skill tests live under `plugins/skills/skills/<skill>/tests/`:

- [`journaling/tests/`](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/journaling/tests) — `journal-entry`, `list-journal`, `query`.
- [`taking-notes/tests/`](https://github.com/marklauter/claude/tree/main/plugins/skills/skills/taking-notes/tests) — `take-note`, `list-notes`, `query`.

## Source

- [`plugins/skills/tests/run-tests.sh`](https://github.com/marklauter/claude/blob/main/plugins/skills/tests/run-tests.sh) — the runner and assertion library.

## Related

- [Shared scripts](Shared-Scripts) — what the shared tests cover.
- [Adding a skill](Adding-a-Skill) — when to add tests for a new skill's scripts.
