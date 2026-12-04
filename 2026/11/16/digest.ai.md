# Git mailing list daily digest for 2026/11/16

## The day in brief

Three topics were marked ready for 'next' today: the credential-store `lockTimeout` rename, the `git repo` object-counting speedup, and the `--follow=merges` option for `git log`. Two partial-clone lazy-fetch bugs were also reported, one with an in-flight fix already confirmed working.

## Notable threads

### credential-store: add lockTimeout config option

*Long thread (root 2026/09/02/08-31-37): 43 replies so far from 5 participants over 76 days; 2 messages that day.*

Okhuomon Ajayi's Outreachy patch adds `credentialStore.lockTimeout` as the preferred name for the credential lock retry timeout, keeping `credentialStore.lockTimeoutMS` as a deprecated synonym; the value stays in milliseconds, matching other file-lock retry settings such as `rerere.lockTimeout` and `core.packedRefsTimeout` that omit the unit from the name. The v3 series rewords the commit message to explain why the unit is dropped and rebases onto current master. Junio C Hamano reviewed the patch as looking good and marked the topic ready for 'next'.

### log: make --follow following renames for non-linear history optional

Miklos Vajna's series makes the per-parent rename following that `git log --follow` gained for non-linear history opt-in: plain `--follow` behaves as before, while `--follow=merges` and a matching `log.follow=merges` configuration follow the path separately in each parent of a merge at higher cost. The v2 documentation explains that cost so users can decide whether to enable it, and config parsing now reports a proper error for invalid values. Patrick Steinhardt reviewed the v2 range-diff and concluded the version looks good to him; Junio C Hamano said he would mark the topic ready for 'next'.

### builtin/repo: improve counting of objects

*Long thread (root 2026/11/13/11-46-16): 9 replies so far from 4 participants over 4 days; 8 messages that day.*

Patrick Steinhardt's two-patch series reduces the memory footprint and speeds up `git repo structure` in very large repositories by only parsing objects as needed and not fully parsing trees in `builtin/repo.c`. Earlier, Kristofer Karlsson had suggested rewording a comment that overstated the dependency on pre-parsed commits; v2 adopts the "should ... in theory" wording. Today Patrick Steinhardt posted v2, Kristofer Karlsson said the range-diff addresses his only nit and that he is happy with the version, Derrick Stolee called the memory reduction (3.4 GiB to 0.7 GiB) impressive and said he is happy with v2, and Junio C Hamano marked the topic ready for 'next'.

### t: use test_must_fail instead of NOT operator

Hardik Kumar's patch replaces the `!` operator with `test_must_fail` in four test files (`t/t5564-http-proxy.sh`, `t/t6030-bisect-porcelain.sh`, `t/t7400-submodule-basic.sh`, `t/t9001-send-email.sh`) where a git command is expected to fail, so that a crash or a kill by signal fails the test instead of being accepted as an expected failure. Junio C Hamano reviewed the changes as sensible and said he will queue the patch, noting his understanding that the author selected only the simple cases where the leading `!` was the sole issue; Hardik Kumar confirmed that was deliberate.

### partial clone lazy-fetches a blob it just wrote

Google -- Mergify reported that since Git 2.54.0 a cherry-pick in a blob:none partial clone can lazy-fetch a blob the cherry-pick just wrote to the local object store, bisected the regression to 5946a564cd, and analyzed that the loose object cache is not refreshed when a new loose object is written. Patrick Steinhardt identified the issue as known with a fix already in-flight and asked for testing; after the two patches on master made the cherry-pick succeed and the new test pass, he acknowledged the confirmation.

## In brief

- לירון עדן reported that in a blobless partial clone, `index-pack` starts a nested lazy fetch for REF_DELTA bases already inside the pack being indexed when the server sends a thin pack without ofs-delta; the prefetch loop in `fix_unresolved_deltas()` in `builtin/index-pack.c` does not skip in-pack bases, causing recursive fetches of thousands of in-pack objects on Azure DevOps Services.
- Andreas Wendleder reported that with `submodule.recurse=true`, switching branches in a superproject worktree whose submodule is a linked worktree aborts with a `BUG()` in `validate_submodule_legacy_git_dir()` in `submodule.c`, and with `extensions.submodulePathConfig` enabled the same setup dies with a message recommending the already-enabled extension.
- Jasper Mayone retracted patches 4/5 of the worktree series (the `%(currentworktree)` atom and the `git branch` marking change) after Junio C Hamano objected, asking to stop the series at 3/5; Phillip Wood had separately questioned the atom's design. *Long thread (root 2026/10/21/17-33-36): 41 replies so far from 8 participants over 27 days; 3 messages that day.*
- Patrick Steinhardt confirmed the v4 rerere subcommand series makes `--skip-locked` valid only after the subcommand, a backwards-incompatible change; Junio C Hamano decided to break it and have users fix their scripts. *Long thread (root 2026/10/27/10-46-43): 32 replies so far from 6 participants over 21 days; 3 messages that day.*
- Jasper Mayone confirmed v7 of the `--delete-integrated` series addresses his earlier points, ran t3200 with his added tests (all passing), and added a Tested-by tag. *Long thread (root 2026/09/29/07-30-30): 58 replies so far from 7 participants over 49 days; 1 message that day.*
- Julia Evans posted v7 of the detached HEAD guide, adding a sentence about experimental commits without a branch and clarifying the dual-purpose commit message; Junio C Hamano asked for a final fresh-eyes review before merging to 'next'. *Long thread (root 2026/10/07/14-52-01): 46 replies so far from 5 participants over 41 days; 2 messages that day.*
- Patrick Steinhardt agreed the v4 "root refs vs pseudorefs" documentation series looks sensible and should be ready. *Long thread (root 2026/10/22/21-28-48): 31 replies so far from 4 participants over 26 days; 1 message that day.*
- Patrick Steinhardt judged the v2 http-backend patch dropping strbuf pre-sizing "good enough"; Junio C Hamano concurred the miscounted preallocation is pointless work.
- Patrick Steinhardt reviewed the v2 fix for the `git for-each-ref --no-format` segfault as looking good overall, preferring consistency with `git branch` and `git tag`.
- **Tanga Joris plans leak fix in parse_git_diff_header() for v3**: Adding free() before the assignment makes the test pass under SANITIZE=leak; he will include it as a preparatory patch in v3 along with a cover letter and range-diff.

- **Verbose default for git history**: Jelle van der Waa said replies favor verbose as default with opt-out; he will drop the `--verbose` option and follow `commit.verbose`.
