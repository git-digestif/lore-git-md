## The period in brief

The week of 2026/12/07 through 2026/12/13 saw seven active days of heavy, eventful traffic on the Git mailing list. The most consequential threads centered on SHA-1/SHA-256 interoperability with pack index v3, where review surfaced serious correctness concerns; a seven-patch hardening of `git repack --drop-filtered` for partial clones; and a pair of reftable robustness fixes addressing fsync gaps and silent error swallowing that could lead to data loss. A heated debate over where `--remove-worktrees` belongs in the branch-deletion series and a security fix for `git fast-import` also drew significant attention.

## Key developments

### SHA-1/SHA-256 interoperability: pack index v3
*Long thread: 22 replies so far from 6 participants over 46 days.*

Junio C Hamano's review of the 13-patch pack index v3 series found that `nth_packed_object_id()` indexes the v3 full-OID table by sorted position while the table is in pack order, causing `fsck --full` and `cat-file --batch-all-objects` to read wrong object IDs; `get_pack_fanout()` still assumes v2 layout for v3 packs, breaking `git multi-pack-index write`; and `pack-redundant.c` computes v2 offsets that land past v3 table ends. Patrick Steinhardt proposed splitting the series into ODB-layer and pack-index parts and suggested operating on `struct loose_object_map` directly with an enum for the new flag.

### repack: harden --drop-filtered and support --filter=blob:none

Ravi Mistry's seven-patch series hardens `git repack --drop-filtered` against data loss in partial clones and adds `--filter=blob:none` to evict previously fetched promisor blobs. Junio C Hamano reviewed patches 1/7 and 2/7, calling the incompatible-options list "very well reasoned" but noting patch 1 "still feels a bit brittle"; Mistry explained that non-promisor index blobs are protected via `--indexed-objects` but older packed local blobs are lost, and committed to v2 changes. v2 was posted on 2026/12/11 with changes to patches 1 and 4.

### reftable: fsync ordering and ref-read error propagation

Aman Ganapathy posted two related safety fixes for the reftable backend. The first moves the footer write before the flush callback in `reftable_writer_close()`, closing an fsync gap where a crash could leave a table without its footer while `tables.list` references it, causing Git to act as if no refs existed and `git gc --prune=now` to delete every object. The second is a five-patch series making revision and reachable code die on unreadable refs instead of silently ignoring errors, so `git rev-list --all` and `git prune` no longer print nothing and exit 0 on a corrupt table.

### branch: --delete-integrated and --remove-worktrees
*Long thread: 84 replies so far from 8 participants over 73 days.*

Harald Nordgren's series extends `git branch` deletion with `--delete-integrated <pattern>` for branches merged via squash or rebase, and `--remove-worktrees` to delete linked worktrees holding merged branches. Junio C Hamano agreed the worktree removal is useful but objected to the flag living on `git branch`, arguing the reverse of `git worktree add -b` belongs in `git worktree`; Nordgren conceded the UI points but countered that a `git worktree --delete-integrated` would still leave users running `git branch --delete-integrated` afterward.

### fast-import: disallow allow-unsafe-features from the input stream

Jeff King submitted a patch explicitly rejecting `option git allow-unsafe-features` in the fast-import input stream, which is untrusted, while keeping the command-line override available. The option was previously accepted from the stream but silently did nothing; the patch adds a `check_unsafe_option()` call and a test verifying rejection with "forbidden in input". King noted he had sent it to the security list and that it is not urgent.

### update-ref --batch-updates segfault on locked HEAD branch

Ivan Tung reported that `git update-ref --stdin --batch-updates` segfaults (exit 139) when HEAD's branch is locked but `HEAD.lock` is absent, because the rejected update's `backend_data` stays NULL and the split HEAD update dereferences a NULL `parent_lock` in `lock_ref_for_update()`. Without `--batch-updates` the same input fails cleanly; the bug reproduces on git 2.56.0, and the same code is unchanged in v2.56.1, v2.98.0-rc1, and master, so those are likely affected too. Tung suggested rejecting the split update when its parent was rejected or checking `parent_lock` for NULL.

### rebase: --whitespace=fix with the merge backend

This four-patch series teaches the merge backend of `git rebase --interactive` to apply `--whitespace=fix` by comparing whitespace-normalized records in xdiff and merge-ort. Junio C Hamano flagged that the xdiff `line_transform` callback's memory ownership needs documenting, that hashing transformed lines mismatches when `XDF_WHITESPACE_FLAGS` is set, and that `line_transform` is silently lost on fallback sub-diffs; he also found the merge-ort fix can revert intentional deletions and that the routing patch breaks `git rebase --apply --whitespace=strip`.

### sideband: sanitize split lines as a whole

