# Git mailing list daily digest for 2026/11/29

## The day in brief

Torsten Bögershausen posted a squashed v7 of the read-cache size-change fix, then withdrew it in favor of keeping only Curtis Allen Smith's original commit, which Junio C Hamano agreed is the best way forward. Junio also reviewed the submodule worktree-config and stale-URL status series, flagging a symlink canonicalization asymmetry and a sparse-index caution. Smaller series advanced, including `git var GIT_COMMENT_STRING` and fsck's verbose object count, which drew micronits to address in v3.

## Notable threads

### read-cache: do not trust a size change when conversion is active

*Long thread: 23 replies so far from 7 participants over 323 days; 7 messages that day.*

This topic changes `read-cache.c` so that `ie_modified()` no longer treats a changed file size as proof of changed content for regular files when line-ending conversion or input filters are active; the shortcut is kept for symlinks. The motivation is that `git status`, `git ls-files -m`, and `git update-index --refresh` wrongly report CRLF-only rewrites as modified. Earlier, the series went through v6 as two patches, with Junio C Hamano endorsing the check in `ie_modified()` for the first patch but disputing the second patch's optimization as a regression. Today Torsten Bögershausen posted v7 as a single squashed commit crediting Curtis Allen Smith with Helped-by, but after Junio's review flagged commit-message issues and argued the squash carried forward the fast-path and symlink regressions previously raised against v6 2/2, Torsten said to ignore v7 and keep only Curtis Allen Smith's commit ad71f84572aa21e58abcc089c9794ad2034abe80, dropping v6 2/2. Junio C Hamano agreed that keeping only that commit is the best way forward and matches the material he is preparing to push out.

### submodule: worktree-specific configuration and gitdir copying

This series makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled, keeps `submodule.<name>.gitdir` relative for linked worktrees, and makes `git submodule init` copy an existing gitdir setting into the worktree config. Today Junio C Hamano reviewed the fourth patch and pointed out a symlink asymmetry in `submodule_git_dir_matches_current_worktree()`: the superproject path is canonicalized with `real_pathdup()` while the submodule path only gets lexical normalization, so an absolute gitdir written through a symlink would fail the `modules/` prefix check and cause a custom setting to be overwritten. He suggested canonicalizing both sides with `strbuf_realpath_forgiving()`, noted the new t7425 test's use of `pwd -P` may hide the symlink case, questioned the warning message wording, and noted `submodule_mismatch_warning` needs `_()` for translation.

### status: report when submodule URLs are out of sync

This series makes `git status` warn when a submodule's URL in `.git/config` differs from `.gitmodules` and suggest `git submodule sync`, resolving relative URLs and suppressing the warning when the submodule has a custom remote URL. Today Junio C Hamano reviewed the third patch, endorsing the placement of `s.check_submodule_urls = 1` in `cmd_status()` so the check applies to the top-level command in every output format. He explained that `repo_config_get_value_multi()` with a NULL test handles valueless entries, flagged a possible inconsistency in `submodule_has_custom_remote_url()` where `is_submodule_populated_gently()` inspects `.git` relative to the current directory rather than `repo->worktree`, and cautioned that directly iterating the index in `wt_status_check_submodule_urls()` needs care under a sparse index.

## In brief

- Junio C Hamano reviewed v5 of the series letting `-m`/`-F`/`-c`/`-C` work with all `--fixup` variants in `builtin/commit.c`, calling 1/3 "Looking good" and suggesting a test and an in-code comment for the `--fixup` + `-c` editor behavior in 3/3.
- Yoichi NAKAYAMA posted a two-patch series fixing unusual submodule names: `git submodule deinit` now matches names exactly instead of via regexp, and `git submodule add` rejects "." as a name.
- Junio C Hamano praised the `acquire_expensive_lock_` hardlink-based lock reclaim in the EXPENSIVE test serialization patch as "Neat-o" and "Very nicely done".
- Phillip Wood posted v3 adding `GIT_COMMENT_STRING` to `git var` so scripts can query the comment string; Junio C Hamano said it "looks good."
- Aniket Gupta posted v2 making `fsck --verbose` report the actual object count via `get_object_count()`; Junio C Hamano raised micronits and Aniket agreed to address them in v3.
