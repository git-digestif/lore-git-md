## The period in brief

The week of 2026/11/30 -- 2026/12/06 saw seven active days of steady development traffic, headlined by the Git v2.98.0-rc0 preview release and Git for Windows 2.56.1(2). Readers should not miss the tree-walk fix for over-long path names, Patrick Steinhardt's pluggable object database series, and the resolution of the pack-objects attribution dispute.

## Key developments

### Git v2.98.0-rc0 and Git for Windows 2.56.1(2) released

Junio C Hamano announced Git v2.98.0-rc0, comprising 610 non-merge commits from 131 contributors (71 new), while Johannes Schindelin released Git for Windows 2.56.1(2) featuring opt-in hardware-accelerated collision-detecting SHA-1 via `core.sha1dcBackend`, alongside Bash v5.3.20 and faster checkout for repositories with many symbolic links.

### tree-walk: preserve large entry path lengths as size_t

Kristofer Karlsson and Alessio Attilio converged on fixing t1600 EXPENSIVE tests 13-15, which failed since 53d5cfc3b8 switched tree buffers to `size_t`: entry names longer than `INT_MAX` wrapped the `int` pathlen to negative values. Attilio's v2 keeps lengths as `size_t` through `tree-walk.c` and callers, while Karlsson suggested checking against `INT32_MAX` for platform-identical behavior and identified remaining `int` narrowings in `read_tree_at()` and `emit_path()`. Junio C Hamano reviewed the approach on December 6, questioning the 4096-byte portability note.

### Pluggable object database and commit graphs

Patrick Steinhardt advanced two related series: v3 of "pluggable commit graphs (pt. 1)" refactoring commit-graph writing interfaces so ODB backends control storage paths, and an eight-patch series introducing a new `git objects` builtin with `pack`, `unpack`, `optimize`, and `verify` subcommands as a single entry point for pluggable backends. *Long thread: 20 replies so far from 4 participants over 19 days.*

### Coverity overflow fixes reach v5

Johannes Schindelin posted v5 of his five-patch series fixing integer overflows in `archive-tar.c`, `http.c`, `write_in_full()`, and `approxidate()`, addressing Junio C Hamano's critique of v4's weekday guards with a pre-multiplication bound check. Junio gave the series a positive review on December 6, saying he will replace the previous version. *Long thread: 36 replies so far from 7 participants over 54 days.*

### Worktree: treat rebased or bisected branches as checked out

Junio C Hamano marked v6 of this three-patch series ready for `next` on December 6: it makes `git worktree remove` refuse worktrees mid-rebase or bisect without `--force`, documents `%(worktreepath)` usage, and makes `%(worktreepath)` name the worktree holding a branch being rebased or bisected. *Long thread: 45 replies so far from 8 participants over 47 days.*

### Serializing EXPENSIVE tests to avoid CI OOM

Kaartic Sivaraam posted v6 of the patch serializing EXPENSIVE tests through a hard-link lock file in `TEST_RESULTS_DIR`, addressing CI out-of-memory hangs when `prove --jobs` runs memory-hungry tests concurrently. Patrick Steinhardt reviewed v5 as happy with the version, and Sivaraam incorporated rewording suggestions. *Long thread: 25 replies so far from 5 participants over 16 days.*

### pack-objects attribution dispute resolved

Patrick Steinhardt objected when Alessio Attilio's series reproduced his existing patches and tests verbatim without attribution; Attilio apologized, explaining an LLM had generated the content, and asked that his series be dropped. Steinhardt proposed taking Attilio's comment himself with Co-authored-by credit.

### Junio's integration queue actions

Junio C Hamano fast-tracked a cache-tree fix skipping ODB transactions for repair-only updates (fixing Windows long-path failures), queued the promisor-remote crash fix for `next`, and queued Aman Ganapathy's reftable footer fsync patch. He also identified false-match failure modes in pack index v3 prefix queries.

## In brief

- **NonStop x86 build failure**: Randall Becker reported 2.98.0-rc0 fails on NonStop x86 due to the precompiled-header step rejecting `tools/precompiled.h`; Todd Zullinger suggested commit 8d3a673147 hard-coded the `.gch` suffix.

- **Configurable orphaned commit checks**: Wyatt Holden revised his series to add `--[no-]orphaned-commit-warning` to `git checkout` and `git switch`, overriding `checkout.orphanedCommitWarning`, after measuring 204s vs 14s checkout times with the check skipped.

- **Reflog expiration performance**: Patrick Steinhardt's v2 series cuts `git maintenance run --auto` from 385.2 ms to 17.9 ms by evaluating entries only against `gc.reflogExpire` and skipping reftable writes when expiration results in no changes.

- **diff --no-optional-locks**: Elvis Pranskevichus fixed `git diff` ignoring `--no-optional-locks` when refreshing the index, adding a `use_optional_locks()` guard in `refresh_index_quietly()`.

- **reftable writer fsync**: Aman Ganapathy moved the footer write ahead of the flush callback so `core.fsync=reference` covers it, preventing crashes that leave `tables.list` referring to a footerless table; queued for `next`.

