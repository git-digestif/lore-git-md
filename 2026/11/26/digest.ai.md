# Git mailing list daily digest for 2026/11/26

## Long threads

### fetch: `--refmap` and limited-fetch for shallow clones

*Long thread (root 2026/09/19/14-47-26): 90 replies so far from 7 participants over 69 days; 2 messages that day.*

Harald Nordgren's series lets a remote fetch only the branches that local branches track, via `remote.<name>.fetchUpstreams`, `remote.<name>.fetchRefmap`, and `git remote add --limited-fetch`, which becomes the default in shallow repositories. Today Junio C Hamano reviewed v16 patches 2/7 and 3/7 and raised several corner cases: calling `filter_prefetch_refspec()` on `effective_refmap` in 3/7 would break `--refmap=` and `remote.<name>.fetchRefmap =` used with `--prefetch`; 3/7 does not check `effective_refmap->nr`, so with no refmap configured it still copies and frees every unmapped ref; the autotags handling in 3/7 probably shares 2/7's issue; and `if (orefs)` in 2/7 is not enough to tell whether anything was mapped for storage, because `get_fetch_map()` appends entries with `peer_ref == NULL` when a refmap item has no destination, and such destinationless items (like `--refmap=refs/heads/main:`) trigger tag following without storing any ref. He requested tests covering these cases.

### notes: passing the repository through `notes.[ch]`

*Long thread (root 2026/10/31/10-45-26): 43 replies so far from 5 participants over 27 days; 8 messages that day.*

Okhuomon Ajayi's preparatory series stores the repository in `struct notes_tree` and uses it in `notes.[c,h]` and its direct callers, leaving display-notes globals and the notes-cache functions for future series. Today he posted v6 0/6: the reading patch's log message was rewritten to give the wider picture first (the `.repo` member, the NULL-tree contract, entry points versus leaf helpers, with `copy_note()` as the exception), the helper patch's message now calls `init_notes()` at that step, and the `KEY_INDEX` and `SUBTREE_SHA1_PREFIXCMP` macros are listed under what is left because they still derive their byte offset from `the_hash_algo`; patches 2, 4, 5 and 6 are unchanged from v5.

### Coverity overflow fixes in wrapper and date code

*Long thread (root 2026/10/14/06-09-26): 27 replies so far from 7 participants over 44 days; 2 messages that day.*

Johannes Schindelin's five-patch series addresses Coverity-reported overflows, notably changing `write_in_full()` to return an `int` status instead of `ssize_t` and adding `read_in_full_or_error()`. Today Phillip Wood confirmed that the status-returning `write_in_full()` is a much nicer API and that this round fixes all the caller issues he had found. Aniket Gupta separately reported that `approxidate` results before 1970 wrap around because `update_tm()` returns a negative `time_t` that `approxidate_str()` casts to `timestamp_t`; he noted this is not caused by the current series and proposed returning 0 when the result is negative.

### packfile lifecycle improvements

*Long thread (root 2026/11/20/12-02-27): 18 replies so far from 4 participants over 7 days; 11 messages that day.*

Patrick Steinhardt's six-patch series renames packfile lifecycle functions to `packfile_` prefixes, adds `packfile_free()`, and enforces `pack_max_fds`/`core.packedGitLimit` via a global `all_packfiles` list so the limits are truly process-wide. Today Toon Claes raised nits (a "relict" typo, the confusing `all_packfiles` name, and suggested `close_one_lru_pack()`-style names), clarified that `use_pack()` honors the `do_not_close` bit, and suggested splitting `fstat()` into a separate `if{}` after Junio C Hamano flagged a `pack_open_fds` accounting mismatch when `fstat()` fails after `git_open()` succeeds. Junio argued the `do_not_close` bit could be removed since its only setter, git-fast-import, manages its own packfiles, and agreed public `TYPE_free()` helpers should be NULL-safe like `free(NULL)`.

### SHA-1/SHA-256 interoperability: pack index v3

*Long thread (root 2026/10/23/07-25-45): 12 replies so far from 5 participants over 35 days; 9 messages that day.*

This 13-patch series adds reading and writing of pack index v3, which stores object IDs in both the main and compatibility hash algorithms so packed objects can be mapped between algorithms. Today Kaartic Sivaraam reviewed patches 1-5, questioning a new NULL check, the `odb.h` include of `loose.h`, per-directory map reloading, and the `-1` error returns of the new vtable callbacks. Junio C Hamano reviewed 07/13, warning that the compat conversion in `unpack_entry_data()` and `resolve_delta()` runs even when `opts.version < 3`, which could regress ordinary v2 indexing in a compat repository, and that `append_obj_to_pack()` populates only `obj->idx.oid`, not `.compat_oid`. brian m. carlson explained that index v2 cannot be used in a repository with compatibility object IDs and that a later patch forces v3 when a compatibility algorithm is in use.

## The day in brief

