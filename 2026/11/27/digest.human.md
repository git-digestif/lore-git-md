# Git mailing list daily digest for 2026/11/27

## The day in brief

Junio C Hamano endorsed Xing Xin's fix for the split-index and `index.skipHash` conflict as "a good direction to go", and reviewed Kaartic Sivaraam's v3 serialization of EXPENSIVE tests as "clean and well thought out". Torsten Bögershausen also resent the v6 read-cache series that stops trusting file-size changes when line-ending conversion is active.

## Notable threads

### read-cache: hash the shared index even with index.skipHash

A split index's shared index is named after its trailing hash, which the split index records in its "link" extension to find it. Since `index.skipHash` was added, `do_write_index()` skips that hash for the shared index too, so with both `index.skipHash` and `core.splitIndex` set the shared index is written as `sharedindex.<null OID>`; on re-read a null base means there is no shared index, the moved entries are lost, and `git status` reports them as deleted and untracked, while fsmonitor hits a `BUG()` in `fsmonitor.c`. Scalar sets `index.skipHash`, and `feature.manyFiles` implies it. Today Xing Xin conceded that the patch's log message overstates the case -- once a split index is in use the shared index is rewritten rarely, so skipping its hash saves little -- and enumerated three resolutions: disable split index and keep `skipHash`, keep split index and ignore `index.skipHash`, or keep both but always hash the shared index. He backed the comparison with trace2 measurements on a 100k-file repository, leans toward the third option, and will send a v2 once the direction is settled. Junio C Hamano endorsed that route as "a good direction to go" and characterized the configuration-coherence concern as mostly a defect of Scalar.

### test-lib: run EXPENSIVE tests one at a time

The test suite has acquired several EXPENSIVE tests needing multi-gigabyte memory (in `t1600`, `t4300`, `t4141`, plus the 5GB filtered hash-object test in `t1007`); with `GIT_TEST_LONG`, `prove --jobs` runs them concurrently and the 16GB CI runners exhaust memory, with sanitizer jobs hanging in `t1007` until job timeout. Today Kaartic Sivaraam posted [PATCH v3], which serializes EXPENSIVE tests through a shared lock file (`expensive.lock` in `TEST_RESULTS_DIR`) created by hard-linking a PID file with `ln(1)`; v3 fixes a race where a waiter could remove a lock another script had just taken, fixes a deadlock where a killed script left an ownerless lock, treats a lock naming the waiter's own PID as stale, and runs the test anyway if the lock cannot be created. Junio C Hamano said the "only one test runs at a time" guarantee is not needed -- "we never deadlock" must be a strong guarantee -- and reviewed v3 as "clean and well thought out" / "Very nice", with minor suggestions on wording, lock-helper ordering, and cleanup consistency.

### read-cache: do not trust a size change when conversion is active

When `git status` runs, a file whose stat fields match the index is unchanged, but the shortcut "different size on disk means different content" no longer holds once line-ending conversion (CRLF to LF) or input filters are active, because the on-disk file must be converted and re-hashed. Today Torsten Bögershausen resent the v6 series: patch 1/2 by Curtis Allen Smith modifies `ie_modified()` to fall through to `ce_modified_check_fs()` for paths subject to conversion instead of returning early on a size change, so `git status`, `git ls-files -m`, `git update-index --refresh`, `git rebase`, and `git pull --rebase` no longer report CRLF-only rewrites as modified; patch 2/2 removes the `would_convert_to_git()` check from patch 1 because `ce_compare_data()` already performs it. The shortcut is kept for symlinks, which undergo no conversion.

## In brief

- Alessio Attilio posted v3 of "status: report when submodule URLs are out of sync", which warns on stderr when a submodule's cached URL in `.git/config` differs from `.gitmodules`, resolving relative URLs only once, limiting the warning to pathspec-matched submodules, suppressing it with `--ignore-submodules`, and gating it behind a new `check_submodule_urls` flag after agreeing with all of Junio C Hamano's review points.
- Aniket Gupta posted v2 of "history: refuse to rewrite branches used by other worktrees", making `git history` refuse to rewrite local branches checked out in another worktree (including during rebase or bisect), fixing bare-repository and dual-worktree cases and using revision-walk decorations instead of a second walk.
- Nahid Hasan Sagor's v2 of "push: shell-quote names in suggested push commands" quotes remote, branch, and ref names in suggested `git push` commands with `sq_quote_buf_pretty()`; Junio C Hamano reviewed it as cleanly addressing v1's points and "Looking good".
- Okhuomon Ajayi posted v7 of "notes: start passing the repository through notes.[ch]", a preparatory series storing the repository in `struct notes_tree`, rewording the reading patch's log message per review. *Long thread: 47 replies so far from 5 participants over 28 days; 5 messages that day.*
- Tuomas Ahola and Junio C Hamano agreed on a v5 plan for the documentation linter that passes guide names as command-line arguments from `Documentation/Makefile`, avoiding changes to `extract_variable()` after a `$1`/`$i` heredoc bug was diagnosed.
