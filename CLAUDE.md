# CLAUDE.md: `bsafe`

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you
   write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): Blood only, `caps: [.Fs]`, `provide { std.sys.Host }` in tests only, fail closed.
3. Gate: `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test --show-output`, then `bsynth scan --repo . --json`. No findings.
4. The public API in [README.md](README.md) changes with the code, in the same commit.
5. In `bsafe` 0.3.0, use `bsafe.fixture` only for disposable tests. Keep directory pins, no-follow opens and
   the 2,000-file time check. Preserve the V01 JSON fields and completeness checks in `bsafe.coverage`.
