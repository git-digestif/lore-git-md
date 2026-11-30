# Git mailing list daily digest for 2026/11/29

## Long threads

### read-cache: do not trust a size change when conversion is active

*Long thread (root 2026/01/11/19-51-49): 23 replies so far from 7 participants over 323 days; 7 messages that day.*

This thread concerns a change to `read-cache.c` that removes the "different size implies different content" shortcut in `ie_modified()` for regular files when line-ending conversion or input filters are active, while keeping the shortcut for symlinks. The motivation is that with CRLF-to-LF conversion or input filters, a file whose on-disk size differs from the index entry may still convert to the same blob, so `git status` and related commands wrongly report it as modified. Torsten Bögershausen posted `[PATCH v7 1/1]`, a single commit squashing the earlier two-patch v6 series, with new tests in `t/t0020-crlf.sh` and Curtis Allen Smith credited via Helped-by. Junio C Hamano reviewed v7, correcting the commit message (including that `git add` does not report "nothing to commit" and a doubled word) and flagging that the diff removes the size-change shortcut unconditionally for all regular files and symlinks, breaks symlink handling and the `GIT_WINDOWS_NATIVE` `MAX_PATH` workaround, and leaves a stray empty comment line and an "if"->"is" typo, while noting the two new tests are nicely scoped; he sent a near-duplicate review by mistake and retracted it. Earlier, Junio had judged that keeping the new check in `ie_modified()` rather than `ie_match_stat()` was the right call and had rejected the v6 2/2 optimization as a serious regression. After re-reading the thread, Torsten Bögershausen said it is best to ignore v7 completely and drop the v6 2/2 commit, keeping only Curtis Allen Smith's commit `ad71f84572aa21e58abcc089c9794ad2034abe80`, and Junio C Hamano agreed that keeping only that commit is the best way forward and matches the material he is preparing to push out.

## The day in brief

The read-cache size-shortcut thread converged on keeping only Curtis Allen Smith's single commit after Torsten Bögershausen withdrew his v7 squash, with Junio C Hamano agreeing. Junio C Hamano gave positive reviews across several series, calling the submodule-URL status patch "a very pleasant read" and the EXPENSIVE-lock test-lib change "Very nicely done", while the commit `--fixup` message-source series received "Looking good" on its first patch. Several smaller patches and documentation updates were posted or reviewed, including a duplicate CI fix that was acknowledged as already applied.

## Notable threads

### commit: allow -c/-C for all --fixup variants

This series changes `builtin/commit.c` so that all four message sources (`-m`, `-F`, `-c`, `-C`) work consistently across plain `--fixup`, `--fixup=amend:`, and `--fixup=reword:`, which today only support `-m` in some forms. Today Junio C Hamano reviewed the v5 series: on 1/3 he explained that the if/else-if placement of the fixup and squash subject blocks is safe because `parse_and_validate_options()` already rejects combining `--fixup` and `--squash`, and gave the verdict "Looking good"; on 2/3 he walked through the option interactions and pointed out a now-unneeded `echo` setting up a log file; on 3/3 he agreed that keeping the editor on for `--fixup` with `-c` is desirable, asked whether the combination needs a new test in `t7500`, declined a Helped-by line, and suggested a short in-code comment for the `use_editor` disabling.

### status: report when submodule URLs are out of sync

This series makes `git status` warn when a submodule's URL in the superproject's `.git/config` no longer matches `.gitmodules`, suggesting `git submodule sync`, with helpers moved into `submodule.c` and URL resolution made repository-aware. Today Junio C Hamano confirmed that placing `s.check_submodule_urls = 1` inside `cmd_status()` restricts the warning to the top-level command regardless of output format, endorsed it with "Good", explained the non-NULL test in the remote-URL check, flagged a possible inconsistency where `is_submodule_populated_gently()` inspects `"%s/.git"` relative to the current working directory rather than `repo->worktree`, cautioned that directly iterating the index requires care under a sparse index, and gave the positive verdict that this iteration was "a very pleasant read".

### submodule: support worktree-specific configuration

