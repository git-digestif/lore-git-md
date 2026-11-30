## Long threads

### fetch: limited-fetch and --refmap semantics for shallow clones

*Long thread: 90 replies so far from 7 participants over 69 days.*

Harald Nordgren's series adds `git remote add --limited-fetch` with `remote.<name>.fetchUpstreams` and `remote.<name>.fetchRefmap` so shallow single-branch clones fetch only tracked branches rather than every branch of a new remote. The series reached v16 during the week, with tags now followed when refspec-less fetches store refs through `--refmap` or `fetchRefmap`, and `--prune` no longer pruning under configured destinations. Junio C Hamano reviewed patches 2/7 and 3/7, flagging that `filter_prefetch_refspec()` on the effective refmap would break `--refmap=` with `--prefetch`, that 3/7 skips a check on the effective refmap, and that a refmap entry with no destination triggers tag following without storing a ref; he requested tests for these cases.

### branch: --delete-integrated for squash- and rebase-merged branches

*Long thread: 75 replies so far from 7 participants over 58 days.*

Harald Nordgren's series adds `git branch --delete-integrated <pattern>` to delete branches whose changes landed upstream via squash or rebase merges, naming the upstream commit containing all changes. The series reached v11, extending `--dry-run` to `-d`/`-D` and making `--dry-run` with non-deleting operations name that operation in its error. Discussion turned to extending `--dry-run` to branch create and rename; Harald Nordgren agreed with Junio C Hamano that this topic is the wrong place, and planned to add dry-run to remaining operations afterward.

### notes: passing the repository through notes.[ch]

*Long thread: 47 replies so far from 5 participants over 28 days.*

Okhuomon Ajayi's preparatory series makes `notes.[ch]` use the repository stored in `struct notes_tree` instead of `the_repository`, adding a `notes_tree_or_default()` helper and passing the repository to ref glob helpers and combine_notes callbacks. The series reached v7 with commit-message fixes after Christian Couder's review, while display-notes globals and `notes-cache.c` remain for future series.

### utf8: bounds-related fixes and a doc fix

*Long thread: 38 replies so far from 3 participants over 10 days.*

Dirk Gouders's series fixes `utf8_strnwidth()` in `utf8.c` disregarding its `len` argument and adds counted variants of `display_mode_esc_sequence_len()` that never read past a buffer end. The series reached v6, which Junio C Hamano reviewed and said all looks good.

### http: exponential backoff, configurable retry status codes, post_rpc() retries

*Long thread: 35 replies so far from 4 participants over 26 days.*

Ravi Mistry's series closes gaps in HTTP 429 retry support: fixing an off-by-one retry count, adding exponential backoff, configurable `http.retryStatusCodes`, `post_rpc()` retries for read-only services, and a 10-second default `http.retryAfter`. The series reached v5, which Junio C Hamano said he would mark ready for `next` barring objections.

### Coverity-reported overflow fixes across archive, http, and date code

*Long thread: 27 replies so far from 7 participants over 44 days.*

Johannes Schindelin's five-patch series fixes Coverity-reported overflows, including a zero-length guard in archive-tar, `size_t` for byte positions in http, `write_in_full()` returning int status, a new `read_in_full_or_error()`, and `approxidate()` rejecting quantities above `INT_MAX`. The series reached v3; Phillip Wood called the status-return API "a much nicer api" and confirmed the round fixes all caller issues he had found.

### read-cache: do not trust a size change when conversion is active

*Long thread: 23 replies so far from 7 participants over 323 days.*

This long-running topic changes `ie_modified()` so the shortcut "different on-disk size means different content" is not applied to regular files when line-ending conversion or input filters are active. Torsten Bögershausen posted v7 squashing earlier work, but after Junio C Hamano objected that it removed the shortcut unconditionally for symlinks, Torsten withdrew v7 and agreed to keep only Curtis Allen Smith's original commit, which Junio confirmed is the best way forward.

### packfile lifecycle improvements

*Long thread: 18 replies so far from 4 participants over 7 days.*

