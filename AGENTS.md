# AGENTS.md: `bsafe`

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## What this package is

Other Blood tools link `bsafe` 0.5.0. Its public API is in [README.md](README.md); change both together.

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
- Every place in `src/redact.blood` that puts a mark into a line calls `Tally.take` with the part that goes. The report counts
  those calls. Never count marks in the text: one from before may stand in a secret.
- Open: in `password: f(?token=)` the inner value takes the `)`, so a second pass no longer sees a call and hides all of it.

- **One fence, two doors.** `check_path` and `CompiledFence` share `decide` in `src/fence.blood`. Extra patterns run before the
  built-in names, and their reason stays `matches an extra deny pattern`: callers read it.
- `src/fence_tests.blood` ends with the plain fence of 0.1.0. A faster fence has to agree with it on every verdict and reason.
  When a rule changes on purpose, change it in both places and say so in the commit. That happened once, in 0.5.0: copies of the
  files in `.kube`, `.docker` and `.config/gh`, and the token stores of `gcloud`.
- Open: a copy of a whole folder, such as `.ssh.bak/`, is let through.
- `bsafe.pinned` takes its fence as a closure, so that a policy and a compiled fence run through the same checks.
- A new suffix for a table in `src/fence.blood` has one dot, its first byte, or `secret_name` does not find it.

## Fixtures and V01 coverage

- Keep `bsafe.fixture` for disposable test data. Use the existing `.Fs` direct writer. No FFI grant, sync or rename.
  Pin each directory and refuse symlinks. Check the descriptor before truncation. Never use these helpers for state.
- Keep `bsafe.coverage` pure. Both JSON types must report incomplete coverage on any scope or count gap.
  A partial reason, truncation or continuation must prevent a complete result.
- Run the 2,000-file check on macOS and Linux. Verify all contents and keep the write phase under two seconds. Tests run side by
  side, so a test that changes many files on disk slows this one down. Use `std.sys.MemFs` where the real disk proves no more.

## Handles, cursors and the index (V04, V14, V06)

- **`src/handle.blood`:** an envelope or a cursor names something and permits nothing. Do not describe their hashes as proof of who
  wrote them. `decode_envelope` accepts only what `encode_envelope` writes, byte for byte. Any new field needs a new version.
- Redact a payload string by string, never as one text, so that it stays JSON. `audit_export_envelope` never fails and never shows
  a secret or an absolute home path. A new way to write such a path gets a line in the `homes` list of its test and a head in
  `HOME_HEADS` of `src/prop_gen.blood`. What only looks like one goes into `OTHER_HEADS`.
- A cursor holds hashes and a plain hint. Anything that may be a path is hashed in `encode_cursor` too, not only in
  `CursorToken.new`. Keep the four errors apart, and keep text from the input out of all errors.
- **`src/index.blood`:** `.Fs` only. No lock, database or FFI. Publish with `std.sys.Fs.write_atomic`. Change `INDEX_SCHEMA` with
  every change of the format or of an order, because the searches rely on the stored order, and when new languages get facts. The
  magic stays `BIDX1`, so that an older reader can say which version it does not know.
- The fence stands in three places: the extractor, the writer and the reader. Keep all three.
- **`src/index_lex.blood`, `src/index_extract.blood` and `src/index_native.blood` (Go, Rust, C):** one pass, no failure on broken
  code, and time in proportion to the length. A loop that looks ahead needs a limit, such as `MAX_AHEAD`. A scan over the head of a
  TypeScript declaration takes its limit from `ahead`: to the end of the file where no scan was before, so that 500 type parameters
  are no end, and `MIN_AHEAD` steps elsewhere. It has to move `read_to` to where it stopped, also when it found nothing. It steps with
  `over`, which always goes forward, and ends at a token for which `is_close` holds: that bracket closes around the place where
  the scan began. Never set an index to a `mate` without that check.
  In the return type of an arrow function, `opens_function_type` tells the `=>` of a function type from the one before the body, by the
  rules of the compiler. Do not take the first `=>`.
  A new shape gets a line in the exact list of its language's test, a piece in the `hostile text` test, and its words in the
  `any order of pieces` test. Strings do not go into signatures, and names from strings go through `safe_name`.
