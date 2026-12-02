# Git mailing list daily digest for 2026/12/01

## Long threads

### branch: let --delete-integrated find squash-merged branches

*Long thread: 79 replies so far from 8 participants over 64 days; 1 message that day.*

This series adds `git branch --delete-integrated <pattern>` to `builtin/branch.c`, deleting branches whose changes landed upstream via squash or rebase merge and naming the upstream commit in the output. Earlier, Harald Nordgren posted v11 with `--dry-run` error improvements, and Ben Knoble proposed unifying the two delete options into one with modifiers. Today Kristoffer Haugsbakk asked what GitGitGadget did to the Cc list.

### builtin/rerere: convert to use subcommands

*Long thread: 45 replies so far from 6 participants over 36 days; 1 message that day.*

Patrick Steinhardt's series modernizes `git-rerere(1)` in `builtin/rerere.c` to parse subcommands with `OPT_SUBCOMMAND()`; v5 documents the `--skip-locked` placement change, fixes stale `git rerere diff` documentation, and restores the synopsis for unknown subcommands. Earlier, Junio C Hamano accepted breaking `--skip-locked` placement. Today Patrick Steinhardt noted that `OPT_SUBCOMMAND()` has no way to mark a subcommand as optional, and that he would rather not add one.

### worktree: treat a branch being rebased or bisected as checked out

*Long thread: 44 replies so far from 8 participants over 42 days; 2 messages that day.*

Jasper Mayone's series makes `git worktree remove` refuse a worktree mid-operation without `--force` and makes `%(worktreepath)` name the worktree rebasing or bisecting a branch. Earlier, the `%(currentworktree)` patches were dropped after Junio C Hamano objected. Today Phillip Wood clarified that "* (no branch, rebasing topic)" is the HEAD entry while "+ topic" is the branch's own entry, reviewed the first three v5 patches as fine, and agreed dropping the rest makes sense.

### doc: move BreakingChanges to a manpage

*Long thread: 25 replies so far from 5 participants over 65 days; 1 message that day.*

Kristoffer Haugsbakk's series turns `Documentation/BreakingChanges.adoc` into a `gitbreaking-changes(7)` manpage, keeping a stub file and replacing message IDs with lore URLs. Today Patrick Steinhardt said he remains in favor of including the series, ideally with the Git 2.98 release so users can see what changes in Git 3.0, and judged v2 good enough.

### test-lib: run EXPENSIVE tests one at a time

*Long thread: 23 replies so far from 5 participants over 13 days; 11 messages that day.*

Kaartic Sivaraam's patch serializes EXPENSIVE tests in `test-lib.sh` with a PID-holding hard-link lock, fixing CI OOM hangs when memory-hungry tests run together. Earlier, v4's hard-link scheme was praised as "very nicely done". Today reviewers discussed the remaining stale-lock race window; Kaartic Sivaraam posted v5 with a `remove_expensive_lock_owned_by_` helper, stderr lock messages, and t0000 subtests.

## The day in brief
Patrick Steinhardt backed including the BreakingChanges manpage series with Git 2.98, and Kaartic Sivaraam posted v5 of the EXPENSIVE-test serialization fix after a round of review. Nicolas Riebesel confirmed an fsmonitor bug on Linux where edits in subdirectories of a renamed directory are silently missed.

## Notable threads

### fsmonitor (Linux): edits in subdirectories of a renamed directory are missed
Nicolas Riebesel confirmed the bug on git 2.56.0: after `git mv old new`, `git status` reports only `new/top.txt` while the subdirectory edit is traced as `old/sub/f.txt`, silently missing from `git add -A`. He traced the cause in `fsm-listen-linux.c`: after `rename_dir()`, `add_watch()` hits the `EEXIST` early return, leaving watch descriptors mapped to old paths. Setting `core.fsmonitor=false` is the only workaround he knows.

### 2.98.0-rc0 does not build on NonStop x86
rsbecker reported that 2.98.0-rc0 fails on NonStop x86 with "c99: error: Invalid input file extension" for `tools/precompiled.h`. Todd Zullinger pointed at commit 8d3a673147, which hard-coded the `.gch` suffix, and proposed switching to `.pch` or defining `NO_PRECOMPILED_HEADER`.

### history: refuse to rewrite branches used by other worktrees
Aniket Gupta's patch makes `git history` refuse to rewrite branches checked out in another worktree, counting rebasing or bisecting as used. Patrick Steinhardt called the checks "somewhat broken" and racy; Phillip Wood explained the check must run before rewriting so `git history reword` does not make the user edit a message only to then refuse. Aniket Gupta answered that `rebase_in_progress()` is not obsolete and committed to documenting the bisect refusal in v3.

## In brief
- Patrick Steinhardt objected to `git history squash` defaulting to the commits not in the upstream as too magical, preferring the status quo.
- Aniket Gupta posted v3 ignoring CRLF-empty and space-only lines in pattern files; Patrick Steinhardt called it obviously good.
- Patrick Steinhardt suggested `INT32_MAX` in the tree-walk name-length overflow fix; Kristofer Karlsson agreed to use it in v2.
- Patrick Steinhardt flagged inconsistent bundle-list map removal in v5 3/3; Aniket Gupta proposed dropping the bundle in both cases in v6.
- Patrick Steinhardt suggested renaming `get_object_count()` to `get_parsed_object_count()` in the fsck connectivity patch; Aniket Gupta agreed for v4.
- Justin Tobler posted v2 of the multi-pack-index de-globalization series with review feedback incorporated. *Long thread: 10 replies so far from 2 participants over 2 days; 11 messages that day.*
