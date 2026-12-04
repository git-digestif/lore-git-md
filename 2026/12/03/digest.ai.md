# Git mailing list daily digest for 2026/12/03

## The day in brief

Patrick Steinhardt objected when a submitted patch series reproduced his own pack-objects work verbatim, and the submitter apologized after explaining an LLM had generated it. Patrick Steinhardt also continued review exchanges on the pluggable commit-graph series, answering design questions and accepting wording suggestions from Kaartic Sivaraam. D. Ben Knoble reported a bug in `git history squash` where a non-empty revision range is reported as empty.

## Notable threads

### pack-objects handling of missing objects when excluding promisor objects

This topic concerns `git pack-objects --exclude-promisor-objects-best-effort`, which partial clones use to repack local non-promisor objects that become reachable from promisor objects, keeping the promisor/non-promisor object partition intact. After Junio C Hamano flagged possibly duplicated efforts, Patrick Steinhardt proposed taking his patch in favor of Attilio Alessio's series, offering to take Alessio's comment and add Alessio as Co-authored-by. Patrick then objected that Alessio's patches and tests matched his own 1:1 down to the comments, saying that while he does not mind handing patches to someone else, submitting another contributor's work without attribution or a link back to the previous approach is not okay. Alessio apologized, explaining that he had used an LLM which reproduced Patrick's existing patch and tests verbatim without his realizing it, and asked that his own duplicated series be dropped completely.

### Pluggable commit graphs, part 1

*Long thread (root 2026/11/16/13-07-36): 20 replies so far from 4 participants over 18 days; 15 messages that day.*

Patrick Steinhardt's series refactors commit-graph writing so object database backends gain control over where commit graphs are read and written, with storage path derivation moving into the "files" backend. Today he answered Justin Tobler's questions on patch 5/7: a local non-split commit graph can serve as a chain base only because it must be renamed from `objects/info/commit-graph` to `objects/info/commit-graphs/*`, which he refuses to do in alternates; the geometric progression check stays in generic logic so `--size-multiple=` behaves the same across backends; and the intent is to make the commit-graph-chain format pluggable (the layer on-disk format stays fixed), motivated by GitLab's MVCC backend whose "manifest" would replace the chain format. Patrick also extended `test-tool read-graph` to expose which layers were loaded, deduplicating test logic across six files, and agreed to adapt the patch 1/7 test to assert layer coverage via `test-tool read-graph`. Kaartic Sivaraam reviewed patches 1/7 through 6/7, suggesting commit-message rewordings, test renames, and comment changes; Patrick accepted the patch 1/7 message rewording and test rename, agreed patch 2/7's comment was stale, declined to document canonicalization semantics in patch 3/7, proposed renaming the patch 4/7 function to "finalize", agreed to rephrase patch 5/7's merge/chain rules and wrap the loop in the split-flag check, and accepted the patch 6/7 commit-message suggestion.

### git-history-squash feedback

D. Ben Knoble reported first-use feedback on `git history squash`. He found that `git history squash origin..HEAD` incorrectly errors with "the revision range is empty" even though `git rev-list origin..HEAD` lists the commits, suspecting a bug in `resolve_squash_range()`; using the merge-base as the base instead squashes the commits into a commit with the expected parent. He also suggested that the editor's commit list show actual commit IDs instead of "commit message number <N>" (from `add_squash_message_header()`), so users can examine the exact commit directly from the message editor or another terminal.

### Makefile: let ccache cache objects built with the precompiled header

Harald Nordgren's patch enables ccache's `pch_defines` and `time_macros` sloppiness when building with the precompiled header, because since the header was introduced, ccache refuses to cache compilations using it and rebuilds nearly every object; on his machine a warm-cache `make clean && make -j8` drops from about 100 seconds to under 30. Phillip Wood reported testing the patch with gcc and seeing the same result, with the cache also used when switching branches and back, and asked whether `-fno-pch-timestamp` should also be added to address the Clang cache miss when switching branches. Harald Nordgren said he would take a look at the `-fno-pch-timestamp` point and thanked Phillip Wood for the review.

### test-lib: run EXPENSIVE tests one at a time

*Long thread (root 2026/11/19/07-40-31): 25 replies so far from 5 participants over 15 days; 2 messages that day.*

This patch serializes tests marked EXPENSIVE via a hard-link lock file in the test results directory, after memory-hungry tests in t1600, t4300, t4141 and t1007 were found to exhaust memory on 16GB CI runners when `prove --jobs` runs them concurrently. Patrick Steinhardt reviewed v5 and stated he is happy with the version, characterizing his comments on the verbose lock-ownership comment, the "Rarely" race-condition wording, and the "removing" phrasing as nits that can be ignored. Kaartic Sivaraam agreed to drop the verbose comment, replace "Rarely" with "In some scenarios" in the comment about two waiters running together after a holder is killed, and change "removing" to "removed" in the stale EXPENSIVE lock message.

## In brief

- Elvis Pranskevichus submitted a patch making `git diff` honor `--no-optional-locks` (and `GIT_OPTIONAL_LOCKS=0`) when refreshing the index, adding a `use_optional_locks()` guard in `refresh_index_quietly()` in `builtin/diff.c` plus a new test `t/t4075-diff-optional-locks.sh`.
- Toon Claes submitted v2 of "setup: use SHA-256 when experimental features are enabled", teaching `feature.experimental` to make SHA-256 the default object format for new repositories while keeping existing SHA-1 repositories on SHA-1.
- zibuyu submitted a patch to `unpack-trees` rejecting missing submodules early via `verify_submodules_available()`, checking each active gitlink has a local repository before unpacking files; Ben Knoble called the idea and tests solid and suggested expanding the commit message's opening sentence.
- Tanga Joris discussed user-initiated recovery for a stale `index.lock`, proposing the command check whether the PID file is older than `index.lock`, and noted `gc.pid` already stores the hostname next to the PID.
- Patrick Steinhardt reviewed the patches making `clone` and `fetch` reject a negative `--jobs`, suggesting `OPT_UNSIGNED()` with `UINT_MAX` as the "not given" sentinel instead of `OPT_CALLBACK()`, and said the changes overall looked good.
- Johannes Schindelin announced Git for Windows 2.98.0-rc0, shipping Git v2.98.0-rc0, faster-starting launchers, Windows AppContainer sandbox support for Git Bash and MSYS2 programs, and a fix so freshened loose objects are no longer marked writable.
- Patrick Steinhardt stated that the v4 patch making `fsck` report the actual number of objects in the "Checking connectivity" message is "close enough by now".
