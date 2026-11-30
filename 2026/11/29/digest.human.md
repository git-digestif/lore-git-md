# Git mailing list daily digest for 2026/11/29

## Long threads

### read-cache: do not trust a size change when conversion is active

*Long thread: 23 replies so far from 7 participants over 323 days; 7 messages that day.*

This topic changes `ie_modified()` in `read-cache.c` so that the long-standing shortcut "a different on-disk size means different content" is not applied to regular files when line-ending conversion or input filters are active; instead the file is converted and re-hashed, so `git status` no longer reports a file as modified when only its working-tree size changed through CRLF conversion. Earlier, Curtis Allen Smith had carried the fix through several revisions, and Torsten Bögershausen had posted a two-patch v6 series whose first patch Junio C Hamano judged the right approach while rejecting the second as a regression. Today Torsten Bögershausen posted [PATCH v7 1/1], a single commit squashing the v6 series and crediting Curtis Allen Smith via Helped-by. Junio C Hamano reviewed it with commit-message corrections and objected that the diff removes the size-change shortcut unconditionally for regular files and symlinks, breaking symlink handling and the `GIT_WINDOWS_NATIVE` `MAX_PATH` workaround. Torsten Bögershausen then said v7 should be ignored completely, keeping only Curtis Allen Smith's commit, and Junio C Hamano agreed that keeping only that commit is the best way forward.

## The day in brief

The read-cache size-shortcut thread converged on keeping only Curtis Allen Smith's commit after Torsten Bögershausen withdrew his v7 squash. Junio C Hamano gave positive review verdicts on the `--fixup` message-source series, the stale-submodule-URL status warning, `GIT_COMMENT_STRING`, and the EXPENSIVE test lock, while flagging symlink and sparse-index concerns in the submodule worktree-config and status patches.

## Notable threads

### commit: allow -m/-F/-c/-C for all --fixup variants

This series changes `builtin/commit.c` so that all four message sources (`-m`, `-F`, `-c`, `-C`) work consistently with plain `--fixup`, `--fixup=amend:`, and `--fixup=reword:`, which previously accepted only some of them. Today Junio C Hamano reviewed the v5 series: he gave "Looking good" on the preparatory refactor in 1/3, walked through the option interactions in 2/3 and pointed out a leftover `echo` setup that can be removed, and on 3/3 agreed that keeping the editor on for `--fixup` with `-c` is desirable, asked whether the combination needs a new test in `t7500`, and declined a Helped-by line.

### status: report when submodule URLs are out of sync

This series changes `wt-status.c` so that `git status` warns when a submodule's URL in the superproject's `.git/config` no longer matches `.gitmodules`, suggesting `git submodule sync`, while suppressing the warning when the populated submodule has a custom remote URL. Today Junio C Hamano confirmed that setting `s.check_submodule_urls = 1` in `cmd_status()` restricts the warning to the top-level command, flagged that directly iterating the index needs care under a sparse index, noted a possible worktree-path inconsistency in `is_submodule_populated_gently()`, and called this iteration "a very pleasant read".

### submodule: support worktree-specific configuration

This series changes `builtin/submodule--helper.c` and related submodule code so that submodule settings, including `submodule.<name>.gitdir`, become worktree-specific when `extensions.worktreeConfig` is enabled, keeping gitdir paths relative for linked worktrees. Today Junio C Hamano identified a symlink asymmetry in `submodule_git_dir_matches_current_worktree()` -- the superproject path is canonicalized with `real_pathdup()` while the submodule path only gets lexical normalization -- and suggested `strbuf_realpath_forgiving()`; he also questioned the wording of `submodule_mismatch_warning` and noted it needs `_()` for translation.

## In brief

- Aniket Gupta posted v2 of "dir: ignore CRLF-empty and space-only lines in pattern files", skipping `add_pattern()` for trimmed-empty lines in `add_patterns_from_buffer()`; Matt Hunter reviewed it favorably and Aniket accepted wording tweaks for v3.
- Aniket Gupta posted v2 of the fsck patch reporting the actual object count in the verbose "Checking connectivity" message via a new `get_object_count()`; Junio C Hamano reviewed with micronits, and Aniket will address them in v3.
- Phillip Wood posted v3 of "var: add GIT_COMMENT_STRING", letting scripts query the comment string via `git var`; Junio C Hamano said "Looking good."
- Junio C Hamano reviewed the `acquire_expensive_lock_` implementation that serializes EXPENSIVE tests in `t/test-lib.sh`, calling it "Very nicely done."
- Maik Riechert posted v2 of "worktree add: skip HEAD reads for destination checks", using `get_worktrees_without_reading_head()` in `builtin/worktree.c` with only a reworded benchmark introduction.
- Yoichi NAKAYAMA submitted a two-patch series fixing `git submodule deinit` for names with regexp metacharacters and rejecting "." as a submodule name in `git submodule add`.
- Phillip Wood reviewed v2 of "config: make the suggested 'set' command safe to paste" and said it looks fine.
- Matt Hunter proposed a condensed rewrite of the bracketed-character-class bullet in the `.gitignore` documentation; Junio C Hamano agreed it improves on his version but suggested rephrasing negation and slash exclusion as features.
