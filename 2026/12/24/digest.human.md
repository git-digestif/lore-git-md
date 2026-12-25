# Git mailing list daily digest for 2026/12/24

## The day in brief

Harald Nordgren posted v13 of the branch/worktree deletion series, moving the feature from `git branch` to `git worktree remove`, and Jasper Mayone reported a dry-run mismatch for worktrees mid cherry-pick or revert. Junio C Hamano objected to unilaterally changing when the `receive-report` hook fires, and Ben Boeckel posted a related `git describe` fix that also covers v1 commit graphs.

## Notable threads

### worktree remove --delete-merged and --delete-integrated

*Long thread: 95 replies so far from 8 participants over 87 days; 2 messages that day.*

This series adds a way to delete branches that were merged via squash or rebase and therefore are not reachable from the upstream, together with the worktrees checked out on them, so that one-worktree-per-topic setups do not leave gigabytes of checkouts behind. Previously the discussion had centered on a `git branch --remove-worktrees` option, which Junio C Hamano objected to because the branch-plus-worktree pair is created with `git worktree add -b`, so the reverse operation belongs in `git worktree`. Today Harald Nordgren posted v13 of the 13-patch series, which drops `git branch --remove-worktrees` in favor of `git worktree remove --delete-branch`, `--delete-merged` and `--delete-integrated`, moves the branch deletion code to `branch.c` and the worktree removal checks to `worktree.c`, reports skipped worktrees with reasons including one in the middle of a bisect, lets `--force` remove worktrees with modified or untracked files or submodules and `--force` twice remove locked ones, and fixes deletion of a branch checked out in two worktrees and of a stacked branch's base. Jasper Mayone then reported that `git worktree remove --dry-run --delete-merged` promises to remove a linked worktree in the middle of a cherry-pick or revert, but the real run refuses with a fatal error from the child process instead of a "Skipping" line; he suggested `worktree_blocks_removal()` needs the same `check_no_operation_in_progress()` check that single-path `git worktree remove` uses, and noted merge conflicts with `next` in `builtin/worktree.c` around that check and around untracked-files handling in `worktree_has_changes()`.

### receive-report hook without a requested report

Olivier Campeau's patch changes `git-receive-pack` in `builtin/receive-pack.c` so that the `receive-report` hook runs after reference updates even when the client did not request a status report, with the output discarded in that case, so hooks can observe every push. Today Junio C Hamano objected that unilaterally changing the existing hook to trigger when it used to be silent would break server operators who rely on its current behavior, and suggested keeping the existing hook as-is while adding a separate new hook so both use cases are served.

### describe distance with skewed commit dates

*Long thread: 25 replies so far from 9 participants over 55 days; 1 message that day.*

Linus Torvalds's patch fixes `git describe` in `builtin/describe.c` miscounting the commit distance when commit dates are skewed, as happens in the kernel tree where rebased merges keep their original committer dates, by taking commit generation numbers into account when ordering commits; without a commit graph the old behavior remains. Today Ben Boeckel posted a related patch series that addresses the same commit-date-skew issue and works for both v1 and v2 commit graphs, noting that he suspects the patch under consideration fails with v1 commit graphs but has not tested it, that his series includes test cases for v1, that rapid merge sequences can place commit dates within Git's 1-second resolution, and that he offers to adapt the patch to handle `--exact` and `--no-exact` if desired.

## In brief

- Aigeus submitted a patch to `gitdiff_verify_name()` in `apply.c` rejecting `/dev/null` on a `---` or `+++` line without the matching mode line, with four new tests in `t/t4133-apply-filenames.sh`.
- **git shell argv[0] fix v2**: Abhishek Agarwal agreed to send a v2 with `cmdname`, adding a second patch so non-ENOENT exec failures report "cannot exec"; nonexistent commands still say "unrecognized command".

- Junio C Hamano questioned the framing of Manthan Gupta's `object-file.c` patch that recreates a vanished fan-out directory and retries, asking whether the race is specific to `receive-pack` or any object creation racing with `git prune-packed`, and why only `ENOENT` is checked.
- Senthilnathan replied to Junio C Hamano's review of the `rev-parse --glob` detached-form patch, proposing to use `opt_with_value()` to let all required-argument options accept both forms in separate patches while leaving optional-argument options unchanged.
- Qin ShiCheng noted the geometric repack default makes the `.keep` race in `git repack -d` easier to hit, agreed to add a `t7703` test with `--geometric=2 --write-midx`, and will add a Tested-by tag before sending v7.
- Yoichi NAKAYAMA tested Nyan Helsing's submodule `core.worktree` patch and confirmed it resolves the linked-worktree misconfiguration, arguing it should stay separate from his own superproject-side series.
- Ashwani Kumar Kamal posted a `t/t1006-cat-file.sh` patch feeding the resolved OID to the `--batch-check with %(rest)` test so it passes for object names containing whitespace.
- Matt Hunter agreed to incorporate Junio C Hamano's suggested fixes to the `remote.<name>.followRemoteHEAD` lazy-evaluation series, including a heap-allocation-free rework of `get_follow_remote_head()`. *Long thread: 25 replies so far from 3 participants over 68 days; 3 messages that day.*
