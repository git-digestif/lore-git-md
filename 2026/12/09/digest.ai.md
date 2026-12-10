# Git mailing list daily digest for 2026/12/09

## The day in brief

Aman Ganapathy posted two related fixes for silent data loss when the reftable stack cannot be read: a patch to fsync the reftable footer before the flush callback, and a five-patch series making revision and reachable code die instead of ignoring ref and reflog read errors. Ivan Tung reported a segfault in `git update-ref --batch-updates` when HEAD's branch is locked. Harald Nordgren posted v17 of the shallow-repo limited-fetch series and v12 of the branch-deletion series adding `--remove-worktrees`.

## Notable threads

### `update-ref --batch-updates` segfault with locked HEAD branch

Ivan Tung reported that `git update-ref --stdin --batch-updates` segfaults (exit 139/SIGSEGV) when HEAD's branch (`refs/heads/main`) is locked but `HEAD.lock` is absent, leaving behind `HEAD.lock` and `refs/heads/other.lock` in addition to the pre-existing `refs/heads/main.lock`. Without `--batch-updates` the same input fails cleanly with "cannot lock ref" (exit 128), and with `HEAD.lock` also present, or with a locked ref that HEAD does not point to, both update cases are rejected cleanly (exit 0); only a locked branch that HEAD points to crashes. From reading the source in `refs/files-backend.c`, he identified that in `lock_ref_for_update()`, when the update for `refs/heads/main` fails to lock and is marked rejected by `ref_transaction_maybe_set_rejected()`, its `backend_data` stays NULL, and the log-only HEAD update split off from it (`REF_LOG_VIA_SPLIT`) then executes `oidcpy(&lock->old_oid, &parent_lock->old_oid)` where `parent_lock` is NULL. He suggested rejecting the split update whenever its parent was rejected, or checking `parent_lock` for NULL. He reproduced the bug on git 2.56.0 and noted the same code is unchanged in v2.56.1, v2.98.0-rc1, and master, so those versions are likely affected too.

### revision and reachable code stop ignoring ref read errors

Aman Ganapathy posted a five-patch series to stop ignoring errors from reading refs and reflogs in `revision.c` and `reachable.c`, motivated by the fact that with a corrupt reftable table, `git rev-list --all` prints nothing and exits 0, and `git prune` thinks nothing is reachable and deletes every commit. Patch 1/5 makes callers of `handle_revision_pseudo_opt()` exit with code 128 when it returns a negative error value instead of printing spurious "unrecognized argument" messages. Patch 2/5 makes `handle_refs()` return the ref iterator's result and reports "could not read references" for `--all`, `--branches`, `--tags`, `--remotes`, `--bisect`, `--glob`, and pattern options. Patch 3/5 makes `add_reflogs_to_pending()` return the first error from `refs_for_each_reflog()` and makes `--reflog` report "could not read reflogs" on failure. Patch 4/5 makes `handle_one_reflog()` report "could not read reflog '<name>'" for individual failures. Patch 5/5 makes `mark_reachable_objects()` die with "could not read references" or "could not read reflogs", preventing `git prune` from deleting every commit in a repository with corrupt reftable tables. He noted that `git fsck` and `git for-each-ref` have similar problems but were left out of this series.

### reftable writer fsyncs table after writing its footer

Aman Ganapathy posted a patch fixing a durability gap in the reftable writer: when adding a table to the stack, the table is fsynced before `tables.list` is updated, but `reftable_writer_close()` called the flush callback before writing the footer, so the footer was not covered by the fsync. After a crash, the new table could end up without its footer while `tables.list` already referred to it, making git act as if there were no refs at all -- `git for-each-ref` prints nothing and `git gc --prune=now` deletes every object. The fix writes the footer before calling the flush callback, and adds a test asserting nothing is written after the flush.

### fetch avoids fetching every branch of a new remote in a shallow repo

*Long thread (root 2026/09/19/14-47-26): 97 replies so far from 7 participants over 82 days; 4 messages that day.*

Harald Nordgren's v17 of the series adding `remote.<name>.fetchUpstreams` and `git remote add --limited-fetch` lets a shallow single-branch clone fetch only the branches that local branches track instead of every branch of a newly added remote. In v17, `map_refs_without_dst()` skips refmap items without a non-empty destination so every entry in `orefs` has a `peer_ref`, fixing tag following when nothing is stored, with tests for `--refmap=""`, `--refmap=refs/heads/main`, and `--refmap=refs/heads/main:`. The refmap gets its own filter that keeps every item and only moves non-empty destinations under `refs/prefetch/`, so an empty refmap stays empty with `--prefetch`. v16 and v17 reject `--refmap` when there is nothing for it to map, dying with "--refmap option is only meaningful with refspec(s) to fetch"; tags are followed when the refmap ends up storing a ref, so `--refmap=""` follows none. Since v16, `--prune` with `--refmap` and no command-line refspecs leaves configured destinations alone. Earlier, Junio C Hamano had criticized sending v17 before finishing discussion of v16 reviews, which Harald acknowledged.

