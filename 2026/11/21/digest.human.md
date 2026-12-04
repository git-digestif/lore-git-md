# Git mailing list daily digest for 2026/11/21

## The day in brief

Aniket Gupta posted a two-patch fix for combined diffs of merges with more than 32 parents, Harald Nordgren sent v10 of `git branch --delete-integrated` for squash-merged branches, and Orgad Shaneh posted v2 of the series making `fetch --prune-tags` clobber changed tags as documented.

## Notable threads

### combine-diff: fix patches for merges with more than 32 parents

Aniket Gupta posted a two-patch series fixing the combined diff of merges with more than 32 parents, a bug Sami Jawhar reported in which lines land in the wrong columns and 64-parent merges show no hunks at all. Patch 1 changes `1<<parent` to `1UL << parent` in `coalesce_lines()` in `combine-diff.c`, fixing the int shift that set the wrong parent's bit for the 33rd parent and later, with a test using forty parents where two lose the same line. Patch 2 makes merges too large for the masks (more than 62 parents, 30 where `long` has 32 bits) print an error and skip the patch instead of showing wrong output, without dying so `git log --cc` is not cut short on big octopus merges; raw format output is unchanged.

### branch: let --delete-merged find squash merged branches

*Long thread: 68 replies so far from 7 participants over 54 days; 3 messages that day.*

Harald Nordgren posted v10 of the series adding `git branch --delete-integrated <pattern>`, which works like `--delete-merged` but also deletes a branch when some upstream commit contains all of its changes, naming that commit in the output. The v10 changelog reports that the file merge is now a plain text merge that ignores merge drivers set in `.gitattributes`, a fix for a branch that replaced a file or submodule with a directory never being found as landed, a new commit making `--dry-run` work with `-d` and `-D`, the "Deleted"/"Would delete" messages printed from one table of templates, the opt-out helper renamed to `opted_out_of_delete_merged()`, and new tests for `--dry-run`, `--quiet`, and `branch.<name>.deleteMerged=false` with `--delete-integrated`. Earlier, Junio C Hamano had objected to the generic helper name and proposed the operation-specific naming the author adopted; Jasper Mayone had confirmed the submodule-replacement crash and proposed the base-mode fix that Harald carried into v9.

### fetch: make --prune-tags clobber changed tags

Orgad Shaneh posted v2 of the series fixing `--prune-tags`, which is documented to force-update tags that changed on the remote but since Git 2.20 rejects them with "would clobber existing tag". Instead of treating `--prune-tags` like `--force`, v2 prepends "+" to the `TAG_REFSPEC` refspec that `--prune-tags` implies in `builtin/fetch.c`, updates the documentation in `Documentation/git-fetch.adoc` and `Documentation/config/fetch.adoc`, and extends the tests in `t/t5516-fetch-push.sh` to verify the local tag was actually updated, while fetching a tag by name remains refused even with `fetch.pruneTags` set.

## In brief

- Yoichi NAKAYAMA posted v2 of a series making submodule settings worktree-specific when `extensions.worktreeConfig` is enabled, keeping `submodule.<name>.gitdir` relative for linked worktrees and making `git submodule init` copy a gitdir setting to the worktree config only when it belongs to the current worktree.
- Laveesh Bansal posted v3 of a series making `git reflog expire` expire each reflog only once, using a strset to skip reflogs already processed in the same run while keeping the expiration order, with new tests for repeated output and `--updateref`.
- Wonseok Oh submitted a patch clearing the saved HEAD OID to the null OID when HEAD cannot be resolved during `git cherry-pick`, so `--abort` on an unborn branch reports "cannot abort from a branch yet to be born" instead of "Could not parse object".
- William Hatfield asked whether the design of his v2 series adding `--reverse-traversal`, `--include-superproject`, and the `--reversive` shorthand to `git submodule foreach` is acceptable before resending, and raised whether the name `--reverse-traversal` works.
- Tamir Duberstein's v4 of the ls-files untracked-cache series takes the index lock after `fill_directory()` using `repo_lock_and_update_index_if_able()`, now that a master commit lets the optional write detect concurrent index changes with `index.skipHash` enabled.
- Junio C Hamano rejected the reasoning behind Wonseok Oh's fast-import patch for a missing `data` command after inline `M` at EOF, identifying that the proposed loop would spin forever on an incomplete final line without a trailing LF.
- René Scharfe countered Dominik Maier's archive patch, proposing the `stat(2)` for `--add-file` move to after any `--no-add-file` is applied but before archive content is written, refusing it when `--remote` is set.
- brian m. carlsson posted a documentation patch stating clearly that `http.extraheader` is not intended for credentials, warning in `Documentation/config/http.adoc` and `Documentation/gitfaq.adoc` and removing it from the sensitive-variable list in `Documentation/git.adoc`.
