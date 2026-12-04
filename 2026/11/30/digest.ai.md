# Git mailing list daily digest for 2026/11/30

## The day in brief

Junio C Hamano announced Git v2.98.0-rc0 for testing, and Johannes Schindelin announced Git for Windows 2.56.1(2) with opt-in hardware-accelerated SHA-1. On the patch front, Kristofer Karlsson fixed a tree-walk regression that has broken EXPENSIVE tests on 64-bit platforms, Alessio Attilio extended `--whitespace=fix` to the merge backend of rebase, and Harald Nordgren posted v17 of the shallow-repo limited-fetch series.

## Notable threads

### Git v2.98.0-rc0 release candidate

Junio C Hamano announced that the early preview release Git v2.98.0-rc0 is now available for testing at the usual places. It comprises 610 non-merge commits since v2.56.0, contributed by 131 people, 71 of whom are new contributors. The tarballs are on kernel.org's testing directory, and the `v2.98.0-rc0` tag is present in all the public repositories.

### Git for Windows 2.56.1(2)

Johannes Schindelin announced that Git for Windows 2.56.1(2) is available from gitforwindows.org. The headline feature is opt-in hardware-accelerated collision-detecting SHA-1: set `core.sha1dcBackend` to `accel` for the accelerated C implementation or `rust` for the Rust one, while the original implementation remains the default (`c` forces the safe-but-slow default). The release also ships Bash v5.3.20, a slightly optimized `git.exe` startup cost, the MSYS2 runtime based on Cygwin v3.6.12, and Git Credential Manager v3.1.0. Bug fixes include checkout of repositories with large numbers of symbolic links no longer taking an unexpectedly long time, and a proper error message instead of a crash when `sh.exe` is hidden in a sandbox. Hexadecimal checksums were provided for all artifacts, including the 64-bit and arm64 installers, PortableGit, MinGit variants, and tar.bz2 archives.

### tree-walk: reject tree entries whose name length overflows an int

Kristofer Karlsson submitted a patch to `tree-walk.c` diagnosing why the EXPENSIVE tests 13-15 in t1600 have been failing in CI on all 64-bit platforms since 53d5cfc3b8: `decode_tree_entry()` stores a 2^32-2 byte tree entry name length in the `int` pathlen of `struct name_entry`, where it wraps to -2, so `update_tree_entry()` lands in the middle of the name and fails to parse it. The patch keeps the name length in a `size_t` and rejects names longer than `INT_MAX` with "too long filename in tree entry", noting that read-cache already enforces the same limit for index entries and `index.maxPathLen` cannot be set higher. It also updates t/t1600-index.sh to expect the new message. Karlsson noted that Harald independently arrived at the same fix at the same time and closed PR #2512 in favor of this submission.

### rebase: support --whitespace=fix with the merge backend

Alessio Attilio posted a four-patch series so that `--whitespace=fix` works with `--interactive` and the merge backend, which the apply backend implements through `git apply` and therefore cannot combine with interactive rebases. Patch 1/4 adds an optional line transformation to xdiff's record preparation so merge matching uses transformed bytes while retaining original records for output. Patch 2/4 makes merge-ort use the path's whitespace rules to compare and repair changed lines in the merge result after a three-way merge, leaving lines inherited from "our" side untouched and treating files added by the replayed commit as having an empty base. Patch 3/4 routes `--whitespace=fix` to the merge strategy when the merge backend is selected, validates the whitespace action before backend selection, keeps other whitespace actions on the apply backend, and updates documentation and incompatibility tests. Patch 4/4 adds tests covering interactive replay, attribute rules, existing whitespace in the base, added files, end-of-file handling, and rejection of unsupported actions.

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread (root 2026/09/19/14-47-26): 91 replies so far from 7 participants over 73 days; 2 messages that day.*

Harald Nordgren posted v17 of the series that lets a shallow single-branch clone fetch only the branches that local branches track, through `remote.<name>.fetchUpstreams`, `remote.<name>.fetchRefmap`, and `git remote add --limited-fetch`. This revision changes that refmap entries without a destination (such as `--refmap=refs/heads/main`) no longer cause tag following, that `--prefetch` no longer drops an empty `--refmap` or `fetchRefmap`, and that a fetch for a remote without a refmap no longer copies unmapped refs. Earlier, the series had made `--refmap` apply to configured refspecs, added the `--limited-fetch` default for `git remote add` in shallow repositories, and addressed Junio C Hamano's concerns about tag auto-following and pruning semantics. D. Ben Knoble also discussed using a push refmap to specify how to rewrite refs when pushing the current branch plus his notes.

## In brief

- Toon Claes identified a gap in the `git history` worktree-safety patch: a branch that another worktree's `rebase --update-refs` will update is not detected, and Aniket Gupta plans to close it in v3 by moving `branch_used_elsewhere()` into `branch.c` around `register_checked_out_branch()`.
- D. Ben Knoble reviewed the submodule stale-URL warning series, spelling out concrete breakage from double-resolving already-resolved relative URLs and suggesting the gitmodules remote URL be computed from the raw `sub->url`.
- Kaartic Sivaraam reviewed the pack index v3 series, asking when it would be enabled by default and raising naming, type-consistency, and `struct pack_idx_entry` size concerns.
- Mark C. Chu-Carroll posted v9 of revision filtering for `git repo structure`, fixing command-line processing of `--` and non-revision arguments and cleaning up resources on error. *Long thread (root 2026/09/24/16-45-02): 21 replies so far from 5 participants over 68 days; 2 messages that day.*
- Adrian Ratiu posted v3 of the compatObjectFormat fixes, making `convert_commit_object()` copy unknown commit headers unchanged so both conversion paths produce the same compat object.
- Derrick Stolee fixed delta-island mark propagation so trees revisited from paths of different depths receive the union of delta marks, using a depth-priority queue in `resolve_tree_islands()`.
- Tuomas Ahola posted v5 of the series keeping `Documentation/Makefile` and `command-list.txt` in sync via a lint check over the manual-page variables.
- Mark C. Chu-Carroll posted v6 of degree-of-concern reporting for `git repo structure`, revamping the concern-stat structures and using `size_t` uniformly for concern values.
- Dominik Maier posted v3 of the config fix that skips continued lines when matching section headers, simplifying the guard in `skip_section_header()`.
- Christian Couder called the EXPENSIVE-test serialization patch good and offered optional hardening so a waiter does not delete a lock another waiter just took.
- Justin Tobler posted a five-patch series removing `the_repository` and global options state from `git multi-pack-index`, dropping the top-level `--object-dir=` and `--[no-]progress` options.
- Ben Knoble proposed unifying `--delete-merged` and `--delete-integrated` as `--delete-integrated[=merged,squashed,rebased]`, and D. Ben Knoble objected that the proposed message ordering would print "deleted" before the delete actually happens. *Long thread (root 2026/09/29/07-30-30): 78 replies so far from 8 participants over 63 days; 3 messages that day.*