### branch deletion gains `--delete-integrated` and `--remove-worktrees`

*Long thread (root 2026/09/29/07-30-30): 80 replies so far from 8 participants over 72 days; 1 message that day.*

Harald Nordgren posted v12 of the series extending `git branch` deletion options. New commit 6/8 makes `--delete-merged` and `--delete-integrated` list deleted branches in name order. New commit 7/8 makes `--delete-merged` report a merged branch checked out in a worktree with "Skipping 'topic' (checked out in '<path>')" instead of skipping silently. New commit 8/8 adds `--remove-worktrees`, which with `-d`, `-D`, `--delete-merged`, or `--delete-integrated` removes the linked worktree holding the branch and then deletes the branch; worktrees that `git worktree remove` would refuse (modified or untracked files, locked, submodules, main/current/rebase/bisect worktrees) are kept along with their branch. Earlier, D. Ben Knoble and Junio C Hamano had debated whether `--delete-merged` and `--delete-integrated` should be unified, with Junio arguing they should remain separate classes of requests.

## In brief

- Junio C Hamano reviewed Elia Pinto's v4 "use size_t for a few more object and buffer sizes" series, confirming the overflow math in `diff_words_append()` and the `size_t` conversions in `convert.c`, and said he will queue it and mark the topic ready for `next`. *Long thread (root 2026/10/21/10-16-36): 25 replies so far from 6 participants over 50 days; 4 messages that day.*
- Junio C Hamano marked Aniket Gupta's "bundle-uri: do not die on unresolvable relative URIs" topic ready for `next`. *Long thread (root 2026/11/05/15-28-39): 24 replies so far from 4 participants over 35 days; 1 message that day.*
- Junio C Hamano approved Xing Xin's v3 fix hashing the shared index even with `index.skipHash`, calling it a clean fix, after noting the commit message clearly lays out the trade-off with concurrent-update detection and `git fsck`.
- Junio C Hamano said Christian Sagstetter's v2 `ls-files --error-unmatch` documentation clarification looks good and will queue it for `next`.
- Junio C Hamano gave a "Looking good" verdict on Julian Maurin's `remote-curl` patch matching option names exactly with `xstrncmpz()`, and will mark it ready for `next`.
- Patrick Steinhardt posted a two-patch series making `fetch-pack` honor `fetch.fsck.*` during partial fetches and packfile-URI fetches; Justin Tobler reviewed both patches and found them good.
- Patrick Steinhardt posted v4 of "Introduce pluggable commit graphs (pt.1)", a nine-patch refactoring of commit-graph write interfaces; Kaartic Sivaraam and Justin Tobler reviewed and found the version good. *Long thread (root 2026/11/16/13-07-36): 28 replies so far from 4 participants over 24 days; 4 messages that day.*
- Elia Pinto reviewed Alessio Attilio's v3 "tree-walk: preserve large entry path lengths" against 2.98-rc1 and added a `Reviewed-by`; Attilio confirmed he will send a v4 including the grep commit. Harald Nordgren noted CI fails t1600.13-15 on master until the series lands.
- Adrian Ratiu posted v4 of the compatObjectFormat fix series, adding rejection of continuation lines after `tree`/`parent` and refusing unknown headers that look like they hold an object ID in both conversion paths; Eric W. Biederman reviewed the approach as a good start. *Long thread (root 2026/11/12/19-57-37): 24 replies so far from 4 participants over 28 days; 2 messages that day.*
- Justin Tobler posted a seven-patch series introducing `odb_transaction_abort()` to explicitly discard pending ODB transactions, converting `git-receive-pack` and remerge diffs off the `tmp_objdir` interface.
- **Orphaned commit check**: Wyatt Holden reported `--quiet` cut checkout from ~204s to 14s by skipping `orphaned_commit_warning()`, with ref enumeration a contributor but not separated from history traversal, and agreed to add `--[no-]orphaned-commit-warning` to `checkout` and `switch` in v2.

- Kristoffer Haugsbakk submitted a patch adding `--show-metadata`/`--no-show-metadata` and `--show-diff`/`--no-show-diff` to `git range-diff` to suppress either the metadata or the diff proper.
