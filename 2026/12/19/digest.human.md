# Git mailing list daily digest for 2026/12/19

## The day in brief

Three topics were marked ready for `next` today: the xdiff series allowing merge results over 2 GiB on 64-bit Windows, the diff-delta microoptimization comparing candidate matches 16 bytes at a time, and a test fix propagating `GIT_TEST_MAINT_AUTO_DETACH` to Apache CGI processes. Several other series received detailed reviews, while new versions were posted for the `git history` worktree-safety patch, the sideband line-sanitizing rework, and a `git grep -W` hang fix.

## Notable threads

### Allow merges with results over 2 GiB on 64-bit Windows

This three-patch series in the xdiff merge code converts the remaining callers that still passed merge-result sizes as `unsigned long` to `size_t`, which lets the `LONG_MAX` check in `xdl_do_merge()` be dropped now that `mmfile_t` stores its size as a `size_t`. Earlier series had already made the merge buffer size a `size_t` and added overflow-checked arithmetic; this finishes the conversion so merge results over 2 GiB no longer fail on LLP64 platforms such as 64-bit Windows. Today Junio C Hamano marked the topic as ready for `next` after noting that the review had already concluded positively.

### diff-delta candidate matches extended 16 bytes at a time

This patch microoptimizes the hot inner loop of `create_delta()` in the packfile delta compression code: instead of comparing candidate matches one byte per iteration, a new static `match_length()` helper compares 16 bytes at a time via `memcmp()`, falling back to a byte loop for the remaining tail. The author reports that generated deltas and packfiles are bit-for-bit identical. Today Junio C Hamano checked the bounds and arithmetic of `match_length()`, confirming that `n <= len` holds throughout so `len - n` cannot underflow and every 16-byte `memcmp()` stays within `[0, len)`, concluded "Makes sense", queued the v3 version, and marked the topic ready for `next`.

### Test httpd: propagate maintenance setting to CGI processes

This standalone test fix adds `PassEnv GIT_TEST_MAINT_AUTO_DETACH` to `t/lib-httpd/apache.conf` so the setting reaches CGI processes spawned by Apache; previously the variable did not propagate there, leaving a theoretical race in which a push-triggered auto-maintenance could detach and cause spurious failures. Today Junio C Hamano locally fixed a typo and marked the topic for `next`.

## In brief

- Aniket Gupta posted v3 of "history: refuse to rewrite branches used by other worktrees", adding `branch_used_elsewhere()` to `branch.c` to detect branches checked out, rebased, bisected, or targeted by `rebase --update-refs` in other worktrees. *Long thread: 25 replies so far from 5 participants over 27 days; 1 message that day.*
- Jim Carreer posted v2 of "sideband: sanitize split lines as a whole", holding back the raw text of unfinished lines so ANSI color sequences split across packet boundaries are recognized and sanitized once the line is complete.
- Daniel Lockyer submitted a fix for a hang in `git grep -W` when the last line contains only whitespace without a terminating newline, also correcting the peek loop to decrement `peek_left` over newlines.
- Junio C Hamano reviewed the v4 series making `feature.experimental` select SHA-256, explaining why setting the hash only when still unknown preserves `init.defaultObjectFormat`, and gave the verdict "Looking good."
- Junio C Hamano reviewed both patches fixing deferred object checks in `builtin/index-pack` for `--verify` and pluggable object databases, concluding "Looking good" and "Nicely done."
- Junio C Hamano reviewed v2 of the commit-graph series that fails instead of writing wrong parents when merging layers, calling the diagnosis "nicely diagnosed" and saying "OK". *Long thread: 20 replies so far from 5 participants over 6 days; 2 messages that day.*
- Junio C Hamano asked whether `cmd_objects_verify()` should call `disable_replace_refs()` and clear `fetch_if_missing` like `cmd_fsck()` does, so `odb_fsck()` checks true objects rather than replacements.
- Junio C Hamano reviewed the v3 beginner branches tutorial, finding the structure helpful but listing nits such as using `git init -b main` and spelling commit options as two independent flags.