Junio C Hamano queued the graph octopus-merge fix for `next`, said he would queue the `GIT_COMMENT_STRING` patch, and would replace the remote-curl `--no-thin` patch marking it ready unless objections arose. Review continued on fetch `--refmap`, packfile lifecycle, and pack index v3, with corner cases and regressions raised.

## Notable threads

### graph: do not fuse merge parents with the column to their left
This patch fixes `graph_insert_into_new_columns()` so that in a left-skewed merge with three or more parents, the second parent's edge is not swallowed by the shortcut meant for existing non-parent columns; the fix only takes the shortcut when `idx < 0`. Junio C Hamano confirmed the guard against both callers, suggested rephrasing the commit message, decided to queue the patch, and marked the topic ready for `next`.

### var: add `GIT_COMMENT_STRING`
Phillip Wood's v2 adds `GIT_COMMENT_STRING` to `git var` so scripts can query the comment string set by `core.commentString` or `core.commentChar` without parsing config themselves, with cross-references added to the relevant documentation. Junio C Hamano reviewed v2, suggested small documentation tweaks, and said "Looking very good. Will queue."

### remote-curl: honor `--no-thin` when pushing
Julian Maurin's v2 forwards the `thin` option to transport helpers and teaches remote-curl to honor it, so `git push --no-thin` to a smart HTTP remote no longer sends a thin pack -- which matters for shallow, treeless partial clones where a thin push lazily fetches every advertised tip's missing tree. Junio C Hamano explained the `--objects-edge-aggressive` mechanism behind the problem and said he will replace the patch and mark the topic ready for `next` unless somebody objects.

### promisor-remote: fix crash without a repository
Christian Couder's v2 two-patch series fixes a crash when `git ls-remote` runs outside a repository and tries to reply to a server's promisor-remote advertisement: patch 1/2 adds a `struct repository *repo` parameter to `promisor_remote_reply()`, and patch 2/2 returns early without accepting anything when the repository is NULL or has a NULL `gitdir`, with tests for both crash cases.

### read-cache: hash the shared index even with `index.skipHash`
Xing Xin's patch forces hash computation for the shared index of a split index even when `index.skipHash` is set, because since that option was added the shared index could be written as `sharedindex.<null OID>`, losing its entries on re-read and hitting a `BUG()` with fsmonitor. Junio C Hamano questioned whether forcing the hash against the user's `index.skipHash` setting is the right direction, noting splitIndex implies a large base index that benefits most from skipHash, and asked for a pros-and-cons comparison against disabling splitIndex when both are enabled.

## In brief
- Dominik Maier's v2 makes `repo_config_copy_or_rename_section_in_file()` track backslash-continued values like `git_parse_source()`, fixing corruption when removing, renaming, or copying a section whose value spans lines; Junio C Hamano and Chris Torek reviewed the parsing details.
- Christian Couder discussed `--filter-to-loose` for `git repack`, raising a data-loss concern when the destination is the repository's own objects directory combined with `-d`, and proposed separating how filtered-out objects are handled from where they are written.
- Harald Nordgren's patch shell-quotes values in `git config`'s suggested `set` command so it is safe to paste; Ben Knoble, Phillip Wood, and Junio C Hamano discussed centralizing quoting in `sq_quote_buf_pretty()` and shell-specific output.
- erik88 agreed to guard `use_editor = 0` with `if (!edit_message)` in the `--fixup` series so that plain `--fixup` with `-c` keeps `-c`'s edit semantics instead of silently behaving like `-C`.
- Bhushan Gaikwad proposed a multi-valued `worktree.sharedFile` setting that makes `worktree add` symlink configured root files from the primary worktree into linked worktrees.
- Hamdan Khubaib posted an RFC for a native `git task` primitive (`git task start`/`git task done`) that groups commits into named units via a trailer ID, offering to build a prototype.
- Aniket Gupta posted v5 of the bundle-uri series, which now drops a bundle whose relative URI cannot be resolved instead of dying, so a server-advertised list still uses the bundles before the bad entry.
- Nahid Hasan's patch shell-quotes remote, branch, and ref names in suggested `git push` commands; Junio C Hamano pointed out a missed hint in the detached-HEAD message and a partially quoted `HEAD:upstream` form.
- Junio C Hamano reviewed Harald Nordgren's series rejecting invalid branch names in `remote add -t`, `set-branches`, and `add -m` before any configuration is written, approving the validation approach in each patch.
- **Blame slab leak**: Onur Gündüz fixed the suspects slab leak in cleanup_scoreboard() in blame.c with a LeakSanitizer regression test.

- Onur Gündüz fixed `debug_ref_iterator_release()` in `refs/debug.c` to call `ref_iterator_free()` on the wrapped iterator instead of its vtable release callback directly.
- Onur Gündüz fixed `debug_release()` in `refs/debug.c` to release the wrapped ref store via `ref_store_release()` and free it, instead of leaking the store, its gitdir, and the copied descriptor.
