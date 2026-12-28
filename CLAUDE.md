# CLAUDE.md: `bsafe`

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you
   write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): Blood only, `caps: [.Fs]`, `provide { std.sys.Host }` in tests only, fail closed.
3. Gate: `blood check && blood lint && blood test`, then `bsynth scan --repo . --json`. No findings.
4. The public API in [README.md](README.md) changes with the code, in the same commit.
