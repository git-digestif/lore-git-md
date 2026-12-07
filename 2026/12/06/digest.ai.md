# Git mailing list daily digest for 2026/12/06

## The day in brief

Junio C Hamano marked several fixes ready for `next`: the worktree series treating rebased or bisected branches as checked out, a promisor-remote crash fix for `git ls-remote` outside a repository, a reftable fsync fix, and a `git config` hint quoting fix. He also fast-tracked a cache-tree change that avoids needless ODB transactions during repair-only updates for v2.98.0-rc1.

## Notable threads

### worktree: treat a branch being rebased or bisected as checked out

*Long thread (root 2026/10/21/17-33-36): 45 replies so far from 8 participants over 47 days; 1 message that day.*

While a worktree is rebasing or bisecting a branch, its HEAD is detached, so `git worktree remove` deletes such a worktree when its files are clean, and `%(worktreepath)` and `git branch` do not show which worktree holds the branch. Jasper Mayone's three-patch series makes `git worktree remove` refuse a worktree in the middle of an operation unless `--force` is given, documents how to read `%(worktreepath)` safely, and makes `%(worktreepath)` name the worktree that is rebasing or bisecting a branch. Earlier revisions dropped the `%(currentworktree)` and `git branch` marker patches after discussion with Junio C Hamano and Phillip Wood. Today Junio C Hamano marked the topic as ready for `next`.

### promisor-remote: fix crash without a repository

`git ls-remote` run outside a repository crashes when replying to a server's "promisor-remote" advertisement, because it tries to save the advertised information into a repository config it does not have. The two-patch series adds a `struct repository *` argument to `promisor_remote_reply()` and makes it return right away, without replying, when it is not passed a real repository. Today Junio C Hamano decided to queue this version of the fix and merge it to `next`.

### config: make the suggested "set" command safe to paste

When `git config` is given `key=value` as a single argument and the value contains spaces, the shell splits the value and the suggested `git config set` command fails when pasted back into a shell. Harald Nordgren's patch quotes the key and the value when they need it and puts the command on a hint line of its own so it can be copied without the surrounding quotes. Today Junio C Hamano said he would merge the patch to `next`.

### cache-tree: do not start an ODB transaction for repair-only updates

Since ODB transactions in the files backend eagerly create a temporary object directory, `cache_tree_update()` with `WRITE_TREE_REPAIR` -- which only hashes tree buffers and checks whether objects already exist, never writing any -- makes `git checkout` create and then remove a temporary object directory for nothing. On Windows without `core.longPaths=true`, the `mkdir()` can refuse paths of 248 characters or more, which broke Git for Windows' `t7429-submodule-long-path.sh`. Johannes Schindelin's patch skips the transaction for repair-only calls while keeping the existing in-flight guard. Today Junio C Hamano reviewed the safety of the change in detail, judged it clean and well-scoped for v2.98.0, and decided to fast-track it for -rc1.

### reftable/writer: fsync table after writing its footer

`reftable_writer_close()` calls the flush callback before writing the footer, so the footer is not covered by the fsync that precedes the rename into place. After a crash, the new table can end up without its footer while `tables.list` already refers to it, and reading the stack then fails so that Git acts as if there were no refs at all: `git for-each-ref` prints nothing and `git gc --prune=now` deletes every object. Aman Ganapathy's patch writes the footer before calling the flush callback and adds a test that checks nothing is written after the flush. Today Junio C Hamano queued the patch and marked it as ready for `next`.

## In brief

- Junio C Hamano queued Maik Riechert's v2 patch making `git worktree add` use `get_worktrees_without_reading_head()` for destination checks, avoiding unnecessary HEAD lookups.
- Junio C Hamano said he will apply a typofix ("dela base" to "delta base") and then queue Derrick Stolee's delta-islands patch.
- Junio C Hamano identified two false-match failure modes in the prefix query logic of `for_each_prefixed_object_in_pack` when searching with `GET_OID_HASH_ANY` in the pack index v3 series.
- Abhishek Agarwal posted a fix for the two t7527 failures, where `remove_watch()` removed the wrong reverse entry after renames; Dirk Gouders confirmed all tests pass with it applied.
- Abhishek Agarwal posted a three-patch series fixing Linux fsmonitor listener rename handling: wrong reverse-entry removal, stale paths below renamed directories, and directories moved into the worktree from outside not being watched.
- Junio C Hamano gave Johannes Schindelin's v5 Coverity overflow series a positive review ("This round looks good to me") and said he will replace the previous version. *Long thread (root 2026/10/14/06-09-26): 36 replies so far from 7 participants over 54 days; 1 message that day.*
- Junio C Hamano reviewed Tanga Joris's patch rejecting a trailing "diff --git" line at the end of `git apply` input and gave a "Looking good." verdict. *Long thread (root 2026/10/17/15-17-02): 20 replies so far from 5 participants over 51 days; 1 message that day.*
- Junio C Hamano reviewed Patrick Steinhardt's v2 reflog-expiration performance series, calling the progression from the reftable optimizations to the auto-maintenance heuristic fix coherent ("Looking good", "Makes sense"). *Long thread (root 2026/11/18/09-30-59): 20 replies so far from 4 participants over 19 days; 5 messages that day.*
- **Junio reviewed tree-walk patch**: Junio C Hamano said the patch overstates its coverage: functions inside tree-walk.c and callers still narrow tree_entry_len() to int, risking out-of-bounds reads.

- Aniket Gupta analyzed a race window in the `git history` worktree-branch check and concluded the early check should stay, with a check right before the write possible later on top. *Long thread (root 2026/11/23/10-39-11): 24 replies so far from 5 participants over 14 days; 2 messages that day.*
- Erik Cervin-Edin posted v6 of the series allowing `-m`/`-F`/`-c`/`-C` for all `--fixup` variants of `git commit`. *Long thread (root 2026/05/18/11-22-24): 20 replies so far from 6 participants over 203 days; 1 message that day.*
- Junio C Hamano reviewed Aman Ganapathy's patch syncing symbolic refs to disk under `core.fsync=reference` and concluded "looking good".
