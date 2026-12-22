# Git mailing list daily digest for 2026/12/21

## The day in brief

Junio C Hamano announced the Git v2.98.0 feature release and posted the latest "What's cooking" report, which notes the tag and warns that stalled "Needs review" topics in `seen` may be dropped. Harald Nordgren continued the review exchange on his limited-fetch series for shallow clones, acknowledging several remaining gaps in refmap handling that he said can be fixed.

## Notable threads

### Git v2.98.0 release announcement

Junio C Hamano announced that Git v2.98.0 is available at the usual places, comprising 707 non-merge commits since v2.56.0 contributed by 161 people, 83 of them new contributors, with the tarballs published and the `v2.98.0` tag present in all the public repositories.

### What's cooking in git.git (Dec 2026, #05)

Junio C Hamano reported that Git 2.98 has been tagged, and warned that too many "Needs review" topics remain in `seen`; unless the situation improves before mid-January he will probably kick them out and stop taking new topics that have not received positive reviews on the list, noting that a one-liner "Looks good to me" is not a review. Two new topics were introduced: `ps/objects-builtin`, a `git objects` builtin command providing a backend-agnostic home for low-level object database operations starting with the `pack`, `unpack`, `optimize`, and `verify` subcommands (Needs review), and `ps/agents-guardrails`, a root-level `AGENTS.md` file steering AI agents toward project guidelines and security boundaries while barring them from authoring prose or unguided changes on a user's behalf, along with simplified AI guidance in `SubmittingPatches` (Needs review).

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread: 104 replies so far from 7 participants over 94 days; 4 messages that day.*

This v17 series lets a remote fetch only the branches that local branches track, via `git remote add --limited-fetch` setting `remote.<name>.fetchUpstreams` and `remote.<name>.fetchRefmap`. Today Harald Nordgren confirmed and acknowledged the review-identified gaps: after `git remote rename`, `remote.<name>.fetchRefmap` still points at the old `refs/remotes/<old-name>/` location and the refs stay there; the online `git remote show` reports none of the branches tracked through `fetchRefmap`, which he proposed fixing; `tracking_for_push_dest()` can point `@{push}` at a remote-tracking ref excluded by a negative refspec; and on a `--limited-fetch` remote, `git push --force-with-lease` is rejected with "stale info" while `git branch --delete-merged` would delete a branch that pushes to its own upstream. He said both remaining gaps can be fixed.

## In brief

- Junio C Hamano reviewed the status/push series for rebased push branches, identifying edge cases where the force-push hints look up the wrong branch or a stale remote-tracking ref; Harald Nordgren agreed to the proposed fixes.
- Sam Reis's patch makes `upload-pack` acknowledge a `wait-for-done` request without haves; Patrick Steinhardt confirmed the diagnosis and said the fix looks good.
- Abhishek Agarwal posted a patch restoring the full path as `argv[0]` for custom commands run via `git shell -c`, fixing a regression that made Gitea exit silently.
- Patrick Steinhardt posted v2 of the `AGENTS.md` guardrails series; Junio C Hamano affirmed the proposed `SubmittingPatches` wording.
- Harald Nordgren proposed moving the worktree-removal feature from `git branch --remove-worktrees` to `git worktree remove --delete-merged/--delete-integrated`; Junio C Hamano found edge cases in `removable_worktree()`. *Long thread: 90 replies so far from 8 participants over 84 days; 5 messages that day.*
- Tanga Joris noted that Xing Xin's fix for the shared index hash problem is already in `next` as `xx/split-index-skip-hash`, suggesting his own patch could be dropped.
- Zunnoor Awan submitted a patch removing the incorrect `pure` attribute from `re_string_fetch_byte_case()` in `compat/regex`; Patrick Steinhardt confirmed it matches the upstream fix.
- Junio C Hamano reviewed v3 of Aniket Gupta's `history: refuse to rewrite branches used by other worktrees`, praising the commit message but noting a remaining flaw with `--update-refs=head`. *Long thread: 26 replies so far from 5 participants over 29 days; 1 message that day.*