This series makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled, keeps `submodule.<name>.gitdir` relative for linked worktrees, and makes `git submodule init` copy an existing gitdir setting to the worktree config. Today Junio C Hamano identified a symlink asymmetry in `submodule_git_dir_matches_current_worktree()`: `super` is canonicalized with `real_pathdup()` while the submodule path only undergoes lexical normalization, so an absolute gitdir written through a symlink would fail to match and trigger a false mismatch warning; he suggested `strbuf_realpath_forgiving()` for the submodule path. He also questioned the wording of `submodule_mismatch_warning` and noted it needs to be wrapped in `_()` for translation.

### dir: ignore CRLF-empty and space-only lines in pattern files

This patch fixes `add_patterns_from_buffer()` in the pattern-file code so that a two-byte `"\r\n"` line or a space-only line, which becomes an empty string after stripping, is skipped instead of becoming a zero-length pattern that affects `git check-ignore foo/` and cone-mode sparse-checkout. Today Aniket Gupta posted `[PATCH v2]` with the fix kept in `add_patterns_from_buffer()`, a rewritten log message, and a new test that a trailing-slash directory is not ignored by such lines. Matt Hunter reviewed v2, suggesting "path argument" instead of "path" and dropping "like before", and Aniket Gupta accepted both changes for v3. Earlier, Junio C Hamano had explained that the fix belongs in `add_patterns_from_buffer()` rather than `match_basename()` because cone-mode sparse-checkout breaks before any matching runs.

### test-lib: serialize EXPENSIVE tests to avoid OOM in CI

This series changes `t/test-lib.sh` to serialize EXPENSIVE tests via a lock file, after sanitizer CI jobs on GitLab and GitHub hung and timed out from multiple memory-hungry tests running in parallel. Today Junio C Hamano reviewed the `acquire_expensive_lock_` implementation in v4, approving the approach of hardlinking a PID file and, on failure, checking whether the lock owner is gone, unlinking it, and retrying; he noted that another waiter may take the lock first, causing one additional wait, which "isn't too bad", and concluded "Very nicely done."

## In brief

- Yoichi NAKAYAMA submitted a two-patch series fixing unusual submodule names: `git submodule deinit` now parses `git config` output to handle names with regexp metacharacters, and `git submodule add` rejects "." as a submodule name.
- Aniket Gupta posted `[GSoC PATCH v2]` adding `get_object_count()` so fsck's verbose "Checking connectivity" message reports the actual number of objects rather than the hash bucket count; Junio C Hamano reviewed with micronits and Aniket agreed to fixes for v3.
- Phillip Wood posted `[PATCH v3]` adding `GIT_COMMENT_STRING` to `git var` so scripts can query the comment string; Junio C Hamano reviewed it with "Looking good."
- Maik Riechert posted v2 of "worktree add: skip HEAD reads for destination checks", using `get_worktrees_without_reading_head()` in `builtin/worktree.c` with a reworded benchmark introduction and no code changes.
- Phillip Wood reviewed Harald Nordgren's v2 patch making the suggested `git config set` hint safe to paste and said it "looks fine to me".
- Matt Hunter proposed a condensed rewrite of the gitignore bracketed-character-class bullet, and Junio C Hamano reviewed it, suggesting negation and slash exclusion be phrased as features and asking about splitting the bullet.
- Omri Sarig posted `[PATCH v3]` reformatting all of `Documentation/git-update-index.adoc`, and asked whether his quoting of "assume unchanged" and "skip-worktree" is the correct format.
- Matt Hunter's gitignore paragraph-reordering patch was reviewed by Junio C Hamano, who suggested citing the commit that split the paragraphs and an alternative reordering; Matt agreed.
- Alessio Attilio posted a CI patch using `sudo` when replacing `/usr/bin/dirname`, which Todd Zullinger noted was already applied in commit `c9d34aed3f`; Alessio acknowledged the duplicate.
- Alexander Duytschaever asked whether vendor branching has ever been considered in Git, whether deeper support beyond `git subtree` is intended, and whether it scales to larger projects.
