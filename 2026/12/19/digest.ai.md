# Git mailing list daily digest for 2026/12/19

## The day in brief

Junio C Hamano marked two reviewed series ready for `next`: the xdiff change allowing merge results over 2 GiB on 64-bit Windows, and the diff-delta microoptimization that extends candidate matches 16 bytes at a time. Aniket Gupta posted v3 of the `git history` worktree-safety patch, Jim Carreer sent v2 of the sideband line-sanitization fix, and Daniel Lockyer submitted a patch fixing a hang in `git grep -W`.

## Notable threads

### Allow merges with results over 2 GiB on 64-bit Windows

This three-patch series in the xdiff merge code converts the remaining functions that receive merge-result sizes as `unsigned long` to `size_t`, and then drops the `size > LONG_MAX` check in `xdl_do_merge()`. The check was added for LLP64 platforms like 64-bit Windows, where `mmbuffer_t` stored its size in a `long` and a larger result could be silently truncated; since `mmfile_t` now uses `size_t`, and `odb_write_object()`, `write_buf_to_worktree()` and `create_file()` in `apply.c` have all been converted, the check no longer prevents any truncation. Patch 1/3 also fixes an existing bug in the object database's use of `size_t` for object sizes. Junio C Hamano marked the topic ready for `next` after noting the review had already concluded positively.

### diff-delta: extend candidate matches 16 bytes at a time

This patch microoptimizes the hot inner loop of `create_delta()` in the packfile delta-compression code, where a rolling Rabin hash finds candidate offsets and each candidate is scanned byte by byte for the longest match. Daniel Lockyer extracted the comparison into a static `match_length()` helper that compares 16 bytes at a time via `memcmp()`, falling back to a byte loop for the tail; generated deltas and packfiles are bit-for-bit identical. Junio C Hamano checked the bounds and arithmetic of the helper, confirming `n <= len` holds throughout so `len - n` cannot underflow and every 16-byte `memcmp()` stays within `[0, len)`, concluded "Makes sense", stated that all nits from the previous iteration were addressed, queued the v3 version, and marked the topic ready for `next`.

### history: refuse to rewrite branches used by other worktrees

*Long thread (root 2026/11/23/10-39-11): 25 replies so far from 5 participants over 27 days; 1 message that day.*

This patch to the `git history` builtin makes it refuse to rewrite local branches that another worktree has checked out, is rebasing, is bisecting, or is going to update via `rebase --update-refs`, matching what `git branch -f` and `git rebase --update-refs` already do; previously the branch would move while the other worktree's index and working tree stayed behind, showing the rewrite as staged changes and breaking a later `git rebase --continue`. Aniket Gupta posted v3, which adds `branch_used_elsewhere()` to `branch.c`, also covers branches targeted by another worktree's `rebase --update-refs`, suppresses the `--update-refs=head` hint when that mode would also refuse, uses `get_current_worktree()`, and refuses to rewrite HEAD while a rebase is in progress in the current worktree. Earlier, Patrick Steinhardt and Phillip Wood had debated whether the checks validate the pre-rewrite state rather than the pending ref updates and leave a race window while the editor is open; Aniket Gupta acknowledged the race and agreed a re-check at ref-update time could be added later, and it is explicitly not part of this patch.

### sideband: sanitize split lines as a whole

This two-patch series in `sideband.c` fixes stray ANSI escape sequences in remote output: when a color sequence is split across two packets, sanitizing each packet on its own leaves a stray `^[[0m`. Patch 1/2 changes the sanitization helpers from `int` to `size_t` so whole lines spanning any number of packets do not wrap and die with "Out of memory, realloc failed" over 2 GiB. Patch 2/2 holds back the raw text of unfinished lines in a scratch buffer and sanitizes the whole line only once it is complete or must be shown, so split color sequences are recognized and keywords are highlighted only at the real start of a line. Jim Carreer posted the v2 cover letter and both patches, responding to an earlier question about unbounded memory by noting a remote that never sends a newline can already cause unbounded buffering, and saying he is not exactly sure a limit is worth adding.

### grep: avoid hanging on trailing whitespace with -W

This patch to `git grep` fixes a hang in the `-W` function-context display when the last line of a file contains only whitespace and no terminating newline: the peek loop that scans past empty lines kept advancing past the end of the buffer because `end_of_line()` had already consumed the remaining bytes, so `is_empty_line()` kept returning true indefinitely. The patch stops at the end of the buffer and decrements `peek_left` for each newline skipped, which also prevents the scan from including the terminating NUL and showing trailing lines as function context when a blank line precedes the unterminated whitespace. Daniel Lockyer submitted the patch with tests covering both cases.

## In brief

- Junio C Hamano reviewed Patrick Lühne's v2 commit-graph series, calling the stale-parent-position diagnosis "nicely diagnosed" and the range check inside `find_commit_pos_in_graph()` much cleaner than checking at each write callsite, and asked others to validate that all points from the previous iteration are covered. *Long thread (root 2026/12/14/16-14-24): 20 replies so far from 5 participants over 6 days; 2 messages that day.*
- Junio C Hamano reviewed the v4 series making `feature.experimental` select SHA-256 for new repositories, confirmed the `GIT_HASH_UNKNOWN` guard preserves `init.defaultObjectFormat` regardless of config order, judged the test coverage good, and gave the verdict "Looking good."
- **Junio reviewed the new `git objects verify` subcommand**: He asked whether `cmd_objects_verify()` should call `disable_replace_refs()` and clear `fetch_if_missing` like `cmd_fsck()` does, and noted that a commit-message comma should instead be a full stop.

- Junio C Hamano reviewed both index-pack deferred-checks patches, concluding "Looking good" and "Nicely done" after confirming the backend-agnostic change removes the last `odb_source_files` dependency in `builtin/index-pack.c`.
- Junio C Hamano accepted Jeff King's correction that the double-quoted test body in the EXPENSIVE lock-setup patch breaks if `TEST_RESULTS_DIR` contains metacharacters, agreeing the here-doc snippet feature is the right tool.
- Pol Acedo Montagut posted v3 of the credential-cache patch that makes `lookup_credential()` skip expired entries, updating the author name to comply with DCO requirements.
- Junio C Hamano locally fixed a typo in the `t/lib-httpd` patch that propagates `GIT_TEST_MAINT_AUTO_DETACH` to Apache CGI processes and marked it for `next`.
- Junio C Hamano reviewed Julia Evans's v3 beginner branches tutorial, finding the structure helpful but listing nits including use of `git init -b main`, spelling `-a -m` as two flags, and a commit log message that reads like author notes.
- René Scharfe defended keeping the `--no-add-file` and `--no-add-virtual-file` archive options for consistency with other builtins, and agreed to rename `filter_string_list_func()` to `string_list_filter_func()`.
- Jaakko Luttinen reported that the libsecret credential helper in a flatpak-like sandbox stores credentials via the Secret Portal file backend but retrieves them via Secret Service, attaching a tested patch that switches the get operation to `secret_password_searchv_sync()`.
- Arya Fardmanesh submitted a patch adding a `GIT_ASN1_STRING_LENGTH` wrapper in `imap-send.c` that uses `ASN1_STRING_get_length()` on OpenSSL 4.1+ to fix `DEVELOPER=1` builds failing on the deprecated `ASN1_STRING_length()`.
- Ritesh Pandit posted a newcomer patch to `t/t6137-pathspec-wildcards-literal.sh` that writes `git ls-files`/`git ls-tree` output to a file before sorting, so a git failure is not masked by the pipe.
