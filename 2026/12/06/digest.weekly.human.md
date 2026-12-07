## The period in brief

The week of 2026/11/30 -- 2026/12/06 saw seven active days of heavy traffic, anchored by the Git v2.98.0-rc0 preview release and Git for Windows 2.56.1(2). Development focused on correctness fixes for 64-bit tree entry handling, crash-safety in the reftable backend, and several long-running series reaching review milestones. Junio C Hamano fast-tracked a cache-tree fix for v2.98.0-rc1 and queued the promisor-remote crash fix and worktree branch-handling series for `next`.

## Key developments

### Git v2.98.0-rc0 and Git for Windows 2.56.1(2) releases

Junio C Hamano announced Git v2.98.0-rc0, comprising 610 non-merge commits since v2.56.0 from 131 contributors, 71 of them new. Johannes Schindelin released Git for Windows 2.56.1(2) with opt-in hardware-accelerated collision-detecting SHA-1 via `core.sha1dcBackend`, alongside Bash v5.3.20 and fixes for large symlink checkouts and sandboxed `sh.exe` crashes.

### tree-walk: preserve large entry path lengths as size_t

Kristofer Karlsson and Alessio Attilio converged on fixing t1600 EXPENSIVE tests 13-15, which failed on 64-bit platforms since 53d5cfc3b8 switched tree buffer sizes to `size_t`. The fix keeps decoded path lengths as `size_t` through `tree-walk.c` rather than rejecting names longer than `INT32_MAX`, with Attilio posting v2 that also fixes narrowing in `builtin/grep.c` and notes in `gitdatamodel(7)` that names over 4096 bytes are not portable. Junio C Hamano reviewed the approach on 12/06, noting remaining `int` narrowing sites.

### Worktree: treat rebased or bisected branches as checked out

*Long thread: 45 replies so far from 8 participants over 47 days.*

This v6 three-patch series makes `git worktree remove` refuse worktrees mid-rebase or bisect without `--force`, documents `%(worktreepath)` usage, and makes `%(worktreepath)` name the worktree holding a branch being rebased or bisected. After v5 dropped patches 4 and 5, Junio C Hamano marked the topic ready for `next` on 12/06.

### Pluggable commit graphs and the new `git objects` builtin

*Long thread: 20 replies so far from 4 participants over 19 days.*

Patrick Steinhardt posted v3 of the seven-patch pluggable commit-graph series, answering Justin Tobler's design questions about chain bases and backend-specific storage, with Kaartic Sivaraam reviewing patches 1-6. Separately, Steinhardt proposed an eight-patch series introducing `git-objects(1)` with `pack`, `unpack`, `optimize`, and `verify` subcommands as a single entry point for pluggable object databases.

### Coverity overflow fixes across date and I/O helpers

*Long thread: 36 replies so far from 7 participants over 54 days.*

Johannes Schindelin posted v5 of his five-patch series fixing integer overflows in `archive-tar.c`, `http.c`, `write_in_full()`, and `approxidate()` after Junio C Hamano identified defects in v4's weekday guards. The new version uses a pre-multiplication bound check and rejects numbers above `INT_MAX`; Junio gave it a positive review on 12/06 and said he will replace the previous version.

### Serializing EXPENSIVE tests to avoid CI OOM hangs

*Long thread: 25 replies so far from 5 participants over 16 days.*

Kaartic Sivaraam posted v6 of the patch serializing EXPENSIVE tests through a hard-link lock file in `TEST_RESULTS_DIR`, addressing Patrick Steinhardt's review nits about stale-lock races and comment wording. The series targets CI out-of-memory hangs when `prove --jobs` runs multiple multi-gigabyte tests concurrently on 16GB runners.

### pack-objects attribution dispute and promisor-remote crash fix

Patrick Steinhardt objected when Alessio Alessio's pack-objects series reproduced his existing patches and tests verbatim without attribution; Alessio apologized, explaining an LLM had generated the content, and asked that his series be dropped. Separately, Steinhardt's two-patch fix for `git ls-remote` crashing outside a repository when a server advertises promisor-remote was queued by Junio C Hamano for `next` on 12/06.

### cache-tree: skip ODB transaction for repair-only updates

Junio C Hamano fast-tracked this fix for v2.98.0-rc1: since e928a32355dc, every ODB transaction eagerly creates a temporary object directory, but repair-only updates never write objects. The patch computes `start_transaction` as false for `WRITE_TREE_REPAIR`, fixing Git for Windows' `t7429-submodule-long-path.sh` failure on Windows without `core.longPaths=true`.

