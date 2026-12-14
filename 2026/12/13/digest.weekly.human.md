## The period in brief

The week of 2026/12/07 through 2026/12/13 saw seven active days of heavy traffic on the Git mailing list, with several long-running threads reaching new milestones. Readers should not miss Junio C Hamano's detailed correctness review of the pack index v3 interoperability series, the ongoing debate over where branch-and-worktree deletion flags belong, Ravi Mistry's multi-day arc hardening `git repack --drop-filtered`, and Jeff King's security fix closing a near-miss in `git fast-import`.

## Key developments

### SHA-1/SHA-256 interoperability: pack index v3
*Long thread: 22 replies so far from 6 participants over 46 days.*

Junio C Hamano reviewed patch 09/13 of the 13-patch series adding pack index v3 support, which stores object IDs in both the main and compatibility hash algorithms. He identified that `nth_packed_object_id()` indexes the v3 full-OID table directly by `n` despite the table being in pack order while callers pass sorted order, causing `fsck --full` and `cat-file --batch-all-objects` to read wrong object IDs. He also found `get_pack_fanout()` still assumes v2 layout for any index above v1, breaking `git multi-pack-index write` on v3 packs, and that `pack-redundant.c` computes v2 offsets landing past the end of v3 tables. Patrick Steinhardt suggested splitting the series into an ODB-layer part and a pack index v3 part to ease review, and proposed design changes including operating on `struct loose_object_map` directly and using an enum for the new `OBJ_MAP_WRITE` flag.

### repack: harden --drop-filtered and support --filter=blob:none

Ravi Mistry posted a seven-patch series hardening `git repack --drop-filtered` against data loss in partial clones and adding `--filter=blob:none` to evict previously fetched promisor blobs. Junio C Hamano reviewed patches 1/7 and 2/7, confirming that skipping `--filter` for the main pack-objects invocation preserves locally created objects while calling the code "a bit brittle", and praising the list of incompatible options as "very well reasoned". Mistry answered with planned v2 changes separating the `filter_to` check from the `--filter` push and mentioning `--indexed-objects` in the commit message, then posted v2 on 2026/12/11 with only patches 1 and 4 changed.

### branch: --delete-integrated and --remove-worktrees
*Long thread: 84 replies so far from 8 participants over 73 days.*

Harald Nordgren's series extends `git branch` deletion with `--delete-integrated <pattern>` for branches whose changes landed upstream via squash or rebase merges, and `--remove-worktrees` to remove linked worktrees holding merged branches. Junio C Hamano agreed the operation is useful but objected to the flag living on `git branch`, arguing that since such branch-and-worktree pairs are created with `git worktree add -b`, the reverse operation belongs in `git worktree`. Nordgren conceded the UI-design points but countered that a `git worktree --delete-integrated` would still leave users running `git branch --delete-integrated` afterward, since worktrees are an extension of branches.

### reftable: fsync ordering and ref-read error propagation

Aman Ganapathy posted two related safety fixes for the reftable backend. The first fixes an fsync gap in `reftable/writer` where the footer was written after the flush callback, so a crash could leave a table without its footer while `tables.list` already referred to it, causing Git to act as if there were no refs and `git gc --prune=now` to delete every object. The second is a five-patch series making revision and reachable code die instead of silently ignoring unreadable refs, fixing cases where `git rev-list --all` printed nothing and exited 0, and `git prune` deleted every commit, when the reftable stack could not be loaded.

### fast-import: disallow allow-unsafe-features from the input stream

Jeff King submitted a patch explicitly disallowing `option git allow-unsafe-features` in the fast-import input stream. The option was previously accepted from the stream but silently did nothing, a "scary near-miss" since the override is meant to be available only from the trusted command line. The patch adds a `check_unsafe_option()` call in `parse_one_option()` to reject the stream form with "forbidden in input", and adds a test in `t/t9300-fast-import.sh`. King noted he had previously sent the patch to the security list and that it is not urgent.

### update-ref --batch-updates segfault on locked HEAD branch

