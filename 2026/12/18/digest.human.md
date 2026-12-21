# Git mailing list daily digest for 2026/12/18

## The day in brief

Junio C Hamano marked two topics ready for `next`: the `pack-objects` fix for missing objects when excluding promisor objects, and the first half of the pluggable commit-graph refactoring. A v2 of the `git log -m --follow=merges` history-loss fix also arrived, with Junio signaling he will mark it ready for `next` unless others object.

## Notable threads

### pack-objects: handle missing objects when excluding promisor objects

This patch touches `pack-objects` in the partial-clone machinery. In a partial clone, Git maintains two object sets: promisor objects received from a promisor remote, which may not be fully connected, and non-promisor objects, and the "promisor" property is contagious. When `git index-pack` indexes a pack from a promisor remote whose objects reference non-promisor objects, it runs `git pack-objects --exclude-promisor-objects-best-effort` to repack the reachable local objects into a new promisor pack; the revision walk in that best-effort mode must not die when it reaches the missing trees of promisor commits below the former shallow boundary. Today Kaartic Sivaraam said the v4 changes look good to him, and Junio C Hamano marked the topic as ready for `next`.

### Introduce pluggable commit graphs (pt.1)

*Long thread: 31 replies so far from 4 participants over 33 days; 1 message that day.*

Patrick Steinhardt's nine-patch v4 series refactors the existing interfaces for writing commit graphs in `commit-graph.c` and the test helpers, as the first half of making commit graphs pluggable; the split is somewhat arbitrary but the simplifications stand on their own. Earlier revisions had reworked chain verification to check each layer's trailer hash against the chain file immediately on load, renamed `commit_graph_validate_chain()` to `commit_graph_finalize_chain()`, deduplicated `graph_read_expect()` across t4216, t5318, t5324 and t5328, and extended `test-tool read-graph` to report loaded layers. Kaartic Sivaraam and Justin Tobler had already reviewed the v4 changes as good. Today Junio C Hamano marked the topic for `next`.

### log: fix -m --follow=merges losing the history of later parents

Miklos Vajna posted v2 of a fix to `log-tree.c`. With `git log -m --follow=merges`, a merge is diffed against each parent with rename following, but the parent loop in `log_tree_diff()` did not restore the followed path between parents: after the diff against the first parent found a rename, the second parent was diffed against the already-renamed path, and the path recorded for each parent started from that updated path, losing history on the second parent's side. The patch saves the merge's path before the parent loop and restores it before diffing each parent and after the loop, and moves the pathspec equality check into `set_pathspec_to_single_path()`. Vajna also confirmed he can reproduce a related `--remerge-diff` issue that loses a parent's history, which he will look into separately. Junio C Hamano stated he will mark the topic as ready for `next` unless others object.

## In brief

- Junio C Hamano reviewed v4 of the worktree-repair series and identified a flaw in the backward scan of `get_worktree_id()` that does not reject `.` or `..` as an extracted worktree ID, plus a misleading new error message when a linked worktree of another repository is passed to `git worktree repair`.
- Alessio Attilio dropped the inline `includeIf` conditional-values proposal after confirming the parser bugs Junio C Hamano found and agreeing that a block syntax would relax Git's config syntax and break older Git versions and third-party parsers.
- Patrick Steinhardt agreed to make AGENTS.md explicitly discourage blind AI-agent use, while Toon Claes surveyed agent-tool support for the file and Theodore Tso shared commit-message guidance for agents.
- Junio C Hamano endorsed Brett Wilson's diff-lib fix that processes a tree file versus a sparse-index directory as a deletion plus addition, and queued the patch.
- Patrick Lühne posted v2 of the commit-graph series making `git commit-graph write --split` fail cleanly instead of writing wrong parent edges when merging layers with a missing commit.
- Mark C. Chu-Carroll posted v11 of the `git repo structure` revision-filtering patch, fixing a bug where objects named in negative filter queries were being counted. *Long thread: 26 replies so far from 5 participants over 86 days; 1 message that day.*
- Patrick Steinhardt said Orgad Shaneh's v5 series documenting that `--prune-tags` needs `--force` to update tags is good enough as-is.
- Sam Reis submitted a patch making `upload-pack` acknowledge `wait-for-done` requests even with no `have` lines, fixing a `git fetch --negotiate-only` failure when negotiation runs out of commits to offer.
