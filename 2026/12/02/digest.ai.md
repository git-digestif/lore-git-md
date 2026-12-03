# Git mailing list daily digest for 2026/12/02

## Long threads

### fetch: limited-fetch for new remotes in shallow clones

*Long thread (root 2026/09/19/14-47-26): 92 replies so far from 7 participants over 75 days; 1 message that day.*

In a shallow single-branch clone of a large repository, `git remote add upstream <url>` sets a wildcard `+refs/heads/*` refspec, so the next fetch downloads every branch and defeats the point of the shallow clone. Harald Nordgren's series adds `git remote add --limited-fetch`, `remote.<name>.fetchUpstreams`, and `remote.<name>.fetchRefmap` so a refspec-less fetch only retrieves the branches that local branches track. Earlier, v17 addressed Junio C Hamano's review points about refmap entries without destinations, `--prefetch`, and unmapped refs. Today Junio C Hamano objected to the process: submitting v17 before the v16 review discussion concluded is not good manners, and contributors should respond to reviews, wait for responses, and reach agreement on the next iteration before sending it.

### branch: --delete-integrated for squash- and rebase-merged branches

*Long thread (root 2026/09/29/07-30-30): 80 replies so far from 8 participants over 65 days; 1 message that day.*

Branches merged on GitHub with "Squash and merge" or "Rebase and merge" are never deleted by `git branch --delete-merged`, because their tips are not reachable from upstream. Harald Nordgren's series adds `git branch --delete-integrated <pattern>`, which also deletes such a branch when an upstream commit contains all of its changes and names that commit in the output. Earlier, v10 extended `--dry-run` to `-d`/`-D`, and v11 made the error for non-deleting operations name the specific operation. Today Junio C Hamano answered proposals to unify `--delete-merged` and `--delete-integrated`: his earlier `branch.*.deleteDone` idea was meant to let one setting disable all such destructive operations, not to combine the two modes. "Remove branches that have been merged" and "remove branches that do not need to be upstreamed anymore" should remain separate classes of requests, because letting `--delete-merged` remove non-merged branches would make it easier to lose branches.

### worktree: treat a branch being rebased or bisected as checked out

*Long thread (root 2026/10/21/17-33-36): 44 replies so far from 8 participants over 43 days; 1 message that day.*

While a worktree is rebasing or bisecting a branch its HEAD is detached, so `git worktree remove` would delete the worktree when its files are clean and `%(worktreepath)` did not show which worktree holds the branch. Today Jasper Mayone posted v6 0/3, dropping the `%(currentworktree)` and `git branch` marker patches from v5 after discussion with Junio C Hamano, with Phillip Wood agreeing to keep only three patches. The remaining patches make `git worktree remove` refuse a worktree in the middle of a rebase, `git am`, bisect, cherry-pick, or revert unless `--force` is given, document how to read `%(worktreepath)` safely, and make `%(worktreepath)` name the worktree that is rebasing or bisecting a branch.

### packfile: lifecycle improvements

*Long thread (root 2026/11/20/12-02-27): 29 replies so far from 4 participants over 13 days; 12 messages that day.*

Patrick Steinhardt's series polishes packfile lifecycle handling, motivated by making `pack_max_fds` and `core.packedGitLimit` truly process-wide through a global `all_packfiles` list independent of any repository or backend. Today he posted v2 0/7, adding a patch that fixes the open file descriptor counter when `fstat()` fails after a successful open, making `packfile_free()` NULL-safe, and renaming the LRU window/pack functions. He initially leaned toward dropping the `do_not_close` bit altogether, as Junio C Hamano had proposed, but retracted that because `git-fast-import(1)` calls `use_pack()` indirectly via `unpack_entry()` on the pack it is writing, and dropping the bit causes test failures.

### history: refuse to rewrite branches used by other worktrees

*Long thread (root 2026/11/23/10-39-11): 22 replies so far from 5 participants over 10 days; 3 messages that day.*

By default `git history` rewrites every local branch that descends from the commit it changes; if another worktree has such a branch checked out, the branch moves but that worktree's index and working tree stay behind. The patch makes `git history` refuse when a local branch containing the commit is used by a worktree, using `branch_checked_out()` so a branch being rebased or bisected in any worktree counts as used. Today Patrick Steinhardt questioned that `head_target` is resolved only for the current worktree and suggested validating when the ref transaction is prepared; Phillip Wood explained that HEAD is special-cased because `branch_checked_out()` gives no guarantee which worktree it returns when a branch is checked out in several, and proposed collecting all refs to update in a first revision walk. Patrick acknowledged that the new object IDs are known after `compute_pending_ref_updates()` and argued that validating the actual ref updates at commit time is race-free and more thorough, while conceding that there are currently no checks at all.

## The day in brief
New iterations arrived for the worktree rebase/bisect series (v6, trimmed to three patches) and the packfile lifecycle series (v2, with counter and NULL-safety fixes), while Junio C Hamano pushed back on review process for the fetch limited-fetch series and on unifying the branch deletion modes. Patrick Steinhardt's reflog-expiration v2 reports `git maintenance run --auto` improving from 853.2 ms to 18.6 ms.

