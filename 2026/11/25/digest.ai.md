# Git mailing list daily digest for 2026/11/25

## Long threads

### fetch: limited-fetch for shallow clones and refmap handling

*Long thread (root 2026/09/19/14-47-26): 88 replies so far from 7 participants over 68 days; 1 message that day.*

Harald Nordgren posted v16 of the series that lets a shallow single-branch clone fetch only the branches local branches track, instead of every branch of a newly added remote. The new revision follows tags when a fetch without command-line refspecs stores refs through `--refmap` or `fetchRefmap` (`--refmap=""` stores nothing and follows no tags), rejects `--refmap` without command-line refspecs again when the remote has nothing configured to fetch, stops `--prune` with `--refmap` from pruning under the destinations in `remote.<name>.fetch`, and states in the docs and first commit message that a refspec with a non-empty destination is not mapped. The series adds `remote.<name>.fetchRefmap` as the configured default for `--refmap`, `remote.<name>.fetchUpstreams` so a refspec-less fetch also fetches local branches' upstreams, `git remote add --limited-fetch`, and a default to `--limited-fetch` in shallow repositories.

### branch: --delete-integrated for squash- and rebase-merged branches

*Long thread (root 2026/09/29/07-30-30): 75 replies so far from 7 participants over 58 days; 2 messages that day.*

Harald Nordgren posted v11 of the series adding `git branch --delete-integrated <pattern>`, which deletes branches whose changes landed upstream via squash or rebase merge even when their tips are not reachable, naming the upstream commit that contains all changes. The v11 changelog notes that `--dry-run` with a non-deleting operation now names that operation in its error (for example "--dry-run is not supported for branch renaming") and the documentation states other operations do not support it.

### utf8: bounds-related fixes in utf8_strnwidth()

*Long thread (root 2026/11/16/18-56-59): 38 replies so far from 3 participants over 10 days; 3 messages that day.*

Dirk Gouders posted v6 of the four-patch series fixing bounds handling in `utf8.c`: `utf8_strnwidth()` disregarded its `len` argument for proper strings, and its comment incorrectly claimed it returns `strlen()`. The new revision reorders credits, drops the `strbuf.h` include from the unit tests, uses test functions matching return types, changes "terminated by len" to "bounded by len", adds a problem example and a TODO comment about future `size_t` return types, and reworks the last commit message to explain why the ANSI-escape bounds check remains valid although `utf8_width()` is now called with a bound argument. Junio C Hamano reviewed v6, noting the update avoids measuring `strlen(text)` by letting `display_mode_esc_sequence_len()` handle it via `SIZE_MAX`, and said "All looks good. Will replace."

### notes: pass the repository through notes.[ch]

*Long thread (root 2026/10/31/10-45-26): 36 replies so far from 5 participants over 26 days; 17 messages that day.*

Okhuomon Ajayi posted v5 of the preparatory series that makes `notes.[c,h]` and its direct callers work on the repository stored in `struct notes_tree` instead of `the_repository`. Rerolled as v5 to keep `b4` thread automation consistent, it has six patches: a new `notes_tree_or_default()` helper for the shared NULL-tree check, storing the repository in `struct notes_tree`, using the tree's repository when reading, writing and pruning notes, and passing the repository to the ref glob helpers and the combine_notes callbacks. Earlier review had flagged that `copy_note()` would dereference `t->repo` even when `t` is NULL; the v5 changelog adds the NULL guard and lists the four `notes-cache.c` functions still on `the_repository` as future work.

### http: exponential backoff, configurable status codes, post_rpc() retries

*Long thread (root 2026/10/31/15-57-00): 35 replies so far from 4 participants over 26 days; 4 messages that day.*

Ravi Mistry posted v5 of the five-patch series addressing gaps in the HTTP 429 retry support added earlier: an off-by-one retry count, missing exponential backoff when `Retry-After` is absent, no configurable retry status codes, and no retries of transient errors in `post_rpc()`. The v5 changelog states patches 1/5, 2/5 and 5/5 are unchanged, patch 3/5 adds documentation that an empty `http.retryStatusCodes` disables all retries and that listing 401 or 404 has no effect (plus a test), and patch 4/5 clears the results struct before each `run_one_slot()` call in `post_rpc()` and `probe_rpc()` so a failed start does not report the previous attempt's status. Junio C Hamano reviewed the series, accepted the new documentation wording, said he will replace the topic, and marked it ready for `next` unless objections arrive.

## The day in brief
Harald Nordgren posted new revisions of both the limited-fetch series (v16) and the `--delete-integrated` series (v11), while Ravi Mistry's HTTP retry series reached v5 and was marked ready for `next` by Junio C Hamano. Okhuomon Ajayi rerolled the notes repository-passing work as v5 with a new NULL-tree helper, and Dirk Gouders' utf8 bounds fixes were approved in v6.

## Notable threads

### repack: --filter-to-loose writes filtered-out objects as loose
Adithya Chakilam posted v2 of the two-patch series adding `--filter-to-loose=<directory>` to `git repack`, which streams filtered-out objects through `unpack-objects` directly into another object directory instead of an intermediate pack, for key-value object stores that manage objects individually. The revision uses `<directory>` consistently, switches to `OPT_FILENAME`, requires an existing directory, and fixes a double-close of `unpack.in` on `start_command()` failure. Junio C Hamano's review raised several concerns: the commit message still says `<dir>`, the newly allocated `filter_to_loose` must be freed, pointing the option at the source's own object directory can lose objects, `move_loose_filtered_objects()` returns 0 for any filter other than `blob:limit`, and enumerating all loose files ignores reachability, pack membership and the index.

