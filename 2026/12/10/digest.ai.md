# Git mailing list daily digest for 2026/12/10

## The day in brief

Junio C Hamano marked the ccache/precompiled-header Makefile topic ready for `next`, proposed merging the `clone --dissociate` fsmonitor fix down to `next`, and closed out review of the `diff --no-optional-locks` fix with "Looking good. Thanks." Harald Nordgren's `branch --remove-worktrees` work drew design objections about whether the feature belongs in `git branch` or `git worktree`, while Patrick Steinhardt said the `refs/debug` iterator leak fix looks ready.

## Notable threads

### Makefile: let ccache cache objects built with the precompiled header

This build change addresses a slowdown in ccache-assisted rebuilds introduced when `git-compat-util.h` started being precompiled: ccache refuses to cache a compilation that uses a precompiled header unless its `pch_defines` and `time_macros` sloppiness is enabled, so it reruns the compiler for nearly every object file. The patch enables both settings whenever the precompiled header is used, which the author states is safe because the header is only pulled in with `-include` and no source uses `__DATE__`, `__TIME__` or `__TIMESTAMP__`, and it adds `-Xclang -fno-pch-timestamp` for clang9 in `config.mak.dev`. On the author's machine a warm-cache `make clean && make -j8` drops from about 100 seconds to under 30. Today, Junio C Hamano marked the topic as ready for `next`.

### clone: pass work tree to repack child of --dissociate

This fix to `git clone --dissociate` addresses a problem in the fsmonitor daemon: after the borrowed objects are copied, `dissociate_from_references()` runs `git repack -a -d` in a child that inherits `GIT_DIR` but not `GIT_WORK_TREE`, so with `core.fsmonitor` enabled the implicitly started daemon watches the directory clone was run from instead of the new work tree, never sees the cookie files, and every fsmonitor query waits for the cookie timeout. The patch exports the work tree to the child as `GIT_WORK_TREE`, with a test asserting no "cookie_wait timed out" in the trace. Today, Junio C Hamano explained that splitting the `test_when_finished` cleanup into two commands works because handlers run in LIFO order, stopping the daemon before the directory is removed, and he proposed merging the patch down to `next`.

### diff: honor --no-optional-locks when refreshing the index

This bugfix makes `git diff` respect `--no-optional-locks`: when comparing the work tree with the index it currently takes the index lock to write back refreshed stat information, even though `git status` was taught to skip that opportunistic write so background tools do not hold `index.lock`. The v2 series drops the note in `config/diff.adoc`, refills the whole `GIT_OPTIONAL_LOCKS` entry in `git.adoc`, and moves the new tests into `t7508-status.sh` next to the status test. Today, Junio C Hamano approved each of those v2 changes, judging the full refill better in the longer term and the test placement fine, and concluded the review with "Looking good. Thanks."

### refs/debug: free the wrapped ref iterator

This is a memory-leak fix in the debug ref backend: since commit `cec2b6f55a` moved ref-iterator deallocation into `ref_iterator_free()`, the debug iterator still called the wrapped iterator's release callback directly, freeing backend resources but leaking the iterator itself. The v3 patch calls `ref_iterator_free()` instead and adds a tracing test in `t/t1405-main-ref-store.sh`. Today, Patrick Steinhardt said the v3 patch "looks ready to me now."

### branch: let --delete-merged remove the worktrees of merged branches

*Long thread (root 2026/09/29/07-30-30): 84 replies so far from 8 participants over 73 days; 4 messages that day.*

This v12 series extends `git branch` deletion: `--delete-integrated <pattern>` deletes branches whose changes landed upstream via squash or rebase merge, naming the landing commit, and `--remove-worktrees` removes the linked worktree holding a merged branch before deleting it, keeping worktrees that `git worktree remove` would refuse. Earlier revisions added name-ordered deletion output and "Skipping 'topic' (checked out in '<path>')" messages. Today, Junio C Hamano said he is fine with `git branch` printing "removed" before actually removing as long as anticipated failures do not `die()` first, but objected to putting `--remove-worktrees` on `git branch`, arguing the reverse of `git worktree add -b` belongs in `git worktree`; Harald Nordgren conceded the UI points, explained he wants to clean up integrated branches regardless of worktree disk usage, and noted that a `git worktree` surface would require refactoring the branch-finding logic into a shared location and would still leave a separate `git branch --delete-integrated` run afterward.

## In brief

- Junio C Hamano thanked Justin Tobler for reviewing Patrick Steinhardt's pluggable commit-graph pt.1 series and stated he will replace the series; Kaartic Sivaraam confirmed the v2 comments are addressed in v4. *Long thread (root 2026/11/16/13-07-36): 30 replies so far from 4 participants over 25 days; 2 messages that day.*
- Matthew John Cheetham posted an RFC for a multi-valued `safe.host` protected-config setting limiting which hosts Git connects to, with enforcement for `git://`, SSH, and HTTP(S)/FTP(S) including redirect and connection-reuse callbacks.
- Adrian Ratiu answered Eric W. Biederman's questions on the v4 compatObjectFormat series, confirming both conversion paths now share `check_commit_header_copyable()` so `change-id` headers convert while object-ID-looking headers are refused, and proposing a separate thread for longer-term header conventions. *Long thread (root 2026/11/12/19-57-37): 25 replies so far from 4 participants over 29 days; 1 message that day.*
- Patrick Steinhardt reviewed all seven patches of the ODB transaction abort series, giving a "Looks good" to the failed-commit cleanup and noting the remerge-diff conversion becomes trivial with transactions.
- Patrick Steinhardt posted v2 of the fetch-pack fsck-config series, de-globalizing fsck state and fixing bundle URIs ignoring `fetch.fsck.*`; Junio C Hamano reviewed the early refactoring patches favorably.
- Abhishek Agarwal posted v2 of the Linux fsmonitor rename-handling fixes, covering wrong reverse-entry removal, stale paths below renamed directories, unwatched directories moved in from outside, and shutdown when a renamed directory cannot be watched.
- Alessio Attilio posted v4 keeping tree entry path lengths as `size_t` through tree-walk, `tree-diff.c`, and `builtin/grep.c` so oversized paths are rejected instead of wrapping.
- Miklos Vajna posted a fix for `git log -m --follow=merges` losing the history of later parents by restoring the merge's path around the parent loop in `log_tree_diff()`.
- Abhishek Agarwal posted v2 adding `OPT_JOBS()` to the parse-options API and using it for `clone`, `fetch`, and `submodule update --jobs`; Patrick Steinhardt questioned hardcoded names, suffixes, and `--no-jobs` semantics.
- Junio C Hamano agreed with Mark C. Chu-Carroll that the `git repo structure` subcommand should be renamed before the degree-of-concern series is rebuilt on top.
- Phillip Wood reported the Ubuntu CI dependency failures resolved overnight, and Patrick Steinhardt judged the series superseded by the patches in pull 2514 v3.