- **compatObjectFormat unknown headers**: Adrian Ratiu and Eric W. Biederman debated handling unknown commit headers, with Ratiu proposing to fail only when headers look like object IDs (motivated by Jujutsu's `change-id` header).

- **Shared index null OID**: Xing Xin fixed `read-cache.c` writing `sharedindex.<null OID>` when `index.skipHash` and `core.splitIndex` are both set; Junio requested a final reroll.

- **git-shell argv[0] regression**: Juri Berlanda reported Git 2.53.0 passes `argv[0]` as `gitea` instead of `git-shell-commands/gitea` for symlinked custom commands, breaking statically linked binaries.

- **git history worktree gap**: Review found `is_shared_symref()` misses branches another worktree's rebase or bisect will update; Phillip Wood suggested moving the check into `branch.c`. *Long thread: 22 replies so far from 5 participants over 10 days.*

- **Shallow single-branch clones**: Harald Nordgren posted v17 letting shallow clones fetch only tracked branches, fixing destinationless refmap entries triggering tag following. *Long thread: 91 replies so far from 7 participants over 73 days.*

- **Delta-islands fix**: Derrick Stolee's patch fixes mark propagation with a depth-priority queue; Junio queued it after a typofix.

- **rebase --whitespace=fix**: Alessio Attilio posted a four-patch series teaching the merge backend of `git rebase --interactive` to support `--whitespace=fix`.

- **Submodule URL resolution**: D. Ben Knoble showed resolving already-resolved URLs twice breaks the stale-URL warning.

- **bundle-uri v6**: Aniket Gupta posted v6 so clones report unresolvable relative URIs and drop the bundle instead of dying. *Long thread: 20 replies so far from 4 participants over 28 days.*

- **add_patterns_from_buffer**: Aniket Gupta's v3 skips CRLF-empty and space-only lines in pattern files that otherwise become zero-length patterns.

- **feature.experimental SHA-256**: Toon Claes posted v2 defaulting new repositories to SHA-256 alongside reftable when `feature.experimental` is set.

- **apply.c trailing diff**: Tanga Joris fixed `find_header()` rejecting a trailing `"diff --git"` line; Junio gave "Looking good." *Long thread: 20 replies so far from 5 participants over 51 days.*

- **git history squash empty range**: D. Ben Knoble reported `git history squash origin..HEAD` wrongly errors on empty range; Harald Nordgren fixed it by walking from the fork point.

- **Stale index.lock recovery**: Tanga Joris proposed checking whether the PID file is older than `index.lock` for user-initiated recovery.

- **unpack-trees submodule check**: zibuyu submitted a patch rejecting missing submodules early via `verify_submodules_available()`.

- **Negative --jobs**: Abhishek Agarwal reported `OPT_UNSIGNED()` still lets huge values turn negative downstream, preferring the callback that rejects negative `--jobs`.

- **git rm --staged/--worktree**: Adam T. posted an RFC adding `--staged` and `--worktree` to `git rm`.

- **transport-helper dry-run**: Daniel Pfeifer posted a patch negotiating the dry-run option before listing refs.

- **Sequoia sq**: brian m. carlson stated Git will not prefer Sequoia sq because it salts messages, breaking deterministic tests.

- **commit -m with --fixup**: Erik Cervin-Edin agreed to drop a test echo in his series allowing `-m`/`-F`/`-c`/`-C` with `--fixup` variants. *Long thread: 20 replies so far from 6 participants over 202 days.*

- **refs/debug iterator leak**: Onur Gündüz reported v2 of his fix passes LeakSanitizer tests under both backends.

- **--reflink worktree**: Torstein Eide expressed support for adding `--reflink` for copy-on-write worktree creation.

- **fsmonitor renamed directory**: Nicolas Riebesel confirmed edits in subdirectories of renamed directories are missed on Linux fsmonitor due to `EEXIST` in `add_watch()`.

- **ccache pch_defines**: Harald Nordgren's Makefile patch enables ccache sloppiness for precompiled-header builds.

- **git-svn duplicate spec**: Dimitry Andric proposed changing `'id|i=s'` to `'id=s'` to fix a warning on Debian/Ubuntu.

- **GIT_WORK_TREE for repack**: Daniel Fox exports `GIT_WORK_TREE` to the `git repack` child of `git clone --dissociate`.

- **-Z NUL rev-list**: Kristoffer Haugsbakk posted a 12-patch series adding `-Z` to NUL-terminate commit records in the `git-rev-list` family.

- **fsck object count**: Patrick Steinhardt called Aniket Gupta's v4 fsck patch reporting parsed object count "close enough by now".

- **config set hint quoting**: Junio will merge Harald Nordgren's patch quoting keys and values in `git config set` error hints.

- **worktree add destination**: Junio queued Maik Riechert's v2 using `get_worktrees_without_reading_head()` for destination checks.

- **strbuf_getwholeline**: Patrick Steinhardt reviewed the series making it clear its buffer on EOF, finding nothing warranting a reroll.