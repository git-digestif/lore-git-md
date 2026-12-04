# Git mailing list daily digest for 2026/12/03

## Long threads

### test-lib: run EXPENSIVE tests one at a time

*Long thread (root 2026/11/19/07-40-31): 25 replies so far from 5 participants over 15 days; 2 messages that day.*

This thread concerns the test suite's `test-lib.sh`, where `prove --jobs` can run several memory-hungry `EXPENSIVE` tests concurrently and exhaust memory on 16GB CI runners, with sanitizer jobs hanging in `t1007` until job timeout. Kaartic Sivaraam's series serializes `EXPENSIVE` tests via a PID-holding hard-link lock in `TEST_RESULTS_DIR`, with a `remove_expensive_lock_owned_by_` helper that checks the lock still names the expected owner before deleting it, lock messages sent to stderr as `#` comments, and `t0000` subtests for stale-lock takeover and mid-test exit release. Earlier, Patrick Steinhardt, Christian Couder, and Junio C Hamano reviewed the approach, with discussion of a residual race between re-reading the lock and removing it that the owner re-check only narrows. Today Patrick Steinhardt reviewed v5 and said he is happy with the version, offering only nits: the owner-check comment is verbose, the "Rarely" race-condition comment is courageous, and the stale-lock message should say "removed" rather than "removing". Kaartic Sivaraam agreed to drop the verbose comment, replace "Rarely" with "In some scenarios", and change "removing" to "removed".

### bundle-uri: do not die on unresolvable relative URIs

*Long thread (root 2026/11/05/15-28-39): 21 replies so far from 4 participants over 29 days; 1 message that day.*

This series changes the bundle-uri code so that a bundle list containing a relative URI that cannot be resolved is reported and the clone carries on, instead of the whole clone dying. Aniket Gupta's v6 adds `relative_url_gently()`, which returns NULL and records the failure reason instead of dying while `relative_url()` keeps dying for existing callers, names the original URL in the failure message, and updates `bundle_list_update()` to drop a bundle via a new `drop_bundle()` helper both when its URI cannot be resolved and when a `uri` key has no value, stopping list parsing; a server-advertised list still uses bundles before the bad entry while a `--bundle-uri` list is rejected as a whole. Earlier revisions addressed a redundant second "has no uri" error for server-advertised lists and review feedback on variable naming and map handling. Today Patrick Steinhardt suggested dropping the comment above the `drop_bundle()` helper in v6 3/3, arguing it documents the callsite rather than the code and would go stale if new callsites are added.

### Introduce pluggable commit graphs (pt.1)

*Long thread (root 2026/11/16/13-07-36): 20 replies so far from 4 participants over 18 days; 15 messages that day.*

This is the first half of Patrick Steinhardt's series making commit graphs pluggable so object database backends control where commit graphs are read from and written to, moving storage path derivation into the "files" backend. The v2 series refactors commit-graph writing interfaces, verifies every layer's trailer hash against the chain file, decides mergeable and chainable layers by depth counts rather than directory paths, and derives split-graph bookkeeping from the passed-in chain. Earlier, Justin Tobler reviewed several patches approvingly and asked questions about base-layer eligibility and where the geometric progression check belongs. Today Patrick Steinhardt confirmed that a local non-split commit graph can serve as a chain base only because it must be renamed into `objects/info/commit-graphs/`, which is refused for alternates; that the geometric progression check stays in generic logic so `--size-multiple=` behaves the same across backends; and that the commit-graph-chain format becomes pluggable while the on-disk layer format stays fixed. He also extended `test-tool read-graph` to report loaded layers, deduplicating test logic across six files, and agreed with Kaartic Sivaraam on rephrasing commit messages, renaming the chain-validation function to "finalize", and gating the new merge/chain loop on `COMMIT_GRAPH_WRITE_SPLIT`.

## The day in brief

Patrick Steinhardt said the v5 test-lib patch serializing `EXPENSIVE` tests is good to go with only wording nits, and Aniket Gupta's v6 bundle-uri series received a suggestion to drop a stale-prone comment. Elvis Pranskevichus submitted a patch making `git diff` honor `--no-optional-locks`, and Toon Claes posted v2 of making `feature.experimental` default new repositories to SHA-256.

## Notable threads

### pack-objects: handle missing objects when excluding promisor objects