Ivan Tung reported a segfault in `git update-ref --stdin --batch-updates` when HEAD's branch is locked but `HEAD.lock` is absent, leaving behind stray lock files. He identified the root cause in `lock_ref_for_update()` in `refs/files-backend.c`: the rejected update's `backend_data` stays NULL, and the log-only HEAD update split from it then executes `oidcpy()` with a NULL `parent_lock`. He suggested rejecting the split update whenever its parent was rejected, and reproduced the bug on git 2.56.0, noting the code is unchanged in v2.56.1, v2.98.0-rc1, and master.

### Rejecting negative --jobs in clone, fetch, and submodule update

Abhishek Agarwal posted v3 of a series adding `OPT__JOBS()` to the parse-options API so `git clone --recurse-submodules`, `git fetch`, and `git submodule update` reject negative `--jobs` values before any work begins. Changes since v2 include renaming `OPT_JOBS()` to `OPT__JOBS()`, parsing with `strtol_i()` to reject `k`/`m`/`g` suffixes, and making `--no-jobs` set 1 instead of 0. Junio C Hamano criticized the v3 2/4 commit message for clone's negative `--jobs` rejection as incoherent, offered a rewrite, and asked whether the `git-clone(1)` SYNOPSIS should document `--no-jobs`.

### submodule deinit: handle regexp metacharacters in names

Yoichi NAKAYAMA posted v3 of a fix for `git submodule deinit` leaving stale config sections when submodule names contain regexp metacharacters, because the name was embedded directly in the `git config --get-regexp` pattern. The patch changes deinit to invoke `git config` with `--regexp "^submodule\\."` and parse returned keys to match the name exactly. Junio C Hamano reported the v3 round is identical to v2 1/2 of the earlier series and will take it as a standalone patch, and separately agreed that rejecting "." as a submodule name belongs in `validate_submodule_legacy_git_dir()` rather than `check_submodule_name()` to avoid cascading failures in `git fsck` and transfer checks.

## In brief

- **rebase --whitespace=fix with merge backend** -- Junio C Hamano reviewed the four-patch series and flagged memory ownership issues in the xdiff `line_transform` callback, mismatches when hashing transformed lines with whitespace flags set, and a routing bug breaking `git rebase --apply --whitespace=strip`.

- **pack-objects promisor exclusion** -- Patrick Steinhardt posted v3 of a fix for a `BUG()` crash in `git pack-objects --exclude-promisor-objects-best-effort` when the revision walk hits missing objects in `tree:0` partial clones; Kaartic Sivaraam questioned whether corrupt objects should be skipped and suggested test helper extraction.

- **shared index with index.skipHash** -- blanet posted v3 of a fix so the shared index is hashed even with `index.skipHash`, preventing lost entries when `core.splitIndex` is also set.

- **hash algorithm detection fix** -- Junio C Hamano marked brian m. carlsson's "setup: fix hash algorithm detection" for `next` after Patrick Steinhardt approved v5. *Long thread: 20 replies so far from 4 participants over 32 days.*

- **worktree-specific submodule configuration** -- Junio C Hamano reviewed v4 of the series, and Yoichi NAKAYAMA accepted follow-ups on documentation and loop variable type.

- **reftable error-checking** -- Patrick Steinhardt asked for error-checking fixes in reftable callsites that ignore callback errors; Aman Ganapathy accepted and will send them as a separate series.

- **t1600 long-test breakage** -- Elia Pinto confirmed the breakage comes from his tree-walk size_t topic and that the v2 fix restores the expected error message.

- **Linux fsmonitor rename handling** -- Nicolas Riebesel tested the series with t7527 passing fully and offered a Tested-by; Abhishek Agarwal posted v2 covering a double-remove bug, stale paths below renamed directories, and directories moved in from outside.

- **shell-quoting in git push suggestions** -- Junio C Hamano gave a "Looks good to me" to v3 of the patch shell-quoting branch and remote names in suggested `git push` commands.

- **blame slab free and AGENTS.md** -- A small fix frees the `blame_suspects` slab at scoreboard teardown; Patrick Steinhardt separately proposed an `AGENTS.md` file requiring agents to read `Documentation/SubmittingPatches` and `Documentation/CodingGuidelines` before coding.

