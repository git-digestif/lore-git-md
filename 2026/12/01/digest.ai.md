# Git mailing list daily digest for 2026/12/01

## Long threads

### branch: let --delete-integrated find squash-merged branches

*Long thread (root 2026/09/29/07-30-30): 79 replies so far from 8 participants over 64 days; 1 message that day.*

Harald Nordgren's series adds `git branch --delete-integrated <pattern>` to `builtin/branch.c`, which deletes branches whose changes landed upstream via squash or rebase merges even when their tips are not reachable, naming the upstream commit in the output. Earlier, v11 was posted with `--dry-run` naming the unsupported operation in its error, and Ben Knoble proposed unifying `--delete-merged` and `--delete-integrated` into a single `--delete-integrated[=merged,squashed,rebased]` option. Today Kristoffer Haugsbakk asked what GitGitGadget did to the Cc list.

### builtin/rerere: convert to use subcommands

*Long thread (root 2026/10/27/10-46-43): 45 replies so far from 6 participants over 36 days; 1 message that day.*

Patrick Steinhardt's 13-patch v5 series modernizes `git-rerere(1)` in `builtin/rerere.c` to parse subcommands with `OPT_SUBCOMMAND()` like other Git commands, including a documented backwards-incompatible change for `--skip-locked` placement. Earlier, Junio C Hamano accepted breaking the flag placement and reviewed the usage-string and `diff` documentation fixes. Today Patrick Steinhardt noted that `OPT_SUBCOMMAND()` has no interface to explicitly mark a subcommand as optional, and that he would rather not add one to avoid encouraging more use of that pattern.

### worktree: treat a branch being rebased or bisected as checked out

*Long thread (root 2026/10/21/17-33-36): 44 replies so far from 8 participants over 42 days; 2 messages that day.*

Jasper Mayone's v5 series makes `git worktree remove` refuse a worktree mid-operation without `--force`, documents reading `%(worktreepath)` safely, and makes `%(worktreepath)` name the worktree rebasing or bisecting a branch. Earlier, patches 4 and 5 (`%(currentworktree)` and the `git branch` "+" marker change) were dropped after Junio C Hamano objected. Today Phillip Wood clarified he had misunderstood the branch list output -- "* (no branch, rebasing topic)" is the HEAD entry while "+ topic" is the branch entry, so keeping the "+" marker makes sense -- and stated the first three patches look fine.

### doc: move BreakingChanges to a manpage

*Long thread (root 2026/09/28/10-41-24): 25 replies so far from 5 participants over 65 days; 1 message that day.*

Kristoffer Haugsbakk's v2 series moves `Documentation/BreakingChanges.adoc` to a `gitbreaking-changes(7)` manpage for visibility via `git help`, replacing message IDs with lore URLs. Earlier, Junio C Hamano decided to proceed with the manpage approach. Today Patrick Steinhardt stated he remains in favor of including the series, ideally with the Git 2.98 release so users can be pointed to what changes in Git 3.0, and judged v2 good enough to be included.

### test-lib: run EXPENSIVE tests one at a time

*Long thread (root 2026/11/19/07-40-31): 23 replies so far from 5 participants over 13 days; 11 messages that day.*

Kaartic Sivaraam's patch serializes EXPENSIVE tests in the test suite via a PID-holding hard-link lock in `TEST_RESULTS_DIR`, fixing CI hangs where memory-hungry tests like t1007's 5GB filtered hash-object test get OOM-killed alongside new t1600 tests. Earlier, v4 was reviewed and Christian Couder suggested an ownership-check helper and stderr messages. Today Sivaraam posted v5, squashing the test patch into the main one and adding the `remove_expensive_lock_owned_by_` helper, `#`-prefixed stderr lock messages, and a comment acknowledging the owner re-check is not a complete race fix.

## The day in brief
Patrick Steinhardt backed including the BreakingChanges manpage series with Git 2.98, and Kaartic Sivaraam posted v5 of the EXPENSIVE-test serialization fix incorporating review feedback. Nicolas Riebesel confirmed a Linux fsmonitor bug where edits in subdirectories of a renamed directory are missed.

## Notable threads

