# Git mailing list daily digest for 2026/11/26

## Long threads

### fetch: limited-fetch and --refmap in shallow clones

*Long thread: 90 replies so far from 7 participants over 69 days; 2 messages that day.*

Harald Nordgren's series lets a shallow single-branch clone fetch only the branches local branches track, via `remote.<name>.fetchUpstreams`, `remote.<name>.fetchRefmap`, and `git remote add --limited-fetch`. Today Junio C Hamano reviewed v16 2/7 and 3/7, noting that filter_prefetch_refspec() on effective_refmap would break `--refmap=` with `--prefetch`, that 3/7 skips the effective_refmap->nr check, and that a refmap entry with no destination triggers tag following without storing a ref; he requested tests for these cases.

### notes: passing the repository through notes.[ch]

*Long thread: 43 replies so far from 5 participants over 27 days; 8 messages that day.*

Okhuomon Ajayi's preparatory series stores the repository in `struct notes_tree` and uses it throughout `notes.[ch]` and its direct callers, leaving display-notes globals and `notes-cache.c` for future series. Today he posted v6, rewriting the reading patch's message to give the wider picture first, fixing the helper patch's message to name `init_notes()`, and listing the `KEY_INDEX` and `SUBTREE_SHA1_PREFIXCMP` macros as future work since they still read `the_hash_algo`.

### Coverity overflow fixes in wrapper, http, and date code

*Long thread: 27 replies so far from 7 participants over 44 days; 2 messages that day.*

Johannes Schindelin's five-patch series addresses Coverity-reported overflows, including changing `write_in_full()` to return `int` status instead of `ssize_t` and adding `read_in_full_or_error()`. Today Phillip Wood called the status-return API "a much nicer api" and confirmed this round fixes all the caller issues he had found. Aniket Gupta separately reported that `approxidate` results before 1970 wrap via a negative `time_t` cast, not caused by this series.

### packfile lifecycle improvements

*Long thread: 18 replies so far from 4 participants over 7 days; 11 messages that day.*

Patrick Steinhardt's six-patch series renames packfile lifecycle functions to `packfile_` prefixes, adds `packfile_free()`, and enforces fd limits through a global `all_packfiles` list. Today Toon Claes agreed `packfile_free()` should be NULL-safe, suggested LRU-explicit names for `unuse_one_window()` and `close_one_pack()`, and proposed splitting `fstat()` into a separate check after acknowledging Junio C Hamano's earlier `pack_open_fds` concern. Junio argued the `do_not_close` bit could be removed and that public `*_free()` helpers should be NULL-safe.

### SHA-1/SHA-256 interoperability: pack index v3

*Long thread: 12 replies so far from 5 participants over 35 days; 9 messages that day.*

This 13-patch series adds pack index v3, which stores object IDs in both hash algorithms so packed objects can be mapped between them. Today Kaartic Sivaraam reviewed patches 1-5, raising issues in 4/5 and 5/13 such as `odb.h` including `loose.h` and per-directory map reloading. Junio C Hamano warned that 07/13's compat conversion runs even when `opts.version < 3`, which could regress v2 indexing; brian m. carlson explained v2 cannot preserve the mapping and a later patch will force v3.

## The day in brief

Junio C Hamano queued the graph merge fix for `next` and said he will queue the `GIT_COMMENT_STRING` patch, and will replace the remote-curl `--no-thin` patch and mark it ready for `next`. Reviews continued on the fetch `--refmap`, notes, packfile, and pack index v3 series, raising corner cases in refmap tag handling, hash macros, fd accounting, and v2 indexing.

## Notable threads

### graph: do not fuse merge parents with the column to their left
This fix for `git log --graph` stops left-skewed merges with three or more parents from losing the second parent's edge; the shortcut in `graph_insert_into_new_columns()` now applies only to existing non-parent columns (`idx < 0`). Today Junio C Hamano confirmed the guard, suggested rephrasing the commit message, and queued the patch, marking the topic ready for `next`.

### var: add GIT_COMMENT_STRING
Phillip Wood's patch adds `GIT_COMMENT_STRING` to `git var` so scripts can query the comment string from `core.commentString` or `core.commentChar` without parsing config output. Today he posted v2 with documentation cross-references; Junio C Hamano said "Looking very good. Will queue." and Kristoffer Haugsbakk agreed.

### remote-curl: honor --no-thin when pushing
Julian Maurin's patch forwards the `thin` option to transport helpers and teaches `remote-curl` to honor it, so `git push --no-thin` to a smart HTTP remote no longer sends a thin pack, avoiding lazy promisor fetches from shallow treeless partial clones. Today he posted v2 with that use case in the commit message; Junio C Hamano explained the `--objects-edge-aggressive` behavior and said he will replace the patch and mark the topic ready for `next`.

## In brief
- Christian Couder posted v2 fixing a crash when `git ls-remote` runs outside a repo and the server advertises promisor remotes; `promisor_remote_reply()` now takes a repository argument and returns early without one.
- Christian Couder clarified that `--filter` writes filtered-out objects to a separate pack and `--filter-to` only picks its location, flagged a data-loss risk with `--filter-to-loose` into the repo's own objects directory, and proposed a separate loose-output option.
- Aniket Gupta posted v5 of the bundle-uri series so an unresolvable relative URI no longer kills the clone; the bundle is dropped from the list and the error reported.
- **Junio reviewed three branch-validation patches**: He approved `add -t` and `set-branches` but flagged a factual nit in `add -m`, noting `-m HEAD` still passes validation.
