# bsafe

The Blood tools share `bsafe` 0.3.0. It uses pure Blood `0.0.28`, has no dependencies or program, and needs
only the `.Fs` capability. Existing 0.2.0 dependency grants still work.

| Module | Question |
|---|---|
| `bsafe.fence` | Is this path the name of a secret? |
| `bsafe.pinned` | Does this path stay inside the root, and is the file I opened the one I checked? |
| `bsafe.redact` | Which parts of this text must nobody see? |
| `bsafe.fixture` | How can a test create thousands of disposable files quickly? |
| `bsafe.coverage` | Did the operation cover the requested scope and return all its results? |

```blood
namespace app

pub fn main() fails { std.sys.IoError } {
    provide { std.sys.Host } {
        let policy = bsafe.fence.FencePolicy.default()
        let file = try { bsafe.pinned.read_file_safe(policy, ".", "docs/setup.md", 1_000_000)? } catch {
            e => { std.sys.Stdio.eprintln(e.message()); return }
        }
        std.sys.Stdio.write_out(bsafe.redact.redact_bytes(file.bytes))?
    }
}
```

## Add it to a package

A `.Path` dependency resolves only inside one workspace, so both packages need a `workspace.blood` in a folder above
them:

```blood
Workspace { members: ["app", "bsafe"] }
```

```blood
Dep { name: "bsafe", source: .Path { path: "../bsafe" }, caps: [.Fs] }
```

A package on its own names a commit instead. Run `blood pkg lock` afterwards.

```blood
Dep { name: "bsafe", source: .Git { url: "https://github.com/vilmerfrost/bsafe.git", rev: "<40-digit commit>" }, caps: [.Fs] }
```

## `bsafe.fence`

```blood
pub struct FencePolicy {
    extra_deny_globs: Vec<str> = [], allow_exact_paths: Vec<str> = [],
    allow_env_examples: bool = false, allow_ssh_config: bool = false, reject_hardlinks: bool = true,
}
pub fn FencePolicy.default() -> FencePolicy
pub enum FenceVerdict { Allow, Deny { reason: str } }
pub fn FenceVerdict.is_allowed(v: FenceVerdict) -> bool
pub fn check_path(policy: FencePolicy, rel_path: str) -> FenceVerdict

pub fn CompiledFence.new(policy: FencePolicy) -> CompiledFence
pub fn CompiledFence.check_path(fence: CompiledFence, rel_path: str) -> FenceVerdict
pub fn CompiledFence.is_allowed(fence: CompiledFence, rel_path: str) -> bool
pub fn CompiledFence.policy(fence: CompiledFence) -> view FencePolicy
```

`check_path` looks at the name only. It ignores case, takes `/` and `\` as separators and skips empty segments and `.`.
It applies the built-in rules and extra deny patterns both before and after resolving `..` lexically. This keeps
`.aws/../notes` fenced and catches `.kube/cache/../config`. Use `resolve_safe` to check containment and links.

- **Environment:** `.env`, `.env.*`, `*.env`, `.envrc`. `allow_env_examples` lets files named `.env.example`,
  `.env.sample` and `.env.template` through.
- **Keys and bundles:** `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.p8`, `*.jks`, `*.keystore`, `*.keytab`, `*.kdbx`, `*.ppk`,
  `*.gpg`, `*.asc` and similar, and `id_rsa`, `id_ed25519`, `id_ecdsa`, `id_dsa`. `id_rsa.pub` passes. An `.asc` file
  may be a public signature; its name does not tell, so it is refused.
- **Credential filenames:** `credentials`, `.git-credentials` and filenames containing `credentials` that end in
  `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.conf`, `.xml`, `.txt`, `.properties`, `.csv`, `.plist`, `.db`,
  `.sqlite`, `.sqlite3`, `.bak` or `.old`. Other rules still cover `.env`, `.pem`, `.key` and `.secret`.
  `src/credentials.ts` and `docs/credentials.md` pass.
- **Other secrets:** `secrets.{json,yaml,yml,toml}`, `*.secret`, `*.secrets`, `.netrc`, `.npmrc`, `.pypirc`, `.pgpass`,
  `.my.cnf`, `kubeconfig`, `.kube/config`, `.docker/config.json`, `.dockercfg`, `.config/gh/hosts.yml`, `local.settings.json`,
  service account JSON, and everything in `.ssh`, `.aws`, `.azure` and `.gnupg`. `*.pub` in `.ssh` passes, and `.ssh/config`
  with `allow_ssh_config`.
- **Terraform:** `terraform.tfstate`, `terraform.tfstate.*`, `*.tfvars` and `*.tfvars.json`, including auto-loaded files.
- **Copies and other spellings:** `client.pem.bak`, `.env~`, `client.pem::$DATA`, `client.pem.`, and letters that macOS
  takes for ASCII ones.

In `extra_deny_globs`, `*` and `?` stay in one segment and `**` crosses segments. A pattern without `/` is held against each
segment, one with `/` against the path from the root. A pattern that matches a folder refuses what is below it.
`allow_exact_paths` wins over deny rules. It matches the requested path with case and `..` preserved, ignoring
separator differences, empty segments and `.`.

Extra patterns come first: a path that one of them matches is refused with the reason `matches an extra deny pattern`, also
when a built-in rule would refuse it.

### Many paths, one policy

`check_path` reads the patterns again on every call. Code that walks a folder compiles them once:

```blood
let fence = bsafe.fence.CompiledFence.new(bsafe.fence.FencePolicy { extra_deny_globs: ["*.sqlite", "build/**"] })
for path in paths { if fence.is_allowed(path) { show(path) } }
```

Both give the same verdict and the same reason for every path. `CompiledFence` keeps its own copy of the policy, so a later
change to the policy does not reach it. `fence.policy()` lends that copy to the functions of `bsafe.pinned`.

Without extra patterns, a lower-case ASCII path without `\` and `..` is checked in place, without a heap allocation.
`CompiledFence` holds to that with extra patterns too, as long as each has fewer than 64 steps (a character, `?`, `*` or `**`).

| Twelve source paths, median | 0.1.0 | 0.2.0 | |
|---|---|---|---|
| `check_path`, default policy | 4.2 µs | 0.81 µs | 5.2x |
| `check_path`, eight patterns | 61 µs | 7.3 µs | 8.4x |
| `CompiledFence`, eight patterns | 61 µs | 5.6 µs | 10.8x |

Measured on an Apple silicon Mac with `blood bench -k fence`, both versions built with Blood `0.0.28`. On Linux
x86-64 the same rows give 5.0x, 10.4x and 12.3x.

## `bsafe.pinned`

```blood
pub fn resolve_contained(root: str, rel_path: str) -> Contained needs { std.sys.Fs } fails { PinnedError }
pub fn resolve_safe(policy: FencePolicy, root: str, rel_path: str) -> Contained needs { std.sys.Fs } fails { PinnedError }
pub fn read_file_safe(policy: FencePolicy, root: str, rel_path: str, max_bytes: u64) -> SafeFile needs { std.sys.Fs } fails { PinnedError }