Patrick Steinhardt's six-patch series renames packfile lifecycle functions to `packfile_` prefixes, adds `packfile_free()`, and enforces fd limits through a global `all_packfiles` list. Toon Claes suggested LRU-explicit names for `unuse_one_window()` and `close_one_pack()`, and proposed splitting `fstat()` into a separate check; Junio C Hamano argued the `do_not_close` bit could be removed and that public `*_free()` helpers should be NULL-safe.

## The period in brief

The week of 2026/11/23 through 2026/11/29 saw heavy traffic across seven active days, with several long-running series reaching new revisions and Junio C Hamano queuing multiple topics for `next`. Readers should not miss the limited-fetch work for shallow clones, the `--delete-integrated` branch deletion feature, and the read-cache fix for size-change shortcuts under line-ending conversion.

## Key developments

### history: refuse to rewrite branches used by other worktrees

Aniket Gupta's series makes `git history` refuse to rewrite local branches checked out in other worktrees, matching `git branch -f` behavior. Phillip Wood reviewed it as useful, Junio C Hamano identified a bare-repository hole, and v2 now checks the current worktree's branch against other worktrees using revision-walk decorations. By week's end Junio called the v2 patch solid with tests covering worktree, bare repository, rebase, bisect, and `--dry-run` cases.

### graph: do not fuse merge parents with the column to their left

Dominik Maier's fix for `git log --graph` stops left-skewed merges with three or more parents from losing the second parent's edge by adding an `idx < 0` condition in `graph_insert_into_new_columns()`. Junio C Hamano confirmed the guard, suggested rephrasing the commit message, and queued the patch, marking the topic ready for `next`.

### var: add GIT_COMMENT_STRING

Phillip Wood's patch adds `GIT_COMMENT_STRING` to `git var` so scripts can query the comment string from `core.commentString` or `core.commentChar`. After v2 added documentation cross-references and v3 was posted, Junio C Hamano said "Looking good" and earlier "Will queue."

### remote-curl: honor --no-thin when pushing

Julian Maurin's patch forwards the `thin` option to transport helpers so `git push --no-thin` to smart HTTP remotes no longer sends thin packs, avoiding lazy promisor fetches from shallow treeless partial clones. Junio C Hamano said he will replace the patch and mark the topic ready for `next`.

### read-cache: hash the shared index even with index.skipHash

Xing Xin's patch fixes a bug where `index.skipHash` and `core.splitIndex` together caused the shared index to be written as `sharedindex.<null OID>`, losing entries on re-read. With benchmarks showing index writes of 0.3-0.9ms versus 15-18ms, Junio C Hamano endorsed always hashing the shared index. blanet posted v2 changing `do_write_index()` to take a `skip_hash` parameter, and Junio asked whether concurrent-update detection still works with both features active.

### test-lib: run EXPENSIVE tests one at a time

Kaartic Sivaraam's change serializes EXPENSIVE tests using a hard-link lock recording the owner's PID, fixing races and deadlocks from the earlier mkdir-based approach. The series reached v4 with new `t0000` subtests; Junio C Hamano called the hard-link scheme "Very nice" and the implementation "Very nicely done."

### status: report when submodule URLs are out of sync

Alessio Attilio's series makes `git status` warn when a submodule's URL in `.gitmodules` differs from the cached `submodule.<name>.url`, suggesting `git submodule sync`. The series reached v4, split into three patches with the warning suppressed only by `--ignore-submodules=all`; Junio C Hamano called the iteration "a very pleasant read" while flagging sparse-index and worktree-path concerns.

### commit: allow -m/-F/-c/-C for all --fixup variants

Erik Cervin-Edin's series makes all four message sources work consistently with plain `--fixup`, `--fixup=amend:`, and `--fixup=reword:`. The series reached v5; Junio C Hamano gave "Looking good" on the refactor, agreed that keeping the editor on for `--fixup` with `-c` is desirable, and asked whether the combination needs a new test in `t7500`.

### submodule: support worktree-specific configuration

