# Git mailing list daily digest for 2026/11/27

## Long threads

### notes: pass the repository through notes.[ch]

*Long thread (root 2026/10/31/10-45-26): 47 replies so far from 5 participants over 28 days; 5 messages that day.*

Okhuomon Ajayi's preparatory series makes the code in `notes.[ch]` and its direct callers work on the repository stored in `struct notes_tree` instead of `the_repository`, deliberately leaving the rest of the notes subsystem -- display-notes globals, the notes-cache.c functions, and the `KEY_INDEX`/`SUBTREE_SHA1_PREFIXCMP` macros in `load_subtree()` -- for future series. Earlier, Junio C Hamano and Christian Couder reviewed the intermediate revisions, settling on a `notes_tree_or_default()` helper for the NULL-tree entry points, a NULL guard in `copy_note()`, and a rewritten commit message for the reading patch; v6 had already folded those in. Today Christian Couder reviewed v6 patch 3/6, suggesting the commit message reference the `notes_tree_or_default()` helper more directly and mark the `get_note()` -> `note_tree_find()` call chain as an example, and said the rest of the v6 series looked good; he also noted the v6 cover letter's In-Reply-To header incorrectly referenced the v2 cover letter. Okhuomon Ajayi acknowledged the review and posted [PATCH v7 0/6], whose only change since v6 is the reworded commit message for patch 3/6 per that review.

## The day in brief

Okhuomon Ajayi posted v7 of the notes repository-passing series with the final commit-message rewording. Xing Xin backed the shared-index hashing patch with benchmarks and an analysis of the three ways to resolve the `index.skipHash`/split-index conflict, and Junio C Hamano endorsed the direction. Kaartic Sivaraam posted v3 of the EXPENSIVE-test locking change, which Junio C Hamano reviewed favorably.

## Notable threads

### read-cache: hash the shared index even with index.skipHash

Xing Xin's patch fixes the case where `index.skipHash` and `core.splitIndex` are both set: the shared index is then written as `sharedindex.<null OID>`, the split index records a null base, and on re-read the moved entries are lost, with fsmonitor hitting a BUG() in `fsmonitor.c`. Today Xing Xin conceded that the log message's "keeps most of the benefit" overstates the case, since the split index file is small enough that skipping its hash saves next to nothing, and explained that the index format forces the null OID: readers die() unless the "link" extension names the shared index's trailing hash, and a trailer that is neither null nor the real hash fails `git fsck`. He laid out three resolutions -- disable the split index, ignore `index.skipHash` while a split index is in use, or always hash the shared index (this patch) -- and reported benchmarks on a 100k-file repository: index writes took ~15-18ms with neither feature, ~6ms with skipHash only, under 2ms with splitIndex only, and 0.3-0.9ms with both under this patch. He argued the settings are asymmetric, since `index.skipHash` is only ever a configuration variable while the split index is enabled by `core.splitIndex` or `git update-index --split-index`, and said he leans toward option 3, happy to switch to option 2 if Junio prefers. Junio C Hamano agreed the justification -- the shared index is only written when rewritten, which the split index makes rare -- is a very good one for the commit message and documentation, suggested the conflict is mostly a defect of Scalar, and called the patch's direction good.

### test-lib: run EXPENSIVE tests one at a time

This series addresses sanitizer CI jobs hanging and being OOM-killed on 16GB runners when `prove --jobs` runs several multi-gigabyte EXPENSIVE tests at once. Today Kaartic Sivaraam posted v3, replacing the mkdir-based lock with a hard-link file recording the owner's PID; the changelog notes fixes for a race where a waiter could remove a newly-taken lock, a deadlock from a killed script leaving an ownerless lock, stale locks naming the waiter's own PID, and a fallback that runs the test anyway if the lock cannot be created. Junio C Hamano stated that never deadlocking must remain a strong guarantee, and that it is sufficient if most of the time the expensive tests try not to run at the same time; he later reviewed v3 with minor wording and ordering suggestions, an optional regression subtest in `t/t0000-basic.sh`, and concluded "Very nice."

### read-cache: do not trust a size change when conversion is active