This patch keeps the revision walk from dying when `git pack-objects --exclude-promisor-objects-best-effort` reaches missing trees of promisor commits below a fetched descendant of a local non-promisor commit in a partial clone. Today Patrick Steinhardt, noticing Junio C Hamano's earlier message about possibly duplicated efforts, asked Attilio Alessio whether he would be okay with Patrick taking Alessio's comment, adding him as Co-authored-by, and taking the patch in favor of Alessio's series; he also objected that the patches and tests were identical 1:1 to his own and that submitting another contributor's patches without attribution is not okay. Attilio Alessio apologized, explained that an LLM had reproduced Patrick's existing patch and tests verbatim without his realizing it, and asked that his series be dropped completely.

### diff: honor --no-optional-locks when refreshing the index

Elvis Pranskevichus submitted a patch to `builtin/diff.c` making `git diff` honor `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0` by skipping the opportunistic index lock and stat-refresh when work-tree contents match the index but stat information changed, matching the existing `git status` behavior from 27344d6a6c. The change adds a `use_optional_locks()` guard in `refresh_index_quietly()`, updates `Documentation/config/diff.adoc` and `Documentation/git.adoc`, and adds `t/t4075-diff-optional-locks.sh`.

### git-history-squash feedback

D. Ben Knoble reported first-time feedback on `git history squash`: running `git history squash origin..HEAD` can incorrectly error with "the revision range is empty" even when `git rev-list origin..HEAD` lists commits, while using the merge-base as the base works, so he suspects `resolve_squash_range()` is not counting right and thinks this is a bug. He also suggested the editor show actual commit IDs instead of "commit message number <N>" from `add_squash_message_header()` so users can examine the exact commit from the editor or another terminal.

### setup: use SHA-256 when experimental features are enabled

Toon Claes posted v2 of a patch teaching `feature.experimental` to select SHA-256 as the default object format for new repositories, still overridable by `init.defaultObjectFormat`, `GIT_DEFAULT_HASH`, or `--object-format=`, analogous to the reftable default from 793b14e1c8. The v2 is rebased onto a fix for hash-algorithm detection so re-running `git init` in an existing SHA-1 repository with the setting enabled keeps SHA-1, adds tests that re-initializing and cloning SHA-1 repositories with the setting enabled stay SHA-1, and fixes a "features.experimental" typo in a touched comment.

### unpack-trees: reject missing submodules early

Zibuyu submitted a patch to `unpack-trees.c` that checks each active gitlink scheduled for checkout has a local repository before unpacking files, fixing the case where a recursive clone lacks a submodule removed before the cloned tip and checking out an older commit with `--recurse-submodules` leaves worktree changes after failing. It uses the incoming `.gitmodules` mapping when it will replace the current one, keeps the old mapping for removing submodules from the previous checkout, advises retrying with `--no-recurse-submodules` then `git submodule update --init --recursive`, and adds tests for both gitdir layouts and a clone whose active pathspec excludes the missing submodules. Ben Knoble reviewed it, calling the idea and tests solid, suggesting the log message's opening sentence be expanded to clarify the failing scenario, and noting the Signed-off-by name might raise questions per the real-name guidance.

## In brief

- Phillip Wood tested Harald Nordgren's Makefile patch enabling ccache `pch_defines,time_macros` sloppiness for precompiled-header builds and confirmed the cache is also hit when switching branches and back; he suggested adding `-fno-pch-timestamp` for Clang, which Harald Nordgren said he would look at.
- **Stale index.lock recovery discussion**: Tanga Joris discussed user-initiated recovery for a stale `index.lock`, noting that when users manually remove the lock as instructed before Git 2.54, subsequent lock-taking processes run without PID files, proposing to detect this by comparing PID-file and lock ages, and noting `gc.pid` already stores the hostname next to the PID.

- Patrick Steinhardt reviewed Abhishek Agarwal's patches making `git clone` and `git fetch` reject a negative `--jobs` at parse time, suggested `OPT_UNSIGNED()` with a `UINT_MAX` sentinel as an alternative to `OPT_CALLBACK()`, and said the changes look good.
- Patrick Steinhardt reviewed Aniket Gupta's v4 fsck patch reporting the true parsed-object count in the "Checking connectivity" message and said the version is close enough.
- Toon Claes suggested fixing the "easiliy" typo in Patrick Steinhardt's reflog-expiration series and said he is happy to accept it as-is; Patrick Steinhardt fixed the typo locally without resending.
- Christian Sagstetter submitted a documentation patch clarifying that `ls-files --error-unmatch` errors when a `<file>` matches no path selected by the other options, rather than checking index membership.
- Johannes Schindelin announced Git for Windows 2.98.0-rc0, featuring Git v2.98.0-rc0, faster-starting launchers, AppContainer sandbox support for Git Bash and MSYS2 programs, and a fix for loose objects marked "freshen" being incorrectly marked writable.
