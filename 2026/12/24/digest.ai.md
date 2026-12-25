# Git mailing list daily digest for 2026/12/24

## The day in brief

Harald Nordgren posted v13 of the 13-patch series for deleting integrated branches and their worktrees, moving the user-facing feature from `git branch` to `git worktree remove`. Aigeus submitted a patch making `git apply` reject `/dev/null` headers that lack a mode line, and Ben Boeckel posted a related series addressing `git describe` commit-date skew for both v1 and v2 commit graphs.

## Notable threads

### branch and worktree deletion of integrated branches

*Long thread (root 2026/09/29/07-30-30): 95 replies so far from 8 participants over 87 days; 2 messages that day.*

This series adds commands to delete branches that were merged via "Squash and merge" or "Rebase and merge" (whose tips are not reachable from upstream) and to remove the worktrees checked out on them, since `git branch --delete-merged` leaves both behind. Earlier rounds debated whether the worktree-removal UI belonged in `git branch --remove-worktrees` or in `git worktree`, with Junio C Hamano insisting that creation and deletion of a branch+worktree pair not be split across two commands. Today Harald Nordgren posted v13 of the 13-patch series, which drops `git branch --remove-worktrees` in favor of `git worktree remove --delete-branch`, `--delete-merged` and `--delete-integrated`, moves branch deletion code to `branch.c` and worktree removal checks to `worktree.c`, reports skipped worktrees with reasons (including one in the middle of a bisect), lets `--force` remove worktrees with modified or untracked files or submodules and `--force` twice remove locked ones, and fixes deletion of a branch checked out in two worktrees and of a stacked branch's base. Jasper Mayone then reported that `git worktree remove --dry-run --delete-merged` promises to remove a linked worktree in the middle of a cherry-pick or revert, but the real run refuses with a fatal error from the child process instead of a "Skipping" line; he suggested `worktree_blocks_removal()` needs the same `check_no_operation_in_progress()` check that single-path `git worktree remove` uses, and noted merge conflicts with `next` in `builtin/worktree.c` around that check and around untracked-files handling in `worktree_has_changes()`.

### apply: reject /dev/null without a mode line

`gitdiff_verify_name()` in `apply.c` only recognizes `/dev/null` on a `---` or `+++` line when `patch->is_new` or `patch->is_delete` has already been set by a "new file mode" or "deleted file mode" line; otherwise the line goes to `find_name()`, which strips one path component and turns `/dev/null` into a file literally named `dev/null`, so a git-style header without the mode line renames a file to `dev/null` while `git apply --check` reports no error. Today Aigeus submitted a patch modifying `gitdiff_verify_name()` to record a `/dev/null` seen on a `---` or `+++` line when the matching flag is not yet set, so that `parse_git_diff_header()` reports an out-of-order error if the mode line appears later or otherwise rejects the header as an unexpected `/dev/null`, along with four new test cases in `t/t4133-apply-filenames.sh` covering `/dev/null` without a mode line and `/dev/null` appearing before the mode line.

### receive-pack: run receive-report hook without a requested report

`git-receive-pack(1)` runs the `receive-report` hook only when the client requests a status report; the hook runs after reference updates have been applied so it can observe the push outcome. The patch proposes always running the hook after reference updates regardless of whether a report was requested, discarding the output when none was. Today Junio C Hamano objected that unilaterally changing the existing `receive-report` hook to trigger when it used to be silent would break server operators who rely on its current behavior, and suggested keeping the existing hook as-is while adding a separate new hook so that both use cases are served.

### describe: count the distance correctly when commit dates are skewed

*Long thread (root 2026/10/31/06-55-03): 25 replies so far from 9 participants over 55 days; 1 message that day.*

