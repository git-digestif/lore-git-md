# Git mailing list daily digest for 2026/12/01

## The day in brief

Review discussion moved several series forward: the EXPENSIVE-test serialization patch reached v5 with lock-handling hardening, the `git history` worktree-safety patch drew a detailed exchange about its race window, and the tree-walk over-long-name fix settled on a platform-independent `INT32_MAX` limit. The proposed `worktree.sharedFile` mechanism drew skepticism in favor of hooks or documentation, and a Linux fsmonitor bug was confirmed with a reproduction.

## Notable threads

### worktree: sharing root files with linked worktrees via `worktree.sharedFile`

Bhushan Gaikwad's patch proposes a multi-valued `worktree.sharedFile` setting so that `worktree add` creates absolute symbolic links from a new linked worktree to configured root-level files in the primary worktree, for files like `.env` that must stay identical across worktrees. Answering D. Ben Knoble's review questions, Gaikwad conceded that without symlink support v1 fails the whole `worktree add` and removes the new worktree, explained that nested paths were rejected in v1 only to keep it small, and outlined a v2 that would allow nested paths, follow `worktree.useRelativePaths` for link style, and default to copying with an opt-in `worktree.sharedFileMode` of `symlink`. Eric Sunshine said he is similarly negative on the automatic proposal as too specialized for the generic worktree mechanism, though he found Gaikwad's alternative of documenting a post-checkout hook recipe in `git-worktree(1)` reasonable and suggested a sample hook in `.git/hooks/` might be better. Patrick Steinhardt agreed the use case is too niche and a hook is the better solution, questioning whether a hook is needed at all and suggesting a small wrapper script around `git-worktree(1)` could suffice.

### `git history` refusing to rewrite branches used by other worktrees

The v2 patch makes `git history` refuse to rewrite local branches containing the target commit and checked out in another worktree, matching `git branch -f` and `git rebase --update-refs`, using `branch_checked_out()` so rebases and bisects count as used. Patrick Steinhardt called the checks "somewhat broken" for two reasons: `head_target` validates the pre-rewrite state rather than pending ref updates from `handle_reference_updates()`, so the `--update-refs` case is missed; and even if all were detected, validating before old and new commit IDs are gathered leaves a race where a worktree starts using a branch mid-rewrite. He also asked whether `branch_used_elsewhere()` makes `rebase_in_progress()` obsolete for non-current worktrees. Phillip Wood replied the check must run before rewriting so a reword does not make the user edit a message only to then refuse, and sketched a race-free design using a `$GIT_DIR/history/ref-updates` file, calling the current checks a good first step. Aniket Gupta answered point by point, said v3 will fix the missed `--update-refs` case by checking the same refs that get updated, and acknowledged the race, agreeing the ref-updates-file idea could close it but suggesting it be left for later.

### test-lib: serializing EXPENSIVE tests to avoid CI OOM

*Long thread (root 2026/11/19/07-40-31): 23 replies so far from 5 participants over 13 days; 11 messages that day.*

The series makes `test-lib` run tests marked `EXPENSIVE` one at a time through a lock file in `TEST_RESULTS_DIR`, after CI sanitizer jobs on 16GB runners began hanging in `t1007` when new multi-gigabyte tests in `t1600` ran alongside it. Following Christian Couder's hardening suggestions, Kaartic Sivaraam posted v5, squashing the v4 test patch into the main one, introducing a `remove_expensive_lock_owned_by_()` helper used both when releasing and when reclaiming a stale lock, sending lock messages to stderr as `#` comments, and adding a comment acknowledging the owner re-check narrows but does not fully fix the stale-lock race. Patrick Steinhardt's nits on v4 were resolved in the exchange, including why the owner re-check exists and why the retry path only fires when the lock is absent.

### tree-walk: rejecting tree entry names that overflow an int

