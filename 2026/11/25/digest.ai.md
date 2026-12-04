# Git mailing list daily digest for 2026/11/25

## The day in brief

Harald Nordgren posted new revisions of two series that change how `git fetch` and `git branch` behave in shallow clones and for squash-merged branches, while Ravi Mistry's HTTP retry series reached v5 and Junio C Hamano said he will mark it ready for `next`. Alessio Attilio iterated a partial-clone fix through five revisions in a single day, and Adithya Chakilam's new `git repack --filter-to-loose` option drew a detailed review.

## Notable threads

### repack: write filtered-out objects as loose objects

Adithya Chakilam posted v2 of a two-patch series adding `--filter-to-loose=<directory>` to `git repack`, aimed at key-value object stores that manage objects individually: instead of writing filtered-out objects into a pack via `--filter-to`, repack streams the filtered pack into `unpack-objects` so the objects land directly as loose objects in the destination directory. Patch 2/2 extends the option to loose objects excluded by the filter, removing source copies with `-d`. Earlier the same day he added motivating context about offloading large objects to other repositories and uploading individual objects to a large-object promisor. Junio C Hamano reviewed both patches: he asked for consistency between `<dir>` in the commit message and `<directory>` in the docs, flagged that `OPT_FILENAME` allocates `filter_to_loose` which must be freed at the cleanup label, and raised a data-loss hazard when `--filter-to-loose` names the source's own object directory, suggesting a realpath comparison plus a test. On patch 2/2 he noted that `move_loose_filtered_objects()` silently no-ops for filters other than `blob:limit`, that enumerating all loose files ignores reachability and the index, that `copy_file()` maps 0444 to 0666 and the `<oid>.tmp-<pid>` name is not `tmp_obj_`-prefixed, and that the `ls -i` test is not portable.

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread (root 2026/09/19/14-47-26): 88 replies so far from 7 participants over 68 days; 1 message that day.*

Harald Nordgren posted v16 of his seven-patch series that lets a shallow single-branch clone fetch only the branches local branches track, via `git remote add --limited-fetch`, `remote.<name>.fetchRefmap`, and `remote.<name>.fetchUpstreams`. In v16, a fetch without command-line refspecs now follows tags when it stores refs through `--refmap` or `fetchRefmap`, while `--refmap=""` stores nothing and follows no tags; `--refmap` is again rejected without command-line refspecs when the remote has nothing configured to fetch, such as a bare URL; and `--prune` with `--refmap` no longer prunes under the destinations in `remote.<name>.fetch`. The docs and first commit message now state that a refspec with non-empty `<dst>` is not mapped, and the commit message says "a later commit". Earlier, v15 had added `fetchUpstreams` so a `fetchRefmap` alone no longer changes what is fetched, and Junio C Hamano had raised concerns about tag auto-following and pruning under `--refmap`.

### pack-objects: handle missing promisor objects

Alessio Attilio iterated a partial-clone fix through five revisions in one day. The patch changes `is_not_in_promisor_pack_obj` in the pack-objects code so that when the object-info lookup fails for a promisor commit whose tree is missing during the best-effort repack that `index-pack --promisor` runs after a filtered `--unshallow` or `--deepen`, it returns 0 instead of hitting a `BUG()`, treating the missing object like one already in a promisor pack. V2 passed `OBJECT_INFO_SKIP_FETCH_OBJECT` explicitly so the check never triggers a lazy fetch, and moved tests to `t/t5616-partial-clone.sh`; v4 rewrote the commit message to explain the scenario; v5 expanded the in-code comment. Junio C Hamano reviewed v2, asking that the commit log document when the "assume it is a promisor object" assumption is activated and why it is safe, noting the function is only called under the undocumented `--exclude-promisor-objects-best-effort` option.

### branch: let --delete-integrated find squash merged branches

*Long thread (root 2026/09/29/07-30-30): 75 replies so far from 7 participants over 58 days; 2 messages that day.*

Harald Nordgren posted v11 of his five-patch series adding `git branch --delete-integrated <pattern>` to `builtin/branch.c`, which deletes a branch when some upstream commit since the fork point contains all of its changes, as after a squash or rebase merge, naming that commit in the output ("landed as <commit>"). V11 changes `--dry-run` with non-deletion operations to name the operation in the error ("--dry-run is not supported for branch renaming") instead of the generic message, moves the `branch.<name>.deleteMerged=false` opt-out into the `opted_out_of_delete_merged()` helper, and extends `--delete-integrated` to find branches squash-merged onto files upstream also changed via a plain text merge that ignores merge drivers. Earlier, v10 had made the file merge ignore `.gitattributes` drivers and made `--dry-run` work with `-d`/`-D`, and Junio C Hamano had debated the dry-run error wording with the author.

### http: exponential backoff, configurable status codes, and post_rpc() retries

*Long thread (root 2026/10/31/15-57-00): 35 replies so far from 4 participants over 26 days; 4 messages that day.*

Ravi Mistry posted v5 of his five-patch series for the HTTP transport (`http.c`, `remote-curl.c`) addressing four gaps in the HTTP 429 retry support: an off-by-one retry count and `Retry-After` Trace2 timing, no exponential backoff when `Retry-After` is absent, transient 5xx errors not retried, and read-only HTTP POSTs not retried in `post_rpc()`. Changes since v4 include documenting that an empty `http.retryStatusCodes` disables all retries and that listing 401/404 has no effect, plus clearing slot results before each request in `post_rpc()`/`probe_rpc()` so a failed `start_active_slot()` does not report stale status. Junio C Hamano reviewed the v5 cover letter, accepted the wording, and said he will mark the topic as ready for `next` unless he hears objections.

## In brief

- Johannes Schindelin posted v3 of his five-patch series addressing Coverity-reported overflows in `archive-tar.c`, `http.c`, `wrapper.c` (`write_in_full()`/`read_in_full_or_error()`), and `date.c` (`approxidate`); Junio C Hamano additionally spotted a similar overflow in `approxidate_alpha()`'s weekday-name handling. *Long thread (root 2026/10/14/06-09-26): 25 replies so far from 6 participants over 43 days; 6 messages that day.*
- Okhuomon Ajayi posted v5 of a six-patch preparatory series passing the repository through `notes.[ch]` via a new `notes_tree_or_default()` helper, fixing `copy_note()`'s NULL-tree handling after Junio C Hamano's review. *Long thread (root 2026/10/31/10-45-26): 36 replies so far from 5 participants over 26 days; 17 messages that day.*
- Harald Nordgren posted a three-patch series rejecting invalid branch names in `git remote add -t`, `add -m`, and `set-branches` before any configuration is written.
- Harald Nordgren posted a patch making `git history squash` with no range default to the commits on the current branch not in its upstream.
- A patch to run `EXPENSIVE` tests one at a time in the test suite drew endorsement from Harald Nordgren, while Junio C Hamano warned against introducing a deadlock in the locking.
- Phillip Wood approved the v4 refactor of `prepare_to_commit()` for `commit --fixup` variants but objected to plain `--fixup` with `-c` behaving like `-C`.
- Junio C Hamano and René Scharfe reviewed v2 of Dominik Maier's archive-zip prefix-stripping fix for extra and virtual files, calling it a good find.
