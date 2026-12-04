## The period in brief

The week of 2026/11/23 through 2026/11/29 saw seven active days of heavy, review-intensive traffic on the Git mailing list. The most consequential movements were Ravi Mistry's HTTP retry and backoff series being marked ready for `next`, Harald Nordgren's v16 of the limited-fetch work for shallow clones, and Aniket Gupta's v2 fixing a bare-repository bug in `git history`'s new worktree protections. Review also advanced on the SHA-1/SHA-256 pack index v3 series and the split-index/`index.skipHash` interaction.

## Key developments

### HTTP retry and backoff series marked ready for `next`
Ravi Mistry posted v5 of the five-patch HTTP transport series closing gaps in the earlier 429 retry support: fixing an off-by-one retry count, adding exponential backoff when Retry-After is absent, retrying transient 5xx errors and read-only POSTs, and clearing slot results before each attempt in `post_rpc()`. Junio C Hamano reviewed the cover letter, accepted the handling of 401/404, and said he will mark the topic ready for `next` unless objections arise.
*Long thread: 35 replies so far from 4 participants over 26 days.*

### Limited fetch for shallow clones reaches v16
Harald Nordgren's v16 of the series preventing shallow single-branch clones from fetching every branch of a newly added remote revised tag-following behavior, refmap handling, and prune semantics. Junio C Hamano reviewed patches 2/7 and 3/7, raising questions about `filter_prefetch_refspec()` interactions with `--refmap=` and destinationless refmap entries, and requested tests for those cases.
*Long thread: 90 replies so far from 7 participants over 69 days.*

### `git history` refuses to rewrite branches used by other worktrees
Aniket Gupta posted v2 of the patch making `git history` refuse to rewrite local branches checked out in another worktree, including during rebase or bisect, fixing the bare-repository bug identified on 11/23 where a branch checked out elsewhere could be moved and desynchronize that worktree. Junio C Hamano reviewed the v2 in detail, calling the single-walk validation clean and the tests good coverage, and suggested documentation clarifications.

### SHA-1/SHA-256 pack index v3 under active review
The 13-patch series adding pack index v3 support -- storing object IDs in both hash algorithms -- drew detailed review from Kaartic Sivaraam and Junio C Hamano. Sivaraam questioned includes and naming in patches 01-05; Hamano warned that computing compat OIDs unconditionally would regress v2 indexing and noted `append_obj_to_pack()` does not populate `.compat_oid`. brian m. carlsson clarified that v1/v2 cannot be used with compatibility object IDs and that a later patch will force v3 when needed.
*Long thread: 12 replies so far from 5 participants over 35 days.*

### Split index always hashed even with `index.skipHash`
blanet posted v2 ensuring the shared index is always hashed even when `index.skipHash` is set, fixing data loss where the shared index was written as `sharedindex.<null OID>` and entries vanished on re-read. Junio C Hamano endorsed the direction as "a good direction to go" and raised an open question about concurrent-update detection when both features are active.

### Read-cache size-change shortcut under conversion withdrawn
Torsten Bögershausen posted v7 of the series removing the "different size means different content" shortcut for files under line-ending conversion, but after Junio C Hamano argued the squash carried forward regressions, Bögershausen withdrew v7 in favor of keeping only Curtis Allen Smith's original commit ad71f84572aa21e58abcc089c9794ad2034abe80. Hamano agreed this was the best way forward.
*Long thread: 23 replies so far from 7 participants over 323 days.*

### remote-curl honors `--no-thin` when pushing
Julian Maurin posted v2 forwarding the thin option through `transport-helper.c` so `git push --no-thin` to a smart HTTP remote no longer sends a thin pack, adding the use case of pushing from a shallow treeless partial clone. Junio C Hamano said he will replace the topic and mark it ready for `next`.

### EXPENSIVE tests serialized to avoid CI OOM
Kaartic Sivaraam posted v4 serializing EXPENSIVE tests via a hard-link lock file in the test results directory, fixing races and deadlocks from earlier versions. Junio C Hamano praised the lock reclaim mechanism as "Neat-o" and "Very nicely done".

## In brief

