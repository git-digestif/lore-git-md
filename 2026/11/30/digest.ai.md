# Git mailing list daily digest for 2026/11/30

## Long threads

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread (root 2026/09/19/14-47-26): 91 replies so far from 7 participants over 73 days; 2 messages that day.*

Harald Nordgren posted v17 of the series addressing shallow single-branch clones, where `git remote add` sets up a wildcard `+refs/heads/*` refspec and the next fetch downloads every branch of the remote. The series separates what to fetch from where to store it: `remote.<name>.fetchRefmap` becomes the configured default for `--refmap`, `remote.<name>.fetchUpstreams` makes a refspec-less `git fetch <name>` also fetch the upstream branches that local branches track, `git remote add --limited-fetch` sets both instead of a wildcard fetch refspec, and `git remote add` defaults to `--limited-fetch` in a shallow repository. Today's v17 fixes three corners raised in earlier review: a refmap entry without a destination no longer triggers tag following, `--prefetch` no longer drops an empty `--refmap` or empty `fetchRefmap`, and a fetch for a remote without a refmap no longer copies unmapped refs. Previously, Junio C Hamano had questioned whether destinationless refmap entries should follow tags and requested tests for those cases.

### branch: let --delete-merged find squash-merged branches

*Long thread (root 2026/09/29/07-30-30): 78 replies so far from 8 participants over 63 days; 3 messages that day.*

The series adds `git branch --delete-integrated <pattern>`, which deletes branches whose changes landed upstream via squash or rebase merge even when their tips are not reachable, naming the upstream commit that contains all changes. Today's discussion turned to the option's shape: Harald Nordgren proposed dropping `--delete-integrated` as a separate option and asked whether the two should be unified now while there is still a chance, and Ben Knoble proposed a unified `--delete-integrated[=merged,squashed,rebased]` accepting comma-separated modifiers with `all` as an alias, possibly with later negative modifiers. D. Ben Knoble also questioned printing "deleted..." messages before the deletion is carried out, since an interrupted delete would report an operation that never happened. Earlier, v11 had extended `--dry-run` to `-d`/`-D` and made it name the unsupported operation in its error for non-deleting operations.

### doc: new detached HEAD state guide

*Long thread (root 2026/10/07/14-52-01): 47 replies so far from 5 participants over 55 days; 1 message that day.*

Julia Evans's series adds a `git help detached-head` guide for users who accidentally end up in detached HEAD state, dual-purpose with the DETACHED HEAD section of `git-checkout.adoc`. Today D. Ben Knoble assessed the series as looking good and possibly near its final version, suggesting only minor polish: backtick-quoting `v1.3` for parallelism, clarifying the rules for backtick-quoting "HEAD", and mentioning that `git branch BRANCHNAME ID` (or `HEAD@{1}`) can make a detached commit findable again rather than garbage-collected. Earlier, v7 had added the sentence about making experimental commits without being on a branch, and Junio C Hamano had asked for a fresh-eyes final pass.

### repo: revision filtering options for "repo structure"

*Long thread (root 2026/09/24/16-45-02): 21 replies so far from 5 participants over 68 days; 2 messages that day.*

Mark C. Chu-Carroll posted v9 of the patch adding `[<revs>...]` to `git repo structure`, limiting the objects processed to those reachable from the given revision expressions and defaulting to all objects reachable from a reference. The implementation uses `setup_revisions`, accepting a double ref-walk when revs are specified. Today's v9 changelog fixes command-line processing of `--` and non-revision rev args and cleans up `revs` resources on the error path via `release_revisions()`, addressing three points Junio C Hamano had raised earlier about losing `--` without `PARSE_OPT_KEEP_DASHDASH`, basing the decision on `revs.rev_input_given`, and the leaked error path.

## The day in brief

Harald Nordgren posted v17 of the limited-fetch series for shallow clones, fixing refmap corner cases around tag following and `--prefetch`. Mark C. Chu-Carroll posted v9 of revision filtering for `git repo structure` with argument-processing and cleanup fixes. Derrick Stolee fixed delta-islands marking so revisited trees union their delta marks, and Kristofer Karlsson fixed tree-walk to reject entry names longer than `INT_MAX`.

## Notable threads

### tree-walk: reject tree entries whose name length overflows an int