pub struct Contained { root: str, path: str, rel: str, stat: std.sys.Stat }
pub struct SafeFile { bytes: Vec<u8>, path: str, rel: str, stat: std.sys.Stat, pin: PinKind }
pub enum PinKind { VolumeId, ProcFd, PathId }
pub enum PinnedError {
    BadPath { why: str }, BadRoot, Escapes, Fenced { reason: str }, NotFound, NotRegular,
    HardLinked { links: u64 }, TooLarge { size: u64, limit: u64 }, Changed, Io { kind: std.sys.IoKind },
}
pub fn PinnedError.message(e: PinnedError) -> str
```

`resolve_contained` follows the path one segment at a time and refuses `..` and links that leave the root. Links that stay
inside are followed. `resolve_safe` adds the fence, for the path as asked for and for the path it leads to, so
`notes.txt -> .env` is refused. `read_file_safe` then opens the file and proves that it is the one that was checked. No
error holds the path. A failure never comes with bytes.

### What the proof is worth

Blood `0.0.28` has no `openat` behind `.Fs`. `SafeFile.pin` says what stood in for it:

- **`VolumeId` (macOS):** the file is opened as `/.vol/<device>/<inode of its folder>/<name>`, after one lookup for each
  folder from `/` on. Nobody can lead the open elsewhere by swapping a folder for a link.
- **`ProcFd` (Linux):** `/proc/self/fd` names the open file, and that has to be the checked path. The tests pass on
  Linux x86-64.
- **`PathId` (neither is there):** the path is resolved again after the read and still has to lead to the open file.
  Someone who swaps a folder at both moments goes unseen. Refuse this value if that matters to you.

In all three cases the open does not follow a link, the descriptor has to be the regular file that was checked, and its
size, times and link count must not move during the read. A file that is replaced meanwhile is tried again, three times in
all, and then fails `Changed`. Two things stay out of reach: a write that keeps the size and puts both times back, and what
happens after the call returns. `resolve_contained` and `resolve_safe` hold for the moment of the call only.

A second hard link may have a fenced name, so files with one are refused. Package managers that link files into place need
`reject_hardlinks: false`. Windows is not supported.

## `bsafe.redact`

```blood
pub const MARK: str = "[REDACTED]"
pub const MAX_LINE: u64 = 8_388_608
pub fn redact(text: str) -> str
pub fn redact_bytes(text: [u8]) -> Vec<u8>
pub fn is_secret_key(name: str) -> bool
pub fn Redactor.new() -> Redactor
pub fn Redactor.with_max_line(bytes: u64) -> Redactor
pub fn Redactor.feed(mut r: Redactor, chunk: [u8], mut out: std.bytes.Bytes)
pub fn Redactor.finish(mut r: Redactor, mut out: std.bytes.Bytes)
```

For a stream, `feed` takes chunks cut anywhere and `finish` ends it. Output comes one line late or more, because a secret
must be seen whole. `Redactor` replaces a line over its limit as a whole; `redact` has no limit.

- **Private keys:** PEM and PGP blocks, also without their end, without their beginning, in a diff, or in one JSON string.
- **URLs:** the password in `scheme://user:password@host`, up to the last `@`.
- **Tokens:** AWS, GitHub, GitLab, OpenAI and Anthropic, Stripe, Google, npm, PyPI and Hugging Face shapes, JWTs,
  and `Bearer <token>`. Slack prefixes include `xoxb-`, `xoxp-`, `xoxa-`, `xoxr-`, `xoxs-`, `xoxc-`, `xoxd-`, `xoxe-`,
  `xoxe.` and `xapp-` with at least eight token characters after the prefix.
