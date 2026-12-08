# Git mailing list daily digest for 2026/12/07

## The day in brief

Junio C Hamano marked brian m. carlsson's hash-algorithm detection fix for `next` and gave a "Looks good to me" to the shell-quoting fix for suggested `git push` commands. Ravi Mistry posted a seven-patch series hardening `git repack --drop-filtered` and adding `--filter=blob:none` support for partial clones. Review continued on the pack index v3 interoperability series, with new correctness concerns raised in `packfile.c` and `pack-redundant.c`.

## Notable threads

### SHA-1/SHA-256 interoperability: pack index v3

*Long thread: 22 replies so far from 6 participants over 46 days; 8 messages that day.*

This series adds support for reading and writing pack index v3, which stores object IDs in both the main and the compatibility hash algorithm so packed objects can be mapped between algorithms. Today Junio C Hamano reviewed patch 09/13 (`packfile: read pack index v3`) and found that `nth_packed_object_id()` indexes the v3 full-OID table directly by `n` even though that table is in pack order while callers pass sorted order, so `fsck --full` and `cat-file --batch-all-objects` would read wrong object IDs; he also noted `get_pack_fanout()` still assumes any index above v1 has a v2 fanout table, so `git multi-pack-index write` on a v3 pack misreads header fields, and that `pack-redundant.c` computes v2 offsets that land past the end of v3 tables, concluding both need explicit v3 support or explicit rejection. Patrick Steinhardt suggested the loose object map subsystem operate on `struct loose_object_map` directly, recommended an enum instead of a `#define` for the new `OBJ_MAP_WRITE` flag, asked whether the on-disk format should allow multiple compatibility hashes, and proposed splitting the 13-patch series into an ODB-layer part and a pack index v3 part to ease review.

### rebase: --whitespace=fix with the merge backend

This four-patch series teaches the merge backend of `git rebase --interactive` to apply `--whitespace=fix` by comparing whitespace-normalized records in xdiff and merge-ort and fixing only lines introduced by replay. Junio C Hamano reviewed the xdiff `line_transform` patch and flagged that the callback's memory ownership contract needs documenting, that hashing transformed lines with `xdl_hash_record_verbatim()` mismatches when `XDF_WHITESPACE_FLAGS` is set, and that `line_transform` is silently lost on fallback sub-diffs in `xhistogram.c`, `xpatience.c`, and `xdiffi.c`. He also found the merge-ort whitespace fix unconditionally appending trimmed EOF blank lines can revert intentional deletions, that `fix_blob_whitespace()` lacks binary and size checks, and that the rebase routing patch breaks `git rebase --apply --whitespace=strip` because the new validation rejects valid apply-backend options.

### repack: harden --drop-filtered and support --filter=blob:none

Ravi Mistry posted a seven-patch series that hardens `git repack --drop-filtered` against data loss and conflicting options, makes it usable in non-bare repositories while preserving HEAD and checked-out files, and adds `--filter=blob:none` so partial clones can evict previously fetched promisor blobs. Patch 1/7 stops passing the filter to the main pack-objects invocation so locally created non-promisor blobs are preserved; patch 2/7 rejects conflicting options such as `-A`, `--cruft`, and `--write-bitmap-index`; patch 5/7 preserves blobs referenced by any worktree's index or HEAD instead of aborting; and patch 7/7 inserts every matching promisor blob into the drop set during a single pack-order scan.

## In brief

- Patrick Steinhardt posted v3 of a fix for a `BUG()` crash in `git pack-objects --exclude-promisor-objects-best-effort` when the revision walk hits missing objects in `tree:0` partial clones.
- blanet posted v3 of a fix so the shared index is hashed even with `index.skipHash`, preventing lost entries when `core.splitIndex` is also set.
- Junio C Hamano marked brian m. carlsson's "setup: fix hash algorithm detection" for `next` after Patrick Steinhardt approved v5. *Long thread: 20 replies so far from 4 participants over 32 days; 1 message that day.*
- Junio C Hamano reviewed v4 of the worktree-specific submodule configuration series, and Yoichi NAKAYAMA accepted follow-ups on documentation and loop variable type.
- Patrick Steinhardt asked for error-checking fixes in reftable callsites that ignore callback errors; Aman Ganapathy accepted and will send them as a separate series.
- Elia Pinto confirmed the t1600 long-test breakage comes from his tree-walk size_t topic and that the v2 fix restores the expected error message.
- Nicolas Riebesel tested the Linux fsmonitor rename-handling series (t7527 passes fully) and offered a Tested-by; Abhishek Agarwal agreed to v2 hardening changes.
- Junio C Hamano gave a "Looks good to me" to v3 of the patch shell-quoting branch and remote names in suggested `git push` commands.