- `contract_diff` reads signatures, so what others rely on has to be in one. `type_parts` writes the members of a type in one way,
  whatever the layout. `whole_signature` ends a long one with a hash, made after the strings are hidden. Every signature of every
  language goes through it, most by way of `signature`. Give it the whole text, head included: what is cut before is not in the hash.
  `head_text` reads the tokens for it and keeps the time linear where heads stand in each other. Never call `cut_text` on a signature.
  `member_key` sorts the members of a TypeScript type by kind and name with a stable sort, so that overloads keep their order. Its key begins with the kind (`call:`, `prop:`), or a name such as `'()'` looks like one.
  `key_text` reads the escapes in a quoted name.
  `type_goes_on` decides where a line break ends a member, by the rules of the compiler. `goes_on` is for statements. `shown_to` keeps
  a type inside of a type from being read twice. A `;` at the end of an item of a `pub trait` means that it has no default:
  `is_required` in `src/impact.blood` relies on it.
- `read_export_lists` runs before the other facts of a script are read, because `export { a }` may stand before or behind `a`. `lead_of`
  joins it with the modifiers, so that both ways to export one name give one signature. `Listed` keeps `type` for each name on its own:
  never one flag for all names of a declaration. `read_js_default` reads what has no name or
  stands in brackets behind `export default`, and sets `taken`, so that `read_js_symbol` does not add it again.
- `contracts` in `src/impact.blood` joins the declarations of one name and kind in one file, where `has_order` says that their order
  counts. Methods stay apart, because `get a` and `set a` share a name.
- Each of Go, Rust and C has its own list of words that are no calls. A keyword of one is a name in the next, as `select` in C.
- A Vue file is read block by block. `template_end` and `tag_end` find the end of a block once, and a flag stops the search after
  the first slip, so that broken files stay linear and keep their script.
- After a change to a parser, compare it with another parser over a real code base. The exact lists in the tests came from that.
- Keep the limits in the `time: 200 files` test: 500 ms to build and write, 100 ms to read, merge and query.
- **`src/impact.blood` (`bsafe.fabric`):** pure, and it reads the sorted lists of a view only. Never lex or open a file there. When
  only a name ties a call to its target, set `by_name_only`. When a limit ends the walk, set `is_cut`. Everything that a query names
  gets depth 0 before the first call is followed. Of equally near calls `settle` keeps the surest and then the first name, and
  `begin` sorts the query, so that its order changes nothing. The walk over imports in `affected_tests` sorts the files as well:
  any new walk that a limit can end has to do so. What a deleted file had comes from `removed_symbols` of the view.
  Keep each question under 2 ms in the `time: a change` test.

## Property tests

- **`src/prop.blood`:** pure, without services. `assert_prop` alone needs `std.test.Asserts`. All values follow from the seed: no
  clock, no `std.sys.Random`, no `Map` order. A change to `Rng` or to `PIECES` changes what every seed means, in other tools too.
- **`src/prop_gen.blood`:** values with a shape. Each says what is true of it in a way that does not use the code under test. The
  seed rule holds here too: a new choice in a generator changes its later values.
- Every step of a shrinker has to be simpler than its value, or the tries run out. `prop: each step of a shrinker` checks that.
  `shrink_str`, `shrink_bytes` and `shrink_vec` give no value twice: `cut` names equal parts by their leftmost place.
  `.None` stands behind the last step only, because `count_steps` searches by halves.
- A law over random input needs a check that the input reaches the rule, as in `law: the random values reach the rules`.
- Laws use fixed seeds in `src/prop_tests.blood` and `src/prop_gen_tests.blood`, so that the same tests run everywhere.
  To look further, raise the seeds and keep what you find as an exact case in the tests of that module.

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
