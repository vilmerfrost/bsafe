# AGENTS.md: `bsafe`

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## What this package is

Other Blood tools link `bsafe` 0.4.0. Its public API is in [README.md](README.md); change both together.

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
  `expect` in `src/bsafe_tests.blood` checks the last one, byte by byte as well, and `expect_cut` every pair of cuts.
- A second pass sees the output. So `Quotes` goes over what stands in the place of a hidden value, and `take_line` holds back
  the rest of a line behind a secret from the lines before. Flush the held lines before you look at what is open.
- Open: in `password: f(?token=)` the inner value takes the `)`, so a second pass no longer sees a call and hides all of it.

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

## Handles, cursors and the index (V04, V14, V06)

- **`src/handle.blood`:** an envelope or a cursor names something and permits nothing. Do not describe their hashes as proof of who
  wrote them. `decode_envelope` accepts only what `encode_envelope` writes, byte for byte. Any new field needs a new version.
- Redact a payload string by string, never as one text, so that it stays JSON. `audit_export_envelope` never fails and never shows
  a secret or an absolute home path. A new way to write such a path gets a line in the `homes` list of its test.
- A cursor holds hashes and a plain hint. Anything that may be a path is hashed in `encode_cursor` too, not only in
  `CursorToken.new`. Keep the four errors apart, and keep text from the input out of all errors.
- **`src/index.blood`:** `.Fs` only. No lock, database or FFI. Publish with `std.sys.Fs.write_atomic`. Change `INDEX_SCHEMA` with
  every change of the format, and with every change of an order, because the searches rely on the stored order.
- The fence stands in three places: the extractor, the writer and the reader. Keep all three.
- **`src/index_lex.blood` and `src/index_extract.blood`:** one pass, no failure on broken code, and time in proportion to the
  length. A loop that looks ahead needs a limit. It steps with `over`, which always goes forward, and ends at a token for which
  `is_close` holds: that bracket closes around the place where the scan began. Never set an index to a `mate` without that check.
  A new shape gets a line in the exact list of its language's test, a piece in the `hostile text` test, and its words in the
  `any order of pieces` test. Strings do not go into signatures, and names from strings go through `safe_name`.
- After a change to a parser, compare it with another parser over a real code base. The exact lists in the tests came from that.
- Keep the limits in the `time: 200 files` test: 500 ms to build and write, 100 ms to read, merge and query.

## Property tests

- **`src/prop.blood`:** pure, without services. `assert_prop` alone needs `std.test.Asserts`. All values follow from the seed: no
  clock, no `std.sys.Random`, no `Map` order. A change to `Rng` or to `PIECES` changes what every seed means, in other tools too.
- Every step of a shrinker has to be simpler than its value, or the tries run out. `prop: each step of a shrinker` checks that.
- A law over random input needs a check that the input reaches the rule, as in `law: the random values reach the rules`.
- Laws use fixed seeds in `src/prop_tests.blood`, so that the same tests run everywhere. To look further, raise the seeds and keep
  what you find as an exact case in the tests of that module.

## Before you commit

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test --show-output
BLOOD_NO_VERDICT_CACHE=1 blood test --release
blood test --seeds 3000 -k "redact: no part"
blood test --seeds 1000 -k "fence parity"
blood test --seeds 3000 -k "any order of pieces"
bsynth scan --repo . --json
blint check --repo . --pack blood --json
blint check --repo . --pack docs --json
```

Run the first two lines and `bsynth` on Linux x86-64 as well.
