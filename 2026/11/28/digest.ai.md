# Git mailing list daily digest for 2026/11/28

## The day in brief

Junio C Hamano's review split the read-cache size-change series: he endorsed keeping the conversion check in `ie_modified()` but rejected the second patch's optimization as a regression, and Torsten Bögershausen said he will rework the series into a single patch. blanet posted a v2 fixing the shared index being written with a null hash under `index.skipHash`, and Sami Jawhar confirmed the `pack-objects` BUG on missing promisor objects with a depth-2 reproduction. Aniket Gupta's `git history` worktree-safety patch earned a "looks solid" verdict, and Yoichi NAKAYAMA rerolled the submodule worktree-config series as v3.

## Notable threads

### read-cache: do not trust a size change when conversion is active

This series changes `read-cache.c` so that `git status` no longer uses the "different size on disk means different content" shortcut for regular files when line-ending conversion or input filters are active; such files must be converted and re-hashed, while symlinks keep the shortcut. Today Junio C Hamano reviewed patch 1/2 and judged that keeping the new check in `ie_modified()` rather than `ie_match_stat()` is the right call, because `preload_index()` calls `ie_match_stat()` from worker threads where attribute lookups must not run, and confirmed the fall-through to `ce_modified_check_fs()` converts and hashes a size-changed file with conversion active. He rejected patch 2/2's optimization, arguing it disables the size-mismatch fast path for non-converted regular files -- forcing every size-modified file to be opened and hashed -- and breaks symlink handling, concluding that patch 1/2 alone was probably fine. Torsten Bögershausen replied that he will take over the series and combine both changes into a single patch with a better commit message.

### read-cache: hash the shared index even with index.skipHash

This fixes the split index's shared index being written as `sharedindex.<null OID>` when both `core.splitIndex` and `index.skipHash` are set, which made entries moved to the shared index disappear from `git ls-files`, show as deleted in `git status`, and could hit a BUG in `fsmonitor.c`. Today blanet posted v2, changing `do_write_index()` to take a `skip_hash` parameter so `write_shared_index()` always computes the hash for the shared index, adding a test in `t/t1700-split-index.sh` and removing `GIT_TEST_SPLIT_INDEX` workarounds from three test scripts. Junio C Hamano asked whether concurrent-update detection still works with both options enabled, noting that the split index is written with a null trailing hash and `merge_base_index()` does not overwrite the main index's `.oid`, so `verify_index_from()` falls back to `index_file_unchanged()`, and that `git fsck` accepts the null trailer on `.git/index` while verifying the real hash on the shared index file.

### pack-objects: handle missing objects when excluding promisor objects

This patch concerns `git pack-objects --exclude-promisor-objects-best-effort`, which `git index-pack` runs to reinstate the promisor/non-promisor object partition when a pack from a promisor remote references non-promisor objects. Today Sami Jawhar reported that the underlying bug occurs with no moved ref in a depth-2 clone of a merge commit: `git fetch --filter=tree:0 --unshallow` exits 128 with "BUG at pack-objects.c" on v2.56.1 and master, but exits 0 with the patch applied, with `git fsck` also clean. He also listed conditions under which v2.56.1 does not exhibit the bug: `--filter=blob:none`, no filter, a side branch with one commit, or a side branch forking from root.

### history: refuse to rewrite branches used by other worktrees

This v2 patch makes `git history` refuse to rewrite local branches that contain the target commit and are checked out in another worktree, matching `git branch -f` and `git rebase --update-refs`, using `branch_checked_out()` so rebases and bisects count as uses. Today Junio C Hamano reviewed the patch in detail: he called the approach of asking other worktrees whether they use the current HEAD target a neat way to handle bare repositories, clarified that `--update-refs=head` only refuses when HEAD's own branch is used elsewhere, explained that `branch_used_elsewhere()` asks non-current worktrees via `is_shared_symref()`, suggested using `get_current_worktree()` instead of enumerating all worktrees, and concluded the patch looks solid to him, praising the new tests in `t/t3450-history.sh`. Aniket Gupta agreed to state the `--update-refs=head` behavior in v3, fix the `advice.adoc` wording, drop a mistaken `log-tree.h` inclusion, and use `get_current_worktree()`.

### submodule: support worktree-specific configuration

This series makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled, because settings like `submodule.<name>.gitdir` shared across worktrees make submodule worktrees share HEAD and index even when superproject worktrees record different commits. Today Yoichi NAKAYAMA posted the v3 reroll as four patches: [1/4] always stores `submodule.<name>.gitdir` as a relative path so it survives moving the worktree; [2/4] resolves symlinks in the gitdir value with `strbuf_realpath_forgiving`; [3/4] stores submodule settings in the worktree config and handles duplicate gitdir entries on `git worktree add`; [4/4] makes `git submodule init` copy an existing gitdir setting to the worktree config only when it belongs to the current worktree, warning otherwise.

## In brief

- Erik Cervin-Edin posted v5 of "commit: allow -m/-F/-c/-C for all --fixup variants"; patch 3/3 now keeps the editor on for plain `--fixup -c` so `-c` is not silently treated like `-C`.
- Aniket Gupta's patch stops blank lines in ignore files from becoming patterns that match directories; he proposed for v2 making `match_basename()` return 0 for an empty pattern instead, which also fixes `!`, `/`, and `!/`.
- Alessio Attilio posted v4 of "status: report when submodule URLs are out of sync" as three patches, with the `git status` warning suppressed only by `--ignore-submodules=all` and silent when a populated submodule has a custom remote URL a sync would overwrite.
- Maik Riechert changed `add_worktree()` to use `get_worktrees_without_reading_head()` for destination checks; detached `git worktree add --no-checkout` with 200 linked worktrees dropped from 11.13 ms to 6.77 ms (files) and 18.86 ms to 7.60 ms (reftable).
- Kaartic Sivaraam posted v4 serializing EXPENSIVE tests via a PID-holding hard-link lock in `TEST_RESULTS_DIR`, plus new `t0000` subtests for stale-lock takeover and lock release.
- René Scharfe moved the per-path `export-subst` attribute value out of `struct archiver_args` into an `export_subst` parameter of `object_file_to_archive()`; Junio C Hamano agreed the old `convert` name was misleading and said the patch looks good.
- Junio C Hamano posted v3 of the gitignore wildcard documentation rewrite, adding explicit rules that bracketed character classes never match a slash, even via ranges like `[.-0]`.
- Edward Ash fixed `git p4 unshelve` to initialize the client-spec mapping when `git-p4.useclientspec` is enabled, so unshelved files land at client-relative paths, with a regression test in `t/t9832-unshelve.sh`.
- Junio C Hamano reviewed Phillip Wood's `sq_quote_buf_pretty()` rework and pointed out empty quote pairs emitted around backslash-escaped segments when braces are open, suggesting a helper that emits a segment only when non-empty.
- Manoj switched the "Delta compression using up to %d threads" message in `builtin/pack-objects.c` from `_()` to `Q_()` with singular and plural forms.
- Harald Nordgren posted v2 quoting both key and value in the `git config` "did you mean" hint using `sq_quote_buf_pretty()` directly.
- Matt Hunter moved the "separator at the beginning or middle" bullet in `Documentation/gitignore.adoc` next to the "For example" bullet it illustrates.
