# AGENTS.md: `bsafe`

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## What this package is

Other Blood tools link `bsafe` 0.3.0. Its public API is in [README.md](README.md); change both together.

- Blood only. No other language, wrapper or script, tests included.
- `caps: [.Fs]` and nothing more. No process, network, environment or terminal access, no `main`, no dependencies.
- `provide { std.sys.Host }` stands in `test` blocks only. Exported functions say `needs { std.sys.Fs }` or nothing.
- Functions stay at 450 lines or less.
- No real secrets, personal paths, private hosts or private repository names, in tests and docs too. Secrets in tests are made up.

## Rules for changes

- **Fail closed.** If a path cannot be proved, refuse it. If the end of a secret is not clear, take the rest of the line.
- **Say what is not proved.** A weaker proof gets its own `PinKind`, and the README says what it does not cover.
- Errors never hold a path or file content.
- Every loop over text takes time in proportion to its length. A new scan gets a line in the `hostile lines` test.
- A redaction rule needs a test for what it hides, one for what it must leave, and it must change nothing on a second pass.
  `expect` in `src/bsafe_tests.blood` checks the last one, and every cut between two chunks.

- **One fence, two doors.** `check_path` and `CompiledFence` share `decide` in `src/fence.blood`. Extra patterns run before the
  built-in names, and their reason stays `matches an extra deny pattern`: callers read it.
- `src/fence_tests.blood` ends with the fence of 0.1.0, unchanged. A faster fence has to agree with it on every verdict and
  reason. When a rule changes on purpose, change it in both places and say so in the commit.
- A new suffix for a table in `src/fence.blood` has one dot, its first byte, or `secret_name` does not find it.

## Fixtures and V01 coverage

- Keep `bsafe.fixture` for disposable test data. Use the existing `.Fs` direct writer. No FFI grant, sync or rename.
  Pin each directory and refuse symlinks. Check the descriptor before truncation. Never use these helpers for state.
- Keep `bsafe.coverage` pure. Both JSON types must report incomplete coverage on any scope or count gap.
  A partial reason, truncation or continuation must prevent a complete result.
- Run the 2,000-file check on macOS and Linux. Verify all contents and keep the write phase under two seconds.

## Before you commit

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test --show-output
blood test --seeds 3000 -k "redact: no part"
blood test --seeds 1000 -k "fence parity"
bsynth scan --repo . --json
```
