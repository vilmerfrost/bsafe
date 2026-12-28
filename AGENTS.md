# AGENTS.md: `bsafe`

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## What this package is

A library that other Blood tools link. Its public API is in [README.md](README.md); change both together.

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

## Before you commit

```sh
blood check && blood lint && blood test
blood test --seeds 3000 -k "redact: no part"
bsynth scan --repo . --json
```