## In brief

- **NonStop x86 build failure** -- Randall S. Becker reported that 2.98.0-rc0 fails on NonStop x86 because the c99 compiler rejects `tools/precompiled.h`; Todd Zullinger suggested the issue stems from commit 8d3a673147 hard-coding the `.gch` suffix.

- **Configurable orphaned commit checks** -- Wyatt Holden revised his series to add `--[no-]orphaned-commit-warning` to `git checkout` and `git switch` in v2, after measuring that skipping the check with `--quiet` cuts checkout time from 204 to 14 seconds in large mono-repos.

- **Reflog expiration performance** -- Patrick Steinhardt posted v2 of a four-patch series cutting `git maintenance run --auto` from 385.2 ms to 17.9 ms by evaluating entries only against `gc.reflogExpire` and skipping reftable writes when expiration yields no changes.

- **diff --no-optional-locks** -- Elvis Pranskevichus fixed `git diff` ignoring `--no-optional-locks` when refreshing the index, adding a `use_optional_locks()` guard in `refresh_index_quietly()`.

- **reftable writer fsync** -- Aman Ganapathy's patch moves the footer write ahead of the flush callback so `core.fsync=reference` covers it; Junio C Hamano queued it for `next` on 12/06.

- **compatObjectFormat unknown headers** -- Adrian Ratiu and Eric W. Biederman debated whether `object-file-convert` should copy unknown commit headers unchanged; Ratiu explained Jujutsu's `change-id` header motivates the change, proposing v4 fail only on headers that look like object IDs.

- **Shared index null OID** -- Xing Xin's fix for `index.skipHash` plus `core.splitIndex` writing `sharedindex.<null OID>` drew a request from Junio C Hamano for a final reroll with condensed commit message.

- **git-shell symlinked argv[0] regression** -- Juri Berlanda reported that Git 2.53.0 passes `argv[0]` as `gitea` instead of `git-shell-commands/gitea` for symlinked custom commands, breaking statically linked binaries.

- **Shallow single-branch clones** -- Harald Nordgren posted v17 of the series letting shallow clones fetch only tracked branches. *Long thread: 91 replies so far from 7 participants over 73 days.*

- **git history worktree-rebase gap** -- Review found `is_shared_symref()` misses branches another worktree's rebase or bisect will update; Phillip Wood suggested moving the check into `branch.c` for v3. *Long thread: 22 replies so far from 5 participants over 10 days.*

- **bundle-uri v6** -- Aniket Gupta posted v6 so a clone reports an unresolvable relative URI and drops the bundle instead of dying. *Long thread: 20 replies so far from 4 participants over 28 days.*

- **Delta-islands fix** -- Derrick Stolee's patch fixing mark propagation with a depth-priority queue was reviewed by Elijah Newren; Junio C Hamano will apply a typofix and queue it.

- **feature.experimental SHA-256** -- Toon Claes posted v2 teaching `feature.experimental` to default new repositories to SHA-256 alongside reftable, keeping SHA-1 for existing repositories.

- **git history squash empty range** -- D. Ben Knoble and Harald Nordgren fixed `git history squash origin..HEAD` erroring on an empty range after the base moved, by walking from the fork point.

- **apply.c trailing diff --git** -- Tanga Joris fixed `find_header()` to reject a trailing `"diff --git"` line; Junio C Hamano gave the verdict "Looking good." *Long thread: 20 replies so far from 5 participants over 51 days.*

- **fsck parsed object count** -- Patrick Steinhardt called Aniket Gupta's v4 fsck patch reporting the parsed object count in the connectivity message "close enough by now".

- **Submodule URL resolution** -- D. Ben Knoble reviewed the series, showing double-resolution breaks the stale-URL warning.

- **add_patterns_from_buffer CRLF** -- Aniket Gupta posted v3 skipping CRLF-empty and space-only lines in pattern files.

- **fsmonitor Linux renamed directories** -- Nicolas Riebesel confirmed edits in subdirectories of renamed directories are reported under the old path with fsmonitor on Linux.

- **commit --fixup variants** -- Erik Cervin-Edin agreed to drop a leftover test echo in his series allowing `-m`/`-F`/`-c`/`-C` with all `--fixup` variants. *Long thread: 20 replies so far from 6 participants over 202 days.*