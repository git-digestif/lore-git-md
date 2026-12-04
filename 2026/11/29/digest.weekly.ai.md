## The period in brief

The week of 2026/11/23 through 2026/11/29 saw steady, review-heavy traffic across seven active days, with several long-running series reaching new revisions and a few topics marked ready for `next`. Readers should not miss the HTTP retry and backoff series, which Junio C Hamano marked ready for `next`; Harald Nordgren's v16 of the limited-fetch work for shallow clones; and the resolution of the read-cache size-change debate, which ended with only Curtis Allen Smith's original commit kept.

## Key developments

### HTTP retry and backoff series ready for `next`
*Long thread: 35 replies so far from 4 participants over 26 days.*

Ravi Mistry posted v5 of the five-patch HTTP transport series closing gaps in the earlier 429 retry support: fixing an off-by-one retry count, adding exponential backoff when Retry-After is absent, retrying transient 5xx errors and read-only POSTs, and clearing slot results before each request in `post_rpc()`. Junio C Hamano reviewed the v5 cover letter, accepted the handling of 401/404, and said he will mark the topic ready for `next` unless objections arise.

### Limited fetch for shallow clones reaches v16
*Long thread: 90 replies so far from 7 participants over 69 days.*

Harald Nordgren's v16 series changes `git remote add` and fetch refspec handling so a shallow single-branch clone does not download every branch of a newly added remote, using `remote.<name>.fetchUpstreams`, `remote.<name>.fetchRefmap`, and `--limited-fetch`. The revision adjusts tag following to run when a refspec-less fetch stores refs through `--refmap` or `fetchRefmap`, rejects `--refmap` without command-line refspecs when the remote has nothing configured, and stops `--prune` from pruning under destinations in `remote.<name>.fetch`. Junio C Hamano reviewed patches 2/7 and 3/7, asking whether `filter_prefetch_refspec()` breaks `--refmap=` combinations and requesting tests for destinationless refmap entries.

### `git history` learns to respect other worktrees

Aniket Gupta posted v2 of the patch making `git history` refuse to rewrite local branches checked out in another worktree, including during rebase or bisect, fixing the bare-repository bug identified earlier where the current-worktree skip let `git history drop` move a branch and desynchronize another worktree. The v2 uses revision-walk decorations and checks other worktrees for the current HEAD target. Junio C Hamano reviewed the v2 in detail, called the bare-repository handling neat, and judged the tests in `t/t3450-history.sh` solid.

### Split index shared index always hashed

blanet posted v2 ensuring the shared index is always hashed even when `index.skipHash` is set, fixing a bug where both settings together wrote `sharedindex.<null OID>`, causing `git status` to report moved entries as deleted and untracked and fsmonitor to hit a `BUG()`. The patch makes `do_write_index()` take a `skip_hash` parameter while `write_shared_index()` always passes 0, documents the behavior under `index.skipHash`, and adds a test in `t/t1700-split-index.sh`. Junio C Hamano reviewed the commit message as clearly explaining the failure mode and raised an open question about concurrent-update detection.

### Read-cache stops trusting size changes under conversion
*Long thread: 23 replies so far from 7 participants over 323 days.*

This topic changes `ie_modified()` so a changed file size is no longer proof of changed content for regular files when line-ending conversion or input filters are active, preventing `git status` and friends from reporting CRLF-only rewrites as modified. After Torsten Bögershausen posted a squashed v7, Junio C Hamano argued it carried forward regressions from v6 2/2; Torsten then withdrew v7 in favor of keeping only Curtis Allen Smith's original commit ad71f84572aa21e58abcc089c9794ad2034abe80, which Junio agreed is the best way forward.

### SHA-1/SHA-256 pack index v3 under review
*Long thread: 12 replies so far from 5 participants over 35 days.*

This 13-patch series adds pack index v3 support, storing object IDs in both main and compatibility hash algorithms so packed objects can be mapped between SHA-1 and SHA-256. Kaartic Sivaraam reviewed patches 01/13 through 05/13, raising issues with includes, double-reload risks, and dead code; Junio C Hamano reviewed 07/13, warning that computing compat OIDs for v2 would regress indexing. brian m. carlsson clarified that v1/v2 cannot be used with compatibility object IDs and that a later patch will force v3 when a compatibility algorithm is in use.

### `^/` server-root-relative submodule URLs proposed

