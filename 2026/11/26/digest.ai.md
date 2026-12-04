# Git mailing list daily digest for 2026/11/26

## The day in brief

Junio C Hamano queued two fixes and marked them ready for `next`: a revision-graph fix for left-skewed merges and a remote-curl fix honoring `--no-thin` on push. The pack index v3 interoperability series drew detailed patch-by-patch review, and a fix for the shared index under `index.skipHash` prompted a design question about which setting should yield.

## Notable threads

### graph: do not fuse left-skewed merge parents with the column to their left

The revision graph code loses the edge to a merge's second parent when the merge is skewed left and that parent sits in the adjacent column; with four or more parents the remaining parents shift a slot too far left, leaving a `-1` entry in `graph->mapping[]` and reading before `graph->new_columns[0]` in `graph_draw_octopus_merge()`. The fix restricts the shortcut in `graph_insert_into_new_columns()` to existing non-parent columns (`idx < 0`). Junio C Hamano noted the diagram makes the breakage easier to follow than in v1, asked whether the bug only affects merges with at least three parents (a two-parent left-skewed merge sets `.edges_added` to 0 and skips the shortcut), suggested rephrasing the guard as "existing columns passing past the merge (`idx < 0`)", confirmed from the two callers in `graph_update_columns()` that `idx < 0` is the correct guard, and decided to queue the patch and mark the topic ready for `next`.

### var: add GIT_COMMENT_STRING

Since `core.commentString` was added, scripts have had to combine `core.commentChar` and `core.commentString` themselves to learn the comment string used in template commit messages; this adds `GIT_COMMENT_STRING` to `git var` for that purpose. Phillip Wood posted v2, fixing commit-message typos and adding cross-references between the `git var` documentation and `core.commentString`, using Kristoffer Haugsbakk's earlier suggested wording. Junio C Hamano suggested a `sed` tweak to the example and dropping outer quotes around `git var` in backticks, confirmed the `comment_string()` read function and the test look good, and concluded "Looking very good. Will queue." Kristoffer Haugsbakk said the patch looks good and had nothing to add.

### remote-curl: honor --no-thin when pushing

`git push --no-thin` to a smart HTTP remote still sends a thin pack because `transport-helper.c` does not forward the `thin` option and remote-curl always runs send-pack with `--thin`; pushing from a shallow, treeless partial clone (`--filter=tree:0`) then lazily fetches every advertised tip's missing tree from the promisor. The series forwards `thin` to helpers and teaches remote-curl to honor it, with helpers that do not know the option answering "unsupported". Julian Maurin posted v2, whose only changes are the commit message -- adding the shallow-clone use case -- and a `Helped-by` trailer. Junio C Hamano explained that in `builtin/pack-objects.c` a thin pack in a shallow repository passes `--objects-edge-aggressive` to the internal rev-list walk, visiting boundary trees, while dropping `--thin` switches to `--objects` and avoids the lazy promisor fetches; he said he will replace the topic and mark it ready for `next` unless somebody objects.

### SHA-1/SHA-256 interoperability, part 3: pack index v3

*Long thread (root 2026/10/23/07-25-45): 12 replies so far from 5 participants over 35 days; 9 messages that day.*

This 13-patch series adds support for reading and writing pack index v3, which stores object IDs in both the main and the compatibility hash algorithm so packed objects can be mapped between algorithms. Kaartic Sivaraam reviewed patches 01-05, finding the new `repo` derivation fine but questioning the `dir->loose` non-NULL check, and raising issues in patch 04: `odb.h` including `loose.h` for `OBJ_MAP_WRITE`, an unnecessary include in `odb/source-files.c`, per-directory map reloading that could double-reload, `static inline` on vtable-only callbacks, the packed source's write callback returning -1, and `int flags` where enum types belong. Junio C Hamano reviewed patch 07/13, warning that computing compat OIDs even when `opts.version < 3` would regress v2 indexing, noting a missing space after a comma, that `append_obj_to_pack()` does not populate `.compat_oid`, and that `create_object_entry()` in pack-objects unconditionally looks up compat OIDs and dies. brian m. carlson answered that index v1/v2 cannot be used in a repository with compatibility object IDs because the mapping would be lost, and a later patch will force v3 when a compatibility algorithm is in use; Junio acknowledged the clarification makes sense.

### read-cache: hash the shared index even with index.skipHash

The shared index of a split index is named after its trailing hash, which the split index records in its "link" extension; since `index.skipHash` was added, `do_write_index()` skips that hash for the shared index too, so with both `index.skipHash` and `core.splitIndex` set the shared index is written as `sharedindex.<null OID>`, entries are lost on re-read, and fsmonitor hits a `BUG()` in `fsmonitor.c`. Xing Xin posted a patch adding a `skip_hash` parameter to `do_write_index()` so `write_shared_index()` always computes the hash, with tests and removal of `GIT_TEST_SPLIT_INDEX` workarounds. Junio C Hamano questioned whether forcing the base index to be hashed against the user's `skipHash` preference is the better direction, noting split-index repositories would benefit most from `skipHash` on the large base index, and suggested instead disabling `splitIndex` when both are enabled, asking for the pros and cons of each approach.

## In brief

- Junio C Hamano reviewed v16 of Harald Nordgren's fetch series for shallow repos: he asked whether filtering `effective_refmap` breaks `--refmap=` with `--prefetch`, and argued `if (orefs)` is insufficient to decide tag following because destinationless refmap entries have `peer_ref == NULL`, requesting tests. *Long thread (root 2026/09/19/14-47-26): 90 replies so far from 7 participants over 69 days; 2 messages that day.*
- Okhuomon Ajayi posted v6 of the notes series passing the repository through `notes.[ch]`, rewriting the reading patch's log message and listing the `KEY_INDEX` and `SUBTREE_SHA1_PREFIXCMP` macros as remaining work. *Long thread (root 2026/10/31/10-45-26): 43 replies so far from 5 participants over 27 days; 8 messages that day.*
- Junio C Hamano confirmed Dominik Maier's v2 config fix keeping `repo_config_copy_or_rename_section_in_file()` in sync with `git_parse_source()`'s backslash-continuation handling fixes a real corruption bug; Chris Torek added notes on quoted multi-line values.
- Christian Couder posted v2 fixing the `git ls-remote` crash outside a repository when replying to a promisor-remote advertisement, adding a `repo` parameter to `promisor_remote_reply()` and returning early when there is no repository.
- Aniket Gupta posted v5 of the bundle-uri series: `relative_url_gently()` reports instead of dying, the failure message names the original URL, and unresolvable bundles are dropped from the list.
- Junio C Hamano reviewed Harald Nordgren's series rejecting invalid branch names in `remote add -t`, `set-branches`, and `add -m` before any config is written, approving the validation approach on all three patches.
- Toon Claes and Junio C Hamano discussed Patrick Steinhardt's packfile lifecycle series, including a `pack_open_fds` accounting mismatch when `fstat()` fails and whether to retire the `do_not_close` bit. *Long thread (root 2026/11/20/12-02-27): 18 replies so far from 4 participants over 7 days; 11 messages that day.*
- Phillip Wood called Johannes Schindelin's `write_in_full()` status-return change "a much nicer api"; Aniket Gupta separately reported `approxidate_str()` wrapping for pre-1970 dates. *Long thread (root 2026/10/14/06-09-26): 27 replies so far from 7 participants over 44 days; 2 messages that day.*