Torsten Bögershausen resent the v6 series removing the "different size implies different content" shortcut for regular files when line-ending conversion or input filters are active, keeping it for symlinks. He posted patch 1/2, authored by Curtis Allen Smith, modifying `ie_modified()` in `read-cache.c` to fall through to `ce_modified_check_fs()` for regular files when `would_convert_to_git()` is true, so `git status` no longer reports a file as modified when only the working-tree size changed due to CRLF conversion. Bögershausen also posted patch 2/2, removing the now-redundant `would_convert_to_git()` call since `ce_modified_check_fs()` already performs that check via `ce_compare_data()`, and restricting the early-return condition to gitlinks only.

### history: refuse to rewrite branches used by other worktrees

Aniket Gupta posted v2 of the patch making `git history` refuse to rewrite local branches that contain the target commit and are checked out in another worktree, where the rewrite would otherwise leave that worktree showing staged changes or break a later `git rebase --continue`. The v2 changelog states it now checks the current worktree's branch against other worktrees instead of skipping by name (fixing bare repositories and branches checked out by two worktrees), finds branches via revision-walk decorations instead of a second walk, refuses to rewrite HEAD while a rebase is in progress, and rewords the log message and `advice.adoc`, suggesting `--update-refs=head`.

### status: warn about stale submodule URLs

Alessio Attilio posted v3 of the series making `git status` warn when a submodule's URL in `.gitmodules` differs from the cached `submodule.<name>.url` in `.git/config`, suggesting `git submodule sync`. Addressing Junio C Hamano's review, v3 moves `repo_default_remote()` after the early return for non-relative URLs, switches to `repo_config_get_string_multi()`/`repo_config_get_string()`, reworks the comparison to avoid resolving already-resolved URLs twice, adds a `check_submodule_urls` flag so the warning runs only when `git status` invokes the wt-status machinery, emits on stderr for long, short, and porcelain formats, limits the check to pathspec-matched submodules, and suppresses it under `--ignore-submodules`.

## In brief

- Junio C Hamano reviewed v2 of Nahid Hasan's push shell-quoting patch as cleanly addressing the v1 points and good, with one commit-message formatting nit; Nahid agreed to use single quotes throughout and will wait for further review before sending v3.
- In Tuomas Ahola's lint-docs series keeping `command-list.txt` in sync with the guides, Junio C Hamano found that `$1` inside the heredoc stays bound to the first variable so `MAN7_TXT` is never evaluated, and agreed on passing the guides from `Documentation/Makefile` via `$(patsubst ...)` instead.
- Nahid hasan Sagor reported that Phillip Wood's RFC `sq_quote_buf_pretty()` change drops a leading `~`; Junio C Hamano confirmed, noted brace sequences like `{1..5}` stay unquoted, and asked about tilde expansion in variable assignments.
- Yoichi NAKAYAMA confirmed fixes in the submodule worktree-config series: the `is_submodule_active()` name-vs-path bug, duplicate `submodule.<name>.gitdir` handling via `repo_config_set_multivar_in_file_gently()`, and planned `Documentation/config/submodule.adoc` updates.
- Phillip Wood discussed Harald Nordgren's config-hint quoting patch, arguing tracing output should not depend on the user's shell and that shells like powershell would need a configurable quoting mechanism.
- Aniket Gupta asked Patrick to review the `merge --no-overwrite-ignore` patch for real merges.
- Aniket Gupta asked Phillip to review the patch skipping blank ignore-file lines after trimming.
- Kristoffer Haugsbakk acked Julia Evans's patch restoring the tutorial to `man git`, but Junio C Hamano noted sequencing requirements; Julia asked for guidance on updating a series after a related series merged.
- On the RFC `git task` proposal, Oswald Buddenhagen pointed to existing scripts, and Junio C Hamano asked whether the grouping is simply what branches already provide.
- Phillip Wood acknowledged corrections to the `GIT_COMMENT_STRING` v2: the sed example needs `[^ ]*`, and the doc reference drops outer double quotes.
- brian m. carlsson answered a VPAT/ACR request, explaining Git volunteers do not complete such compliance paperwork and suggesting the requester fill it out themselves or use a distribution with its own accessibility documentation.