Stanislav Aleksandrov's RFC proposes resolving submodule URLs starting with `^/` against the superproject remote's server root, so a forked superproject at a different path depth keeps working. D. Ben Knoble reviewed, asking about later local-path support and documentation restructuring; Junio C Hamano objected to calling `^/` an "absolute path" for scp-style URLs, proposing "paths relative to the server-root", and identified a parsing flaw in `skip_bracketed_host()` that corrupts URLs like `host:dir/@[x]:y/repo.git`.

## In brief

- **Hash algorithm detection**: brian m. carlsson posted v5 of "setup: fix hash algorithm detection", removing an extra check and fixing subshell test bugs; Junio C Hamano offered to squash in a fix-up.

- **repack ".keep" race**: qeesung posted v5 of the three-patch series preventing `git repack -d` from losing objects when a `.keep` appears mid-run, using `--ignore-pack-keep-from=<file>`.

- **filter-branch state-branch map**: A patch validating hex OIDs in the `--state-branch` map received a "Looks good" from Junio C Hamano after he confirmed the vulnerability.

- **utf8 bounds fixes**: Dirk Gouders posted v6; Junio C Hamano said "All looks good. Will replace. Thanks." *Long thread: 38 replies so far from 3 participants over 10 days.*

- **branch --delete-integrated**: Harald Nordgren posted v11 adding `--dry-run` support naming the operation in errors. *Long thread: 75 replies so far from 7 participants over 58 days.*

- **commit --fixup message sources**: Erik Cervin-Edin posted v5 allowing `-m`/`-F`/`-c`/`-C` with all `--fixup` variants; plain `--fixup -c` now opens the editor.

- **graph left-skewed merges**: Dominik Maier's v2 fix for octopus merge rendering was queued by Junio C Hamano and marked ready for `next`.

- **archive --add-file**: Dominik Maier posted v2 deferring stat checks and fixing an out-of-bounds pointer in `write_zip_entry()`.

- **pack-objects missing promisor objects**: Alessio Attilio posted v5 expanding comments on the best-effort pass; Sami Jawhar reported the bug also occurs in depth-2 clones without moved refs.

- **submodule worktree config**: Junio C Hamano reviewed the series, flagging a symlink canonicalization asymmetry in `submodule_git_dir_matches_current_worktree()`.

- **remote-curl --no-thin**: Julian Maurin posted v2 of the push fix; Junio C Hamano said he will mark it ready for `next`.

- **EXPENSIVE test serialization**: Kaartic Sivaraam posted v4 serializing EXPENSIVE tests via a hard-link lock file; Junio praised the lock reclaim as "Neat-o".

- **status submodule URL warnings**: Alessio Attilio posted v4 warning when `.git/config` and `.gitmodules` URLs differ; Junio endorsed the placement in `cmd_status()` but cautioned about sparse index.

- **var GIT_COMMENT_STRING**: Phillip Wood posted v3 adding the variable to `git var`; Junio said it "looks good".

- **notes repository passing**: Okhuomon Ajayi posted v7 of the preparatory series. *Long thread: 47 replies so far from 5 participants over 28 days.*

- **Coverity overflow fixes**: Johannes Schindelin posted v3 across `archive-tar.c`, `http.c`, `wrapper.c`, and `date.c`. *Long thread: 25 replies so far from 6 participants over 43 days.*

- **repack --filter-to-loose**: Adithya Chakilam posted v2; Junio raised a data-loss hazard when the destination is the source object directory.

- **worktree add performance**: Maik Riechert posted a patch using `get_worktrees_without_reading_head()`, cutting median time with 200 linked worktrees from 11.13 ms to 6.77 ms.

- **push shell-quoting**: Nahid Hasan Sagor posted v2 quoting names in suggested push commands; Junio called it "Looking good".

- **submodule name handling**: Yoichi NAKAYAMA posted fixes for `deinit` matching and `add` rejecting ".".

- **fsck --verbose**: Aniket Gupta posted v2 reporting actual object count; Junio raised micronits for v3.

- **promisor-remote crash**: Christian Couder posted v2 fixing `ls-remote` outside a repository.

- **bundle-uri**: Aniket Gupta posted v4 not dying on unresolvable relative URIs.

- **cherry-pick unborn branch**: Wonseok Oh's patch clears saved HEAD OID so `--abort` reports correctly.

- **submodule recursive checkout**: Adrian Ratiu posted v2 supporting linked worktrees.

- **imap-send readability**: Junio C Hamano judged the patch "looks good" and will queue it.

- **cvsexportcommit**: Junio confirmed single-argument `system()` conversion to list form.

- **documentation linter**: Tuomas Ahola and Junio agreed on a v5 plan passing guide names as arguments.