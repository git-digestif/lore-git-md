# Git mailing list daily digest for 2026/12/05

## The day in brief

Johannes Schindelin posted v5 of the Coverity overflow-fix series after Junio C Hamano identified defects in the v4 weekday overflow guards. Juri Berlanda reported symlinked git-shell custom commands failing on Git 2.53.0 with a changed argv[0], asking whether this explains the incompatibility. brian m. carlsson pushed back on moving OpenPGP operations to Sequoia, citing Git's reliance on GnuPG's raw status output and Sequoia's non-deterministic signatures.

## Notable threads

### Coverity overflow fixes across date, archive-tar, http, and I/O wrappers

*Long thread (root 2026/10/14/06-09-26): 35 replies so far from 7 participants over 53 days; 4 messages that day.*

This five-patch series addresses integer overflows flagged by Coverity in `date.c`, `archive-tar.c`, `http.c`, the wrapper read/write helpers, and `write_in_full()`, as part of an effort to bring Git for Windows' Coverity reports to zero. Earlier, Junio C Hamano reviewed v4 and found two defects in the new weekday overflow guards in the approxidate patch: passing signed int 7 to `unsigned_mult_overflows()` checks against `UINT_MAX` instead of `UINTMAX_MAX`, and evaluating `INT_MAX - diff` with a negative diff triggers signed overflow, letting inputs like "1 second 613566756 Friday" bypass all checks; he also noted the `read_in_full_or_error()` commit message still claimed a Boolean return. Today Johannes Schindelin acknowledged the critique and posted v5, fixing the commit message and replacing the buggy weekday guards with a pre-multiplication bound check (`n > (max_days - diff) / 7`), adding overflow guards in the typelen loop and `approxidate_digit()`, and adding tests to `t/t0006-date.sh`. The other v5 patches add a zero-length guard in `get_path_prefix()`, change `fwrite_sha1_file()`'s `posn` to `size_t`, make `write_in_full()` return int status instead of a byte count, and add `read_in_full_or_error()`.

### git-shell symlinked custom command behavior change

Juri Berlanda reported that custom commands reached through symbolic links in `~/git-shell-commands` fail on Git 2.53.0: a symlink to a statically linked Gitea binary exits with status 1 and no output, while Git 2.43.0 runs it successfully. Strace output shows the executable path is identical but argv[0] differs -- "gitea" on 2.53.0 versus "git-shell-commands/gitea" on 2.43.0. He asked whether the changed argv[0] behavior is intentional and whether it explains the incompatibility with Gitea.

### Sequoia for OpenPGP operations

A proposal suggested moving Git's OpenPGP operations from GnuPG to the Sequoia sqz library, arguing that GnuPG implements LibrePGP and refuses v6 and post-quantum keys. Today brian m. carlson responded that the GnuPG situation has changed in the latest version, and explained why a switch is not straightforward: Git parses raw GnuPG `--status-fd` output for validation statuses and exposes it publicly through `--raw`, Sequoia salts every message (including v4, with no way to disable) producing non-deterministic testsuite results that break bit-for-bit interoperability checks between SHA-1 and SHA-256 commits, and a request for deterministic signature support in a test mode (Debian bug #1137357) is still pending. He concluded he does not think sq will be preferred as the implementation, though users can run `gpg-sq` unless running tests.

### clone and fetch reject a negative --jobs

This two-patch series makes `git clone` and `git fetch` reject a negative `--jobs` value at command-line parse time with the same message `git submodule update` gives, instead of silently ignoring it. Today Abhishek Agarwal reported that he tried Patrick Steinhardt's suggestion of `OPT_UNSIGNED()` with a `UINT_MAX` sentinel, but the value still ends up in an int downstream -- fetch passes it to `fetch_multiple()` and `fetch_submodules()`, and clone passes it to submodule update whose `--jobs` remains `OPT_INTEGER()` -- so `git fetch --jobs=3000000000` turns negative in `max_children` and is silently replaced by `fetch.parallel`. He therefore prefers keeping the callback, which accepts the same values as before except negatives, and offered to send a v2 with the unsigned version if Patrick or Junio prefer it.

### git rm gains --staged and --worktree

Adam T. posted an RFC series adding `-S`/`--staged` and `-W`/`--worktree` to `git rm`, making `--cached` a synonym for `--staged` while preserving default behavior; patch 2/2 relaxes `check_local_mod` so `--worktree` without `--staged` only blocks removal when the file has local modifications. D. Ben Knoble accepted the consistency with `git restore`, endorsed refusing `--worktree` on submodules with a hint to use `git submodule deinit`, and suggested rewording the 2/2 subject to "relax worktree-only restrictions". Adam confirmed the submodule clarification, agreed to the rewording and documentation phrasing feedback, and explained the worktree-only limitation dates to 9f95069beb ("git-rm: update to saner semantics", 2006) when there was no use for `-W`, but `git restore` now exists.

## In brief

- Daniel Pfeifer posted a patch negotiating the dry-run option before listing refs in transport-helper, sending an explicit `false` for ordinary pushes so remote helpers can distinguish them from dry runs even when all refs are up to date.
- Junio C Hamano suggested recording the concurrent-update detection and fsck checksum verification behavior in the commit log of the read-cache patch that hashes the shared index even with `index.skipHash`, and requested a hopefully final reroll.
- Erik Cervin-Edin promised to drop a leftover echo in the next reroll of the commit `--fixup` series, proposed changing the `-C` test to `-c`, and agreed to a Helped-by swap and an in-code comment explaining the fixup editor behavior. *Long thread (root 2026/05/18/11-22-24): 20 replies so far from 6 participants over 202 days; 2 messages that day.*
- Onur Gündüz said he addressed Patrick Steinhardt's earlier suggestions in v2 of the refs/debug iterator leak fix, with tests passing under both files and reftable backends including LeakSanitizer, and will submit once CI completes.
- Elijah Newren reviewed the v2 delta-islands range-diff and found it good apart from a typo ("dela base" for "delta base").
- Torstein Eide expressed support for adding `--reflink` for copy-on-write worktree creation.
