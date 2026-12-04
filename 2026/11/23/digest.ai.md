# Git mailing list daily digest for 2026/11/23

## The day in brief

Aniket Gupta's patch making `git history` refuse to rewrite branches checked out in other worktrees drew review that surfaced a bare-repository bug he confirmed and plans to fix in a v2. brian m. carlsson posted v4 of the hash-algorithm detection fix in the setup code, and Aniket Gupta's v4 bundle-uri series won Derrick Stolee's approval. The RFC for `^/` server-root-relative submodule URLs generated pointed review, including a parsing flaw in scp-style URL handling.

## Notable threads

### `git history` refusing to rewrite branches used by other worktrees

Aniket Gupta posted a patch for `git history` addressing the case where rewriting a commit also moves every local branch descending from it: if another worktree has such a branch checked out, that worktree's index and working tree stay behind and show staged changes nobody made, and a rebase in progress on the branch later fails. The patch refuses to proceed when `branch_checked_out()` finds a branch containing the target commit that is used by a worktree (counting branches being rebased or bisected), skips the current worktree's own branch, refuses under `--dry-run` as well, and points to `--update-refs=head` via the existing `advice.historyUpdateRefs` hint. Phillip Wood called it a useful improvement, asked about a rebase running in the same worktree and about `--update-refs=head` checks, and suggested reusing the existing revision walk via decorations. Junio C Hamano identified a bug: in a bare repository whose HEAD points at a branch checked out in another worktree, the current-worktree skip lets `git history drop` move that branch and desync the other worktree. Aniket Gupta confirmed the bug reproduces and said v2 will ask the other worktrees whether they use the current branch instead of skipping it by name, with tests, and will fix the log message.

### `^/` server-root-relative submodule URLs

Stanislav Aleksandrov's RFC proposes resolving a submodule URL starting with `^/` against the superproject's remote from the root of the server, like `../` but absolute, keeping protocol, user, host and port; it fails for superprojects cloned from a local path or without a remote, and for `<transport>::<address>` remotes. D. Ben Knoble reviewed the RFC, asking whether the implementation would prevent later local-path support, whether the rationale should go into the commit message, proposing an explicit list of URL forms in `git-submodule.adoc`, questioning the suppressed warning and the hand-rolled parsing in `root_relative_url()`, and doubting that `^//evil.example.com/x.git` is a security issue. Junio C Hamano objected that calling `^/` an "absolute path" is misleading for scp-style URLs like `git@host:group/super.git`, proposing "paths relative to the server-root", and identified a parsing flaw in `skip_bracketed_host()`: it scans for `@[` past the first slash, so a remote like `host:dir/@[x]:y/repo.git` yields a corrupt URL, and the scan should stop at the first slash.

### setup hash algorithm detection, v4

brian m. carlsson posted v4 of "setup: fix hash algorithm detection", restructuring hash selection so a command-line choice wins, an existing repository's algorithm is kept, and otherwise environment, config, then `GIT_HASH_DEFAULT` apply, with a loud refusal to reinitialize with a different hash; v4 updates the commit message and comment and adds tests. Junio C Hamano said the v4 changes look good, confirmed the reported bug mechanism (`REPOSITORY_FORMAT_INIT` sets `.hash_algo` to `GIT_HASH_DEFAULT`, but `read_repository_format()` overwrites it to `GIT_HASH_SHA1_LEGACY` when version is -1), suggested simplifying a guard to `repo_fmt->version >= 0`, and reported a test script bug where `test_when_finished` does nothing in a subshell. brian m. carlsson said they would do a reroll.

### bundle-uri: do not die on unresolvable relative URIs, v4

Aniket Gupta posted v4 of the three-patch series: `relative_url_gently()` lets callers carry on instead of `die()`, `relative_url()` names the original URL in its failure message, and the bundle code reports an unresolvable relative URI as an error instead of aborting the clone. Derrick Stolee said "This version LGTM" and agreed the toggle to bring back `die()` need not be in this series. Junio C Hamano noted that a failing bundle entry stays in the list's hashmap with a NULL uri, so `fetch_bundle_uri_internal()` may emit an extra "error: bundle '<id>' has no uri" after the error already issued; Aniket Gupta confirmed this reproduces with a server-advertised bad entry and said he will drop the bundle from the list when its URI cannot be resolved in v5, with a test.

### branch: `--delete-integrated` finding squash-merged branches, v10

*Long thread (root 2026/09/29/07-30-30): 71 replies so far from 7 participants over 56 days; 1 message that day.*

Harald Nordgren's v10 of the series adding `git branch --delete-integrated` makes the file merge a plain text merge that ignores merge drivers set in `.gitattributes` (so a `union` driver can no longer cause a branch to be deleted although its change is nowhere upstream), fixes a branch that replaced a file or submodule with a directory never being found as landed, makes `--dry-run` work with `-d` and `-D`, prints the "Deleted"/"Would delete" messages from one table of templates, and renames the opt-out helper to `opted_out_of_delete_merged()`. Earlier, v9 had fixed `--delete-integrated` dying with "unable to read blob object" when a path was a submodule at the fork point and both sides replaced it with different regular files. Junio C Hamano reviewed v10, acknowledging `--dry-run` now works with `-d` and `-D` but noting it is still not supported for branch creation and renaming, and proposed that those errors state "--dry-run is not supported yet for branch creation/renaming".

## In brief

- Adrian Ratiu posted v2 of "submodule: support linked worktrees in recursive checkout", fixing crashes and breakage when a submodule is a linked worktree of its repository; patch 5/5 accepts a linked worktree as the submodule's git dir by validating the worktree's common dir against the submodule name.
- Wonseok Oh's patch clears the saved HEAD OID to the null OID when cherry-picking onto an unborn branch so `--abort` reports "cannot abort from a branch yet to be born" instead of "Could not parse object"; Phillip Wood reviewed it as a good immediate fix and traced the underlying behavior to older commits.
- **Junio C Hamano reviewed v5 utf8 bounds fixes**: Junio C Hamano gave detailed feedback on all four v5 patches, flagging nits like sign-off order and assertion types, and said the series is "in a very good shape" apart from those issues. Dirk Gouders replied to the patch 1 review. *Long thread (root 2026/11/16/18-56-59): 35 replies so far from 3 participants over 8 days; 6 messages that day.*

- Johannes Schindelin posted v2 of the five-patch Coverity overflow series, including a zero-length guard in `archive-tar.c`, `size_t` byte positions in `http.c`, an `int` return for `write_in_full()`, and an overflow check in `approxidate()` in `date.c`.
- Wasswa Edson's v2 converts `git credential` subcommand dispatch to `OPT_SUBCOMMAND()`; Laveesh Bansal reviewed all three patches with a detailed write-up and added a Reviewed-by trailer, and Junio C Hamano called the write-up really helpful.
- Toon Claes stated that no one at GitLab is currently planned to work on the `git-history(1)` worktree issue and welcomed Aniket Gupta to pick it up, asking to be Cc'd for review.
- Dirk Gouders resent v4 of "doc/gitcli: minor fixes"; Junio C Hamano approved the commit message rewording and typo fix but flagged the "When an argument" to "When arguments" pluralization as a regression that omits guidance for names existing as both file and branch.