### fsmonitor (Linux): edits in subdirectories of a renamed directory are missed
Nicolas Riebesel confirmed on released git 2.56.0 that after `git mv old new`, `git status` reports only the top-level edit while the subdirectory edit is traced under the old path, silently causing later edits to be missing from `git add -A`. He identified the cause in `fsm-listen-linux.c`: after `rename_dir()`, `register_inotify()` recurses into subdirectories and `add_watch()` hits the `EEXIST` early return, leaving watch descriptors mapped to old paths. Setting `core.fsmonitor=false` is the only workaround he knows.

### history: refuse to rewrite branches used by other worktrees
Aniket Gupta's v2 patch makes `git history` refuse to rewrite local branches checked out in another worktree, using `branch_checked_out()` so rebasing or bisecting branches count as used. Today Patrick Steinhardt called the checks "somewhat broken" because `head_target` verifies pre-rewrite state rather than pending ref updates; Phillip Wood explained the check must run before rewriting so `git history reword` does not make the user edit a message only to then refuse; and Gupta answered that the early check is deliberate, `rebase_in_progress()` is not obsolete, and he will document the bisect refusal in v3.

### tree-walk: reject tree entries whose name length overflows an int
Kristofer Karlsson's patch fixes EXPENSIVE t1600 tests failing since 53d5cfc3b8 by changing `len` to `size_t` in `decode_tree_entry()` and rejecting names longer than `INT_MAX`. Today Patrick Steinhardt suggested checking against `INT32_MAX` for identical behavior on all platforms, and Karlsson agreed, saying he will change to `INT32_MAX` for a v2 reroll.

### bundle-uri: do not die on unresolvable relative URIs
Aniket Gupta's v5 series lets the bundle code report an unresolvable relative URI and lets the clone carry on, dropping the bundle from the list. Today Patrick Steinhardt asked for range-diffs in future submissions, called the `remote_url`/`remoteurl` pair ugly, and flagged inconsistent map handling; Gupta explained the removal came from Junio's v4 review and proposed dropping the bundle in both broken cases in v6.

### dir: ignore CRLF-empty and space-only lines in pattern files
Aniket Gupta's v3 patch skips calling `add_pattern()` when a trimmed line in a pattern file is empty, fixing `git check-ignore foo/` matching a zero-length pattern. Today Patrick Steinhardt said the change "looks obviously good to me" and suggested clarifying `gitignore(5)`; Gupta answered that the cone-mode sparse-checkout effect is more than cosmetic -- one such line prints two warnings and disables cone matching -- and will update the docs in a v4.

## In brief
- Patrick Steinhardt judged the promisor-remote crash fix without a repository good enough, confirming both new tests fail without the changes.
- Patrick Steinhardt suggested renaming `get_object_count()` to `get_parsed_object_count()` in the fsck connectivity-message patch; Aniket Gupta agreed for v4.
- Patrick Steinhardt said the v5 "setup: fix hash algorithm detection" patch looks good to him.
- Patrick Steinhardt objected to making `git history squash` default to commits not in the upstream, calling it too magical, but remains open to good arguments.
- Patrick Steinhardt and brian m. carlsson both said Toon Claes's patch making `feature.experimental` default to SHA-256 looks good, with Steinhardt noting it should land after the setup-default-hash-algo topic.
- Patrick Steinhardt reviewed the push shell-quoting patch; Nahid Hasan Sagor agreed to simplify comments and trim the tests in v3.
- Todd Zullinger suggested the NonStop 2.98.0-rc0 build failure stems from commit 8d3a673147 hard-coding the `.gch` suffix, proposing `.pch` or `NO_PRECOMPILED_HEADER`.
- Laveesh Bansal posted v4 of the series making `git reflog expire` expire each reflog only once, with a NEEDSWORK comment about worktree prefixes.
- Alessio Attilio posted v5 of the series making `git status` warn when submodule URLs in `.gitmodules` and `.git/config` diverge.
- Justin Tobler posted v2 of the series removing global state from `builtin/multi-pack-index.c`, incorporating review feedback on option ordering and documentation. *Long thread (root 2026/11/30/21-54-56): 10 replies so far from 2 participants over 2 days; 11 messages that day.*
- Xing Xin posted a patch basing `git status`'s "results were cached" remark on the untracked cache rather than `core.fsmonitor`.
- Alessio Attilio submitted a patch keeping tree entry path lengths as `size_t` in `tree-walk.c` so oversized paths are not truncated.
