# Git mailing list daily digest for 2026/12/07

## The day in brief

Junio C Hamano announced the v2.98.0-rc1 release candidate while reviewers continued to dissect two large series: pack index v3 for SHA-1/SHA-256 interoperability and the rebase whitespace-fix work for the merge backend. Several smaller fixes also advanced, including a v3 of the shared-index hashing fix and a v3 of the pack-objects promisor fix.

## Notable threads

### Pack index v3 for SHA-1/SHA-256 interoperability

*Long thread (root 2026/10/23/07-25-45): 22 replies so far from 6 participants over 46 days; 8 messages that day.*

This series adds reading and writing of pack index v3, which stores object IDs in both the main and the compatibility hash algorithms so packed objects can be mapped between algorithms. Today Junio C Hamano reviewed patch 09/13 (packfile: read pack index v3) and found that `nth_packed_object_id()` indexes the v3 full-OID table directly by `n` even though that table is in pack order while callers pass sorted order, so `fsck --full` and `cat-file --batch-all-objects` would read wrong object IDs; he also found `get_pack_fanout()` still assumes any index above v1 has a v2 fanout table, so `git multi-pack-index write` on a v3 pack misreads header fields, and `pack-redundant.c` computes v2 offsets that land past the end of v3 tables, concluding both need explicit v3 support or explicit rejection. Patrick Steinhardt suggested the loose object map subsystem operate on a `struct loose_object_map` directly, recommended an enum instead of the `OBJ_MAP_WRITE` define, asked whether the on-disk format should allow multiple compatibility hashes, and proposed splitting the 13-patch series into an ODB-layer part and a pack index v3 part to ease review.

### Rebase whitespace fixes through the merge backend

This series teaches the merge backend of `git rebase` to support `--whitespace=fix`, which the apply backend previously handled alone via `git apply`. Today Junio C Hamano reviewed the xdiff line-transform patch and found the callback's memory ownership contract undocumented, hashing with `xdl_hash_record_verbatim()` mismatched when whitespace flags are set, `line_transform` silently lost on fallback sub-diffs, and an early shortcut in `xdl_merge()` that can drop whitespace edits. He also reviewed the merge-ort whitespace patch, finding that unconditionally appending trimmed EOF blank lines can revert intentional deletions, that two shortcuts bypass whitespace fixing, and that `fix_blob_whitespace()` lacks binary and size checks and runs during recursive merge-base consolidation. He further noted the rebase routing patch breaks `git rebase --apply --whitespace=strip` because the new validation rejects valid apply-backend options.

### Hashing the shared index with index.skipHash

This patch fixes a bug where, with both `index.skipHash` and `core.splitIndex` set, the shared index is written as `sharedindex.<null OID>` and its entries are lost on re-read, making `git ls-files` miss them and `git status` report them as deleted. Today blanet posted v3, which makes `do_write_index()` take an explicit `skip_hash` parameter so `write_shared_index()` always hashes the shared index while the split index still skips it, documents the behavior, adds a test in `t1700-split-index.sh`, and removes the `GIT_TEST_SPLIT_INDEX` workarounds from `t7508`, `t9210`, and `t9211`.

### pack-objects with missing promisor objects

This patch fixes a `BUG()` crash in `git pack-objects --exclude-promisor-objects-best-effort` when the revision walk reaches missing objects such as missing trees in `tree:0` partial clones. Today Patrick Steinhardt posted v3, which skips missing objects instead of aborting and passes `OBJECT_INFO_SKIP_FETCH_OBJECT` to avoid backfilling, with an improved comment documenting why missing objects are excluded.

### Hardening repack --drop-filtered and --filter=blob:none

Today Ravi Mistry posted a 7-patch series that hardens `git repack --drop-filtered` against data loss and conflicting options, makes it usable in non-bare repositories while preserving HEAD and checked-out files, and adds `--filter=blob:none` so partial clones can evict previously fetched promisor blobs. Patch 1 stops filtering the non-promisor pack so locally created blobs are not permanently deleted, patch 2 rejects conflicting options, patch 5 preserves blobs referenced by any worktree's index or HEAD tree, and patch 7 inserts matching promisor blobs directly into the drop set during a single pack-order scan.

## In brief

- Junio C Hamano announced Git v2.98.0-rc1, comprising 649 non-merge commits since v2.56.0 from 141 contributors, 78 of them new.
- Junio C Hamano marked brian m. carlson's v5 "setup: fix hash algorithm detection" for `next` after Patrick Steinhardt said the version looks good to him. *Long thread (root 2026/11/06/16-50-03): 20 replies so far from 4 participants over 32 days; 1 message that day.*
- Junio C Hamano gave a "Looks good to me" verdict on the v3 patch shell-quoting branch and remote names in suggested `git push` commands.
- Nicolas Riebesel tested the fsmonitor Linux rename-handling series and offered a Tested-by tag; Abhishek Agarwal agreed to several hardening changes for v2.
- Aman Ganapathy posted v3 of "refs/files: sync symbolic refs to disk", adding `test_trace2_counter()` and passing `fileno(fp)` to `fsync_component()`.
- Aman Ganapathy posted v2 of "mktree, bisect, remote: load the default config" so `core.fsync` is honored by those commands.
- Junio C Hamano concluded Daniel Fox's patch passing the work tree to the repack child of `clone --dissociate` looks good.
- Toon Claes posted v3 of "setup: use SHA-256 when experimental features are enabled", with a preparatory patch so a later `feature.experimental=false` overrides an earlier `true`.
- Junio C Hamano reviewed v4 of the submodule worktree-specific configuration series and judged the new tests good; Yoichi NAKAYAMA accepted documentation and type fixes.
- Junio C Hamano reviewed v6 of the test-lib EXPENSIVE lock serialization, calling the subtest isolation "tricky, but correct" and suggesting minor defensive nits. *Long thread (root 2026/11/19/07-40-31): 26 replies so far from 5 participants over 19 days; 1 message that day.*
- Iliass Ayaou posted a patch making `git worktree remove` pass `--untracked-files=normal` so `status.showUntrackedFiles=no` cannot hide untracked files.
- Patrick Steinhardt said the t1600 long-test breakage is already being fixed by a referenced pull request; Elia Pinto confirmed his tree-walk size_t topic exposed a latent path-length bug.