Linus Torvalds reported that `git describe` miscomputes the commit distance when commit dates are not reliable, because it walks commits purely in date order and can walk past the actual tagged release, counting commits already included in the release; his fix takes the commit generation number into account when ordering commits. Earlier discussion covered an opt-out `--no-exact` flag with a warning when no commit graph exists, an alternative prototype from Kristofer Karlsson that computes near-exact depth without generation numbers, and test fallout in `t/t6120-describe.sh` under `GIT_TEST_COMMIT_GRAPH`. Today Ben Boeckel posted a related patch series addressing the commit-date-skew issue that works for both v1 and v2 commit graphs; he suspects the patch under consideration fails with v1 commit graphs but has not tested it, notes that rapid merge sequences such as backport-merging followed by `-s ours` syncup merges can place commit dates within Git's 1-second resolution, and offers to adapt the patch to handle `--exact` and `--no-exact` if desired.

### shell: give custom commands their full path as argv[0] again

When `git shell -c` runs a command from `~/git-shell-commands`, it used to give that command `git-shell-commands/<name>` as `argv[0]`; commit c75841687b fixed a string leak but also dropped the line storing that path in `user_argv[0]`, so `argv[0]` became just `<name>`, which breaks programs like Gitea that inspect `argv[0]`. The patch puts the full path back into `user_argv[0]` while leaving `prog` alone. Today Junio C Hamano analyzed the proposed fix, explaining that the earlier leakfix only needed to preserve `prog` via a new variable, flagging that if `execv()` returns on failure the `cmd` pointer goes out of scope without `free()` before `die("unrecognized command ...")`, and sketching a revised block using `cmdname` with `die_errno("execv failed: ...")`. Abhishek Agarwal agreed that v2 will name the variable `cmdname`, noted that a command without the executable bit is currently reported as "unrecognized", and proposed making `-c` mode match interactive mode by dying with "cannot exec '%s'" only when errno is not ENOENT and otherwise falling through to the existing "unrecognized command" message; he will send a v2 with the `argv[0]` fix as 1/2 and the error-message change as 2/2.

## In brief

- Qin ShiCheng noted that the geometric repack default makes the `.keep` mid-run race in `git repack -d` easier to hit, agreed to add a `t7703` test case using `repack -d -l --geometric=2 --write-midx` with a multi-pack-index, and will add a Tested-by tag before sending v7.
- Junio C Hamano questioned the framing of the patch that recreates a vanished fan-out directory in `object-file.c`, asking whether any object creation path (not just `receive-pack`) races with `git prune-packed`, and stressed that the log message must explain why ENOENT specifically is checked.
- Senthilnathan replied to Junio C Hamano's question about the detached `--glob` form in `rev-parse`, arguing that required-argument options should accept both `--opt=val` and `--opt val` while optional-argument options stay unchanged, and plans to use `opt_with_value()` in logically separate patches.
- Yoichi NAKAYAMA tested Nyan Helsing's patch keeping submodule `core.worktree` in worktree-specific config and confirmed it resolves the described problem, arguing it should remain a separate series from his own superproject-config work.
- Toon Claes responded to a clickjacking report about the Git website, apologized for the delayed reply, stated that no compensation or bug bounty is available, and suggested reporting through GitHub advisories for git-scm.com.
- Matt Hunter agreed to incorporate Junio C Hamano's review fixes to the `remote.<name>.followRemoteHEAD` lazy-evaluation series, including commit-message updates and a revised `get_follow_remote_head()` that avoids heap allocation. *Long thread (root 2026/10/18/23-55-07): 25 replies so far from 3 participants over 68 days; 3 messages that day.*
- Kaartic Sivaraam pointed out that `api-trace2.adoc` also shows a stale `cmd_foo()` signature and proposed clearer wording for the `repo` parameter description in `builtin.h`.
- **Chainlint nested heredoc handling**: Kaartic Sivaraam confirmed chainlint handles nested heredocs inside quoted heredocs properly, and leaned against re-rolling the EXPENSIVE-lock test series just for a quote-style nit.

- Ashwani Kumar Kamal posted a patch to `t/t1006-cat-file.sh` feeding the resolved OID to the `%(rest)` batch-check test so it passes for object names containing whitespace.
- Wolfgang Faust explained that the line wrapping in his `maintenance.adoc` patch documenting the `gc.auto` fallback was style matching, not an 80-column requirement.