- **Values under a secret name:** `.env`, YAML with blocks, JSON (also escaped), XML, command-line flags, query strings,
  HTTP headers, and `name: DB_PASSWORD` followed by `value: ...`.

Names are judged by their words, so `comment`, `author_id`, `public_key`, `token_count` and `max_tokens` stay.

### Limits

When the end of a secret is not clear, the rest of the line goes. Expect too much rather than too little: in source code,
`let token = next()` loses its right side. Redacted text is for reading, not for parsing or writing back.

It does not find:

- a secret with no known shape and no telling name, such as `x = "hunter2"`, `setenv("DB_PASSWORD", "x")` or `curl -u me:x`
- the later lines of a list or an unquoted YAML value that goes on over several lines
- values with harmless names inside a secret map: `secrets: { db: "x" }`
- encoded text, such as a base64 Kubernetes secret under a harmless name

## `bsafe.fixture`

**Use these helpers only for disposable test data in a private scratch directory.** A reader can see a partial
write. Keep `std.sys.Fs.write` for durable production state and `std.sys.Fs.write_atomic` for atomic replacement.

```blood
pub fn write_fixture_bytes(path: str, data: [u8]) needs { std.sys.Fs } fails { std.sys.IoError }
pub fn write_fixture_text(path: str, text: str) needs { std.sys.Fs } fails { std.sys.IoError }
pub fn write_fixture_tree(root: str, entries: Vec<(str, str)>) needs { std.sys.Fs } fails { std.sys.IoError }
```

```blood
test "source tree" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("sources")?
        defer std.r#test.TempDir.close(move tmp)?
        bsafe.fixture.write_fixture_tree(tmp.path(), [("src/a.txt", "a"), ("src/b.txt", "b")])?
        assert std.sys.Fs.read_text("${tmp.path()}/src/a.txt")? == "a"
    }
}
```

Single files need an existing parent. The tree helper takes an existing root and creates directories below it
in entry order. Each pair holds a relative path and UTF-8 text. Empty components, `.`, `..`, backslashes and NUL
bytes are invalid in entries. Errors keep the I/O kind and clear the path. Earlier writes remain in place.

Use a real directory path, such as `TempDir.path()`. The writers reject `..` and symlinks even in the root path.
Each lookup uses a held directory via Linux `/proc/self/fd` or macOS `/.vol`. The call fails if it cannot verify
the directory identity. Blood's `ReadWriteCreateNoFollow` sets `O_NOFOLLOW` and creates files with mode `0644`
subject to umask. The writer checks for a single-link regular file before truncating it, then writes and closes
without a temporary file, rename or `fsync`. A concurrent rename can move a held directory, and another writer
can still change the contents.

## `bsafe.coverage`

Use V01 metadata beside the operation's results. Both types derive `std.Json` and need no host services.

```blood
let meta = bsafe.coverage.EnvelopeMeta {
    coverage: bsafe.coverage.ScopeCoverage {
        requested_scope: "src", effective_scope: "src", scanned: 20,
        excluded: 1, omitted: 2, partial_reason: .Some("read limit")
    },
    truncated: true, next_cursor: .Some("page-2")
}
assert !meta.is_complete()
let json = std.json.encode(meta)
```

Use the same spelling for equivalent scopes. Count examined items in `scanned`, items skipped by policy in
`excluded`, and other missing items in `omitted`. All three counts are `u64`. Set `partial_reason` when the
operation cannot cover the scope, even when the missing count is unknown. The two optional strings use
`.None` for absence. The two gap counts default to zero and `truncated` defaults to false.

`ScopeCoverage.is_complete()` requires matching nonempty scopes, zero exclusions and omissions, and no partial
reason. A scan of an empty directory can report zero items. `EnvelopeMeta.is_complete()` also requires an
untruncated result with no next cursor. Check it before treating zero matches as proof of absence.

## Develop

```sh
blood check && blood lint && blood test
blood test --seeds 3000 -k "redact: no part"   # random passwords and keys cut anywhere
blood test --seeds 1000 -k "fence parity"      # random paths and patterns against the fence of 0.1.0
BLOOD_NO_VERDICT_CACHE=1 blood test -k "fixture: 2000" --show-output
blood bench -k fence
bsynth scan --repo . --json
```

MIT license.
