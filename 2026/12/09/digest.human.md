# Git mailing list daily digest for 2026/12/09

## The day in brief

Ivan Tung reported a segfault in `git update-ref --batch-updates` when HEAD's branch is locked, with a source-level root cause and suggested fix. Aman Ganapathy posted two related reftable-safety efforts: a patch fixing the writer's fsync ordering after the footer, and a five-patch series making revision and reachable code die instead of silently ignoring unreadable refs. Several smaller series were reviewed and marked ready for `next`.

## Notable threads

### `update-ref --batch-updates` segfault on locked HEAD branch

Ivan Tung reported a crash in the refs files backend: `git update-ref --stdin --batch-updates` exits 139 (SIGSEGV) when HEAD's branch (`refs/heads/main`) is locked but `HEAD.lock` is absent, leaving behind `HEAD.lock` and `refs/heads/other.lock` in addition to the pre-existing lock. Without `--batch-updates` the same input fails cleanly with "cannot lock ref" (exit 128), and with `HEAD.lock` also present, or with a locked ref that HEAD does not point to, both cases are rejected cleanly (exit 0); only a locked branch that HEAD points to crashes. From reading the source in `refs/files-backend.c`, he identified that in `lock_ref_for_update()` the rejected update's `backend_data` stays NULL, and the log-only HEAD update split off from it (`REF_LOG_VIA_SPLIT`) then executes `oidcpy(&lock->old_oid, &parent_lock->old_oid)` with `parent_lock` NULL. He suggested rejecting the split update whenever its parent was rejected, or checking `parent_lock` for NULL. He reproduced the bug on git 2.56.0 and noted the same code is unchanged in v2.56.1, v2.98.0-rc1, and master, so those are likely affected too.

### reftable writer fsync after footer

Aman Ganapathy posted a patch to `reftable/writer` fixing an fsync gap: when adding a table to the stack, the table is fsynced before `tables.list` is updated, but `reftable_writer_close()` called the flush callback before writing the footer, so the footer was not covered by the fsync. After a crash the new table can end up without its footer while `tables.list` already refers to it, and reading the stack then fails so that git acts as if there were no refs at all: `git for-each-ref` prints nothing and `git gc --prune=now` deletes every object. The fix writes the footer before calling the flush callback, and adds a test asserting nothing is written after the flush.

### revision and reachable code stop ignoring ref-read errors

Aman Ganapathy posted a five-patch series addressing the follow-up from the reftable footer thread: when the reftable stack cannot be loaded, the ref iterators do return an error, but `handle_refs()` and `add_reflogs_to_pending()` discard it, so with a corrupt table `git rev-list --all` prints nothing and exits 0, and `git prune` thinks nothing is reachable and deletes every commit. Patch 1 makes callers of `handle_revision_pseudo_opt()` exit 128 on error instead of printing spurious "unrecognized argument" messages; patches 2-4 propagate errors from `handle_refs()`, `add_reflogs_to_pending()`, and `handle_one_reflog()` with messages like "could not read references" and "could not read reflog '<name>'"; patch 5 makes `mark_reachable_objects()` in `reachable.c` die when refs or reflogs cannot be read. He noted that `git fsck` and `git for-each-ref` have similar problems but were left out of this series.

## In brief

- Harald Nordgren's v17 of the fetch `--limited-fetch` series: refmap entries without a destination no longer trigger tag following, `--prefetch` keeps an empty `--refmap`/`fetchRefmap`, and `--refmap` is again rejected when there is nothing for it to map. *Long thread: 97 replies so far from 7 participants over 82 days; 4 messages that day.*
- Harald Nordgren posted v12 of the branch deletion series, adding `--remove-worktrees` to delete merged branches checked out in linked worktrees, name-ordered deletion output, and a "Skipping '<branch>' (checked out in '<path>')" message. *Long thread: 80 replies so far from 8 participants over 72 days; 1 message that day.*
- Junio C Hamano reviewed Elia Pinto's v4 `size_t` series for object and buffer sizes, confirmed the overflow details, and said he will queue it and mark it ready for `next`. *Long thread: 25 replies so far from 6 participants over 50 days; 4 messages that day.*
- Junio C Hamano marked Aniket Gupta's "bundle-uri: do not die on unresolvable relative URIs" topic ready for `next`. *Long thread: 24 replies so far from 4 participants over 35 days; 1 message that day.*
- Junio C Hamano reviewed Christian Sagstetter's `ls-files --error-unmatch` documentation clarification and queued it for `next`.
- Junio C Hamano gave a "Looking good" verdict on Julian Maurin's `remote-curl` patch matching option names exactly via `xstrncmpz()`, and marked it ready for `next`.
- Justin Tobler posted a seven-patch series introducing `odb_transaction_abort()` to explicitly discard pending ODB transactions, converting `git-receive-pack` and remerge diffs off the `tmp_objdir` interface.
- Elia Pinto reviewed Alessio Attilio's tree-walk series preserving large entry path lengths as `size_t` and added a `Reviewed-by`; Attilio confirmed a v4 will include the additional grep commit.
