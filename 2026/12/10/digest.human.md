# Git mailing list daily digest for 2026/12/10

## The day in brief

Junio C Hamano marked the Makefile change enabling ccache caching of precompiled-header builds as ready for `next`, and said he will replace Justin Tobler's pluggable commit-graph refactoring series after it drew approving reviews. On Harald Nordgren's branch-deletion series, Junio objected to adding `--remove-worktrees` to `git branch` and argued the operation belongs in `git worktree`.

## Notable threads

### branch: --delete-integrated and --remove-worktrees

*Long thread: 84 replies so far from 8 participants over 73 days; 4 messages that day.*

This series extends `git branch` deletion: `--delete-integrated <pattern>` deletes branches whose changes landed upstream through squash or rebase merges even when the tip is not reachable, naming the upstream commit in the output, and `--remove-worktrees` removes the linked worktree that has a merged branch checked out before deleting the branch. Earlier revisions of the series added name-ordered deletion output and a "Skipping ... (checked out in ...)" message for worktree-held branches. Today Junio C Hamano agreed that removing a worktree dedicated to a single branch is useful, but objected to the flag living on `git branch`: since such a branch-and-worktree pair is created with `git worktree add -b`, he argued the reverse operation belongs in `git worktree` and asked whether the feature could be surfaced there. Harald Nordgren conceded the UI-design points, explaining that he wants to clean up integrated branches regardless of worktrees because each worktree can take gigabytes, and countered that a `git worktree --delete-integrated` would still leave the user running `git branch --delete-integrated` afterward, since worktrees are an extension of branches.

### Makefile: ccache caching with the precompiled header
This build change enables ccache's `pch_defines` and `time_macros` sloppiness whenever Git compiles with the precompiled `git-compat-util.h`, restoring warm-cache rebuild speed that regressed when the precompiled header landed: the author reports `make clean && make -j8` dropping from about 100 seconds to under 30. Both settings are safe because the precompiled header is only pulled in with `-include` ahead of the source file and no source uses `__DATE__`, `__TIME__`, or `__TIMESTAMP__`; a clang-only `-fno-pch-timestamp` flag is also added. Today Junio C Hamano marked the topic as ready for `next`.

### Pluggable commit graphs, part 1

*Long thread: 30 replies so far from 4 participants over 25 days; 2 messages that day.*

This nine-patch series refactors the commit-graph writing interfaces in `commit-graph.c` and the test suite to prepare for pluggable commit-graph backends, including deduplicated `graph_read_expect()` helpers, layer reporting in `test-tool read-graph`, per-layer trailer verification against the chain file, and backend-agnostic merge/chain policy for split graphs. Earlier, Kaartic Sivaraam and Justin Tobler reviewed the v4 patches and found them good. Today Junio C Hamano thanked Justin Tobler for writing and reviewing and stated he will replace the series, and Kaartic Sivaraam confirmed the earlier comments were addressed in v4 and that the version looks good to him.

## In brief
- Daniel Fox's fix exporting `GIT_WORK_TREE` to the repack child of `git clone --dissociate` so the fsmonitor daemon watches the new work tree instead of the clone's parent directory; Junio C Hamano proposed merging it down to `next`.
- Elvis Pranskevichus's fix making `git diff` honor `--no-optional-locks` when refreshing the index; Junio C Hamano approved the v2 changes and closed with "Looking good. Thanks."
- Onur Gündüz's fix calling `ref_iterator_free()` in the debug refs backend so the wrapped iterator itself is freed; Patrick Steinhardt said it looks ready.
- Wyatt Holden's proposal to make the orphaned-commit checks in `git checkout` and `git switch` configurable for large repositories; Junio C Hamano said it is worth measuring before doing anything.
- Matthew John Cheetham posted an RFC for a multi-valued `safe.host` setting in protected config listing the hosts Git may connect to, with enforcement for git, SSH, and HTTP(S) transports.
- Abhishek Agarwal posted v2 of fixes to the Linux fsmonitor listener's rename handling, covering a double-remove bug, stale paths below renamed directories, and directories moved in from outside.
- Aman Ganapathy posted v4 making `git mktree`, `git bisect`, and `git remote` call `git_default_config()` so `core.fsync` is honored.
- Patrick Steinhardt posted v2 of the series making `fetch-pack` honor `fetch.fsck.*` for partial fetches, packfile URIs, and bundle URIs; Junio C Hamano reviewed the refactoring patches positively.