### Coverity overflow fixes across wrappers and date parsing

*Long thread (root 2026/10/14/06-09-26): 25 replies so far from 6 participants over 43 days; 6 messages that day.*

Johannes Schindelin posted v3 of the five-patch series addressing overflows pointed out by Coverity, including making `read_in_full()`/`write_in_full()` callers safe beyond `ssize_t` range and avoiding overflow in `approxidate` relative-time multiplication. Junio C Hamano called the approxidate fix "pedanticly paranoid" and pointed out a similar overflow in the weekday-name handling of `approxidate_alpha` ("40000 Mondays" overflows a 32-bit signed int), suggesting the same `uintmax_t` overflow check there; he called the `write_in_full()` status-return change "a great simplification", questioned the `notes-merge.c` rewrite, and identified `worktree.c:should_prune_worktree()` as the only remaining unbounded `read_in_full()` caller.

### commit: allow -m/-F/-c/-C for all --fixup variants
The v4 series lets the message-source options work with every `--fixup` variant by refactoring `prepare_to_commit()` to write the `--fixup` subject up front, as `--squash` already does. Phillip Wood said the refactor looks good and he is happy with the series apart from patch 3's statement that plain `--fixup` with `-c` behaves like `-C` (never opening an editor); he would prefer not to change the meaning of `-c` combined with `--fixup`, and is happy to merge the series as is and leave it as `#leftoverbits` if fixing it is tricky.

### pack-objects: handle missing promisor objects
Alessio Attilio posted v5 of the patch that makes `is_not_in_promisor_pack_obj` skip instead of hitting `BUG()` when object info cannot be read during the best-effort repack that `index-pack --promisor` runs after a filtered `--unshallow` or `--deepen`, where the walk can encounter a promisor commit whose tree is missing. The patch passes `OBJECT_INFO_SKIP_FETCH_OBJECT` to avoid lazy fetching, and v5 refines the commit message to describe the end-user trigger scenario and explain that a missing object cannot be packed and, if it was not promised, its data was already absent. Tests moved to `t5616-partial-clone.sh` covering filtered `--unshallow`, `--deepen`, and a later fetch.

### submodule: validate update --jobs like submodule.fetchJobs
The patch makes `git submodule update --jobs=0` use the number of CPUs and reject negative values, instead of hitting a `BUG()` in `run-command.c` or a confusing "data too large" fatal. Jacob Keller reviewed it, agreeing the "reasonable number of jobs" wording matches `git fetch --jobs`, and added his Reviewed-by trailer. Junio C Hamano confirmed the diagnosis -- the config parsers reject negative values before `parse_options()` runs, but the `--jobs` option itself was not validated -- endorsed the new check, and concluded "Looking good. Thanks.", while flagging a leftover: `git clone --recurse-submodules --jobs=-1` is silently ignored because `-1` signals "no explicit value".

## In brief
- Wonseok Oh posted v2 saving the null OID in `.git/sequencer/head` and `abort-safety` when cherry-picking onto an unborn branch; Junio C Hamano judged both patches "Looking good".
- Julian Maurin's patch forwards the "thin" option to remote helpers so `git push --no-thin` over smart HTTP no longer sends a thin pack; Junio C Hamano called it a clean fix.
- Dominik Maier's v2 fixes an out-of-bounds pointer advance in `write_zip_entry()` when `--prefix` is longer than an extra or virtual file's path, and defers `--add-file` stat until after option parsing; Junio C Hamano: "Overall, nicely done" and "Looking good".
- Tanga Joris posted v4 rejecting empty "diff --git" headers in `git apply` instead of dying on an assertion; Junio C Hamano said "Looking good" and noted a trailing bare-header edge case for a separate patch.
- Harald Nordgren posted a three-patch series rejecting invalid branch names in `remote add -t`, `add -m` and `set-branches` before any configuration is written.
- Harald Nordgren made `git history squash` default to the commits on the current branch not in its upstream when no range is given.
- Harald Nordgren made the `git config` "did you mean" hint quote values with spaces and put the suggested command on its own line so it pastes safely.
- Julia Evans re-added references to `gittutorial[7]` and `gitdatamodel[7]` in `Documentation/git.adoc` now that a new tutorial exists.
- A patch making test-lib run EXPENSIVE tests one at a time under a lock to stop CI OOM hangs; Junio C Hamano wants the deadlock in the proposed locking killed in the next version.
- Elia Pinto's v3 converts more object and buffer sizes to `size_t`; Toon Claes verified patch 3/4 and Junio C Hamano asked whether v4 would be final. *Long thread (root 2026/10/21/10-16-36): 20 replies so far from 6 participants over 36 days; 2 messages that day.*
- Jean-Noël Avila's four-patch series converts git-svn, git-fast-import and git-fast-export docs to synopsis style; Junio C Hamano's review listed wording and formatting nits.
- Tanga Joris measured the t9300 test-splitting series: sequential runtime rose from 17.8s to 21.1s on a 4-core machine, and `prove -j4` from 11.0s to 11.9s.