Yoichi NAKAYAMA's series makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled. Junio C Hamano identified a symlink asymmetry in `submodule_git_dir_matches_current_worktree()` and suggested `strbuf_realpath_forgiving()`, and questioned the wording of `submodule_mismatch_warning`.

### bundle-uri: do not die on unresolvable relative URIs

Aniket Gupta's series adds `relative_url_gently()` so bundle list entries with unresolvable relative URIs are reported and skipped instead of killing the clone. Derrick Stolee said the version looks good, and v5 drops the bundle from the list when its URI cannot be resolved.

### filter-branch and cvsexportcommit security fixes

Dominik Maier's patches make `git filter-branch --state-branch` require hex-only keys and values to prevent writing outside the temp map directory, and convert `system("git ...")` calls in `git-cvsexportcommit.perl` to list-form to avoid shell metacharacter injection. Junio C Hamano gave both "Looks good. Thanks."

## In brief

- **setup: fix hash algorithm detection** -- brian m. carlsson posted v4 restructuring `repository_format_configure()` so a command-line hash wins; Junio C Hamano said the changes look good but flagged a pointless check and a test-script failure.
- **submodule: linked worktrees in recursive checkout** -- Adrian Ratiu posted v2 replacing a `BUG()` with an error and centralizing advice.
- **cherry-pick onto unborn branch** -- Phillip Wood reviewed Wonseok Oh's fix clearing the saved HEAD OID as a good immediate fix.
- **fast-import EOF handling** -- Wonseok Oh posted v2 making fast-import die on EOF after an inline `M` command.
- **repack --filter-to-loose** -- Adithya Chakilam posted v2 adding the option to write filtered objects as loose; Junio C Hamano flagged reachability and data-loss risks.
- **pack-objects missing promisor objects** -- Alessio Attilio posted v5 and Sami Jawhar confirmed the BUG reproduces on v2.56.1 and master but is resolved by the patch.
- **submodule update --jobs validation** -- Jacob Keller reviewed a patch validating the option like `submodule.fetchJobs`.
- **sequencer null OID for unborn branches** -- Wonseok Oh posted v2 saving the null OID; both patches judged looking good.
- **corrupt diff headers** -- Tanga Joris posted v4 rejecting corrupt `diff --git` headers in `git apply`.
- **convert buffer size_t** -- Toon Claes verified v3 using `size_t` for convert buffer sizes.
- **ls-remote outside repo crash** -- Christian Couder posted v2 fixing a crash when the server advertises promisor remotes.
- **branch validation** -- Junio C Hamano approved `add -t` and `set-branches` but flagged a nit in `add -m`.
- **command-list.txt sync** -- Tuomas Ahola's series keeps the file in sync with guides; v5 will pass guides as command-line parameters.
- **shell-quoting push commands** -- Nahid Hasan posted v2 shell-quoting branch and remote names in suggested `git push` commands.
- **sq_quote_buf_pretty** -- Phillip Wood's RFC drew a report that the proposed code drops a leading `~`.
- **submodule worktree-config fixes** -- Yoichi NAKAYAMA confirmed the `is_submodule_active()` name-vs-path bug and duplicate gitdir entry fixes.
- **dir: ignore CRLF-empty lines** -- Aniket Gupta posted v2 skipping `add_pattern()` for trimmed-empty lines in pattern files.
- **fsck object count** -- Aniket Gupta posted v2 reporting the actual object count in verbose connectivity messages.
- **worktree add performance** -- Maik Riechert changed `add_worktree()` to use `get_worktrees_without_reading_head()`, cutting times from 11-19ms to 6-8ms.
- **export-subst attribute** -- René Scharfe moved the per-path value out of `struct archiver_args`; Junio C Hamano agreed the old name was misleading.
- **submodule deinit regexp** -- Yoichi NAKAYAMA submitted fixes for names with regexp metacharacters and rejecting "." as a submodule name.
- **config set command safety** -- Phillip Wood reviewed v2 making the suggested 'set' command safe to paste.
- **.gitignore documentation** -- Matt Hunter proposed a condensed rewrite of the bracketed-character-class bullet.