- **Hash algorithm detection in repository setup** -- brian m. carlsson posted v5 of the fix restructuring selection so command-line `--object-format` wins and existing repositories keep their algorithm; Junio C Hamano offered to squash in a test fix.
- **`^/` server-root-relative submodule URLs** -- Stanislav Aleksandrov's RFC proposes resolving `^/` URLs against the superproject remote's server root; Junio C Hamano objected to calling it an "absolute path" and identified a parsing flaw in `skip_bracketed_host()`.
- **bundle-uri resilience** -- Aniket Gupta posted v4 making clone report and carry on instead of dying on unresolvable relative URIs.
- **utf8 bounds fixes** -- Dirk Gouders posted v6; Junio C Hamano said "All looks good. Will replace. Thanks." *Long thread: 38 replies so far from 3 participants over 10 days.*
- **`branch --delete-integrated`** -- Harald Nordgren posted v11 adding `--dry-run` support that names the operation in errors. *Long thread: 75 replies so far from 7 participants over 58 days.*
- **repack ".keep" race** -- qeesung posted v5 of the three-patch series passing non-kept pack names to pack-objects via `--ignore-pack-keep-from=<file>`.
- **filter-branch state-branch validation** -- Junio C Hamano confirmed the patch fixes a real vulnerability where malformed keys in `filter.map` could write outside the tempdir.
- **commit `--fixup` message sources** -- Erik Cervin-Edin posted v5 allowing `-m`/`-F`/`-c`/`-C` with all `--fixup` variants; plain `--fixup -c` now opens the editor.
- **graph left-skewed merges** -- Dominik Maier's v2 fix was queued and marked ready for `next` by Junio C Hamano.
- **archive `--add-file` fixes** -- Dominik Maier posted v2 deferring stat checks and fixing an out-of-bounds pointer in `write_zip_entry()`.
- **cvsexportcommit shell safety** -- Junio C Hamano gave a "Looks good" verdict on converting `system()` calls to list form.
- **submodule worktree config** -- Junio C Hamano reviewed the series, flagging a symlink canonicalization asymmetry in `submodule_git_dir_matches_current_worktree()`.
- **`git var GIT_COMMENT_STRING`** -- Phillip Wood posted v3; Junio C Hamano said it "looks good."
- **pack-objects missing promisor objects** -- Alessio Attilio posted v5 expanding comments on the best-effort repack pass; Sami Jawhar reported the bug also occurs in depth-2 clones.
- **`repack --filter-to-loose`** -- Adithya Chakilam posted v2; Junio C Hamano raised a data-loss hazard when the destination is the source object directory.
- **Coverity overflow fixes** -- Johannes Schindelin posted v3 across four files; Junio C Hamano called one change "a great simplification." *Long thread: 25 replies so far from 6 participants over 43 days.*
- **imap-send readability** -- Junio C Hamano judged the header-loop patch "looks good to me" and will queue it.
- **notes repository plumbing** -- Okhuomon Ajayi posted v7 of the preparatory series passing the repository through `notes.[ch]`. *Long thread: 47 replies so far from 5 participants over 28 days.*
- **promisor-remote crash fix** -- Christian Couder posted v2 adding a repository parameter and NULL checks for `ls-remote` outside a repository.
- **status submodule URL warnings** -- Alessio Attilio posted v4 warning when `.git/config` and `.gitmodules` URLs differ; Junio C Hamano cautioned about sparse-index iteration.
- **push command quoting** -- Nahid Hasan Sagor's v2 quotes names in suggested push commands; Junio C Hamano called it "Looking good".
- **documentation linter** -- Tuomas Ahola and Junio C Hamano agreed on a v5 plan passing guide names as arguments.
- **worktree add performance** -- Maik Riechert posted a patch cutting `git worktree add --no-checkout` time with 200 linked worktrees from 11.13 ms to 6.77 ms.
- **submodule name handling** -- Yoichi NAKAYAMA posted fixes for `deinit` matching and `add` rejecting ".".
- **fsck verbose count** -- Aniket Gupta posted v2 reporting actual object count; Junio C Hamano raised micronits for v3.
- **cherry-pick unborn branch** -- Wonseok Oh's patch clears saved HEAD OID so `--abort` reports the correct error.
- **submodule linked worktrees** -- Adrian Ratiu posted v2 supporting linked worktrees in recursive checkout.