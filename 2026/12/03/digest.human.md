# Git mailing list daily digest for 2026/12/03

## Long threads

### test-lib: serialize EXPENSIVE tests to avoid CI OOM

*Long thread: 25 replies so far from 5 participants over 15 days; 2 messages that day.*

The test suite has accumulated memory-hungry EXPENSIVE tests in `t1600`, `t4300`, `t4141` and the 5GB hash-object test in `t1007`; when `GIT_TEST_LONG` is set, `prove --jobs` runs several at once and the 16GB CI runners exhaust memory, with sanitizer jobs hanging in `t1007` until timeout. Kaartic Sivaraam's series makes `test-lib` run EXPENSIVE tests one at a time via a PID-holding hard-link lock in `TEST_RESULTS_DIR`. Earlier revisions added a `remove_expensive_lock_owned_by_` helper, moved lock messages to stderr, and added `t0000` subtests. Today Patrick Steinhardt reviewed v5, said he was happy with it, and offered only nits he said could be ignored; Kaartic Sivaraam replied agreeing to drop the verbose owner-check comment, replace "Rarely" with "In some scenarios", and change "removing" to "removed" in the stale-lock message.

### bundle-uri: do not die on unresolvable relative URIs

*Long thread: 21 replies so far from 4 participants over 29 days; 1 message that day.*

A bundle list can contain a relative URI that cannot be resolved, and one such entry used to make the entire clone die. Aniket Gupta's series makes the bundle code report the failure and let the clone carry on, resolving URIs with a new `relative_url_gently()` and dropping the offending bundle through a `drop_bundle()` helper; v6 also drops a bundle whose `uri` key has no value. Today Patrick Steinhardt suggested dropping the comment above the `drop_bundle()` helper in v6 3/3, arguing it documents the callsite rather than the code and would go stale if new callsites appear.

### Pluggable commit graphs, part 1

*Long thread: 20 replies so far from 4 participants over 18 days; 15 messages that day.*

Patrick Steinhardt's seven-patch series refactors commit-graph writing so object database backends control where commit graphs are read and written, moving storage path derivation into the "files" backend. Today he answered Justin Tobler's review questions: a local non-split commit graph can serve as a chain base only because it must be renamed into `objects/info/commit-graphs/`, which is refused for alternates; the geometric progression check stays in generic logic so `--size-multiple=` behaves the same across backends; and the commit-graph-chain format becomes pluggable while the on-disk layer format stays fixed. He also extended `test-tool read-graph` to report loaded layers, deduplicating test logic across six files. Kaartic Sivaraam approved the early patches with wording suggestions, and Patrick agreed to rephrase commit messages, rename the chain-validation function to "finalize", and mention the prompt lockfile rollback in patch 6/7.

## The day in brief
Patrick Steinhardt signed off on Kaartic Sivaraam's v5 EXPENSIVE-test serialization with only minor nits, while Attilio Alessio asked that his pack-objects series be dropped after an LLM reproduced Patrick Steinhardt's patch verbatim. Elvis Pranskevichus also sent a patch making `git diff` honor `--no-optional-locks` when refreshing the index.

## Notable threads

### pack-objects: handle missing objects when excluding promisor objects
In a partial clone, `git pack-objects --exclude-promisor-objects-best-effort` repacks local objects that become reachable from promisor objects, and the revision walk must not die on the missing trees of promisor commits. Today Patrick Steinhardt objected that Attilio Alessio's submitted patches and tests were identical 1:1 to his own, saying that resubmitting another contributor's work without attribution or a link back is not okay, and asked whether he could take the patch with a Co-authored-by. Attilio Alessio apologized, explained that an LLM had reproduced Patrick's patch verbatim without his realizing it, and asked that his series be dropped completely.

### diff: honor --no-optional-locks when refreshing the index
When `git diff` finds work-tree paths whose stat information changed but whose contents did not, it takes the index lock to write refreshed stat info, ignoring `--no-optional-locks` even though `git status` already honors it. Elvis Pranskevichus submitted a patch adding a `use_optional_locks()` guard in `refresh_index_quietly()` in `builtin/diff.c`, updating `Documentation/config/diff.adoc` and `Documentation/git.adoc`, and adding `t/t4075-diff-optional-locks.sh` covering both `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0`.

### git-history-squash feedback
D. Ben Knoble reported that `git history squash origin..HEAD` can wrongly error "the revision range is empty" even when `git rev-list origin..HEAD` lists commits, suspecting `resolve_squash_range()` miscounts; using the merge-base as the base works. He also suggested the squash message editor show actual commit IDs instead of "commit message number <N>" from `add_squash_message_header()` so users can inspect the exact commit.

## In brief
- Phillip Wood confirmed Harald Nordgren's ccache `pch_defines,time_macros` patch also hits the cache across branch switches with gcc, and suggested `-fno-pch-timestamp` for Clang, which records header mtimes in the precompiled header; Harald Nordgren will look into it.
- Toon Claes posted v2 teaching `feature.experimental` to default new repositories to SHA-256, with tests that re-initializing or cloning a SHA-1 repository keeps SHA-1.
- zibuyu's patch makes `unpack-trees` reject missing submodules early before unpacking files; Ben Knoble called the idea and tests solid and suggested expanding the log message's opening sentence.
- Patrick Steinhardt said the clone/fetch patches rejecting a negative `--jobs` look good, suggesting `OPT_UNSIGNED()` with a `UINT_MAX` sentinel as an alternative to `OPT_CALLBACK()`.
- Patrick Steinhardt reviewed Aniket Gupta's v4 fsck patch reporting the real parsed-object count in the connectivity message and called it "close enough by now".
- Toon Claes is happy to accept Patrick Steinhardt's reflog-expiration performance series as-is, suggesting only a typo fix in one commit message, which Patrick fixed locally.
- Johannes Schindelin announced Git for Windows 2.98.0-rc0, with faster-starting launchers, AppContainer sandbox support, and a fix for loose objects wrongly marked writable.