Kristofer Karlsson's patch fixes `decode_tree_entry()` in `tree-walk.c` storing a tree entry name length in an `int`, which wraps for the 2^32-2-byte names used by the EXPENSIVE tests in `t1600` and made CI fail with "malformed mode in tree entry" after a size_t change. The fix changes `len` to `size_t` and rejects names longer than `INT_MAX`. Patrick Steinhardt endorsed the change but suggested checking against `INT32_MAX` instead so behavior is identical on all platforms. Karlsson agreed, accepted `INT32_MAX` as a safe limit never larger than `INT_MAX` on any supported platform, and said he will use it in a v2 reroll, while pushing back on documenting the limit since real filesystem limits are far below 2^31.

### worktree: treating a rebased or bisected branch as checked out

*Long thread (root 2026/10/21/17-33-36): 44 replies so far from 8 participants over 42 days; 2 messages that day.*

Jasper Mayone's v5 series makes `git worktree remove` refuse a worktree mid-operation without `--force`, documents reading `%(worktreepath)` safely, and makes `%(worktreepath)` name the worktree rebasing or bisecting a branch; earlier discussion had already dropped patches 4 and 5 (`%(currentworktree)` and the `git branch` "+" marking) after Junio C Hamano objected to the latter. Phillip Wood clarified that he had misunderstood the output format -- `* (no branch, rebasing topic)` is printed with HEAD while `+ topic` is the branch entry, so keeping the "+" makes sense -- and said the first three patches look fine and that keeping those three while dropping 4 and 5 makes sense.

## In brief

- Patrick Steinhardt said he remains in favor of including Kristoffer Haugsbakk's series moving `BreakingChanges` to a `gitbreaking-changes(7)` manpage, ideally with the Git 2.98 release, and that v2 is already in good enough shape. *Long thread (root 2026/09/28/10-41-24): 25 replies so far from 5 participants over 65 days; 1 message that day.*
- Patrick Steinhardt reviewed v5 of the hash-algorithm detection fix in `setup` and said "This version looks good to me".
- Toon Claes posted a patch teaching `feature.experimental` to default new repositories to SHA-256 alongside the reftable backend, still overridable via `init.defaultObjectFormat`, `GIT_DEFAULT_HASH`, or `--object-format=`; Patrick Steinhardt said it looks good but should land after the default-hash-algo series, and brian m. carlson called the default sensible.
- Nicolas Riebesel confirmed on git 2.56.0 that with `core.fsmonitor` on Linux, edits in subdirectories of a renamed directory are reported under the old path and missed from `git status`; the root cause is `register_inotify()` hitting the `EEXIST` early return so watch descriptors keep old paths, and `core.fsmonitor=false` is the only workaround.
- Aniket Gupta posted v3 of the fix ignoring CRLF-empty and space-only lines in pattern files; Patrick Steinhardt judged the code change obviously good and suggested clarifying `gitignore(5)`, and Gupta explained the zero-length pattern makes `git check-ignore foo/` report the directory as ignored and breaks cone-mode sparse-checkout.
- Patrick Steinhardt reviewed v5 of the bundle-uri series that stops clones from dying on unresolvable relative URIs, asking for range-diffs and flagging an inconsistency in when a bundle entry is dropped; Aniket Gupta explained the v5 map-removal rationale and proposed dropping the bundle in both cases in v6.
- Patrick Steinhardt approved the v2 fix for the `git ls-remote` crash without a repository when replying to a promisor-remote advertisement, confirming both new tests fail without the changes.
- Patrick Steinhardt reviewed the fsck patch reporting the real object count in the "Checking connectivity" message, proposing to rename `get_object_count()` to `get_parsed_object_count()`; Aniket Gupta agreed for v4.
- Justin Tobler posted v2 of the series removing global state from `builtin/multi-pack-index.c`, incorporating review feedback on option parsing, synopsis wording, and option ordering. *Long thread (root 2026/11/30/21-54-56): 10 replies so far from 2 participants over 2 days; 11 messages that day.*
- Xing Xin submitted a patch basing `git status`'s "results were cached" remark on the untracked cache being used rather than on `core.fsmonitor`, since the untracked cache is what actually caches the enumeration.
