# bsafe

The Blood tools share `bsafe` 0.5.0. It uses pure Blood `0.0.30`, has no dependencies or program, and needs
only the `.Fs` capability. Dependency grants for 0.2.0 to 0.4.0 still work, and every earlier function keeps its signature.

Two things need care when you move from 0.4.0. Index files have schema 2, so an index of 0.4.0 fails `UnsupportedVersion` and
has to be built again. `IndexLang` also names `C`, `Go` and `Rust`, so a `match` over it without `_` needs arms for them.

| Module | Question |
|---|---|
| `bsafe.fence` | Is this path the name of a secret? |
| `bsafe.pinned` | Does this path stay inside the root, and is the file I opened the one I checked? |
| `bsafe.redact` | Which parts of this text must nobody see? |
| `bsafe.fixture` | How can a test create thousands of disposable files quickly? |
| `bsafe.coverage` | Did the operation cover the requested scope and return all its results? |
| `bsafe.handle` | How does one tool hand a result or a position to the next without a path or a secret in it? |
| `bsafe.index` | Which files, symbols, imports and calls does this repository have, with the changes of this worktree? |
| `bsafe.fabric` | What does this change reach, which tests should run, and which public names did it break? |
| `bsafe.prop` | Does this law hold for random values, do two implementations agree, and what is the smallest value that says no? |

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
  service account JSON, the token stores of `gcloud` (`.config/gcloud/access_tokens.db` and `credentials.db`, with the files
  that SQLite leaves beside them), and everything in `.ssh`, `.aws`, `.azure` and `.gnupg`. `*.pub` in `.ssh` passes, and
  `.ssh/config` with `allow_ssh_config`.
- **Terraform:** `terraform.tfstate`, `terraform.tfstate.*`, `*.tfvars` and `*.tfvars.json`, including auto-loaded files.
- **Copies and other spellings:** `client.pem.bak`, `.env~`, `client.pem::$DATA`, `client.pem.`, and letters that macOS
  takes for ASCII ones. Names that count only in their folder have copies too: `.kube/config.bak`, `.docker/config.json~`,
  `.config/gh/hosts.yml.old` and `.kube/.config.swp`. A copy of a whole folder, such as `.ssh.bak/`, is not seen.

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
change to the policy does not reach it. `fence.policy()` lends that copy. To read many files, give the fence itself to
`resolve_safe_compiled` and `read_file_safe_compiled`.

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
pub fn resolve_safe_compiled(fence: CompiledFence, root: str, rel_path: str) -> Contained needs { std.sys.Fs } fails { PinnedError }
pub fn read_file_safe_compiled(fence: CompiledFence, root: str, rel_path: str, max_bytes: u64) -> SafeFile needs { std.sys.Fs } fails { PinnedError }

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
error holds the path. A failure never comes with bytes. The two functions that end in `_compiled` check the same and answer the
same. They read the extra patterns once for all files and not again for each.

### What the proof is worth

Blood `0.0.30` has no `openat` behind `.Fs`. `SafeFile.pin` says what stood in for it:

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

pub fn redact_with_report(s: str) -> RedactReport
pub struct RedactReport { text: str, changed: bool, redactions: u64, kinds: Vec<RedactKind> }
pub enum RedactKind { PrivateKey, UrlPassword, Token, Value }
pub fn RedactKind.label(kind: RedactKind) -> str
```

`redact_with_report` gives the text of `redact`, and says which rules found something and how many marks they left. Two secrets
behind one mark count once. A mark that was there before does not count, also when it stood inside a secret and went with it. The
report holds no part, length or place of a secret.

For a stream, `feed` takes chunks cut anywhere and `finish` ends it. Output comes one line late or more, because a secret
must be seen whole. Above its default 8 MiB limit (or any `with_max_line` of at least 64 KiB), `Redactor` flushes longer
lines mid-line at a safe boundary with a 16 KiB tail overlap carried forward and tracks oversized quoted or unquoted secret
values across flush boundaries in bounded memory, producing the same output as `redact` across chunk splits. To keep memory
and per-`feed` output bursts strictly bounded, unquoted values stop looking past a contiguous whitespace gap over 32 KiB
(32,768 spaces/tabs) or a trailing key name over 512 bytes and fail closed identically in both `redact` and `Redactor`.
Smaller explicit `with_max_line` limits (below 64 KiB) fail closed and replace any line over the limit as a whole with
`[REDACTED]`; `redact` has no line-length limit.

- **Private keys:** PEM and PGP blocks, also without their end, without their beginning, in a diff, or in one JSON string.
- **URLs:** the password in `scheme://user:password@host`, up to the last `@`.
- **Tokens:** AWS, GitHub, GitLab, OpenAI and Anthropic, Stripe, Google, npm, PyPI, Hugging Face, DigitalOcean (`dop_v1_`,
  `doo_v1_`, `dor_v1_`), SendGrid (`SG.`), HashiCorp Vault (`hvs.`, `hvb.`, `hvr.`) and age (`AGE-SECRET-KEY-`) shapes, JWTs,
  and `Bearer <token>`. Slack prefixes include `xoxb-`, `xoxp-`, `xoxa-`, `xoxr-`, `xoxs-`, `xoxc-`, `xoxd-`, `xoxe-`,
  `xoxe.` and `xapp-` with at least eight token characters after the prefix.