## Notable threads

### revision: -Z for NUL-terminated commit records
Kristoffer Haugsbakk posted a 12-patch series introducing `-Z` for the git-rev-list family, NUL-terminating commit records decoupled from the NUL handling internal to diffs, so each record can be processed immediately without deadlock risk when using `git diff-tree --stdin`. The series splits the termination character into `rev_info.delimiter`, flushes each diff when `--stdin` is given, and adds documentation and tests in t4013 and t4205 covering `--patch`, `--stat`, `--diff-merges`, and `--always`.

### reflog expiration performance
Patrick Steinhardt posted v2 of a four-patch series fixing the auto-maintenance reflog-expire heuristic, which treated every reflog entry as pointing to an unreachable commit and spawned a foreground `git reflog expire` on every maintenance run. Patch 3 counts only entries older than `gc.reflogExpire`, and the cover letter reports `git maintenance run --auto` improving from 853.2 ms to 18.6 ms; patches 1-2 make the reftable backend skip writing a new table when expiration is a no-op, and patch 4 fixes a typo in the `maintenance.reflog-expire.auto` documentation.

### checkout: configurable orphaned-commit checks
Wyatt Holden's series makes the orphaned-commit warning in `git checkout` and `git switch` configurable, motivated by a large mono-repo where skipping the routine with `--quiet` cut observed checkout time from about 204 seconds to 14 seconds. Today he enumerated what `--quiet` suppresses, noted that ref enumeration and reachability traversal both happen before the counting loop, and agreed to add a `--[no-]orphaned-commit-warning` option for both commands in v2. Junio C Hamano said the direction is agreeable but that unanswered questions remain to conclude the review.

### tree-walk: preserve large entry path lengths
Alessio Attilio posted v2 preserving tree entry path lengths as `size_t` throughout tree-walk and its callers, after 53d5cfc3b8 stopped truncating tree sizes and exposed wrapped path lengths that made t1600 tests 13-15 fail with `--long`. Kristofer Karlsson reviewed it as the better fix over his own alternative of rejecting over-long names, corrected that only the length wrapped while the path itself did not, identified two remaining callers that narrow the length to an `int`, and asked that a new version be held back to let other reviewers weigh in.

### pluggable commit graphs, part 1
Patrick Steinhardt's v2 of the first half of the pluggable commit-graph series refactors commit-graph writing interfaces and adds a patch verifying each layer's trailer hash against the chain file. Justin Tobler reviewed the chain-linking simplification and the depth-based mergeable/chainable decision, agreeing the refactors look good while asking whether any existing layer can serve as a base regardless of whether it lives in the primary or an alternate object directory, and whether the commit-graph-chain format itself is meant to become pluggable.

## In brief
- Patrick Steinhardt posted v2 fixing a `BUG()` crash in `git pack-objects --exclude-promisor-objects-best-effort` when the walk reaches missing trees of promisor commits in partial clones; Junio C Hamano asked whether this duplicates an earlier effort and suggested squashing the best parts into one series.
- Aniket Gupta posted v6 of the bundle-uri series so an unresolvable relative URI, or a `uri` key with no value, drops the bundle and reports the error instead of killing the clone. *Long thread (root 2026/11/05/15-28-39): 20 replies so far from 4 participants over 28 days; 2 messages that day.*
- Daniel Fox posted a patch exporting `GIT_WORK_TREE` to the `git repack` child of `git clone --dissociate`, so the implicitly started fsmonitor daemon watches the new work tree instead of the directory clone ran from.
- Elijah Newren reviewed Derrick Stolee's delta-islands fix, which unions delta marks when an object is revisited from paths with different marks, with a "Looks good" verdict and minor suggestions; Stolee agreed to fix the Signed-off-by email and add a doc comment in v2.
- Tanga Joris posted a patch making `git apply` reject a `diff --git` line at the very end of the input, which `find_header()` previously skipped because of its remaining-size check.
- Yoichi NAKAYAMA posted v4 of the worktree-specific submodule configuration series, resolving symlinks in `submodule.<name>.gitdir` values and shortening the mismatch warning.
- Abhishek Agarwal posted a two-patch series making `git clone` and `git fetch` reject a negative `--jobs` during command-line parsing, instead of silently ignoring it.
- Dimitry Andric reported the git-svn "Duplicate specification" warning from Getopt::Long 2.55 on Debian and Ubuntu and proposed changing `id|i=s` to `id=s` in git-svn.perl.
- keith.hughitt reported that `git worktree list` with `--separate-git-dir` derives the main worktree path from the metadata directory rather than honoring `core.worktree`, and asked whether it should.
- Patrick Steinhardt noted that tree entries with names beyond filesystem limits can still be created via `git-mktree(1)` or `git-hash-object(1)`, so the INT32_MAX limit remains relevant, and proposed documenting the filename length limit in gitdatamodel(7).
