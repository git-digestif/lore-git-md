# Git mailing list daily digest for 2026/12/02

## The day in brief

Kristoffer Haugsbakk posted a 12-patch series adding `-Z` for NUL-terminated commit records in the rev-list family, and Patrick Steinhardt posted v2 cutting `git maintenance run --auto` from 385 ms to 18 ms by fixing reflog-expiration evaluation. Alessio Attilio posted v2 of the tree-walk path-length fix; Kristofer Karlsson verified it and asked that a new version be held for other reviewers.

## Notable threads

### revision: `-Z` for NUL-terminated commit records

Kristoffer Haugsbakk posted a 12-patch series introducing `-Z`, which NUL-terminates commit records in the git-rev-list(1) family decoupled from the NUL handling internal to diffs, so each record can be read immediately without deadlock risks. The series splits the termination character into a separate `delimiter` field so `-Z` no longer implies `-z` for diff formats, makes `git diff-tree --stdin` flush stdout after each diff output, and NUL-terminates the whole record (commit plus diff) under `-z --patch` or `-z --stat`. It also documents `--no-commit-id`, adds an Examples section to git-diff-tree, notes in git-rev-list that the diff-tree example requires `--always`, and adds extensive tests in t4013 and t4205 covering `-z` with `--patch`, merge-commit diff output, and blank-line regressions.

### reflog expiration performance

Patrick Steinhardt posted v2 of a four-patch series fixing auto-maintenance blocking for roughly 800 ms because the reflog-expire auto condition overcounted prunable entries by evaluating everything against `gc.reflogExpireUnreachable`. The third patch makes `--auto` evaluate entries only against `gc.reflogExpire`, cutting `git maintenance run --auto` from 385.2 ms to 17.9 ms; the first two optimize the reftable backend to skip writing a new table when expiration is a no-op (736.0 ms to 370.3 ms, 2.0x faster), and the fourth fixes a documentation typo in `maintenance.reflog-expire.auto`.

### tree-walk: preserve large entry path lengths

Alessio Attilio posted v2 of a patch keeping decoded tree entry path lengths as `size_t` throughout tree-walk and its callers, fixing t1600 tests 13-15 under `--long` after 53d5cfc3b8 stopped truncating tree sizes. Kristofer Karlsson verified the fix, argued it is better than his own alternative (which rejected names longer than INT32_MAX) because it adds no new path-length limit, and corrected the commit message: only the length wrapped, and the tests die in `update_tree_entry()` before reaching the index. He also identified two remaining int narrowings in `read_tree_at()` and `emit_path()` and asked that a new version be held back so other reviewers could weigh in.

### checkout: make orphaned commit checks configurable

Wyatt Holden answered Junio C Hamano's open questions on the series making orphaned-commit checks configurable: ref enumeration has not been separated from history traversal, and skipping the check with `--quiet` cut checkout from about 204 seconds to 14 seconds in his mono-repo. He reversed his earlier plan of configuration plus `git -c` and added `--[no-]orphaned-commit-warning` for both checkout and switch, overriding `checkout.orphanedCommitWarning` per invocation while `--quiet` keeps its existing skip behavior; the option, documentation, and tests will come in v2. He also listed what `--quiet` suppresses beyond the check and proposed keeping the opt-out in this series while exploring a bounded check as a follow-up.

### pack-objects: skip missing promisor objects

Patrick Steinhardt posted v2 of a patch making `git pack-objects --exclude-promisor-objects-best-effort` skip missing objects instead of hitting a `BUG()` when the revision walk reaches promisor commits whose trees are absent (as in `tree:0` partial clones), adding `OBJECT_INFO_SKIP_FETCH_OBJECT` and tests in t5616. Junio C Hamano asked whether the "assume it is a promisor object" handling duplicates another effort and suggested squashing the two into a single series.

## In brief

- Jasper Mayone posted v6 of the worktree series, dropping the `%(currentworktree)` and `git branch` marker patches from v5; the remaining three make `git worktree remove` refuse a worktree mid-operation without `--force`, document `%(worktreepath)` quoting, and make `%(worktreepath)` name the worktree rebasing or bisecting a branch. *Long thread (root 2026/10/21/17-33-36): 44 replies so far from 8 participants over 43 days; 1 message that day.*
- Aniket Gupta posted v6 of "bundle-uri: do not die on unresolvable relative URIs", adding `relative_url_gently()`, naming the original URL in failure messages, and dropping a bundle via a `drop_bundle()` helper both when its URI cannot be resolved and when a `uri` key has no value, so clones carry on instead of dying. *Long thread (root 2026/11/05/15-28-39): 20 replies so far from 4 participants over 28 days; 2 messages that day.*
- Daniel Fox submitted a patch exporting `GIT_WORK_TREE` to the `git repack` child of `git clone --dissociate`, so the fsmonitor daemon started by reading the index watches the new work tree instead of the directory clone ran from.
- Tanga Joris submitted a patch making `find_header()` in `apply.c` check for `"diff --git"` before the size early-break, so a `"diff --git"` line at the end of input is rejected instead of skipped.
- Dimitry Andric reported the git-svn "Duplicate specification" warning on Debian and Ubuntu and proposed changing the option spec from `id|i=s` to `id=s`.
- Patrick Steinhardt and Phillip Wood debated where `git history` should validate branches used by other worktrees: Steinhardt argued for validating at ref-transaction commit time, while Wood defended pre-flight checks so users are not refused after editing. *Long thread (root 2026/11/23/10-39-11): 22 replies so far from 5 participants over 10 days; 3 messages that day.*
- Junio C Hamano argued `--delete-merged` and `--delete-integrated` should remain separate, not wanting `--delete-merged` to remove branches not actually merged upstream. *Long thread (root 2026/09/29/07-30-30): 80 replies so far from 8 participants over 65 days; 1 message that day.*
