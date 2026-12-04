# Git mailing list daily digest for 2026/12/01

## The day in brief

A portability cause is being pinned down for the 2.98.0-rc0 build failure on NonStop x86, where the precompiled-header step rejects `tools/precompiled.h`. Kaartic Sivaraam posted v5 of the patch that serializes EXPENSIVE tests in the test suite to stop CI out-of-memory hangs, and Kristofer Karlsson's tree-walk fix for over-long tree entry names drew a suggestion to check against `INT32_MAX` for identical behavior on all platforms.

## Notable threads

### NonStop x86 build failure in 2.98.0-rc0 precompiled header

Randall Becker reported that building 2.98.0-rc0 on NonStop x86 fails immediately: the c99 compiler rejects `tools/precompiled.h` with "Invalid input file extension" when the Makefile builds the `tools/precompiled.h.gch` precompiled-header target. Todd Zullinger suggested the failure may be the issue introduced by commit 8d3a673147 ("Makefile: precompile git-compat-util.h"), which hard-coded the `.gch` suffix for precompiled headers, and proposed confirming by changing the suffix to `.pch` or defining `NO_PRECOMPILED_HEADER` to skip the optimization.

### Serializing EXPENSIVE tests in test-lib to avoid CI OOM hangs

*Long thread: 23 replies so far from 5 participants over 13 days; 11 messages that day.*

The test suite has accumulated several EXPENSIVE tests that need multiple gigabytes of memory (in `t1600`, `t4300`, `t4141`, and the 5GB filtered hash-object test in `t1007`), and when `GIT_TEST_LONG` is set, `prove --jobs` runs them concurrently, exhausting memory on 16GB CI runners and hanging sanitizer jobs until they hit the job timeout. Kaartic Sivaraam posted [PATCH v5] "test-lib: run EXPENSIVE tests one at a time", which serializes EXPENSIVE tests through a hard-link lock file in `TEST_RESULTS_DIR` recording the owner's PID; v5 squashes the earlier test patch into the main one, introduces a `remove_expensive_lock_owned_by_` helper that re-checks the lock owner before removing a stale lock, sends lock messages to stderr as `#` comments, and links CI runs reported as passing. Patrick Steinhardt's review nits were addressed along the way, including a comment acknowledging that the owner re-check narrows but does not fully fix the stale-lock race.

### tree-walk: reject tree entries whose name length overflows an int

Kristofer Karlsson's patch fixes EXPENSIVE tests 13-15 in `t1600` failing since commit 53d5cfc3b8: a tree entry name of 2^32-2 bytes wraps the `int` pathlen in `struct name_entry` to -2, so `update_tree_entry()` lands in the middle of the name and reports "malformed mode in tree entry" instead of the expected over-long-path error. The patch changes `len` to `size_t` in `decode_tree_entry()` and rejects names longer than `INT_MAX`. Patrick Steinhardt endorsed the approach but suggested checking against `INT32_MAX` so behavior is identical on all platforms; Karlsson agreed, accepting `INT32_MAX` as a safe limit that is never larger than `INT_MAX` on any supported platform, and said he will use it in a v2 reroll.

## In brief

- Patrick Steinhardt approved the promisor-remote fix that stops `git ls-remote` run outside a repository from crashing when replying to a server's promisor-remote advertisement, confirming both new tests fail without the changes.
- Nicolas Riebesel confirmed on git 2.56.0 that with fsmonitor on Linux, edits in subdirectories of a renamed directory are reported under the old path and missed from `git status`; the root cause is `register_inotify()` hitting the `EEXIST` early return in `add_watch()`, leaving watch descriptors with their old paths, and setting `core.fsmonitor=false` is the only workaround he is aware of.
- Review of the patch making `git history` refuse to rewrite branches used by other worktrees continued: Phillip Wood argued the check must run before rewriting so the user is not sent into an editor first, and Aniket Gupta answered Patrick Steinhardt's concerns point by point, planning a v3 that also covers `--update-refs`.
- Toon Claes posted a patch teaching `feature.experimental` to default new repositories to the SHA-256 object format alongside reftable, still overridable via `init.defaultObjectFormat`, `GIT_DEFAULT_HASH`, or `--object-format=`; Patrick Steinhardt and brian m. carlson both found it good.
- Phillip Wood clarified that `git branch` prints "* (no branch, rebasing topic)" for HEAD and "+ topic" for the branch entry, so keeping the "+" makes sense; he agreed the first three patches of the worktree series look fine and that dropping patches 4 and 5 makes sense. *Long thread: 44 replies so far from 8 participants over 42 days; 2 messages that day.*
- **Aniket Gupta plans v6 bundle-uri update**: He will add a range-diff against v5 and proposed dropping bundles for both unparseable URIs and missing values in v6.

- Aniket Gupta posted [PATCH v3] making `add_patterns_from_buffer()` skip CRLF-empty and space-only lines in pattern files, which otherwise become zero-length patterns that make `git check-ignore foo/` report the directory as ignored; Patrick Steinhardt judged the change obviously good and suggested clarifying `gitignore(5)`.
