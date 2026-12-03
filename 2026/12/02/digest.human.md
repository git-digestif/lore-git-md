# Git mailing list daily digest for 2026/12/02

## Long threads

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread: 92 replies so far from 7 participants over 75 days; 1 message that day.*

Harald Nordgren's series adds `git remote add --limited-fetch` plus the `remote.<name>.fetchUpstreams` and `remote.<name>.fetchRefmap` settings, so a shallow single-branch clone does not download every branch of a newly added remote. Earlier iterations refined how `--refmap` interacts with command-line refspecs, `--prefetch`, and tag following. Today Junio C Hamano objected to posting v17 before the review of v16 had concluded, saying contributors should respond to reviews and reach agreement before sending a new iteration.

### branch: let --delete-merged find squash merged branches

*Long thread: 80 replies so far from 8 participants over 65 days; 1 message that day.*

The series adds `git branch --delete-integrated <pattern>`, which deletes branches whose changes landed upstream via squash or rebase merges even when their tips are unreachable, and extends `--dry-run` to `-d`/`-D`. Earlier discussion weighed unifying `--delete-merged` and `--delete-integrated`. Today Junio C Hamano argued the two must remain separate classes of requests, "please remove branches that have been merged" versus "please remove branches that do not need to be upstreamed anymore", warning that letting `--delete-merged` remove non-merged branches would make it easier to lose branches.

### worktree: treat a branch being rebased or bisected as checked out

*Long thread: 44 replies so far from 8 participants over 43 days; 1 message that day.*

Jasper Mayone's series makes `git worktree remove` refuse a worktree mid-rebase, bisect, `git am`, cherry-pick, or revert without `--force`, documents reading `%(worktreepath)` safely, and makes `%(worktreepath)` name the worktree rebasing or bisecting a branch. Earlier versions dropped the `%(currentworktree)` and `git branch` marker patches after review. Today he posted v6 containing only the three remaining patches, unchanged from v5.

### packfile: some lifecycle improvements

*Long thread: 29 replies so far from 4 participants over 13 days; 12 messages that day.*

Patrick Steinhardt's series polishes packfile lifecycle handling in `packfile.c`: `packfile_`-prefixed function names, a global `all_packfiles` list making fd limits process-wide, and skipping `do_not_close` packs when closing. Today he agreed to several review points (NULL-safe `packfile_free()`, fixing a `pack_open_fds` underflow when `fstat()` fails, LRU-suffixed names) but retracted his initial lean toward dropping the `do_not_close` bit after finding `git-fast-import` needs it via `use_pack()`, and posted v2 with seven patches.

### history: refuse to rewrite branches used by other worktrees

*Long thread: 22 replies so far from 5 participants over 10 days; 3 messages that day.*

Aniket Gupta's patch makes `git history` refuse to rewrite local branches checked out in another worktree, including branches being rebased or bisected there. Earlier review identified a gap with `rebase --update-refs` in other worktrees and debated race conditions. Today Patrick Steinhardt questioned the `head_target` handling and argued validation at ref-transaction time would be race-free, while Phillip Wood explained why HEAD is special-cased and sketched collecting refs and leaf commits in a first walk.

## The day in brief

Junio C Hamano pushed back on process and design in two long-running series, objecting to a new iteration sent before review concluded and to merging `--delete-merged` with `--delete-integrated`. Patrick Steinhardt posted v2 of the packfile lifecycle series after retracting his initial lean toward dropping the `do_not_close` bit, and v2 of a reflog-expiration performance series fixing auto-maintenance blocking roughly 800 ms.

## Notable threads

### Improve performance of reflog expiration
Patrick Steinhardt posted v2 of a series fixing auto-maintenance blocking roughly 800 ms: the `reflog-expire` auto condition overcounted unreachable entries, and no-op expiration in the reftable backend still wrote new tables. The patches skip those writes and count only entries older than `gc.reflogExpire`.

### tree-walk: preserve large entry path lengths
Alessio Attilio's patch keeps tree entry path lengths as `size_t` through `tree-walk.c` so long paths are not wrapped, fixing t1600 failures exposed after 53d5cfc3b8 stopped truncating tree size. Kristofer Karlsson reviewed it as the better fix over his own rejection-based patch, then corrected the commit message: only the length wrapped, and two more callers still narrow it to int.

### pack-objects: handle missing objects when excluding promisor objects
Patrick Steinhardt posted v2 fixing a `BUG()` crash in `git pack-objects --exclude-promisor-objects-best-effort` when walking missing trees of promisor commits in partial clones, skipping missing objects instead of aborting. Junio C Hamano asked whether this duplicates an earlier effort and suggested squashing both into one series.

## In brief
- Kristoffer Haugsbakk posted a 12-patch series adding `-Z` for NUL-terminating commit records in the rev-list family, decoupled from diff NUL handling.
- Daniel Fox posted a patch exporting `GIT_WORK_TREE` to the `git repack` child of `git clone --dissociate` so the fsmonitor daemon watches the new work tree.
- Aniket Gupta posted v6 of the bundle-uri series so an unresolvable relative URI or missing `uri` value drops the bundle instead of killing the clone. *Long thread: 20 replies so far from 4 participants over 28 days; 2 messages that day.*
- Tanga Joris posted a patch making `git apply` reject a trailing `diff --git` line at the end of the input.
