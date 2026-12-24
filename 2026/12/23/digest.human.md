# Git mailing list daily digest for 2026/12/23

## The day in brief

The v6 reroll of the fix for `git repack -d` losing objects to a `.keep` file appearing mid-run arrived with a production reproduction confirming the fix. Junio C Hamano queued the `--prune-tags` documentation update to `next` and proposed marking the `remote.<name>.fetchRefmap` series ready for `next` after a clean review.

## Notable threads

### repack: don't lose objects to a ".keep" that appears mid-run

This series fixes `git repack -d` losing objects when a `.keep` file appears on a pack repack had already decided to delete: repack now tells pack-objects which packs it may delete, and pack-objects ignores `.keep` files on those packs. qeesung posted the v6 reroll; since v5, 1/3 stops the cruft walk from fetching promised objects one at a time in treeless clones and skips commits present only in a stale commit-graph, and 3/3 writes the non-kept packs file to the pack directory as `non-kept-packs_XXXXXX` so a concurrent `git prune` cannot remove it. Harald Nordgren reproduced the object loss twice on Git 2.98 in a repository with 30+ linked worktrees and VS Code autofetch, explaining that since 452b12c2e0 made geometric repack the default after fetches, concurrent fetches into one object store can trigger the race under default settings. He confirmed v6 fixes it (objects missing in 0 of 6 attempts versus 4 of 6 on the base), found patches 2/3 and 3/3 correct, suggested a t7703 case, and provided a Tested-by tag.

### fetch: document that --prune-tags needs --force to update tags

This documentation and test series for `git fetch` clarifies in `Documentation/config/fetch.adoc`, `Documentation/git-fetch.adoc`, and `builtin/fetch.c` that `--prune-tags` needs `--force` to update tags, with tests in `t/t5516-fetch-push.sh` covering a tag deleted on the remote. Junio C Hamano reported that v5 looks good alongside Patrick's OK and is already queued on `os/fetch-prune-tags-doc`, cooking in `next`.

### fetch: add remote.<name>.fetchRefmap

*Long thread: 109 replies so far from 7 participants over 96 days; 5 messages that day.*

This series lets a shallow single-branch clone fetch only the branches that local branches track, instead of every branch of a newly added remote, by adding `remote.<name>.fetchRefmap` (where fetched refs are stored) and `remote.<name>.fetchUpstreams` (what to fetch), both set by `git remote add --limited-fetch`. After v18 addressed v17 review gaps in `git remote rename`, `git push --force-with-lease`, `git branch --delete-merged`, `@{push}`, and `git remote show` for fetchRefmap-only remotes, Junio C Hamano today gave patch 5/7 a "Looking good" verdict. On patch 3/7 he identified two minor `--prefetch` limitations and a branch double-listed as both new and tracked. He said the v17 issues look cleanly addressed and proposed marking the topic ready for `next` unless others object soon. Harald Nordgren agreed with the limitations and said brace-style and double-listing fixes are ready locally for a follow-up.

## In brief

- Johannes Sixt reviewed and queued Wolfgang Faust's v3 series replacing git-gui's "loose objects" prompt with automatic maintenance after each commit, deferring the documentation patch until patches 1 and 2 merge downstream.
- Junio C Hamano said Divyanshu Chandra's v3 patch replacing raw `test -f` and `! test -e` assertions in `t/lib-submodule-update.sh` with `test_path_is_*` helpers looks good and will be queued and marked ready for `next`.
- Junio C Hamano gave Harald Nordgren's v2 seven-patch series on `git status` and `git push` hints for a push branch rebased onto a newer upstream a "Looking good" verdict, but advised waiting until hn/fetch-refmap reaches `next` before rebasing; Harald Nordgren agreed. *Long thread: 21 replies so far from 3 participants over 79 days; 11 messages that day.*
- Kristofer Karlsson submitted a patch plugging a leak in `set_connectivity_errors()` in `builtin/receive-pack.c`, clearing the environment `strvec` whether or not each connectivity check passes, with a test in `t/t5410-receive-pack.sh` verifying only the broken ref is rejected.
- Adam Dinwoodie reported intermittent failures (roughly 1 in 160 runs) in t7450's parallel submodule clone test on v2.98.0 and older releases, suggesting an environment-dependent window condition.
- Matthias Urlichs posted a three-patch series teaching `git worktree move` and `git worktree remove` to handle worktrees with submodules when safe; Jasper Mayone suggested naming the submodule's worktree path in the mid-bisect error, which Matthias Urlichs accepted.
- Junio C Hamano gave the v2 HTTP retry series (trace2 logging of the triggering status code plus `http.maxTotalRetryTime`) a "Looks good to me" verdict.
- Junio C Hamano reviewed Matt Hunter's v3 `remote.<name>.followRemoteHEAD` lazy evaluation series, giving the documentation fix a "Looks good to me" verdict and raising minor commit-message points on the other two patches. *Long thread: 22 replies so far from 3 participants over 67 days; 3 messages that day.*
