# Git mailing list daily digest for 2026/11/24

## The day in brief

Junio C Hamano reviewed and largely endorsed two reliability-minded series: a filter-branch fix for unvalidated state-branch map entries and the v4 HTTP retry series. New revisions were posted for the repack ".keep" race fix, the commit `--fixup` message-source options, and the graph left-skewed merge rendering.

## Notable threads

### repack: don't lose objects to a ".keep" that appears mid-run

`git repack -d` could lose objects when a `.keep` file appeared on a pack it had already decided to delete, because repack and pack-objects each scan for `.keep` files at different times. qeesung posted v5 of the three-patch series, rebased onto current master to resolve a test conflict. Qin ShiCheng's 3/3 makes `repack -d` with `-a`, `-A`, `--cruft` or `--geometric` write the names of non-kept and cruft packs to a tempfile and pass it to every spawned pack-objects via the new `--ignore-pack-keep-from=<file>` option from 2/3, which clears those packs' `pack_keep` flag; 1/3 adds `repo_invalidate_kept_pack_caches()` to drop the kept-pack cache after unmarking packs in the cruft walk.

### filter-branch: check hex oids in state-branch map

When `--state-branch` loads an existing "filter.map" blob, git-filter-branch wrote `../map/$from_commit` without checking that the keys are valid hexadecimal object IDs, so a malformed or untrusted state branch with empty keys, slashes, backslashes or `..` segments could write outside `$tempdir/map`. Junio C Hamano confirmed the patch addresses a real vulnerability -- an empty key like `:foo` fails with "Is a directory" without calling die(), and `../` keys escape into the surrounding working tree -- suggested briefly mentioning why spaces are allowed in `$to_commit`, and gave a "Looks good" verdict.

### http: exponential backoff, configurable status codes, and post_rpc() retries

*Long thread: 32 replies so far from 4 participants over 25 days; 5 messages that day.*

The v4 five-patch series closes four gaps in the HTTP 429 retry support added previously: an off-by-one retry count and Retry-After Trace2 timing, no exponential backoff when Retry-After is absent, transient 5xx errors not retried, and read-only HTTP POSTs not retried. Junio C Hamano endorsed 1/5 and 2/5 as "Looking good", said "Overall looking very good" on the `http.retryStatusCodes` option in 3/5 while suggesting documentation notes, and on 4/5 called out a "nice catch" that the `Content-Encoding: gzip` header must be re-added on retry, raising an open question about whether the results object needs clearing before retry.

## In brief

- Erik Cervin-Edin posted v4 of "commit: allow -m/-F/-c/-C for all --fixup variants", with a new 1/3 refactoring `prepare_to_commit()` to write the `--fixup` subject before the message-source chain so all four message sources behave consistently across every `--fixup` variant.
- Dominik Maier posted v2 of "graph: do not fuse merge parents with the column to their left", adding an `idx < 0` guard in `graph_insert_into_new_columns()` so a left-skewed merge's second parent edge is no longer swallowed, plus tests for 3- and 4-parent octopus merges.
- Dominik Maier posted v2 of the archive series, deferring the `--add-file` stat() check until after option parsing so `--no-add-file` can cancel an earlier `--add-file`, and fixing an out-of-bounds pointer advance in `write_zip_entry()` when `--prefix` is longer than an extra file's path.
- brian m. carlson posted v5 of "setup: fix hash algorithm detection", removing an extra `GIT_HASH_UNKNOWN` check and fixing tests that called `test_config_global` in a subshell; Junio C Hamano offered to squash in a fix-up replacing it with `git config`.
- Junio C Hamano gave a "Looks good. Thanks." verdict on the cvsexportcommit patch converting single-argument `system()` calls to list form, confirming that valid branch names can contain shell metacharacters like `;`.
- Junio C Hamano reviewed v15 of the limited-fetch series, confirming `map_refs_without_dst()` semantics (a non-empty `<dst>` bypasses the refmap, an empty one triggers it) but raising concerns about tag auto-following and prune behavior when `--refmap` is used without command-line refspecs. *Long thread: 88 replies so far from 7 participants over 67 days; 2 messages that day.*
- Junio C Hamano reviewed the submodule worktree-config series, warning of a static-buffer hazard in the `is_absolute_path()` branch and a symlink/normalization mismatch in `submodule_git_dir_matches_current_worktree()`.