- **mktree, bisect, remote load default config** -- Aman Ganapathy posted v4 making these commands call `git_default_config()` so `core.fsync` is honored; Patrick Steinhardt approved, suggesting only that the mktree test use `core.fsync=objects`.

- **status advice for missing upstream** -- Elia Pinto posted v4 of a two-patch series fixing `git status` advice when the upstream branch is missing, rewording the message and only suggesting `git push` when a plain push would create the upstream.

- **size_t for tree-walk paths** -- Alessio Attilio posted v3 preserving large tree-entry path lengths as `size_t` across `tree-walk.c`, `tree-diff.c`, `builtin/grep.c`, and `fsck.c`; Elia Pinto reviewed the series and added a `Reviewed-by`. *Long thread: 25 replies so far from 6 participants over 50 days.*

- **git diff --no-optional-locks** -- Elvis Pranskevichus posted v2 making `git diff` honor `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0` when refreshing the index; Junio C Hamano approved with "Looking good. Thanks."

- **git repo structure revision filtering** -- Patrick Steinhardt reviewed v10, diagnosing a bug in the negative-revs test where UNINTERESTING objects are still counted, and supplied a fix in `builtin/repo.c`. *Long thread: 26 replies so far from 5 participants over 79 days.*

- **refs/files fsync=reference** -- Patrick Steinhardt reviewed the series syncing symbolic refs to disk under `core.fsync=reference`, saying he is "quite happy with the shape of this series".

- **receive-report hook** -- Patrick Steinhardt reviewed a patch running the `receive-report` hook even when no report is requested, suggesting a two-commit split and a `githooks(5)` update.

- **remote followRemoteHEAD lazy evaluation** -- Matt Hunter posted v3 of the series deferring validation of the config value to fetch time.

- **clone --revision hash algorithm** -- Patrick Steinhardt raised questions on the `builtin/clone.c` fix for `--revision` when remote and local hash algorithms differ.

- **fetch --limited-fetch** -- Harald Nordgren's v17: refmap entries without a destination no longer trigger tag following, `--prefetch` keeps an empty `--refmap`/`fetchRefmap`, and `--refmap` is again rejected when there is nothing to map. *Long thread: 97 replies so far from 7 participants over 82 days.*

- **bundle-uri relative URIs** -- Junio C Hamano marked Aniket Gupta's "bundle-uri: do not die on unresolvable relative URIs" topic ready for `next`. *Long thread: 24 replies so far from 4 participants over 35 days.*

- **ls-files --error-unmatch doc** -- Junio C Hamano reviewed Christian Sagstetter's documentation clarification and queued it for `next`.

- **remote-curl option matching** -- Junio C Hamano gave a "Looking good" verdict on Julian Maurin's patch matching option names exactly via `xstrncmpz()`, and marked it ready for `next`.

- **odb_transaction_abort** -- Justin Tobler posted a seven-patch series introducing `odb_transaction_abort()` to explicitly discard pending ODB transactions, converting `git-receive-pack` and remerge diffs off the `tmp_objdir` interface.

- **Makefile ccache with precompiled header** -- Junio C Hamano marked the build change enabling ccache's `pch_defines` and `time_macros` sloppiness as ready for `next`, restoring warm-cache rebuild speed.

- **Pluggable commit graphs part 1** -- Junio C Hamano stated he will replace Justin Tobler's nine-patch refactoring series after it drew approving reviews from Kaartic Sivaraam and Tobler. *Long thread: 30 replies so far from 4 participants over 25 days.*

- **GIT_WORK_TREE for clone --dissociate** -- Daniel Fox's fix exports `GIT_WORK_TREE` to the repack child so the fsmonitor daemon watches the new work tree; Junio C Hamano proposed merging it down to `next`.

- **debug refs backend iterator free** -- Onur Gündüz's fix calls `ref_iterator_free()` in the debug refs backend; Patrick Steinhardt said it looks ready.

