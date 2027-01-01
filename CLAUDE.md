# CLAUDE.md: `bsafe`

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you
   write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): Blood only, `caps: [.Fs]`, `provide { std.sys.Host }` in tests only, fail closed.
3. Gate: `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test --show-output`, the same tests with `--release`, then
   `bsynth scan --repo . --json` and `blint check --repo . --json` with `--pack blood` and `--pack docs`. No findings, on macOS and Linux.
4. The public API in [README.md](README.md) changes with the code, in the same commit.
5. Use `bsafe.fixture` only for disposable tests. Keep directory pins, no-follow opens and
   the 2,000-file time check. Preserve the V01 JSON fields and completeness checks in `bsafe.coverage`.
6. New in `bsafe` 0.4.0: `bsafe.handle` (V04 envelopes and audit exports, V14 cursors) and `bsafe.index` (V06 snapshot, worktree
   overlay, extractor and queries). Handles never hold a path or a secret. The index never holds a fenced file, takes no lock and
   keeps its lists in search order. A change of either format needs a new version number. Rules: [AGENTS.md](AGENTS.md).
7. `bsafe.prop` holds laws against random values and shrinks what breaks them. Use it for a new parser or redaction rule, with fixed
   seeds and a check that the input reaches the rule. Everything in it follows from the seed: no clock and no services.
