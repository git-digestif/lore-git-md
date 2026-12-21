# Git mailing list daily digest for 2026/12/18

## The day in brief

Junio C Hamano marked two topics ready for `next`: the pack-objects fix for missing objects when excluding promisor objects and first half of the pluggable commit-graph series, and said he would mark a `git log -m --follow=merges` fix ready unless others object. Discussion of a proposed AGENTS.md file to discourage blind AI-agent use drew broad input, while the inline conditional config proposal was dropped by its author after parser bugs were identified.

## Notable threads

### AGENTS.md guardrails for AI agents
Patrick Steinhardt proposed adding an AGENTS.md file to the repository to strongly discourage blind use of AI agents, responding to a rise in obviously AI-generated patches that are cheap to produce but costly to review. Junio C Hamano suggested making explicit that the file's presence discourages rather than encourages such systems, and rewording an instruction to "You should also tell the user"; Patrick Steinhardt agreed to both and said he would wait before sending a new version. Toon Claes listed the many tools that read AGENTS.md, noted Claude Code is missing from agents.md, and raised that the SubmittingPatches phrase "things that can be improved" might contradict the new guardrails; Junio C Hamano agreed it was a "very good point" and proposed rewording it to "checking your patch submission you prepared yourself for obvious mistakes". Theodore Tso shared concrete instructions he gives his agents for sane commit messages, which he expects to end up in his projects' AGENTS.md.

### inline conditional config values

Alessio Attilio proposed letting `includeIf` assign a fully qualified variable inline at the condition's position in the config stream, keeping project identity rules inside gitconfig itself. Ben Knoble suggested dropping the `config` keyword for direct `key = value` syntax, and Matt Hunter proposed an alternative `[if "<condition>"]` block syntax. Junio C Hamano criticized the commit message as misleading and identified two parser bugs: quoted subsection names containing `=` retain literal quote characters, and subsections with an odd number of literal quotes are rejected as unbalanced. Alessio Attilio confirmed those bugs and reported that valueless `true` works only for plain keys, conceded the commit message blurred motivation with mechanism, dropped the `includeIf.<condition>.config` approach, and is happy to drop the topic and stick with `includeIf.<condition>.path` unless someone sees a stronger use case.

### pack-objects handling missing objects when excluding promisor objects
This v4 patch fixes `git pack-objects --exclude-promisor-objects-best-effort`, which `git index-pack` runs when indexing a packfile from a promisor remote, so the revision walk no longer dies when it reaches missing trees of promisor commits below the shallow boundary in a partial clone. Kaartic Sivaraam said the v4 changes look good to him, and Junio C Hamano marked the topic as ready for `next`.

### pluggable commit graphs (pt.1)

*Long thread (root 2026/11/16/13-07-36): 31 replies so far from 4 participants over 33 days; 1 message that day.*

Patrick Steinhardt's v4 nine-patch series refactors existing interfaces for writing commit graphs as the first half of making commit graphs pluggable, including deduplicating `graph_read_expect()` across test files, extending `test-tool read-graph` to report loaded layers, and deriving split-graph bookkeeping from the passed-in chain. Earlier, Kaartic Sivaraam and Justin Tobler reviewed the patches and Patrick Steinhardt accepted rewordings and test changes; Justin Tobler said the v4 range-diff looks good to him. Junio C Hamano marked the topic for `next`.

### log -m --follow=merges losing later-parent history
Miklos Vajna posted v2 of a fix for `git log -m --follow=merges` losing the history of later parents in the diamond rename case: the parent loop in `log_tree_diff()` did not restore the followed path between parents, so the second parent was diffed with the already-renamed path. The v2 patch saves the merge's path before the parent loop and restores it before diffing each parent, and moves the pathspec equality check into `set_pathspec_to_single_path()`. Miklos Vajna also confirmed he can reproduce a related `--remerge-diff` issue and will look into it separately. Junio C Hamano said he will mark the topic as ready for `next` unless others object.

## In brief
- Junio C Hamano reviewed v4 of the worktree-repair series, objecting to automatic repair of swapped worktree directories and identifying a flaw in `get_worktree_id()` that does not reject `.` or `..` as the extracted worktree ID.
- Patrick Lühne posted v2 of a two-patch series making `git commit-graph write --split` fail cleanly instead of writing wrong parent edges when merging layers with a missing commit, replacing `BUG()` with `die()` and rejecting stale cached parent positions.
- Brett Wilson's patch fixes sparse-index dir/file conflicts in `diff-lib` by processing the file as a deletion and the sparse directory as an addition; Junio C Hamano validated the approach and queued the patch.
- Sam Reis submitted a patch making `upload-pack` acknowledge `wait-for-done` requests even with no `have` lines, fixing `git fetch --negotiate-only` dying with "expected 'acknowledgments', received 'packfile'".
- Federico Boccaccio reported design problems including commits not recording their originating branch; Junio C Hamano explained Git has no such concept, and Patrick Steinhardt characterized the proposal as obviously AI-generated and unlikely to gain traction.
- Junio C Hamano analyzed why the `--follow=merges` history loss occurs only with `-m` and suggested checking pathspec equality before re-parsing.
- Orgad Shaneh acknowledged sending v4/v5 of the fetch `--prune-tags` documentation before review concluded; Patrick Steinhardt said the series is good enough as-is.
- Patrick Steinhardt posted v3 of the seven-patch packfile lifecycle series; Junio C Hamano reviewed it and asked whether to mark the topic ready for `next`. *Long thread (root 2026/11/20/12-02-27): 37 replies so far from 4 participants over 29 days; 2 messages that day.*
- unlinkedbyte posted v2 fixing `credential-cache` returning expired credentials after suspend/resume by skipping expired entries in `lookup_credential()`; he later gave his real name as Pol Acedo Montagut.
- Mark C. Chu-Carroll posted v11 of the `repo structure` filtering patch, fixing a bug where objects named in negative filter queries were counted. *Long thread (root 2026/09/24/16-45-02): 26 replies so far from 5 participants over 86 days; 1 message that day.*
- Harald Nordgren posted v2 of the series rejecting invalid branch names in `git remote add -t`, `set-branches`, and `add -m`.
- Harald Nordgren posted v2 fixing `git history squash origin/main..HEAD` failing after the base moved on, by keeping descendants of the merge base.