- **orphaned-commit checks configurable** -- Wyatt Holden proposed making the checks configurable and reported benchmarks showing skipping `orphaned_commit_warning()` cuts whole-checkout time from 506 ms to 85 ms; Junio C Hamano said it is worth measuring before doing anything.

- **safe.host RFC** -- Matthew John Cheetham posted an RFC for a multi-valued `safe.host` setting in protected config listing hosts Git may connect to.

- **fetch-pack fsck** -- Patrick Steinhardt posted v2 making `fetch-pack` honor `fetch.fsck.*` for partial fetches, packfile URIs, and bundle URIs; Junio C Hamano reviewed the refactoring patches positively.

- **commit-graph skip expiry after failed write** -- Philipp Lütje submitted a patch skipping `mark_commit_graphs()` and `expire_commit_graphs()` when `write_commit_graph_file()` fails, fixing a crash and stale `commit-graph-chain.lock` that killed later split writes and fetches.

- **git-gui auto maintenance** -- Wolfgang Faust posted v2 of a three-patch series replacing the loose-objects prompt with automatic maintenance after each commit, running `git maintenance run --auto --quiet --detach`.

- **fsmonitor--daemon memory leaks** -- Ju Liu posted a two-patch series fixing leaks caused by `strintern()` pinning path strings, with a benchmark showing daemon RSS plateauing near 10.7 MB after the fix.

- **format-patch --base patch-id** -- Miroslav Cimerman reported that `git format-patch --base` emits prerequisite-patch-id values not matching `git patch-id --stable` when the indent heuristic moves a hunk, and asked if his patch direction is desired.

- **submodule add reject "."** -- Junio C Hamano questioned rejecting "." as a submodule name, noting `validate_submodule_legacy_git_dir()` already handles overlapping names.

- **clone --no-jobs BUG()** -- Abhishek Agarwal reported that with Git 2.56.0 `git clone --recurse-submodules --no-jobs` hits a BUG() because 0 reaches `submodule--helper update`, and committed to making `--no-jobs` equivalent to `--jobs=1` in v3.

- **git-update-index doc formatting** -- Omri Sarig posted v4 of the documentation cleanup replacing `[verse]` with `[synopsis]` and fixing the `USING_ASSUME_ANCHANGED_BIT` typo to `USING_ASSUME_UNCHANGED_BIT`; Junio C Hamano approved, calling it solid and clean.

- **RFC download without local repo** -- Jonatan Holmgren clarified he is not proposing a protocol extension and intends to use existing shallow fetch and partial clone capabilities; brian m. carlsson called the idea interesting but said he would probably not use it.

- **What's cooking: kn/fast-import-tests** -- Karthik Nayak suggested dropping the `kn/fast-import-tests` topic from the cooking report, noting GitLab reviewers are busy and he is on PTO.

- **sideband sanitize split lines** -- Jim's patch changes `demultiplex_sideband()` to sanitize whole lines rather than individual packets, fixing ANSI color sequences split across packet boundaries.

- **xfile series** -- Jeq posted a three-patch "xfile" series adding large-file exchange between authorized devices with `git xfile` commands.

- **git history rewrite** -- Aniket Gupta asked Patrick Steinhardt and Phillip Wood whether the early worktree check can remain in the current patch with further checks deferred. *Long thread: 25 replies so far from 5 participants over 21 days.*

- **READ_INDEX_READ_ONLY** -- Junio C Hamano explained the flag skips FSMN tweaks and sparsity conversion to leave on-disk index state untouched, concluding "OK."

- **gpush topic names** -- Oswald Buddenhagen noted that gpush already persists topic names with commits and that standardizing this in Git would need to piggyback on the change-id discussion.

- **t6407 patch** -- Vansham Bhatia resubmitted the patch writing `git ls-files -s` output to a file before piping to sed so a git crash is not hidden; CI passes.

- **zero-OID reflog entry** -- Rezanur Rahman Tomal asked whether recording a zero-OID reflog entry for dangling symbolic-reference updates would be desirable, citing TODOs in the files and reftable backends.