Jim's patch fixes `demultiplex_sideband()` so ANSI color sequences split across packet boundaries are sanitized as whole lines rather than individual packets, keeping unterminated line starts raw in a scratch buffer until the line completes. This also fixes keyword highlighting for keywords split across packets or at packet starts continuing previous lines. Length parameters in `handle_ansi_sequence()` and related functions change from `int` to `size_t`.

### submodule deinit: handle regexp metacharacters in names

Yoichi NAKAYAMA's v3 fix changes `git submodule deinit` to invoke `git config` with `--regexp "^submodule\\."` and parse returned keys to match the submodule name exactly, preventing names containing regexp metacharacters from leaving stale `submodule.<name>` config sections. Junio C Hamano reported the v3 round is identical to v2 1/2 and will take it as a standalone patch, and agreed that rejecting "." as a submodule name belongs in `validate_submodule_legacy_git_dir()` rather than `check_submodule_name()` to avoid cascading failures in `git fsck` and transfer checks.

## In brief

**Hash algorithm detection fix** -- Junio C Hamano marked brian m. carlsson's "setup: fix hash algorithm detection" for `next` after Patrick Steinhardt approved v5. *Long thread: 20 replies so far from 4 participants over 32 days.*

**Shared index with index.skipHash** -- blanet posted v3 of a fix so the shared index is hashed even with `index.skipHash`, preventing lost entries when `core.splitIndex` is set.

**Worktree-specific submodule configuration** -- Junio C Hamano reviewed v4 of the series, and Yoichi NAKAYAMA accepted follow-ups on documentation and loop variable type.

**Reftable error-checking** -- Patrick Steinhardt asked for fixes in reftable callsites ignoring callback errors; Aman Ganapathy accepted and will send them separately.

**t1600 long-test breakage** -- Elia Pinto confirmed the breakage comes from his tree-walk size_t topic and that the v2 fix restores the expected error message.

**Linux fsmonitor rename handling** -- Nicolas Riebesel tested the series (t7527 passes) and offered a Tested-by; Abhishek Agarwal posted v2 covering a double-remove bug, stale paths, and directories moved from outside.

**Shell-quoting in suggested git push commands** -- Junio C Hamano gave a "Looks good to me" to v3 of the patch quoting branch and remote names.

**Blame suspects slab leak** -- A small fix frees the `blame_suspects` slab in `cleanup_scoreboard()`; Patrick Steinhardt separately proposed an `AGENTS.md` file for Git.

**mktree, bisect, remote load default config** -- Aman Ganapathy's series makes these commands call `git_default_config()` so `core.fsync` is honored; v4 was posted and Patrick Steinhardt approved it, suggesting `core.fsync=objects` in the mktree test.

**Status advice for missing upstream** -- Elia Pinto posted v4 of a two-patch series fixing `git status` advice when the upstream branch is missing.

**size_t for tree-entry path lengths** -- Alessio Attilio's series preserves large tree-entry path lengths as size_t across tree-walk, tree-diff, grep, and fsck; Elia Pinto reviewed it and added a Reviewed-by, and Attilio confirmed a v4 will include the additional grep commit. *Long thread: 25 replies so far from 6 participants over 50 days.*

**diff honors --no-optional-locks** -- Elvis Pranskevichus's fix makes `git diff` honor `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0` when refreshing the index; Junio approved the v2 changes.

**git repo structure revision filtering** -- Patrick Steinhardt reviewed v10 of Mark C. Chu-Carroll's series, diagnosing a bug in the negative-revs test where UNINTERESTING objects are still counted. *Long thread: 26 replies so far from 5 participants over 79 days.*

**refs/files fsync symbolic refs** -- Patrick Steinhardt reviewed the series syncing symbolic refs to disk under `core.fsync=reference`, calling it "quite happy with the shape".

**receive-report hook** -- Patrick Steinhardt reviewed a patch running the hook even when no report is requested, suggesting a two-commit split and `githooks(5)` update.

**followRemoteHEAD lazy evaluation** -- Matt Hunter posted v3 of the series deferring validation of `remote.<name>.followRemoteHEAD` to fetch time.

**clone --revision with differing hash algorithms** -- Patrick Steinhardt raised questions on the `builtin/clone.c` fix asking why code reordering was necessary and why the refspec index must be recorded explicitly.

**fetch --limited-fetch** -- Harald Nordgren's v17 adjusts refmap handling so entries without a destination no longer trigger tag following. *Long thread: 97 replies so far from 7 participants over 82 days.*

**bundle-uri relative URIs** -- Junio C Hamano marked Aniket Gupta's "bundle-uri: do not die on unresolvable relative URIs" ready for `next`. *Long thread: 24 replies so far from 4 participants over 35 days.*

**ls-files --error-unmatch docs** -- Junio C Hamano reviewed Christian Sagstetter's documentation clarification and queued it for `next`.

