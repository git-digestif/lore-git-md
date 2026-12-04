# Git mailing list daily digest for 2026/12/02

## The day in brief
Patrick Steinhardt's reflog-expiration performance series reached v2 with large measured speedups in auto-maintenance, while Wyatt Holden revised the orphaned-commit-check proposal to add a command-line option after review feedback. Alessio Attilio's tree-walk fix for large entry path lengths drew agreement plus follow-up findings about remaining narrowing sites.

## Notable threads

### Configurable orphaned commit checks in checkout and switch
Wyatt Holden's series makes the orphaned commit warning that `git checkout` and `git switch` run when leaving a detached HEAD configurable, motivated by slow checkouts in large mono-repos where `orphaned_commit_warning()` enumerates refs and walks commit history. Today Junio C Hamano noted the overall direction was agreeable but unanswered questions remained. Wyatt Holden answered the cost question: ref enumeration had not been separated from history traversal, stack samples showed loose-ref filesystem operations inside `orphaned_commit_warning()`, and skipping the routine with `--quiet` cut checkout from about 204 seconds to 14. He also reversed his initial plan of configuration plus `git -c`: v2 will add `--[no-]orphaned-commit-warning` to both `checkout` and `switch`, overriding `checkout.orphanedCommitWarning` so the check can be re-enabled per invocation, while `--quiet` keeps its existing behavior. He listed what `--quiet` suppresses beyond the check and proposed keeping the opt-out in this series while exploring a bounded check as a follow-up.

### Reflog expiration performance in the reftable backend and auto-maintenance
Patrick Steinhardt posted v2 of a four-patch series addressing auto-maintenance blocking for hundreds of milliseconds because the reflog-expire auto condition treated every entry as unreachable and overcounted what would be pruned. The first patch makes the reftable backend skip writing a new table during dry-run expiration, cutting `git reflog expire --all --dry-run` from 414.2 ms to 369.1 ms; the second skips writing and committing a new reftable when expiration results in no changes, cutting `git reflog expire --all` from 736.0 ms to 370.3 ms; the third makes `git maintenance run --auto` evaluate entries only against `gc.reflogExpire`, cutting it from 385.2 ms to 17.9 ms; the fourth fixes a documentation typo in `maintenance.reflog-expire.auto`.

### Preserving large tree entry path lengths in tree-walk

Alessio Attilio's patch keeps decoded tree entry path lengths as `size_t` through `tree-walk.c`, `tree-walk.h`, and callers, fixing wrapped lengths exposed after tree buffer sizes became `size_t` in 53d5cfc3b8. Today Kristofer Karlsson reported the patch makes t1600 tests 13-15 pass with `--long` without test changes, suggested parsing `max_tree_entry_len` as `size_t` with `git_parse_size_t()`, and identified two remaining `int` narrowings in `read_tree_at()` in `tree.c` and `emit_path()` in `tree-diff.c`. Karlsson also corrected the failure mechanism: the tests die with "malformed mode in tree entry" before reaching the index because `update_tree_entry()` uses the wrapped length. Attilio Alessio agreed this is the better approach than Karlsson's alternative of rejecting names longer than `INT32_MAX`, posted v2 with the `size_t` parsing, the `builtin/grep.c` narrowing fix, and a note in `gitdatamodel(7)` that names longer than 4096 bytes are not portable, and Karlsson asked that a further version wait for other reviewers.

## In brief
- Kristoffer Haugsbakk posted a 12-patch series adding `-Z` to NUL-terminate commit records in the `git-rev-list` family, decoupled from diff NUL handling, with `git diff-tree --stdin` flushing after each diff.
- Patrick Steinhardt and Phillip Wood debated where `git history` should validate branches used by other worktrees: pre-flight checks versus validation when the ref transaction is prepared. *Long thread: 22 replies so far from 5 participants over 10 days; 3 messages that day.*
- Patrick Steinhardt posted v2 fixing `git pack-objects --exclude-promisor-objects-best-effort` to skip missing objects instead of hitting a `BUG()`; Junio C Hamano asked whether it duplicates another effort.
- Aniket Gupta posted v6 of the bundle-uri series so a clone reports an unresolvable relative URI and drops the bundle instead of dying. *Long thread: 20 replies so far from 4 participants over 28 days; 2 messages that day.*
- Tanga Joris fixed `find_header()` in `apply.c` so a `"diff --git"` line at the end of the input is rejected rather than skipped.
- Daniel Fox exports `GIT_WORK_TREE` to the `git repack` child of `git clone --dissociate` so the fsmonitor daemon watches the new work tree.
- Dimitry Andric reported the git-svn "Duplicate specification" warning on Debian and Ubuntu and proposed changing `'id|i=s'` to `'id=s'`.
