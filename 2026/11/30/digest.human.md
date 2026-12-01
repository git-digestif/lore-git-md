# Git mailing list daily digest for 2026/11/30

## Long threads

### fetch: limited-fetch and refmap handling in shallow clones

*Long thread: 91 replies so far from 7 participants over 73 days; 2 messages that day.*

Harald Nordgren posted v17 of the series that lets a shallow single-branch clone fetch only the branches local branches track, via `git remote add --limited-fetch`, `remote.<name>.fetchRefmap`, and `remote.<name>.fetchUpstreams`. Changes from v16: a refmap entry without a destination (e.g. `--refmap=refs/heads/main`) no longer makes the fetch follow tags, `--prefetch` no longer drops an empty `--refmap` or empty `fetchRefmap`, and a fetch for a remote without a refmap no longer copies unmapped refs. Earlier, Junio C Hamano had asked for tests covering destinationless refmap entries that triggered tag following without storing any ref; v17 addresses those cases.

### branch: --delete-integrated for squash- and rebase-merged branches

*Long thread: 78 replies so far from 8 participants over 63 days; 3 messages that day.*

The series adds `git branch --delete-integrated <pattern>`, which deletes branches whose changes landed upstream via squash or rebase merge even when their tips are unreachable, naming the upstream commit in the output. Today's discussion centered on design: D. Ben Knoble questioned printing "deleted..." messages before the deletion is carried out, and Harald Nordgren proposed unifying `--delete-merged` and `--delete-integrated` into one option, which Ben Knoble sketched as `--delete-integrated[=merged,squashed,rebased]` with comma-separated modifiers and `all` as an alias.

### doc: new detached HEAD state guide

*Long thread: 47 replies so far from 5 participants over 55 days; 1 message that day.*

Julia Evans's series adds `git help detached-head`, dual-purpose with the DETACHED HEAD section of `git-checkout.adoc`. D. Ben Knoble assessed the v7 series as possibly final, suggesting only minor tweaks: backtick-quoting `v1.3`, clarifying when "HEAD" is quoted in the docs, and mentioning that `git branch BRANCHNAME ID` (or `HEAD@{1}`) can make a detached commit findable again rather than garbage.

### repo: revision filtering for "git repo structure"

*Long thread: 21 replies so far from 5 participants over 68 days; 2 messages that day.*

Mark C. Chu-Carroll posted v9 of the patch letting `git repo structure` accept rev expressions to limit which objects are processed. Differences from v8: fixing command-line processing of `--` and non-revision rev args, and cleaning up `revs` resources on error before exit, addressing Junio C Hamano's earlier review points about `rev_input_given` and the leaked error path.

## The day in brief
Harald Nordgren posted v17 of the limited-fetch series and Mark C. Chu-Carroll posted v9 of the `repo structure` filtering patch, while Junio C Hamano announced Git v2.98.0-rc0 with 610 non-merge commits from 131 contributors. New patches also fixed over-long tree entry names in tree-walk and delta-islands marking, and a four-patch series brought `--whitespace=fix` to interactive rebase.

## Notable threads

### tree-walk: reject tree entries with over-long names
Kristofer Karlsson fixed t1600 EXPENSIVE tests 13-15, failing on 64-bit platforms since 53d5cfc3b8, by storing the name length in `decode_tree_entry()` as `size_t` and rejecting names longer than `INT_MAX` with "too long filename in tree entry". The bug: a 2^32-2 byte name wrapped to -2 in the `int` pathlen, making `update_tree_entry()` land mid-name and report "malformed mode in tree entry" instead of the expected path-too-long error.

### delta-islands: revisit trees with new delta marks
Derrick Stolee fixed delta-islands marking where trees and blobs revisited from different paths kept only their first delta marks because the SEEN flag blocked reprocessing. `set_island_marks()` now returns whether an object gained new bits, and a depth-priority queue requeues trees whose marks change, prioritizing shallower trees. Tests cover shared subtrees across commit orders and both `--path-walk` and `--no-path-walk` traversals.

### repo: configurable concern thresholds for "git repo structure"
Mark C. Chu-Carroll posted v6 of the degree-of-concern reporting series; patch 2/2 makes thresholds configurable via `repo.concern.*` config, where 0 disables reporting for a statistic and non-power-of-two values round to the nearest power of two. Earlier he agreed to review suggestions including `size_t` for concern values and renaming the subcommand to "git repo statistics" in a separate change.

## In brief
- Kaartic Sivaraam reviewed pack index v3 support, asking whether it would be enabled by default, suggesting renaming `last_matching_offset` to `first_differing_byte()`, and questioning the roughly 40-byte growth of `struct pack_idx_entry`.
- Toon Claes found that `is_shared_symref()` misses branches checked out in another worktree with an ongoing rebase or bisect; Aniket Gupta plans to close the gap in v3 of the `git history` worktree patch by moving `branch_used_elsewhere()` into `branch.c`.
- D. Ben Knoble flagged that re-resolving already-resolved submodule URLs in the status warning can break relative-URL matching, and objected to commit-message sentences referencing "the next patch".
- Phillip Wood's `sq_quote_buf_pretty()` rework drew discussion of tilde, brace, and sequence-expression quoting across shells; he conceded a leading `~` is dropped and plans to rework that handling.
- Alessio Attilio posted a four-patch series supporting `--whitespace=fix` with `--interactive` rebase by teaching the merge backend to compare whitespace-normalized records.
- Junio C Hamano announced Git v2.98.0-rc0, comprising 610 non-merge commits since v2.56.0 from 131 people, 71 of them new contributors.
- Justin Tobler posted a five-patch series removing global state from `git-multi-pack-index`, dropping top-level `--object-dir=` and `--[no-]progress` options.
