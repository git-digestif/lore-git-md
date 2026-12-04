# Git mailing list daily digest for 2026/11/30

## The day in brief

Junio C Hamano announced the Git v2.98.0-rc0 preview release for testing, and Johannes Schindelin released Git for Windows 2.56.1(2) with opt-in hardware-accelerated SHA-1. On the development side, Kristofer Karlsson posted a fix in `tree-walk.c` for over-long tree entry names that broke the t1600 expensive tests on 64-bit platforms after 53d5cfc3b8 switched tree buffer sizes to `size_t`.

## Notable threads

### Git v2.98.0-rc0 release candidate announcement

Junio C Hamano announced that the early preview release Git v2.98.0-rc0 is now available for testing at the usual places, with the `v2.98.0-rc0` tag pushed to the public repositories. The release comprises 610 non-merge commits since v2.56.0, contributed by 131 people, 71 of whom are new contributors welcomed to the development community.

### Git for Windows 2.56.1(2) with hardware-accelerated SHA-1

Johannes Schindelin announced Git for Windows 2.56.1(2). The headline feature is opt-in hardware-accelerated collision-detecting SHA-1: set `core.sha1dcBackend` to `accel` for the accelerated C implementation or `rust` for the Rust one, while the original implementation remains the default and `c` forces the safe-but-slow default. The release also ships Bash v5.3.20, a slightly optimized `git.exe` startup cost, an MSYS2 runtime based on Cygwin v3.6.12, and Git Credential Manager v3.1.0. Bug fixes include faster checkout of repositories with large numbers of symbolic links and a proper error message instead of a crash when `sh.exe` is hidden in sandboxes. SHA-256 checksums were provided for all installers, PortableGit, MinGit variants, and tar.bz2 archives.

### tree-walk fix for tree entry names overflowing an int

Kristofer Karlsson submitted a patch to `tree-walk.c` fixing the t1600 EXPENSIVE tests 13-15, which have failed on all 64-bit platforms since 53d5cfc3b8 switched tree buffer sizes to `size_t`: `decode_tree_entry()` stores a 2^32-2 byte entry name length in the `int` `pathlen` of `struct name_entry`, where it wraps to -2, so `update_tree_entry()` lands mid-name and fails to parse. The patch keeps the length in a `size_t` and rejects names longer than `INT_MAX` with "too long filename in tree entry", matching the limit read-cache already enforces for index entries, and updates `t/t1600-index.sh` to expect the new message. Karlsson noted that Harald independently arrived at the same fix and closed PR #2512 in favor of this submission.

## In brief

- Derrick Stolee posted a patch fixing delta-island mark propagation: `set_island_marks()` now reports whether an object gained bits, and `resolve_tree_islands()` uses a depth-priority queue to revisit trees whose marks change, with new tests covering shared subtrees across `--path-walk`, `--no-path-walk`, and bitmap modes.
- Alessio Attilio posted a four-patch series teaching the merge backend of `git rebase --interactive` to support `--whitespace=fix`, adding transformed-record matching to xdiff, whitespace repair in merge-ort, backend routing in `builtin/rebase.c`, and tests.
- Harald Nordgren posted v17 of the series letting shallow single-branch clones fetch only tracked branches: destinationless refmap entries no longer trigger tag following, `--prefetch` no longer drops an empty `--refmap` or `fetchRefmap`, and fetches without a refmap no longer copy unmapped refs. D. Ben Knoble separately discussed using a push refmap to rewrite refs when pushing the current branch plus notes. *Long thread: 91 replies so far from 7 participants over 73 days; 2 messages that day.*
- **git history patch review finds worktree-rebase gap**: Review of the `git history` patch refusing to rewrite branches used by other worktrees found `is_shared_symref()` misses branches another worktree's rebase or bisect will update. Phillip Wood suggested moving the check into `branch.c`; Aniket Gupta agreed this closes the gap in v3, alongside documentation rewording.

- D. Ben Knoble reviewed the submodule URL-resolution series, showing that resolving already-resolved URLs twice breaks the stale-URL warning (with superproject remote `a/b` and `.gitmodules` `../mod1`, the cached URL comes out as `a/mod1` instead of `../a/mod1`), and objected to forward-looking sentences in the commit messages.