- **Values under a secret name:** `.env`, YAML with blocks, JSON (also escaped), XML, command-line flags, query strings,
  HTTP headers, and `name: DB_PASSWORD` followed by `value: ...`. Secret HTTP headers such as `Authorization`,
  `Proxy-Authorization`, `Cookie`, and `Set-Cookie` intentionally redact the entire header value to end of line (or to the
  closing quote when quoted, as in `curl -H "Authorization: ..."` or JSON), including the scheme — so
  `Authorization: Bearer ...` becomes `Authorization: [REDACTED]`.

Names are judged by their words, so `comment`, `author_id`, `public_key`, `token_count` and `max_tokens` stay. `github_pat`,
`GITLAB_PAT`, `BASIC_AUTH` and `X-Auth` are secret, and `glob_pat` is not.

### Limits

When the end of a secret is not clear, the rest of the line goes. Lines are split on LF (`\n`): CRLF (`\r\n`) endings are
preserved outside redacted values, whereas a bare CR (`\r` without `\n`) stays part of the current line and does not end an
unquoted secret. Benign code calls and expressions such as `let token = next()` or `const token = lexer.next();` preserve
their right side, while secret literals (including wrapped calls such as `Some("...")`) are redacted. Still, expect too
much rather than too little on ambiguous text: redacted text is for reading, not for parsing or writing back.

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

## `bsafe.handle`

Envelopes (V04) name a result. Cursors (V14) name a position in a listing. Neither proves who made it: the hashes in
them find damage, and anyone can compute them. Do not use either as a permission.

### Envelopes

```blood
pub enum HandleKind { Prep, Prove, Search, Diff, Check, Test, Index, Custom { name: str } }
pub struct HandleEnvelope {
    version: u32 = ENVELOPE_VERSION, kind: HandleKind, handle_id: str, repo_hash: str, tree_hash: str,
    trace_id: str = "", created_epoch_ms: u64, ok: bool, summary: str = "", payload_json: str = "null",
}
pub enum EnvelopeErr { Malformed, UnsupportedVersion { got: u64 }, BadField { field: str }, BadPayload, BadTag, TooLarge }
pub fn encode_envelope(env: HandleEnvelope) -> str fails { EnvelopeErr }
pub fn decode_envelope(raw: str) -> HandleEnvelope fails { EnvelopeErr }
pub fn audit_export_envelope(env: HandleEnvelope) -> str
pub fn strip_home_paths(text: str) -> str
pub fn HandleKind.label(kind: HandleKind) -> str
pub fn EnvelopeErr.message(e: EnvelopeErr) -> str
```

```blood
let text = bsafe.handle.encode_envelope(bsafe.handle.HandleEnvelope {
    kind: .Search, handle_id: "search:7f3a", repo_hash: "a1b2c3d4", tree_hash: "0f1e2d3c", created_epoch_ms: 1_750_000_000_000,
    ok: true, summary: "3 matches", payload_json: "{\"count\":3}"
})?
let env = bsafe.handle.decode_envelope(text)?
```

`encode_envelope` writes one line of JSON with the fields in a fixed order and a SHA-256 tag, so equal envelopes give equal
text. `decode_envelope` accepts only that exact form: an unknown, missing or repeated field, another order, extra spaces or a
changed byte is refused. The limit is `MAX_ENVELOPE_BYTES`, 8 MiB.

- **Names:** `handle_id`, `repo_hash`, `tree_hash` and `trace_id` have up to 128 letters, digits, `.`, `_`, `-` and `:`. Only
  `trace_id` may be empty. A path or a known token shape fails with `BadField`. A custom kind has 1 to 32 characters from
  `a-z`, `0-9`, `_` and `-`.
- **Secrets:** `encode_envelope` redacts the summary and the payload. The payload is redacted string by string, after its
  escapes are read, so it is still JSON. Everything below a secret name goes, except `true`, `false` and `null`. So do
  `["--password", "x"]` and `{"name": "DB_PASSWORD", "value": "x"}`. Without a finding, the text comes back exactly.
- **Audit export:** `audit_export_envelope` is for logs and people. It never fails: what cannot be shown becomes `[REDACTED]`.
  It also replaces absolute home paths with `[HOME]`, as `strip_home_paths` does. `decode_envelope` refuses an export.

