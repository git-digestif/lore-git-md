# Git mailing list daily digest for 2026/12/05

## The day in brief

Johannes Schindelin posted v5 of his Coverity overflow-fix series after Junio C Hamano identified defects in the v4 weekday overflow guards in `date.c`. Xing Xin's fix for the shared index being written with a null OID under `index.skipHash` drew a request for a final reroll from Junio C Hamano. Juri Berlanda reported a git-shell regression on Git 2.53 where symlinked custom commands receive a different `argv[0]` and fail.

## Notable threads

### Coverity overflow fixes across date, wrapper, and I/O helpers

*Long thread: 35 replies so far from 7 participants over 53 days; 4 messages that day.*

This five-patch series by Johannes Schindelin addresses integer overflows flagged by Coverity in `archive-tar.c`, `http.c`, `write_in_full()`, a new `read_in_full_or_error()` wrapper, and `approxidate` relative-time handling in `date.c`. Earlier, Junio C Hamano reviewed v4 and found two defects in the new weekday overflow guards: passing signed `7` to `unsigned_mult_overflows()` checks against `UINT_MAX` instead of `UINTMAX_MAX`, and evaluating `INT_MAX - diff` with a negative `diff` is undefined behavior even for ordinary input like "last Friday at noon", letting an oversized weekday multiplier bypass all checks. He also noted v4 4/5's commit message still claimed a Boolean return for `read_in_full_or_error()`. Today Schindelin acknowledged the critique and posted v5, which fixes the commit message and replaces the buggy weekday guards with a pre-multiplication bound check (`n > (max_days - diff) / 7`), rejects numbers above `INT_MAX` in `approxidate_digit()`, and adds tests to `t/t0006-date.sh`.

### Hashing the shared index even with index.skipHash

Xing Xin's patch fixes a bug in `read-cache.c` where, with both `index.skipHash` and `core.splitIndex` set, the shared index is written as `sharedindex.<null OID>` and the split index records a null base, so entries moved to the shared index are lost on re-read: `git ls-files` no longer shows them, `git status` reports them deleted and untracked, and with fsmonitor it can hit a `BUG()` in `fsmonitor.c`. Scalar enables `index.skipHash` by default. Today Junio C Hamano suggested recording the concurrent-update detection and fsck checksum verification behavior in a condensed form in the commit message and requested a hopefully final reroll.

### git-shell symlinked custom command argv[0] regression

Juri Berlanda reported that a custom command in `~/git-shell-commands` reached through a symbolic link fails on Git 2.53.0 but works on 2.43.0, demonstrated with a symlink to a statically linked Gitea binary: the process exits with status 1 and no output. strace output shows Git 2.53.0 invokes the executable with `argv[0]` set to `gitea` while 2.43.0 used `git-shell-commands/gitea`. He asked whether the changed `argv[0]` behavior is intentional and whether it explains the incompatibility.

## In brief

- Adam T. posted an RFC adding `--staged` and `--worktree` to `git rm` (with `--cached` as an alias for `--staged`); D. Ben Knoble endorsed refusing `--worktree` on submodules and suggested doc and subject rewording, which Adam accepted.
- Daniel Pfeifer posted a patch to negotiate the dry-run option before listing refs in transport-helper, sending an explicit `false` for ordinary pushes so helpers can distinguish them from dry runs even when all refs are up to date.
- Abhishek Agarwal reported that replacing the `--jobs` callback with `OPT_UNSIGNED()` still lets huge values turn negative downstream, so he prefers keeping the callback that rejects negative `--jobs` in `clone` and `fetch`.
- **brian m. carlson on Sequoia sq**: Speaking for himself, brian m. carlson said he does not think Git will prefer Sequoia sq: Git parses raw GnuPG `--status-fd` output, and Sequoia salts messages, breaking deterministic tests.

- Erik Cervin-Edin agreed to drop a leftover test echo and add an in-code comment in the next reroll of his series allowing `-m`/`-F`/`-c`/`-C` with all `--fixup` variants of `git commit`. *Long thread: 20 replies so far from 6 participants over 202 days; 2 messages that day.*
- Onur Gündüz reported that v2 of his `refs/debug` iterator-leak fix passes tests under both files and reftable backends with LeakSanitizer and will be submitted once CI completes.
- Elijah Newren reviewed v2 of Derrick Stolee's delta-islands fix and found it good apart from a "dela base" typo.
- Torstein Eide expressed support for adding `--reflink` for copy-on-write worktree creation.
