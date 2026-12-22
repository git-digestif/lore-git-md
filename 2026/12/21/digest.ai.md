# Git mailing list daily digest for 2026/12/21

## The day in brief

Git v2.98.0 was announced as available, comprising 707 non-merge commits since v2.56.0 from 161 contributors. In the December "What's cooking" report, Junio C Hamano warned that too many "Needs review" topics remain in `seen` and introduced two new topics: a `git objects` builtin and an `AGENTS.md` guardrails file. Several long-running series saw substantive review exchanges, including the shallow-repo fetch refmap work and the push/status rebase hints.

## Notable threads

### Git v2.98.0 release announcement

Junio C Hamano announced that Git v2.98.0 is available at the usual places, with tarballs at kernel.org and the `v2.98.0` tag present in the public repositories. The release comprises 707 non-merge commits since v2.56.0, contributed by 161 people, 83 of them new contributors.

### What's cooking in git.git (Dec 2026, #05)

Junio C Hamano reported that Git 2.98 has been tagged and warned that too many "Needs review" topics remain in `seen`; unless the situation improves before mid-January, he will probably kick them out and stop accepting new topics without positive reviews, noting that a one-liner "Looks good to me" is not a review. In the cooking section, `ps/objects-builtin` introduces a `git objects` builtin command for backend-agnostic object database operations with `pack`, `unpack`, `optimize`, and `verify` subcommands, while `ps/agents-guardrails` adds a root-level `AGENTS.md` steering AI agents toward project guidelines and barring them from authoring prose or unguided changes, plus simplified AI guidance in `SubmittingPatches`; both need review.

### Guardrails for agents via AGENTS.md

Patrick Steinhardt posted `[PATCH v2 0/2]` "Introduce guardrails for agents", a reroll that explicitly discourages blind use of AI, rewords instructions to address the agent rather than the reader, and adds a commit simplifying the `SubmittingPatches` guidance on recommended AI use to "debugging or reviewing their own patch series before submitting them to the mailing list". Patch 2/2 adds an `AGENTS.md` file with agent rules (do not write code before the user states the intended change, do not write commit messages, cover letters, or reviewer replies, do not submit or publish on the user's behalf) plus best-practice and security-boundary guidance. Junio C Hamano affirmed the proposed `SubmittingPatches` wording with "Good." Harald Nordgren called the approach reasonable and less blindly AI-critical than the proposed AGENTS file, and noted that copy-pasting from chatgpt.com into the editor is outdated since the work is now done inside VScode or Claude Code.

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread (root 2026/09/19/14-47-26): 104 replies so far from 7 participants over 94 days; 4 messages that day.*

Harald Nordgren's v17 series adds `remote.<name>.fetchUpstreams`, `remote.<name>.fetchRefmap`, and `git remote add --limited-fetch` so a shallow single-branch clone does not download every branch of a newly added remote. Today he confirmed the remaining review-identified gaps on a `--limited-fetch` remote: `git remote rename` leaves `fetchRefmap` pointing at the old `refs/remotes/<old-name>/` location, online `git remote show` reports none of the branches tracked through `fetchRefmap`, `git push --force-with-lease` is rejected with "stale info" although the remote-tracking branch is current, and `git branch --delete-merged` would delete a branch that pushes to its own upstream. He proposed making rename update `fetchRefmap` and move the refs, making online `git remote show` list these branches, and making both the force-with-lease and delete-merged paths use the same lookup as `@{push}`, and acknowledged both gaps as correct.

### status, push: handle a push branch rebased onto a newer upstream

Harald Nordgren's six-patch series makes `git status` and `git push` hints recognize when a push branch was cleanly rebased onto a newer upstream and suggest `git push --force-with-lease`. Today Junio C Hamano identified edge cases: a `git push origin this:that` while on branch `that` still sets `REJECT_NON_FF_HEAD` because `transport_print_push_status()` compares against the remote destination ref, and the clean-rebase check in patch 6/6 reads the local remote-tracking ref instead of the server's rejected tip, so a stale local ref could drop the "git pull" option and advise only a force push that would fail. Harald Nordgren agreed to add the omitted "Note about fast-forwards" sentence, set `REJECT_NON_FF_HEAD` only when the current branch is what was pushed, offer the force push only when the remote-tracking ref is at the tip the server reported, and run the clean-rebase check only under that same condition.

## In brief

- branch `--delete-integrated` / `--remove-worktrees`: Junio C Hamano agreed refactoring the branch-finding logic into a shared location callable from both `git branch` and `git worktree` is a good first step; Harald Nordgren proposed moving the feature to `git worktree remove --delete-merged` / `--delete-integrated`; Junio later found `removable_worktree()` misses a linked worktree running `git bisect start --no-checkout`. *Long thread (root 2026/09/29/07-30-30): 90 replies so far from 8 participants over 84 days; 5 messages that day.*
- `rm --cached` staging `.gitmodules` removal: Junio C Hamano flagged issues in `git_config_remove_section_in_mem()` (NULL buffer, UTF-8 BOM, line continuations) and `remove_path_from_gitmodules_in_index()` (first `path =` entry wins, a memory leak, missing symlink check), and that keeping the `is_staging_gitmodules_ok()` check under `--cached` breaks sequential removal of multiple submodules.
- `git shell` custom command `argv[0]`: Abhishek Agarwal posted a patch restoring the full path as `argv[0]` for custom commands run via `git shell -c`, reversing an unintentional regression from c75841687b that made Gitea exit with status 1 when run through a symlink.
- read-cache shared index `skipHash`: Tanga Joris reported that Xing Xin had sent a fix for the same shared index hash problem, now in `next` as `xx/split-index-skip-hash`, and suggested his own patch could be dropped in favor of that one.
- upload-pack slow fetches from a shallow repository: Junio C Hamano reviewed Harald Nordgren's v2 patch, which sends the repository's known shallow grafts via `for_each_commit_graft()` instead of a full history traversal, and concluded "Looking good."
- upload-pack `wait-for-done` without haves: Junio C Hamano traced the client behavior and called Sam Reis's fix "Tricky but looks correct"; Patrick Steinhardt agreed it "looks good to me" and raised whether the client should also avoid sending `wait-for-done` in the first place.
- compat/regex `pure` attribute: Zunnoor Awan removed `__attribute((pure))` from `re_string_fetch_byte_case()` in `compat/regex/regex_internal.c`, which broke character classes when the compiler does not inline the call; Patrick Steinhardt reproduced the failures on Clang 21.1.8 and confirmed the fix matches upstream.
- `objects` builtin v3: Patrick Steinhardt posted `[PATCH v3 0/9]`, moving generic verification of flags passed to `odb_generate_pack()` into the generic ODB layer and setting up `git objects verify` like `git-fsck(1)` to avoid lazy-fetching missing promisor objects.
- negotiator parse commits before queueing: Junio C Hamano gave "Looking good" to both the default and skipping negotiator patches in v3, which set `SEEN` only after parsing succeeds.
- **status reword for a missing upstream branch**: Junio C Hamano reviewed the push_creates() check and the reworded format_missing_upstream() message suggesting "git push" to create the missing upstream, concluding "Looking good."

- status submodule URL mismatch warnings: Junio C Hamano reviewed v6, corrected two factual errors in the commit messages, and assessed the series as having "got much better than the previous iterations."
- `history` refusing to rewrite branches used by other worktrees: Junio C Hamano praised the v3 commit message but identified a remaining flaw where `--update-refs=head` fails when the target commit is not an ancestor of HEAD. *Long thread (root 2026/11/23/10-39-11): 26 replies so far from 5 participants over 29 days; 1 message that day.*
