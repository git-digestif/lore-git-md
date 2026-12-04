# Git mailing list daily digest for 2026/11/29

## The day in brief

Torsten Bögershausen's squashed v7 of the read-cache size-change fix was withdrawn in favor of keeping only Curtis Allen Smith's original commit, which Junio C Hamano agreed is the best way forward. Junio also delivered detailed reviews of the submodule worktree-config series, the submodule URL status warning, the commit `--fixup` message-source series, and the EXPENSIVE test lock implementation.

## Notable threads

### read-cache: do not trust a size change when conversion is active

*Long thread (root 2026/01/11/19-51-49): 23 replies so far from 7 participants over 323 days; 7 messages that day.*

This series changes `read-cache.c` so that a changed file size no longer proves changed content for regular files when line-ending conversion or input filters are active, keeping the size shortcut for symlinks. Torsten Bögershausen posted v7 as a single squashed commit combining the fix and the tests in `t/t0020-crlf.sh`, crediting Curtis Allen Smith with Helped-by. Junio C Hamano reviewed it and flagged commit-message issues, and argued the diff removes the size-change fast path unconditionally for all regular files and symlinks -- a regression that wastes full-file hashing when no conversion is active and breaks symlinks plus the `GIT_WINDOWS_NATIVE` `MAX_PATH` workaround -- noting the squash carried forward two bugs previously flagged against v6 2/2; he praised the two new tests as nicely scoped and clean. Later Torsten Bögershausen said to ignore v7 completely and keep only Curtis Allen Smith's commit `ad71f84572aa21e58abcc089c9794ad2034abe80`, and Junio C Hamano agreed that is the best way forward and matches the material he is preparing to push out.

### submodule: support worktree-specific configuration

This series makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled, keeps `submodule.<name>.gitdir` relative for linked worktrees, and makes `git submodule init` copy an existing gitdir setting to the worktree config. Junio C Hamano reviewed v3 4/4 and pointed out a symlink asymmetry in `submodule_git_dir_matches_current_worktree()`: `super` is canonicalized via `real_pathdup()` while `submodule` only undergoes lexical `strbuf_normalize_path()`, so an absolute gitdir written through a symlink by an older Git would fail the `starts_with(..., "modules/")` check and cause a custom setting in config.worktree to be overwritten. He suggested `strbuf_realpath_forgiving(&submodule, submodule.buf, 0)`, noted the new test in `t7425` uses `pwd -P` which may hide the symlink case, questioned the warning message wording, and noted `submodule_mismatch_warning` needs `_()` for translation.

### status: report when submodule URLs are out of sync

This series makes `git status` warn when a submodule URL in `.gitmodules` differs from the superproject's `.git/config`, suggesting `git submodule sync`, resolving relative URLs and suppressing the warning when the populated submodule has a custom remote URL. Junio C Hamano reviewed v4 3/3, endorsed placing `s.check_submodule_urls = 1` inside `cmd_status()` so the check applies to the top-level command regardless of output format, explained that `repo_config_get_value_multi()` with a NULL `.string` test handles valueless entries, flagged a possible inconsistency in `submodule_has_custom_remote_url()` where `is_submodule_populated_gently()` inspects `"%s/.git"` relative to the current working directory rather than `repo->worktree`, and cautioned that directly iterating the index in `wt_status_check_submodule_urls()` needs care when a sparse index is in effect.

### commit: allow -c/-C for all --fixup variants

This series extends `builtin/commit.c` so that `-m`, `-F`, `-c`, and `-C` all supply the message for plain `--fixup`, `--fixup=amend:`, and `--fixup=reword:`, with 3/3 making plain `--fixup -c` open the editor. Junio C Hamano reviewed all three v5 patches: he gave 1/3 a "Looking good." verdict after confirming the if/else-if placement is safe, walked through the option interactions in 2/3 and pointed out the echo setting up the log file contents should be removed along with the "-F log" test check, and agreed in 3/3 that keeping the editor on for `--fixup` with `-c` matches what Phillip suggested, asking whether the combination should have a new test in `t7500` and suggesting a short in-code comment explaining why `use_editor` is disabled only when `!edit_message`.

### test-lib: serialize EXPENSIVE tests to avoid OOM in CI

This series changes `t/test-lib.sh` to serialize EXPENSIVE tests with a lock so memory-hungry tests do not run in parallel and hang sanitizer CI jobs. Junio C Hamano reviewed the `acquire_expensive_lock_` implementation, describing the hardlink-fail-unlink-retry approach for reclaiming locks from dead holders and noting another waiter could interfere and cause an additional wait, then gave positive feedback ("Neat-o", "Very nicely done").

## In brief

- Yoichi NAKAYAMA posted a 2-patch series fixing unusual submodule names: `git submodule deinit` now matches names exactly instead of via regexp so metacharacters no longer leave the config section behind, and `git submodule add` rejects "." as a name.
- Aniket Gupta posted v2 of a patch adding `get_object_count()` so `fsck --verbose` reports the actual object count in "Checking connectivity" instead of the hash bucket count; Junio C Hamano reviewed with micronits and Aniket agreed to fixes for v3.
- Aniket Gupta posted v2 of a fix in `add_patterns_from_buffer()` skipping `add_pattern()` for CRLF-empty and space-only lines in pattern files; Matt Hunter reviewed and Aniket accepted the wording suggestions for v3.
- Matt Hunter proposed a condensed rewrite of the gitignore bracketed-character-class bullet, and Junio C Hamano judged it an improvement while suggesting the bullet be split into three.
- Phillip Wood posted v3 adding `GIT_COMMENT_STRING` to `git var`; Junio C Hamano reviewed and said it "looks good."
- Phillip Wood said Harald Nordgren's v2 making the suggested `git config set` hint safe to paste "looks fine to me."
- Omri Sarig posted v3 reformatting the entire `git-update-index` documentation and asked whether regular quotes are correct for "assume unchanged" and "skip-worktree".
- Matt Hunter agreed to Junio C Hamano's alternative reordering of gitignore paragraphs, citing commit `0f0ce07625` and fixing "preceeding".
- Maik Riechert posted v2 of using `get_worktrees_without_reading_head()` in `add_worktree()` to skip HEAD reads for destination checks, rewording the benchmark introduction as suggested.
- Todd Zullinger noted Alessio Attilio's sudo fix for `ci/install-dependencies.sh` was already made in `c9d34aed3f`; Attilio acknowledged his branch was behind master.
- Alexander Duytschaever asked whether vendor branching has been considered within the Git project and whether there is intention to support it beyond `git subtree`.