Kristofer Karlsson submitted a fix for the t1600 EXPENSIVE tests that have failed on all 64-bit platforms since 53d5cfc3b8: `decode_tree_entry()` stored the entry name length in an `int`, so a 2^32-2 byte name wrapped to -2 and the walk reported "malformed mode in tree entry" instead of the expected path-too-long error. The patch stores the length in a `size_t` and rejects names longer than `INT_MAX` with "too long filename in tree entry", matching the limit read-cache already enforces for index entries.

### delta-islands: revisit trees with new delta marks

Derrick Stolee fixed delta-islands marking where trees and blobs revisited from different paths with different delta marks kept only their first marks because the SEEN flag blocked reprocessing, propagating incomplete marks to recursively reachable objects. The fix makes `set_island_marks()` report whether an object gained new bits and requeues trees whose marks change using a depth-priority queue that prioritizes shallower trees. New tests in t/t5320 cover shared subtrees across commit orders, `--path-walk` and `--no-path-walk`, and bitmap modes; performance measurements on several repositories showed no significant change.

### repo: make concern thresholds configurable

Mark C. Chu-Carroll posted v6 of the series adding degree-of-concern reporting to `git repo structure`, which shows a star count in table mode or `concern_level` fields in lines/nul output. Patch 2/2 makes the thresholds configurable via `repo.concern.*` settings, where 0 disables concern reporting for a statistic and non-power-of-two values are rounded to the nearest power of two. Earlier in the day he agreed to review suggestions including `size_t` for concern values and `git_config_size_t` for reading thresholds.

### history: refuse to rewrite branches used by other worktrees

The patch makes `git history` refuse to rewrite local branches that contain the target commit and are checked out in another worktree, matching `git branch -f` and `git rebase --update-refs`. Today Toon Claes identified a gap: `is_shared_symref()` misses a branch checked out in another worktree that has an ongoing rebase or bisect there, so `git history drop --update-refs=head` moves the branch and the other worktree's rebase later fails. Aniket Gupta confirmed the reproducer and plans to close the gap in v3 by moving a `branch_used_elsewhere()` helper into `branch.c`, which already tracks checkout, rebase, bisect, and `--update-refs` state. Phillip Wood suggested splitting the documentation by worktree; Aniket Gupta plans to group the reasons by what is happening to the branch instead.

### submodule: make URL resolution repository-aware

The v4 series makes `git status` warn when a submodule's URL in `.git/config` is out of sync with `.gitmodules`, suggesting `git submodule sync`, and suppresses the warning for custom remote URLs. Today D. Ben Knoble noted he had "mentioned the double-resolution in passing before" and thanked Junio C Hamano for making the issues explicit. Junio's quoted analysis details two breakage scenarios from re-resolving relative URLs: cached `a/mod1` fails to match `../a/mod1` when `remote.origin.url = a/b`, and double re-resolution of `../a/mod1` yields `../../a/a/mod1`, wrongly suppressing the warning. He suggested computing the gitmodules URL from raw `sub->url` without re-running `relative_url()` on the config URL, with a "huge grain of salt."

## In brief

- Kaartic Sivaraam reviewed pack index v3 support, asking whether it would be enabled by default, suggesting renames such as `first_differing_byte()`, uint64_t casts for offset arithmetic, and questioning the roughly 40-byte growth of `struct pack_idx_entry`.
- Phillip Wood's `sq_quote_buf_pretty()` rework conceded a lost leading `~` and agreed to handle `{1..5}` sequence expressions, `^` for zsh's EXTENDED_GLOB, and empty-quote pairs around potentially empty segments.
- Alessio Attilio posted a 4-patch series supporting `--whitespace=fix` with `--interactive` rebase by teaching merge-ort to compare whitespace-normalized records and fix only lines introduced by replay.
- Adrian Ratiu reposted v3 of compatObjectFormat fixes, including rejecting `compatObjectFormat == objectFormat`, dying in `rev-parse --output-object-format` when an object cannot be mapped, and copying unknown commit headers unchanged.
- Christian Couder said the v4 EXPENSIVE-test serialization patch looks good and could soon unblock CI, suggesting optional hardening: an ownership-checking lock-removal helper and stderr messages naming the holder's PID.
- Mark C. Chu-Carroll posted v6 1/2 adding `--[no-]concern` to `git repo structure`, computing concern levels from base-2 logarithms against thresholds one standard deviation above the sample mean.
- Tuomas Ahola posted v5 keeping `Documentation/Makefile` and `command-list.txt` in sync, adding `gitformat-loose(5)` and `gitpacking(7)` to the command list and extending `lint-manpages.sh` to check guides, with a typo fix changing "gittutorial" to "gittutorial-2".
