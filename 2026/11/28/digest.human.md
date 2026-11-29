# Git mailing list daily digest for 2026/11/28

## The day in brief

Junio C Hamano's review split a `read-cache` series on trusting file-size changes under line-ending conversion, endorsing the core fix but rejecting the follow-up optimization, with Torsten Bögershausen taking over to combine them. A v2 fix for split-index null-OID corruption under `index.skipHash` arrived, with Junio asking whether concurrent-update detection still works when both features are active. Sami Jawhar confirmed a `pack-objects` BUG in partial clones reproduces on current releases and is resolved by the patch.

## Notable threads

### read-cache: do not trust a size change when conversion is active

This series changes `read-cache.c` so that `git status` no longer assumes a file whose on-disk size differs from the index entry must have different content: since CRLF conversion and input filters were introduced, such a file must be converted and re-hashed, and the shortcut is removed for regular files while kept for symlinks. Junio C Hamano reviewed patch 1/2 and judged that keeping the new check in `ie_modified()` rather than `ie_match_stat()` is the right call, because `preload_index()` calls `ie_match_stat()` from worker threads where attribute lookups must not run; he confirmed that a size-changed regular file with conversion active falls through to `ce_modified_check_fs()` to convert and hash, refreshing the cached stat data on a match. He rejected patch 2/2's optimization, arguing it disables the size-mismatch fast path for non-converted regular files and forces every size-modified file to be opened, read, and hashed, and that it breaks symlink handling. Torsten Bögershausen replied that he will take over the series and combine the two changes into a single patch with a better commit message.

### read-cache: hash the shared index even with index.skipHash

With `core.splitIndex` and `index.skipHash` both set, the shared index was written as `sharedindex.<null OID>` and the split index recorded a null base, so on re-read the moved entries were lost, `git ls-files` no longer showed them, and `git status` reported them as deleted and untracked, or fsmonitor hit a BUG; Scalar enables `index.skipHash`. blanet posted v2, changing `do_write_index()` to take a `skip_hash` parameter so callers decide, while `write_shared_index()` always passes 0 to compute the hash; the patch adds a test in `t/t1700-split-index.sh` and removes `GIT_TEST_SPLIT_INDEX` workarounds from three test scripts. Junio C Hamano observed that the commit message explains the failure mode and trade-off clearly, and asked whether concurrent-update detection still works when both features are active, noting that the split index is written with a null trailing hash and `merge_base_index()` does not overwrite the main index's `.oid`, while `git fsck` accepts the null trailer on `.git/index` and verifies the real hash on the shared index file.

### pack-objects: handle missing objects when excluding promisor objects

In a partial clone, `git pack-objects --exclude-promisor-objects-best-effort` repacks local non-promisor objects reachable from promisor objects, and the revision walk must not die when it reaches the missing trees of promisor commits below them. Sami Jawhar reported that the bug occurs with no moved ref in a depth-2 clone of a merge commit: `git fetch --filter=tree:0 --unshallow` exits 128 with "BUG at pack-objects.c" on v2.56.1 and master, but exits 0 with the patch applied, with `git fsck` also exiting 0. He also listed conditions under which v2.56.1 does not exhibit the bug: using `--filter=blob:none`, using no filter, the side branch having one commit, or the side branch forking from root.

## In brief

- Junio C Hamano reviewed v2 of "history: refuse to rewrite branches used by other worktrees" and called the patch solid, with tests covering worktree, bare repository, rebase, bisect, advice, and `--dry-run` cases; Aniket Gupta agreed to wording fixes and to drop a mistaken `log-tree.h` inclusion.
- Yoichi NAKAYAMA posted v3 of "submodule: support worktree-specific configuration", resolving symlinks in `submodule.<name>.gitdir` and making `git submodule init` copy an existing gitdir setting to the worktree config only when it belongs to the current worktree.
- Erik Cervin-Edin posted v5 of "commit: allow -m/-F/-c/-C for all --fixup variants", making plain `--fixup -c` open the editor instead of silently acting like `-C`.
- Alessio Attilio posted v4 of "status: report when submodule URLs are out of sync", split into three patches, with the warning suppressed only by `--ignore-submodules=all`.
- Aniket Gupta's patch on blank ignore-file lines drew review; he proposed for v2 making `match_basename()` return 0 for an empty pattern, which also fixes the `!`, `/`, and `!/` lines.
- Kaartic Sivaraam posted v4 serializing EXPENSIVE tests via a PID-holding hard-link lock in `t/test-lib.sh`, with new `t0000` subtests for stale-lock takeover and lock release.
- Maik Riechert changed `add_worktree()` to use `get_worktrees_without_reading_head()`, cutting detached `git worktree add --no-checkout` with 200 linked worktrees from 11.13 ms to 6.77 ms (files backend) and 18.86 ms to 7.60 ms (reftable).
- René Scharfe moved the per-path `export-subst` attribute value out of `struct archiver_args` into an `export_subst` parameter of `object_file_to_archive()`; Junio C Hamano agreed the old `convert` name was misleading and said the patch looks good.