**remote-curl option matching** -- Junio C Hamano gave a "Looking good" to Julian Maurin's patch matching option names exactly via `xstrncmpz()` and marked it ready for `next`.

**odb_transaction_abort** -- Justin Tobler posted a seven-patch series introducing `odb_transaction_abort()` to explicitly discard pending ODB transactions.

**Makefile ccache with precompiled header** -- Junio C Hamano marked the change enabling ccache caching of precompiled-header builds ready for `next`.

**Pluggable commit graphs, part 1** -- Justin Tobler's nine-patch series refactors commit-graph writing interfaces for pluggable backends; Junio C Hamano thanked Justin Tobler for writing and reviewing and stated he will replace the series. *Long thread: 30 replies so far from 4 participants over 25 days.*

**GIT_WORK_TREE for clone --dissociate** -- Daniel Fox's fix exports `GIT_WORK_TREE` to the repack child so the fsmonitor daemon watches the new work tree; Junio proposed merging it to `next`.

**ref_iterator_free in debug backend** -- Onur Gündüz's fix calls `ref_iterator_free()` in the debug refs backend; Patrick Steinhardt said it looks ready.

**Orphaned-commit checks configurable** -- Wyatt Holden proposed making the checks configurable and reported benchmarks showing skipping `orphaned_commit_warning()` cuts whole-checkout time from 506 ms to 85 ms; Junio said it is worth measuring first.

**safe.host RFC** -- Matthew John Cheetham posted an RFC for a multi-valued `safe.host` setting in protected config for git, SSH, and HTTP(S) transports.

**fetch-pack fsck for partial fetches** -- Patrick Steinhardt posted v2 making `fetch-pack` honor `fetch.fsck.*` for partial fetches, packfile URIs, and bundle URIs; Junio reviewed the refactoring positively.

**commit-graph crash after failed write** -- Philipp Lütje's patch skips expiry after a failed `write_commit_graph_file()`, preventing a crash and stale `commit-graph-chain.lock` that blocked later split writes and fetches.

**git-gui auto maintenance** -- Wolfgang Faust posted v2 replacing the loose-objects prompt with automatic maintenance after each commit, mirroring `git commit`.

**fsmonitor--daemon memory leaks** -- Ju Liu posted a two-patch series fixing leaks from `strintern()` pinning path strings, with a benchmark showing RSS plateauing after the fix.

**format-patch --base patch-id mismatch** -- Miroslav Cimerman reported that prerequisite-patch-id values do not match `git patch-id --stable` when the indent heuristic moves a hunk, and asked if his patch direction is desired.

**Submodule name validation** -- Junio C Hamano questioned rejecting "." in `git submodule add`, noting `validate_submodule_legacy_git_dir()` already handles overlapping names.

**submodule --no-jobs BUG** -- Abhishek Agarwal reported that `git clone --recurse-submodules --no-jobs` hits a BUG() in 2.56.0 and committed to making `--no-jobs` equivalent to `--jobs=1` in v3.

**Reject negative --jobs** -- Abhishek Agarwal posted v3 of the series adding `OPT__JOBS()` to reject negative `--jobs` in clone, fetch, and submodule update; Junio criticized the v3 2/4 commit message as incoherent and offered a rewrite.

**git-update-index documentation** -- Omri Sarig posted v4 of the formatting cleanup; Junio approved it as solid and clean.

**RFC: download without local repository** -- Jonatan Holmgren clarified he is not proposing a protocol extension and intends to use shallow fetch and partial clone; brian m. carlsson called it interesting but said he would probably not use it.

**What's cooking** -- Karthik Nayak suggested dropping the `kn/fast-import-tests` topic from the cooking report, noting GitLab reviewers are busy and he is on PTO.

**pack-objects promisor exclusion** -- Patrick Steinhardt posted v3 of a fix for a `BUG()` crash when the revision walk hits missing objects in `tree:0` partial clones; Kaartic Sivaraam questioned whether corrupt objects should be skipped.

**xfile series** -- Jeq posted a three-patch series (PR #2521) adding large-file exchange between authorized devices with `git xfile` commands.

**git history rewrite** -- Aniket Gupta asked whether the early worktree check can remain in the current patch with further checks deferred. *Long thread: 25 replies so far from 5 participants over 21 days.*

**READ_INDEX_READ_ONLY** -- Junio C Hamano explained the flag skips FSMN tweaks and sparsity conversion to leave on-disk index state untouched, concluding "OK."

**gpush topic names** -- Oswald Buddenhagen noted that gpush already persists topic names and standardizing this would need to piggyback on the change-id discussion.

**t6407 patch** -- Vansham Bhatia resubmitted the patch writing `git ls-files -s` output to a file before piping to sed so a git crash is not hidden; CI passes.

**Zero-OID reflog entries** -- Rezanur Rahman Tomal asked whether recording a zero-OID reflog entry for dangling symbolic-reference updates would be desirable.
