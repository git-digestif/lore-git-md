# Git mailing list daily digest for 2026/11/20

## The day in brief

Christian Couder posted a reworked series that fixes the missing promisor-remote reply in protocol v2 fetch while consolidating capability writing in `connect.c`. Harald Nordgren sent v9 of `git branch --delete-integrated`, fixing a crash when a submodule was replaced by files on both sides, and Junio C Hamano reviewed it in detail. Aniket Gupta reported that the ls-files untracked-cache change holds `index.lock` for a whole cold-cache scan, breaking a concurrent `git add`.

## Notable threads

### promisor-remote reply missing from protocol v2 fetch

Christian Couder posted v2 of an 8-patch series fixing the client not sending a `promisor-remote=...` reply with `fetch` protocol v2 commands, which it already did for `ls-refs` and `bundle-uri`. The series refactors the three client-side functions in `connect.c` that write protocol v2 capabilities so that only `write_command_and_capabilities()` does, fixes `fetch-pack` to always send the reply -- covering HTTP servers, where each request uses a separate upload-pack process, and object-ID-only fetches where no `ls-refs` is sent -- and documents the requirement in `Documentation/gitprotocol-v2.adoc`. The series applies cleanly on maint (v2.56.1) and touches 9 files with 322 insertions and 66 deletions, including new tests in `t/t5710` and a new HTTP test script `t/t5711`.

### `git branch --delete-integrated` for squash-merged branches

*Long thread: 66 replies so far from 7 participants over 53 days; 7 messages that day.*

Harald Nordgren posted v9 of the 4-patch series adding `git branch --delete-integrated <pattern>`, which deletes a branch when some upstream commit contains all of its changes even if the tip is unreachable, as with GitHub squash or rebase merges, naming that commit in the output. v9 fixes `--delete-integrated` dying with "unable to read blob object" when a path was a submodule at the fork point and both the branch and upstream replaced it with different regular files; such a branch is now kept, with a new test. Junio C Hamano reviewed the series: he objected to the generic `branch_opted_out` helper name and proposed either an operation-specific name or a parameterized `branch_opted_out("main", "deleteMerged")`, asked for test coverage of `--dry-run --delete-integrated`, of the `deleteMerged` opt-out, and of `--quiet`, and disagreed with requiring `--dry-run` to be paired with `--delete-merged`/`--delete-integrated`. He concluded the v8-to-v9 changes looked OK.

### ls-files reusing the untracked cache

Aniket Gupta reported a problem in the series letting `git ls-files` reuse and update the untracked cache: with `core.untrackedCache=true` and a cold cache, the patch holds `index.lock` for the entire working-tree scan, so a concurrent `git add` fails with "fatal: Unable to create '.git/index.lock': File exists" (reproduced with 60k untracked files). He noted that master does not do this and that `cmd_status()` locks only after collecting, and asked whether the lock needs to be taken before reading, suggesting that `verify_index_from()` appears to handle skipHash and locking after `fill_directory()`.

## In brief

- Andrei Șova submitted a fix for `git clone --revision` with SHA-256 commit hashes, where the refspec item was created before the destination hash algorithm was set up; Junio C Hamano asked for a clearer commit message and a reordering, and Andrei replied that the reorder hits a circular dependency and proposed not initializing ref prefixes under `--revision`.
- Junio C Hamano corrected the v2 test-lib patch running EXPENSIVE tests one at a time: he fixed a commit hash, and flagged a TOCTOU race in the lock mechanism and a deadlock risk if a process is killed between creating the lock and writing its PID.
- Aniket Gupta reported that `--cherry-mark` makes `git status` much slower on diverged branches (10000 commits on both sides: 60ms to 500ms); Harald Nordgren called the slowdown "bad" but worried the suggested two-pass approach could confuse users.
- Reviewers weighed in on Dominik Maier's config patch skipping backslash-continued lines when matching sections: Junio C Hamano flagged a possible breaking change and a declaration-after-statement warning; Phillip Wood argued it is a bug fix for an unlikely corner case but raised carriage-return handling.
- Aniket Gupta asked whether he could send a patch making `git history` refuse to update a branch checked out in another worktree, covering a reported fixup case.
