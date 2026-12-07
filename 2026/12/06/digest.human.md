# Git mailing list daily digest for 2026/12/06

## The day in brief

Junio C Hamano fast-tracked a cache-tree fix that avoids starting an ODB transaction for repair-only updates, queued the promisor-remote crash fix for `next`, and marked the worktree series treating rebased or bisected branches as checked out ready for `next`. Several smaller fixes were also queued, while review continued on pack index v3 prefix queries and tree-walk path lengths.

## Notable threads

### cache-tree: skip ODB transaction for repair-only updates

This patch touches `cache_tree_update()` in the object-database code. Since e928a32355dc, every ODB transaction in the "files" backend eagerly creates `<objects>/tmp_objdir-transaction-XXXXXX/pack`, but a repair-only update (`WRITE_TREE_REPAIR`) never writes objects -- it only hashes tree buffers and checks whether they already exist. Because `unpack_trees()` and `git checkout` request repair-only updates, a checkout could create and remove a temporary object directory for nothing, and on Windows without `core.longPaths=true` the `mkdir()` refuses paths of 248 characters or more, which made Git for Windows' `t7429-submodule-long-path.sh` fail after rebasing onto v2.98.0-rc0. The fix computes `start_transaction` as no inflight transaction and not repair-only, keeping the begin/commit calls strictly paired. Today Junio C Hamano explained why this is safe -- `update_one()` with repair set never calls `odb_write_object_ext()` -- noted that the dryrun case (`WRITE_TREE_DRY_RUN`) likewise never writes and could optionally be excluded too, suggested an optional test in `t/t0004-unwritable.sh` that a repair-only update succeeds with a read-only `.git/objects`, judged the fix clean and well-scoped for v2.98.0, and decided to fast-track it for -rc1.

### promisor-remote: fix crash without a repository

This two-patch series fixes `git ls-remote` crashing outside a repository when a server advertises the "promisor-remote" capability, because the code tried to save the reply into a repo config it did not have. Patch 1 adds a `struct repository *repo` argument to `promisor_remote_reply()` so callers pass `the_repository` through it, and patch 2 makes the function return right away, without replying, when it is not passed a real repository. Today Junio C Hamano decided to queue this version and merge it to `next`.

### worktree: treat a branch being rebased or bisected as checked out

*Long thread: 45 replies so far from 8 participants over 47 days; 1 message that day.*

This v6 three-patch series touches `builtin/worktree.c`, `branch.c`, `ref-filter.c`, and their documentation and tests. While a worktree is rebasing or bisecting a branch its HEAD is detached, so `git worktree remove` would delete such a worktree when its files are clean, and `%(worktreepath)` did not show which worktree holds the branch. Patch 1 makes `git worktree remove` refuse a worktree in the middle of an operation unless `--force` is given, patch 2 documents how to read `%(worktreepath)` safely, and patch 3 makes `%(worktreepath)` name the worktree that is rebasing or bisecting a branch. Earlier, v5's patches 4 and 5 (`%(currentworktree)` and the `git branch` marker change) were dropped after discussion, and v6 resent patches 1-3 unchanged. Today Junio C Hamano marked the topic ready for `next`.

## In brief

- Junio C Hamano said he would merge Harald Nordgren's patch making the suggested `git config set` command in error hints safe to paste by quoting the key and value to `next`.
- Junio C Hamano queued Aman Ganapathy's reftable/writer patch that writes the table footer before the flush callback so the fsync covers it, and marked it ready for `next`.
- Junio C Hamano identified two false-match failure modes in the prefix query logic of `for_each_prefixed_object_in_pack` when searching with `GET_OID_HASH_ANY` across SHA-1/SHA-256 pack index v3.
- Junio C Hamano reviewed the tree-walk patch preserving large entry path lengths as `size_t`, noting remaining `int` narrowing in several functions and callers and questioning the 4096-byte portability note.
- Junio C Hamano gave Johannes Schindelin's v5 Coverity overflow series a positive review ("This round looks good to me") and said he will replace the previous version. *Long thread: 36 replies so far from 7 participants over 54 days; 1 message that day.*
- Junio C Hamano reviewed Tanga Joris's patch rejecting a trailing `diff --git` line at the end of the input in `apply.c` and gave the verdict "Looking good." *Long thread: 20 replies so far from 5 participants over 51 days; 1 message that day.*
- Junio C Hamano queued Maik Riechert's v2 patch making `git worktree add` use `get_worktrees_without_reading_head()` for destination checks.
- Junio C Hamano said he will apply a typofix ("dela base" to "delta base") and then queue Derrick Stolee's delta-islands patch.
