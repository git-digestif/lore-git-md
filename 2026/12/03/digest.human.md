# Git mailing list daily digest for 2026/12/03

## The day in brief

Patrick Steinhardt's pluggable commit-graph series drew review from Kaartic Sivaraam, while Steinhardt answered Justin Tobler's earlier design questions and accepted wording fixes. Elvis Pranskevichus sent a patch making `git diff` honor `--no-optional-locks` when refreshing the index. An attribution dispute arose over a pack-objects series that reproduced Steinhardt's existing patches verbatim.

## Notable threads

### pack-objects: handle missing objects when excluding promisor objects

This work concerns partial clones, where Git maintains promisor objects (received from a promisor remote, possibly not fully connected) and non-promisor objects, and `git pack-objects --exclude-promisor-objects-best-effort` repacks local objects that become reachable from promisor objects so the promisor property stays contagious. Today, Patrick Steinhardt, noticing Junio C Hamano's earlier message about possibly duplicated efforts, proposed taking Attilio Alessio's comment himself, adding Alessio as Co-authored-by, and taking his own patch in favor of Alessio's series. Steinhardt then objected that Alessio's patches and tests matched his own 1:1 down to the comments, saying that while he does not mind handing patches to someone else, submitting another contributor's work without attribution or a link back is not okay. Alessio apologized, explaining that he had used an LLM which reproduced Steinhardt's existing patch and tests verbatim without his realizing it, and asked that his own patch series be dropped completely.

### Pluggable commit graphs (pt. 1)

*Long thread: 20 replies so far from 4 participants over 18 days; 15 messages that day.*

This seven-patch v2 series refactors commit-graph writing interfaces so object database backends gain control over where commit graphs are read from and written to, moving storage path derivation into the "files" backend. Earlier, Justin Tobler had reviewed patches 1, 2, and 5, finding them good but questioning the wording of patch 5/7. Today, Steinhardt answered Tobler's questions: a local non-split commit graph can serve as a chain base only because it must be renamed from `objects/info/commit-graph` to `objects/info/commit-graphs/*`, which he refuses to do in alternates; the geometric progression check stays in generic logic so `--size-multiple=` behaves the same across backends; and the intent is to make the commit-graph-chain format pluggable (the layer on-disk format stays fixed), motivated by GitLab's MVCC backend whose "manifest" would replace the chain format. Steinhardt also extended `test-tool read-graph` to expose which layers were loaded, deduplicating test logic across six files. Kaartic Sivaraam reviewed patches 1 through 6 with rewording and renaming suggestions; Steinhardt accepted the patch 1/7 commit-message rewording and test rename, agreed patch 2/7's comment was stale, declined to document canonicalization semantics in patch 3/7, proposed "finalize" naming for patch 4/7, accepted patch 6/7's commit-message suggestion, and agreed to patch 5/7's rephrased merge/chain rules.

### diff: honor --no-optional-locks when refreshing the index

When `git diff` compares the work tree with the index and finds paths whose stat information changed but whose contents did not, it takes the index lock to write refreshed stat information back, ignoring `--no-optional-locks` even though `git status` skips this opportunistic write. Today, Elvis Pranskevichus submitted a patch fixing this by adding a `use_optional_locks()` guard in `refresh_index_quietly()` in `builtin/diff.c`, plus a new test `t/t4075-diff-optional-locks.sh` verifying that both `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0` prevent the index refresh.

## In brief

- Harald Nordgren's Makefile patch enables ccache `pch_defines,time_macros` sloppiness for precompiled-header builds; Phillip Wood confirmed the cache is now reused across branch switches with gcc and asked whether `-fno-pch-timestamp` should also be added for Clang, which Nordgren said he would look into.
- Kaartic Sivaraam's v5 of serializing EXPENSIVE tests via a lock file drew Patrick Steinhardt's review that he is happy with the version; Sivaraam agreed to drop a verbose comment, reword "Rarely" to "In some scenarios", and change "removing" to "removed". *Long thread: 25 replies so far from 5 participants over 15 days; 2 messages that day.*
- D. Ben Knoble reported that `git history squash origin..HEAD` wrongly errors "the revision range is empty" even though `git rev-list` lists commits, suspecting `resolve_squash_range()`, and suggested the editor show actual commit IDs instead of "commit message number <N>".
- Tanga Joris discussed user-initiated recovery for a stale `index.lock`, noting that processes which take the lock after a manual removal run without writing a PID file; he proposed checking whether the PID file is older than `index.lock` and noted `gc.pid` already stores the hostname.
- Toon Claes submitted v2 teaching `feature.experimental` to default new repositories to SHA-256, rebased so re-initializing or cloning an existing SHA-1 repository keeps SHA-1.
- zibuyu submitted a patch making `unpack-trees` reject missing submodules early via `verify_submodules_available()`; Ben Knoble called the idea and tests solid and suggested expanding the commit message's opening sentence.
- Patrick Steinhardt reviewed Abhishek Agarwal's patches rejecting a negative `--jobs` in clone and fetch, saying the changes looked good and suggesting `OPT_UNSIGNED()` with `UINT_MAX` as an alternative "not given" sentinel.
- Patrick Steinhardt called Aniket Gupta's v4 fsck patch reporting the parsed object count in the connectivity message "close enough by now".