`strip_home_paths` knows `/Users/<name>`, `/home/<name>`, `/root`, `C:\Users\<name>` and `~name/`, also percent-encoded, with
doubled separators, in a `file:` URL, or as a folder name like `-Users-<name>-src`. The path goes to its end. What only looks
like a home folder stays: a relative path such as `src/home/index.ts`, a folder further inside such as `/var/www/users/alice`,
and a URL with a host such as `https://example.com/users/alice`. A URL goes on behind brackets that it opened itself, as in
`https://example.com/a(b)/home/x`. `https://file/home/x` names a host called `file`, but behind the scheme of an editor, as in
`vscode://file/home/<name>/x`, that is a local file. In the query of a URL, a value that is a home path goes all the same:
`?file=/Users/<name>/x`. The [limits of `redact`](#limits) hold here too: a secret with no known shape and no
telling name is not found.

### Cursors

```blood
pub struct CursorToken {
    scope_hash: str, tree_fingerprint: str, offset: u64, limit: u64, key_hint: str = "", schema_ver: u32 = CURSOR_SCHEMA,
}
pub enum CursorErr { Malformed, UnsupportedVersion, ScopeMismatch, StaleTree }
pub fn CursorToken.new(scope: str, tree: str, offset: u64, limit: u64, key_hint: str) -> CursorToken
pub fn encode_cursor(tok: CursorToken) -> str
pub fn decode_and_revalidate_cursor(opaque: str, expected_scope_hash: str, current_tree_fingerprint: str) -> Result<CursorToken, CursorErr>
pub fn scope_hash(parts: [str]) -> str
pub fn tree_fingerprint(parts: [str]) -> str
pub fn safe_hint(hint: str) -> str
pub fn CursorErr.message(e: CursorErr) -> str
```

```blood
let scope = bsafe.handle.scope_hash(["/srv/app", "query=find"])
let tree = bsafe.handle.tree_fingerprint(["<commit>", "<state of changed files>"])
let next = bsafe.handle.encode_cursor(bsafe.handle.CursorToken.new(scope, tree, 50, 50, "parse_line"))
match bsafe.handle.decode_and_revalidate_cursor(next, scope, tree) {
    .Ok(tok) => show_page(tok.offset, tok.limit),
    .Err(e) => std.sys.Stdio.eprintln(e.message()),
}
```

A cursor looks like `bcur_v1_<base64url>`. Check it before every page: the form, the version, the scope and the tree are
checked in that order, and each has its own error. After `StaleTree`, start the listing again.

`CursorToken.new` hashes a raw scope and tree, and keeps lower-case hex of 16 to 64 digits as it is. A hint is kept when it is a
word of up to 64 letters, digits, `_`, `-` and `:`. Any other hint, such as a file name, becomes `h:` and a hash; compare it with
`safe_hint(name)`. A token from `CursorToken.new` comes back exactly. `encode_cursor` applies the same rules to a token built by
hand, so a path that lands in the wrong field does not get out. The text is encoded, not encrypted: a reader can see the numbers,
the hashes and a plain hint, and can test a guess at a path against its hash.

## `bsafe.index`

One index (V06) that all tools read, so that they do not each scan the repository. A snapshot holds the facts of a commit. An
overlay for each worktree holds the facts of the files that differ from it.

```blood
let facts: Vec<bsafe.index.FileFacts> = []
for path in paths {
    let data = std.sys.Fs.read("$root/$path")?
    if bsafe.index.extract_file_facts(path, data, data.len(), 0) is .Some(found) { facts.push(found.clone()) }
}
bsafe.index.write_snapshot(dir, bsafe.index.CodeSnapshot.from_facts(commit, tree, now_ms, move facts))?

let snap = bsafe.index.read_snapshot(dir)?
let wt = bsafe.index.worktree_hash(root)
let overlay = try { bsafe.index.read_overlay(dir, wt)? } catch {
    bsafe.index.IndexErr.Missing => bsafe.index.WorktreeOverlay.empty(wt, snap.commit_sha),
    _ => ?,
}
let view = bsafe.index.merge_snapshot_and_overlay(move snap, move overlay)?
for call in view.find_callers("check_path") { show(call.file_path, call.line) }
```

### Reading files

```blood
pub fn extract_file_facts(rel_path: str, content: [u8], size_bytes: u64, mtime_ns: i64) -> Option<FileFacts>
pub fn is_indexable(rel_path: str) -> bool
pub fn language_of(rel_path: str) -> IndexLang
pub fn is_test_path(rel_path: str) -> bool
pub fn lex_tokens(src: [u8], lang: LexLang) -> Vec<LexToken>
pub enum LexLang { Python, JsTs, Blood, Go, Rust, Shell }
pub enum TokKind { Word, Number, Text, Mark }
pub struct LexToken { kind, ch, first, start, end, inner_start, inner_end, line, last_line, col, mate, up }
pub struct FileFacts { file: FileEntry, symbols: Vec<SymbolEntry>, imports: Vec<ImportEdge>, calls: Vec<CallEdge> }
pub struct FileEntry { rel_path, size_bytes, mtime_ns, content_hash, lang, is_test, line_count }
pub struct SymbolEntry { name, qualified_name, kind, file_path, start_line, end_line, signature, is_pub, is_test }
pub struct ImportEdge { file_path, target, alias, line, is_relative }
pub struct CallEdge { file_path, caller_sym, callee_name, line, edge_kind }
```

`lex_tokens` cuts source bytes into words, numbers, strings and punctuation marks in one linear `O(N)` pass without
comments, and never fails or panics on arbitrary bytes or broken syntax. It covers Python (including `#` comments
anywhere, triple-quoted strings, raw strings and Python 3.12 PEP 701 f-strings), JavaScript/TypeScript/JSX/TSX/Vue
scripts (regex literals vs division and template literals), Blood (raw strings and nested block comments), Go (backtick
raw strings, runes and `//`/`/* */` comments), Rust (raw/byte/C strings, nested block comments and char literals vs
lifetimes) and Shell (quotes, escapes, `#` comments and heredocs). A byte order mark at the
beginning is skipped. The extractor below reads C with rules of its own, which `LexLang` does not offer. Each token carries
precomputed `mate` (matching bracket index) and `up` (enclosing open-bracket index) links for `O(1)` bracket matching and
scope popping.

`extract_file_facts` gives `.None` for a path that the default `bsafe.fence` refuses, and for one that is absolute or holds `..`,
an empty segment, `\` or a control character. A binary file, a file over 4 MiB and an unknown language give an entry without
facts. Broken code gives fewer facts, never an endless loop. Signatures show strings as `"…"`, and names that come from strings
are redacted. In Python, `is_pub` is false for a function, class or constant whose name begins with `_`. What a Rust trait
declares is as public as the trait. The signature of a Go variable or constant is its name and its type, without the value.
In TypeScript and JavaScript, `is_pub` is true for what has `export` before it, also on the line above, and for what the same file
names at its top in `export { a }`, `export type { a }`, `export { a as b }`, `export default a` or `export default (a)`. The signature
then begins as if `export` stood there, and with `export { a as b }` when others know it by another name. Declarations with `declare`
and without a value count too: `export declare const a: T`, `export let a: T`. A function or class behind `export default` that has
no name is called `default`, and brackets around it change nothing: `export default (function f() {})` declares `f`.

| Language | Symbols | Imports |
|---|---|---|
| Blood | functions, methods, structs, enums, traits, services, constants, types, tests | `Dep` in `package.blood` |
| Python | functions, methods, classes, upper-case constants, `test_*`, routes from decorators | `import`, `from`, relative ones resolved |
| TypeScript, JavaScript | functions, arrow functions, methods, classes, interfaces, enums, types, constants, tests, router calls | `import`, `export from`, `require`, relative ones resolved |
| Go | functions, methods, structs, interfaces and their methods, types, constants, variables, `Test*`, `Benchmark*`, `Fuzz*` and `Example*` in `_test.go` | `import`, also in a list |
| Rust | functions, methods of `impl` and `trait`, structs, enums, traits, constants, types, modules, macros, `#[test]` | `use` with one edge for each name, `mod x;`, `extern crate` |
| C and its headers | functions, prototypes in a header, structs, enums, typedefs, constants, `#define` with a value | `#include`, `"../x.h"` resolved |
| Vue | the component, and its scripts as TypeScript | as TypeScript |
| SQL | tables, views, functions, triggers, types, indexes | none |
| Shell | functions | `source` |
| Markdown | headings with their sections | none |

Calls have a kind. `Direct` and `Method` are `f()` and `a.f()`. `Route` goes from `fetch("/x")` to `/x` and from `GET /x` to the
function that answers. `Sql` goes to a table, also from SQL in a string. `Queue` covers names such as `enqueue`, `publish` and
`.delay()`. `StringDispatch` covers `getattr`, `patch`, `import_module` and `emit`.

It matches shapes and does not resolve names or types, so treat the result as a map and not as proof. It does not see
routes that are put together at run time, or component use in templates, and it may take text in JSX for a call.
Two other parsers served as a check. Name and line range agree with Python's `ast` for all 64,392 functions and classes of one
code base, and with the TypeScript compiler for 4,695 of 4,696 declarations in two others. For Go, Rust and C it was
tree-sitter on public packages:

| | Files | Functions in tree-sitter | Same lines here | Only here |
|---|---|---|---|---|
| Go | 633 | 1,826 | 1,826 | 0 |
| Rust | 588 | 7,732 | 7,732 | 262, in macros that tree-sitter does not read |
| C | 691 | 1,692 | 1,645 | 21 |

The differences in C that were looked at are C++ in a `.c` file, macros at the top of a declaration, and one body under two
heads in `#if` and `#else`.

Paths are written with dots in all languages: `net::http::get` is `net.http.get`, and `a->b` is `a.b`. In a Vue file, only a
`<script>` at the top counts, and not one in a comment, a string, an attribute, or a block such as `<template>` or `<docs>`.

### Files

```blood
pub fn write_snapshot(dir: str, snap: CodeSnapshot) needs { std.sys.Fs } fails { IndexErr }
pub fn read_snapshot(dir: str) -> CodeSnapshot needs { std.sys.Fs } fails { IndexErr }
pub fn write_overlay(dir: str, overlay: WorktreeOverlay) needs { std.sys.Fs } fails { IndexErr }
pub fn read_overlay(dir: str, worktree_hash: str) -> WorktreeOverlay needs { std.sys.Fs } fails { IndexErr }
pub fn CodeSnapshot.from_facts(commit_sha: str, tree_hash: str, built_epoch_ms: u64, move facts: Vec<FileFacts>) -> CodeSnapshot
pub fn WorktreeOverlay.from_facts(worktree_hash: str, base_commit_sha: str, built_epoch_ms: u64, move added: Vec<FileFacts>, move modified: Vec<FileFacts>, move deleted_paths: Vec<str>) -> WorktreeOverlay
pub fn WorktreeOverlay.empty(worktree_hash: str, base_commit_sha: str) -> WorktreeOverlay
pub fn WorktreeOverlay.upsert_file(mut o: WorktreeOverlay, move facts: FileFacts)
pub fn WorktreeOverlay.delete_file(mut o: WorktreeOverlay, rel_path: str)
pub fn worktree_hash(worktree_path: str) -> str
pub fn snapshot_path(dir: str) -> str
pub fn overlay_path(dir: str, worktree_hash: str) -> str fails { IndexErr }
pub enum IndexErr { Missing, Corrupt, UnsupportedVersion { got: u64 }, StaleOverlay, BadWorktreeHash, Invalid { why: str }, Io { kind: std.sys.IoKind } }
```

After one file changes, `upsert_file` puts its new facts into the overlay and `delete_file` takes a file out. The result is that
of an overlay that is built again from all changed files.

The files are `<dir>/snapshot.bidx` and `<dir>/wt-<worktree_hash>.overlay.bidx`. Each begins with `BIDX1`, a schema number, the
kind of file and the lengths of two sections, and ends with an XXH64 of everything before it. One section holds numbers, the other
each different text once. The same facts give the same bytes. The lists are stored in the order in which they are searched.

This version writes and reads schema 2, also called BIDX2. An index of schema 1 knows nothing of C, Go and Rust, so it is refused
with `UnsupportedVersion { got: 1 }`. The first five characters stay `BIDX1`, so that `bsafe` 0.4.0 answers `UnsupportedVersion`
to a new file and not `Corrupt`.

A writer renames a finished file into place, so there is no lock to wait for: a reader gets the old index or the new one, whole.
When two writers finish at once, the last one wins. There is no `fsync`, because the index can always be built again.

Writers refuse a path that `is_indexable` refuses, a file that is there twice and a fact about an unknown file. Readers check the
same again and answer `Corrupt`. The hash finds damage, not forgery: keep the folder where only the user can write. An index holds
relative paths, names and signatures of the source, so treat it like the source.

### Queries

```blood
pub fn merge_snapshot_and_overlay(move snap: CodeSnapshot, move overlay: WorktreeOverlay) -> MergedIndexView fails { IndexErr }
pub fn MergedIndexView.find_symbols(v: MergedIndexView, name_or_prefix: str) -> Vec<view SymbolEntry>
pub fn MergedIndexView.find_callers(v: MergedIndexView, callee_name: str) -> Vec<view CallEdge>
pub fn MergedIndexView.find_importers(v: MergedIndexView, target: str) -> Vec<view ImportEdge>
pub fn MergedIndexView.file_symbols(v: MergedIndexView, rel_path: str) -> Vec<view SymbolEntry>
pub fn MergedIndexView.enclosing_symbol(v: MergedIndexView, rel_path: str, line: u64) -> Option<view SymbolEntry>
pub fn MergedIndexView.file(v: MergedIndexView, rel_path: str) -> Option<view FileEntry>
pub fn MergedIndexView.stats(v: MergedIndexView) -> IndexStats
```

`files`, `symbols`, `imports`, `calls`, `commit_sha`, `tree_hash` and `worktree_hash` lend the parts of a view.

The merge takes both arguments and copies nothing. Every fact of a changed or deleted file leaves the snapshot. An overlay for
another commit fails with `StaleOverlay`.

- `find_symbols` takes a name or its beginning, exact names first. `Fence.check` also finds `app.fence.Fence.check_path`.
- `find_callers("check_path")` finds `fence.check_path()` too. With a dot, only calls written with at least that much count.
- `find_importers` takes a module or a file: `src/util.ts` finds `./util` and `@/util`, and `app/db.py` finds `from app.db import x`.
  `net/src/http.rs` finds `crate::http::get` and `net::http::get`. A Go file finds the imports of its folder. A C file finds each
  `#include` that is an end of its path, so `util.h` may also belong to another folder.
- `enclosing_symbol` gives the innermost symbol around a line, such as the one of a compiler message or a diff.

### Time

| | Build and write | Read, merge and five queries |
|---|---|---|
| Limit in the test, 200 files in five languages | 500 ms | 100 ms |
| Measured, 200 files, 186 KB index | 7 to 27 ms | 1 to 2 ms |
| Measured, 3,082 files with 1,005,304 lines, 19 MB index | 0.9 s, files already in memory | 90 ms, index already in memory, no queries |

Measured with `blood test --release` on an Apple silicon Mac.

## `bsafe.fabric`

What a change reaches. It reads the calls of an index backwards, also from one language to another: from a table to the SQL that
names it, from a handler to its route, and from a route to the `fetch` of a screen.

```blood
let q = bsafe.fabric.FabricQuery.from_overlay(overlay)
let broken = bsafe.fabric.contract_diff(snap, overlay)?
let view = bsafe.index.merge_snapshot_and_overlay(move snap, move overlay)?
for t in bsafe.fabric.affected_tests(view, q).tests { run(t.file_path, t.qualified_name) }
// Who still uses what is gone or different?
let users = bsafe.fabric.affected_symbols(view, bsafe.fabric.FabricQuery { symbols: broken.broken_names(), max_depth: 1 })
```

```blood
pub struct FabricQuery { symbols: Vec<str> = [], files: Vec<str> = [], max_depth: u64 = 16, max_results: u64 = 1000 }
pub fn FabricQuery.from_overlay(overlay: WorktreeOverlay) -> FabricQuery
pub fn affected_symbols(v: MergedIndexView, q: FabricQuery) -> Affected
pub fn affected_tests(v: MergedIndexView, q: FabricQuery) -> AffectedTests
pub fn contract_diff(base: CodeSnapshot, overlay: WorktreeOverlay) -> ContractDiff fails { IndexErr }

pub struct Affected { symbols: Vec<AffectedSymbol>, is_cut: bool }
pub struct AffectedSymbol { qualified_name, kind, file_path, start_line, end_line, is_test, depth, cause, edge, by_name_only }
pub struct AffectedTests { tests: Vec<AffectedSymbol>, files: Vec<str>, importing_files: Vec<str>, is_cut: bool }
pub enum ContractChange { Added, Removed, Changed, Moved }
pub struct ContractItem { change, kind, qualified_name, file_path, line, before, after, old_path, is_required }
pub struct ContractDiff { items: Vec<ContractItem> }
pub fn ContractDiff.is_breaking(d: ContractDiff) -> bool
pub fn ContractDiff.broken_names(d: ContractDiff) -> Vec<str>
```

- **A query** names symbols as the index does (`save`, `Store.save`), routes (`/users/{id}`, `GET /users/{id}`) and files. The
  name of a removed function still finds the calls that are left. The order of the names and files changes nothing in the answer,
  also when a limit cuts it.
- **`from_overlay`** names the files that changed. Ask a view that was merged with the same overlay: it knows which symbols the
  deleted and changed files had before. Their callers and tests are in the answer with `by_name_only`, because nothing is left to
  tie the calls to. `cause` then names a symbol that is gone.
- **`affected_symbols`** lists the nearest first. `depth` 0 is what the query named. `cause` and `edge` say which call led there.
  Of several calls that are equally near, a sure one comes before one with `by_name_only`, and then the first name in the alphabet.
- **`affected_tests`** keeps two lists apart: tests that reach the change through calls, and test files that only import it.
- **`contract_diff`** compares public symbols, routes and tables of the changed files, also the methods of a Go interface or a
  public Rust trait and the types of Go variables. The signature of an exported TypeScript interface or type holds its members, and
  that of a Go interface holds the interfaces and types it embeds. Layout changes nothing there. Nor does the order of the members
  of an interface or of an alias that is one object type, `type A = { .. }` or `type A = ({ .. })`. The order of overloads, which are
  members with one name (`a`, `'a'`, `['a']` and `'\x61'` are one, and so are `0` and `[0]`), call signatures or `new` signatures,
  does count, and so does the order inside of an inner `{ }`, an intersection or a union. An overlay for another commit fails
  `StaleOverlay`.
- **Several declarations of one name** in a TypeScript or JavaScript file, such as the overloads of an exported function or the parts
  of a merged interface, are one item. Its signature has all of theirs in the order of the file, one on a line. So another order, one
  more or one less is `Changed`. The same holds for two Python functions with one name in one module.
- **Export lists:** the signature of a declaration names all that the file exports it as, and says `type` for each name on its own.
  So `export { T, T as Wire }` and `export { T, type T as Wire }` differ for a class, an enum, a function or a constant. For an
  interface or a type they are the same.
- **Declarations without code:** the signature of `export declare const a: T` holds its type, and that of an exported `declare class`,
  or of any exported class in a `.d.ts` file, holds its members, as for an interface.
- **Arrow functions:** the head goes up to the `=>` before the body. A function type that it gives back belongs to the head, as in
  `(a: A): () => B => () => b`, where the body is `() => b`.
- **`is_breaking`** is true when something is gone, moved or different, and for an added item with `is_required`: a method of a Go
  interface, or an item of a public Rust trait without a default, when the interface or trait was public before. `broken_names`
  then gives the item and its interface or trait. A Rust method with a default body breaks nothing.
- **`is_cut`** says that `max_depth` or `max_results` left something out. Then the list is no proof that nothing else is reached.
  With `max_results: 0` the lists are empty, and `is_cut` tells whether there was anything to find. In `affected_tests` the limit
  holds for the walk over calls and for the walk over imports, each on its own. A file of the query that is a test or is imported
  takes one place in the second.

No file is read again. In an index of 1,200 files each question takes less than 1 ms on an Apple silicon Mac, and a test holds it
to 2 ms.

### What it does not see

- Calls are matched by name and not resolved. `by_name_only` marks a result for which only the last name fits, so it may be wrong.
- A test that uses a fixture by its parameter, or that starts a program, is not found. Run all tests before a release.
- A route whose path is put together from parts in other places is not matched.
- Signatures hide the text of strings, and a table has only its name. So a new default text or a new column is no change of
  contract: `'a'` may become `'b'` unseen. Nor is a new type that only the value of a Go variable tells, as in `var Limit = 10`.
- A signature has at most 240 bytes. A longer one, in any language, ends with a hash of all of it, so a change far behind is seen.
  Only in broken code, where thousands of heads stand in each other, may one end without a hash.
- Numbers as names of TypeScript members are compared as they are written. `0x10` and `16`, `1.0` and `1`, or `1_0` and `10` are one
  property for the compiler and two here, so another order of overloads that are spelled in both ways is not seen. Escapes in quoted
  names are read, apart from surrogate pairs such as `'\uD83D\uDE00'`.
- In TypeScript, overloads inside of a class that has code are not compared, only the head of the method with the body. Of
  `export const a = 1, b = 2` only `a` is found, and a constant in a `namespace` is not.
- The head of a function, class or constant with a value shows line breaks as spaces and is not written in one way, so a formatter
  may change it.
- `broken_names` gives the name that a symbol has in its own file. Who imports it as `b` from `export { a as b }` is not found by it.
  One more name for others in such a list counts as a change.
- A TypeScript interface counts as changed also when it only got an optional member. The fields of classes with code and the
  members of enums are not compared, nor is a method of a Go interface that is not exported.

## `bsafe.prop`

Property tests for `test` blocks. A law is a closure that says `.Pass` or `.Fail`. It runs for random values, and the first
value that breaks it is made as small as possible. The same seed gives the same values and the same failure on every machine.

```blood
test "parse reads what show writes" {
    bsafe.prop.assert_prop(bsafe.prop.prop_check_str("round trip", 1, 200, 100, { s => bsafe.prop.equal(parse(show(s)), s) }))
}
```

That is seed 1, 200 runs and texts of up to 100 bytes. A failure names all it takes to see it again:

```text
property "no SECRET" failed: SECRET is there
  seed=1 run=0 shrink_steps=6 shrink_tries=64
  minimal:  "SECRET"
  original: "...200 bytes..."
```

```blood
pub fn prop_check_str(name: str, seed: u64, runs: u64, max_len: u64, law: |str| -> PropOutcome) -> PropResult<str>
pub fn prop_check_bytes(name: str, seed: u64, runs: u64, max_len: u64, law: |Vec<u8>| -> PropOutcome) -> PropResult<Vec<u8>>
pub fn prop_check<T>(name: str, seed: u64, runs: u64, gen: |mut Rng| -> T, shrink: |T, u64| -> Option<T>, law: |T| -> PropOutcome) -> PropResult<T>
pub fn prop_check_pair<A, B>(name, seed, runs, gen_a, gen_b, shrink_a, shrink_b, law: |A, B| -> PropOutcome) -> PropResult<(A, B)>

pub enum PropOutcome { Pass, Fail { reason: str } }
pub fn holds(ok: bool, reason: str) -> PropOutcome
pub fn equal<T>(got: T, want: T) -> PropOutcome
pub fn assert_prop<T>(r: PropResult<T>) needs { std.test.Asserts }
pub fn PropResult.is_ok<T>(r: PropResult<T>) -> bool
pub fn PropResult.message<T>(r: PropResult<T>) -> str
pub struct PropResult<T> { name: str, seed: u64, runs: u64, failure: Option<Counterexample<T>> }
pub struct Counterexample<T> { run_index: u64, shrink_steps: u64, shrink_tries: u64, is_minimal: bool, original: T, minimal: T, reason: str }

pub fn Rng.new(seed: u64) -> Rng
pub fn Rng.for_run(seed: u64, run: u64) -> Rng
// On a `mut` Rng: next_u64, bool, range_u64(lo, hi), range_i64(lo, hi), bytes(max_len), utf8_string(max_len), cuts(len)
```

- **Values:** `utf8_string` mixes words with what parsers stumble over: characters of several bytes, combining marks, CRLF, LF and
  CR, NUL, quotes, escapes, paths and made-up tokens. `cuts` gives places to cut a stream into chunks, also inside a character.
  Ranges leave out `hi`.
- **Shrinkers:** `shrink_u64`, `shrink_i64`, `shrink_bytes`, `shrink_str` (never cuts a character), `shrink_none`,
  `shrink_vec(xs, k, item)` and `shrink_pair(pair, k, first, second)`. None of them gives a value twice, also when items are equal,
  as long as `item`, `first` and `second` do not. The items of `shrink_vec` need `Eq` for that. Your own shrinker gives the `k`th
  simpler value, the boldest first, and `.None` after the last.
- **The end:** one failure runs its law at most `MAX_SHRINK_TRIES` times more, which is 500. When that is not enough, `is_minimal`
  is false and the message says so. There is no limit on time, because that would give other results on a slower machine.
- **Minimal** means that no single step of the shrinker still fails. A smaller value may exist that takes two steps at once.
- **Traps:** a law that traps, for example on an index out of bounds, ends the test at once. Blood cannot catch a trap, so there is
  no smaller value and no seed in the output.
- No runs prove nothing: `assert_prop` fails for `runs: 0`.

### Two implementations

```blood
pub fn check_differential<T, R>(name: str, seed: u64, runs: u64, gen: |mut Rng| -> T, shrink: |T, u64| -> Option<T>, left: |T| -> R, right: |T| -> R) -> PropResult<T>
```

`check_differential` holds a fast version against a plain one, or a new one against the old. A failure shows the smallest value for
which they differ and what each side made of it.

```blood
test "the new parser reads what the old one reads" {
    bsafe.prop.assert_prop(bsafe.prop.check_differential("argv", 1, 500, { mut r => r.shell_command(6, false) }, bsafe.prop.shrink_shell_command,
        { c => old_argv(c.text()) }, { c => new_argv(c.text()) }))
}
```

### Values with a shape

Each of these also knows what is true of it, so a law can hold a parser against the truth.

| On a `mut` Rng | Value | What it knows | Shrinker |
|---|---|---|---|
| `json(depth, max_items)` | `JsonNode` | `text()` | `shrink_json` |
| `shell_word(globs)` | `ShellWord` | `text()`, `value()`, `has_glob()` | `shrink_shell_word` |
| `shell_command(max_words, globs)` | `ShellCommand` in wrappers such as `sudo`, `env`, `timeout` and `sh -c` | `text()`, `argv()`, `outer_argv()` | `shrink_shell_command` |
| `shell_script(max_commands, globs)` | `ShellScript` with `&&`, `\|\|`, `\|`, `;` and line ends | `text()` | `shrink_shell_script` |
| `tree_ops(max, text)` | `Vec<TreeOp>`: write, remove and rename files | `FileTree.apply(op)`, `paths()`, `text(path)` | `shrink_tree_ops` |
| `path_case()` | `PathCase`: a home path, or a link that only looks like one | `text()`, `is_home`, `name` | `shrink_path_case` |
| `code_file(lang, max_functions)` | `CodeFile` in Blood, Python, TypeScript, JavaScript, Vue, Go, Rust, C or Shell | `path()`, `text()`, `declared()`, `called()` | `shrink_code_file` |

`identifier()` gives a plain name, and `shell_quoted(text)` puts a text in single quotes for a shell.

## Develop

```sh
blood check && blood lint && blood test
blood test --seeds 3000 -k "redact: no part"   # random passwords and keys cut anywhere
blood test --seeds 1000 -k "fence parity"      # random paths and patterns against the fence of 0.1.0
BLOOD_NO_VERDICT_CACHE=1 blood test -k "fixture: 2000" --show-output
BLOOD_NO_VERDICT_CACHE=1 blood test -k "time: 200" --release --show-output   # the time of the index
BLOOD_NO_VERDICT_CACHE=1 blood test -k "time: a change" --show-output   # the time of the questions about a change
blood bench -k fence
bsynth scan --repo . --json
```

MIT license.
