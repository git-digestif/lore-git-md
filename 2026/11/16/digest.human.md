# Git mailing list daily digest for 2026/11/16

## The day in brief

Okhuomon Ajayi's `credentialStore.lockTimeout` rename was marked ready for `next`; Junio C Hamano said he would mark Miklos Vajna's `--follow` work and Patrick Steinhardt's `git repo structure` memory fix ready, though the latter remains "Needs review". Steinhardt posted a 12-patch pluggable commit-graph series, and two partial-clone lazy-fetch bugs were reported.

## Notable threads

### credentialStore.lockTimeout config option

*Long thread: 43 replies so far from 5 participants over 76 days; 2 messages that day.*

Okhuomon Ajayi's Outreachy patch adds `credentialStore.lockTimeout` to `builtin/credential-store.c` and `Documentation/config/credential.adoc` as the preferred name for the credential storage lock retry timeout, keeping `credentialStore.lockTimeoutMS` as a deprecated synonym. The motivation is that the other file-lock retry settings, such as `rerere.lockTimeout`, `reftable.lockTimeout`, `core.filesRefLockTimeout`, `core.packedRefsTimeout`, and `core.configLockTimeout`, are measured in milliseconds without spelling the unit in the name. The tests in `t/t0302-credential-store.sh` verify that `lockTimeout=0` wins over `lockTimeoutMS=500` when both are set. After earlier rounds folded the zero-timeout tests into a loop over both variable names and put the naming justification in the commit message, Junio C Hamano reviewed the patch as looking good and marked the topic ready for `next`.

### Optional --follow rename tracking for non-linear history

Miklos Vajna's series speeds up `git log --follow` following renames for non-linear history and makes the merge-following behavior optional through the `log.follow` configuration, since following the path separately for each parent of a merge costs more. In v2 the documentation explains that the `merges` value follows the path separately for each parent at higher cost, giving users context to decide whether to enable it, and config parsing now reports a proper error for invalid values. Patrick Steinhardt reviewed the v2 range-diff and concluded that this version looks good to him, and Junio C Hamano said he would mark the topic ready for `next`.

### Faster, lower-memory object counting in git repo structure

*Long thread: 9 replies so far from 4 participants over 4 days; 8 messages that day.*

Patrick Steinhardt posted v2 of a two-patch series in `builtin/repo.c` that only parses objects as needed and does not fully parse trees when counting objects for `git repo structure`, motivated by an out-of-memory failure in a very large repository. Derrick Stolee called the memory reduction from 3.4 GiB to 0.7 GiB impressive. Kristofer Karlsson said the v2 range-diff addresses his only nit and that he is happy with this version. Junio C Hamano said he would mark the topic ready for `next`, though the status remains "Needs review".

## In brief

- Patrick Steinhardt confirmed the rerere subcommand conversion makes `--skip-locked` valid only after the subcommand, and Junio C Hamano decided to accept the backwards-incompatible change: "Let's break it and have the users fix their scripts." *Long thread: 32 replies so far from 6 participants over 21 days; 3 messages that day.*
- Jasper Mayone retracted patches 4/5 and 5/5 of the worktree series after Junio C Hamano objected to not marking a branch being bisected, stopping the series at 3/5. *Long thread: 41 replies so far from 8 participants over 27 days; 3 messages that day.*
- לירון עדן reported that in a blobless partial clone, `index-pack` lazily fetches REF_DELTA bases that are already in the pack being indexed, causing recursive thin-pack fetches.
- Patrick Steinhardt agreed that Andy Koppe's "root refs vs pseudorefs" documentation series looks sensible and should be ready. *Long thread: 31 replies so far from 4 participants over 26 days; 1 message that day.*
- Junio C Hamano judged Hardik Kumar's replacement of the `!` operator with `test_must_fail` in four test files sensible and said he will queue it.
- Google -- Mergify reported a partial-clone regression where a cherry-pick lazy-fetches a blob it just wrote; Patrick Steinhardt confirmed a fix is already in flight and the reporter verified it.
- Andreas Wendleder reported that a linked-worktree submodule hits a `BUG()` in `validate_submodule_legacy_git_dir()` when switching branches with `submodule.recurse=true`.
- Patrick Steinhardt posted a 12-patch series introducing pluggable commit graphs, moving storage path derivation into the "files" object database backend.
