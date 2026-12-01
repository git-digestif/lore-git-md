## Long threads

### fetch: limited-fetch and refmap handling in shallow clones

*Long thread: 91 replies so far from 7 participants over 73 days.*

Harald Nordgren's series reached v17 by month's end, adding `remote.<name>.fetchRefmap`, `remote.<name>.fetchUpstreams`, and `git remote add --limited-fetch` so shallow single-branch clones fetch only tracked branches instead of every remote branch. Reviewers including Phillip Wood and Junio C Hamano debated refmap semantics, tag following with destinationless refmap entries, and `--prefetch` interactions, with v17 addressing test coverage for these corner cases.

### branch: --delete-integrated for squash- and rebase-merged branches

*Long thread: 78 replies so far from 8 participants over 63 days.*

Harald Nordgren's series reached v11, adding `git branch --delete-integrated <pattern>` to delete branches whose changes landed upstream via squash or rebase merges, naming the landing commit. The series fixed crashes on submodule-to-file replacements, made file merges ignore `.gitattributes` drivers, and extended `--dry-run` to `-d`/`-D`. D. Ben Knoble proposed unifying `--delete-merged` and `--delete-integrated` into a single option with modifiers.

### repo: path keys for `git repo info`

*Long thread: 64 replies so far from 6 participants over 124 days.*

K Jayatheerth's GSoC series reached v9, exposing `path.workingtree.*`, `path.superprojectworkingtree.*`, `path.index.*`, and `path.prefix` keys in `git repo info` after renaming and dropping `path.hooks` and `path.cdup` per review feedback. Phillip Wood reviewed v9 as mergeable as-is, with test consolidation deferred to a follow-up series consolidating `repo` and `rev-parse` logic.

### doc: new detached HEAD state guide

*Long thread: 47 replies so far from 5 participants over 55 days.*

Julia Evans's series reached v7, rewriting the detached HEAD explanation as a standalone `git help detached-head` guide dual-purpose with `git-checkout.adoc`. The discussion settled on wording explaining HEAD can store either a branch or commit ID, and including experimental commits without being on a branch. D. Ben Knoble assessed v7 as possibly final with minor tweaks remaining.

### notes: pass the repository through notes.[ch]

*Long thread: 47 replies so far from 5 participants over 28 days.*

Okhuomon Ajayi's series reached v7, storing the repository in `struct notes_tree` and passing it through `notes.[ch]` instead of using `the_repository`, leaving display-notes globals for future work. Christian Couder reviewed v6 and requested commit message improvements that v7 addressed.

### builtin/rerere: convert to subcommands

*Long thread: 44 replies so far from 6 participants over 25 days.*

Patrick Steinhardt's 13-patch series reached v5, converting `git rerere` to `OPT_SUBCOMMAND()` parsing with a documented backwards-incompatible change requiring options after the subcommand. Junio C Hamano accepted the `--skip-locked` placement break and confirmed fixes for stale `diff` documentation and missing synopsis for unknown subcommands.

### credentialStore.lockTimeout config name

*Long thread: 43 replies so far from 5 participants over 76 days.*

Okhuomon Ajayi's Outreachy patch reached v3, adding `credentialStore.lockTimeout` as the preferred name for credential lock retries (matching other millisecond-based lock settings) while keeping `lockTimeoutMS` as a deprecated alias. Junio C Hamano reviewed it as looking good and marked it ready for `next`.

### worktree: treat a branch being rebased or bisected as checked out

*Long thread: 42 replies so far from 8 participants over 30 days.*

Jasper Mayone's series reached v5 then was trimmed to 3 patches, making `git worktree remove` refuse worktrees mid-operation without `--force` and naming the rebasing worktree in `%(worktreepath)`. Junio C Hamano praised the `check_no_operation_in_progress()` design but objected to dropping the `+` marker, leading to the series stopping at 3/5.

### utf8: bounds fixes in utf8_strnwidth() and ANSI escape handling

*Long thread: 38 replies so far from 3 participants over 10 days.*

Dirk Gouders's series reached v6, fixing `utf8_strnwidth()` to respect its length argument and adding `display_mode_esc_sequence_len_counted()` to prevent reading past buffer ends. Junio C Hamano reviewed v6 and said all looks good after earlier rounds addressed array indexing to avoid `s + len` computation and O(n^2) degradation.

### http: exponential backoff, configurable retry status codes, post_rpc() retries

*Long thread: 35 replies so far from 4 participants over 26 days.*

Ravi Mistry's series reached v5, fixing HTTP 429 retry off-by-one counts, adding exponential backoff, configurable `http.retryStatusCodes`, and `post_rpc()` retries restricted to read-only services with a 10-second default `http.retryAfter`. Junio C Hamano said he would mark it ready for `next` barring objections.

## The period in brief

November 2026 saw heavy traffic across 30 active days, with several long-running series reaching new revisions and multiple security and regression fixes landing. Readers should not miss the Git 2.56.1 security release and v2.98.0-rc0 announcement, the partial-clone regression that broke Kubernetes CI and its fix, and Junio C Hamano's new policy ejecting unreviewed topics from `seen`.

## Key developments

### Partial clone regression breaking Kubernetes CI

Patrick Ohly reported that `git merge` in blobless partial clones failed with "not our ref" since commit 5946a564, breaking Kubernetes CI. Kristofer Karlsson traced it to a stale loose-object cache, and Patrick Steinhardt posted a two-patch fix updating the cache on loose writes, verified by Karlsson and reviewed by Derrick Stolee and Junio C Hamano.

### Security releases and v2.98.0-rc0

Junio C Hamano announced Git 2.56.1 and maintenance releases down to maint-2.43 addressing six CVEs on November 10, and announced Git v2.98.0-rc0 on November 30 with 610 non-merge commits from 131 contributors since v2.56.0.

### Policy on ejecting unreviewed topics from `seen`

Junio C Hamano proposed ejecting topics unreviewed for N weeks from `seen`, with discard warnings for stalled series including the `git repo info` path keys and reference-transaction hooks. Patrick Steinhardt called the rule reasonable, and Phillip Wood suggested clarifying that ejected topics can return.

### Segfaults on valueless config settings

Thomas Bachem posted a 15-patch series fixing segfaults when settings like `rebase.missingCommitsCheck` or `remote.*.tagOpt` are given without a value. After review iterations, v3 was marked ready for `next` on November 12, with some settings warning and ignoring missing values while others error.

### `git log --follow` performance regression

Benchmarks showed the `--follow` rename-following change for non-linear history remained far slower than before its regression (335.9s vs 23.5s on linux.git). Junio C Hamano ejected the speedup topic and queued Miklos Vajna's opt-in `--follow=merges` patch instead, marked ready for `next` on November 16.

### Default hash algorithm for Git 3.0

brian m. carlsson posted patches defaulting the hash algorithm to `GIT_HASH_DEFAULT` (SHA-256 in breaking-changes mode) for new repositories, with v4 restructuring `repository_format_configure()` to refuse reinitializing existing repositories with a different hash. Junio C Hamano said the changes look good.

### splitIndex and skipHash corruption

Tanga Joris diagnosed that with `core.splitIndex` and `index.skipHash` both enabled, the shared index was written with a zeroed checksum, corrupting the index and crashing `git status`. Xing Xin posted a fix always hashing the shared index, with benchmarks showing minimal overhead, and Junio C Hamano endorsed the direction.

## In brief

- **Rust gitcore crate move**: Junio C Hamano wrote "... down." on Mike Hommey's patch moving Rust files into a `rust/` subdirectory, citing limited topics in flight.
- **credential-cache daemon races**: Farid Zakaria posted a two-patch fix for startup races when two `git credential-cache store` commands run at once.
- **Shallow boundary commits**: Nakul V S's patch makes the sequencer refuse to revert or cherry-pick shallow boundary commits, with `--allow-shallow-boundary` as override.
- **`@{push}` resolution**: Junio C Hamano reviewed Harald Nordgren's v2 resolving "simple" `@{push}` when pushing to another remote and will queue it.
- **`git describe` distance**: Linus Torvalds' patch fixes miscounted distance with skewed commit dates using generation numbers; Patrick Steinhardt and Derrick Stolee agreed `ensure_generations_valid()` should be called in `describe_commit()`.
- **Connectivity check**: Kristofer Karlsson's patch makes rev-list's `--connectivity-check` ignore replace refs, endorsed by Junio C Hamano as absolutely the right thing to do.
- **Quarantine alternate-refs**: Karlsson's v3 fix for `--alternate-refs` listing the repository's own refs during quarantine was marked ready for `next`.
- **Early option scanning**: Christian Couder's v4 standardizing early option scanning with `early_scan_options()` was marked for `next`.
- **`repo_config_values` freeze**: Junio C Hamano posted a patch freezing the structure against new members in `environment.h`.
- **Governance.adoc**: Antonin Delpeuch submitted a patch adding `Documentation/Governance.adoc` describing current project governance.
- **fsmonitor untracked cache**: Derrick Stolee posted a fix invalidating untracked cache after failed fsmonitor tokens; Ilia K's v2 was queued on the original base after a `next` merge was reverted.
- **Geometric maintenance**: Christoph Weiss reported that geometric maintenance prunes commits without updating the commit-graph, breaking Forgejo health checks.
- **`git replay` merges**: Philippe Blain reported pre-seeding issues when replaying merges with amended first parents in the 2-parent merge support series.
- **Stash index loads**: Phillip Wood's seven-patch series removes duplicate index loads in `git stash push` and `create`.
- **Default object format**: Adam Dinwoodie reported `git init` with `WITH_BREAKING_CHANGES=1` still defaults to sha1; brian m. carlsson confirmed and has a CI fix.
- **Reftable HEAD reflog**: 井上司 reported the reftable backend records stale values in HEAD reflog; tsukasa inoue posted `ref_transaction_resolve_new_oid()` to fix symref reflogs.
- **Switch tracking-config failure**: 井上司 proposed an all-or-none approach for `git switch` when tracking-config writes fail.
- **`test-tool genbytes`**: Kristofer Karlsson's v4 adding `test-tool genbytes` to replace slow `tr(1)` on macOS was marked ready for `next`.
- **Assume-unchanged config**: Hussain Sitamouwala posted a patch moving `assume_unchanged` into repository configuration.
- **Root refs vs pseudorefs**: Andy Koppe's v4 series distinguishing root refs from pseudorefs in docs was called "looked all sensible" by Junio C Hamano.
- **`%gb` reflog placeholder**: Harald Nordgren's v5 series adding `%gb` to name each reflog entry's branch fixed detached HEAD labeling and rebase cases.
- **Range-diff --matched-only**: Harald Nordgren's patch adds `--matched-only` to show only commits corresponding on both sides.
- **Repack cruft-less MIDXs**: Taylor Blau's series adds tree and tag roots for geometric repacks omitting cruft packs from MIDX.
- **Community voting**: Emily Shaffer's proposal for a community voting process continued with Stéphane Glondu proposing Belenios as the platform.
- **Git 3.0 lowercase hex**: brian m. carlsson's v2 removes uppercase hex acceptance in breaking-changes mode; Patrick Steinhardt added it to his todo list.
- **Shallow-clone hint**: Harald Nordgren's v3 adds a `shallowHistory` advice for `<rev>~N` failures, but Junio C Hamano noted no expressed support.
- **Reference-transaction hooks**: Maciej Ciemborowicz's v6 resolves old object IDs in the common hook layer; Junio C Hamano warned he would discard it without review.
- **Moving `path.*` keys**: K Jayatheerth's GSoC series faced discard warnings from Junio C Hamano after a month without review, prompting Justin Tobler's review.
- **Bare --force-with-lease**: Patrick Peroša reported a bare `--force-with-lease` is ignored on remote groups.
- **`git log --graph`**: herr.kaste posted a patch stopping visual roots with columns to their right from being indented.
- **HTTP backoff**: Ravi Mistry posted v2/v3 of the HTTP exponential-backoff series; Junio C Hamano called it a pleasant read.
- **`git repo structure`**: Mark C. Chu-Carroll posted v6/v9 adding degree-of-concern reporting and revision filtering; Patrick Steinhardt sped up object counting and it was marked ready for `next`.
- **CI consolidation**: Patrick Steinhardt posted v2 of CI test-variable consolidation, reviewed as ready for `next`.
- **Path-walk regression**: Derrick Stolee fixed a path-walk regression from Git 2.55.0 dropping blobs from tagged trees.
- **WWW-Authenticate**: Jeff King reviewed the v2 patch preserving WWW-Authenticate headers across HTTP redirects.
- **Sequencer shallow**: Phillip Wood called the v2 sequencer patch refusing shallow boundary commits "definitely moving in the right direction".
- **Send-pack**: Marc Strapetz revived the series inspecting the old tip's tree to avoid resending unchanged blobs.
- **`git log --follow` regression**: b.murauer reported a regression bisected to 304812ed33; patches are in review.
- **Merge --no-overwrite-ignore**: Aniket Gupta's patch adds `preserve_ignored` to `struct merge_options` for real merges.
- **`git apply` crashes**: Tanga Joris posted Outreachy patches fixing crashes on corrupt `diff --git` headers and unused names.
- **Unpack-trees**: Junio C Hamano posted cleanups dropping `USE_THE_REPOSITORY` and renaming parameters.
- **Sideband fix**: Junio C Hamano reviewed Thomas Bachem's sideband fix skipping unrecognized `allowControlCharacters` keywords and marked it ready for `next`.
- **Bundle-URI**: Aniket Gupta's v4/v5 skips unresolvable relative URIs instead of dying; Derrick Stolee gave an LGTM.
- **Size_t fixes**: Elia Pinto posted multiple series using `size_t` for large blobs in grep, diff, archive, apply, pack-objects, and unpack-objects; Kristofer Karlsson fixed `stream_blob()` for blobs over 4GB.
- **`get_follow_remote_head()`**: Matt Hunter suggested passing transport and fetch_config parameters; Junio C Hamano called it "very cleanly done".
- **Imap-send**: Harald Nordgren posted v5 accepting From, Date and Subject headers in any order.
- **Root-refs docs**: Andy Koppe posted v2 adding both to ref types in `gitdatamodel(7)`.
- **Orphaned commit checks**: Wyatt Holden's series adds `checkout.orphanedCommitWarning` to skip the reachability check.
- **`for-each-ref --no-format`**: Abhishek Agarwal posted v2 fixing a segfault by assigning the default format after parsing.
- **`for-each-ref` double free**: Mustafa Bayar fixed a double free when a ref points to a missing object; marked ready for `next`.
- **Promisor-remote fetch**: Christian Couder posted v2 0/8 fixing the missing `promisor-remote` reply in protocol v2 fetch for stateless servers.
- **`ls-remote` crash**: Christian Couder fixed a crash when running outside a repository with promisor config.
- **`git rerere` UI**: Patrick Steinhardt's series makes option placement backwards-incompatible (`git rerere --skip-locked gc` must become `git rerere gc --skip-locked`).
- **Pack index v3**: A 13-patch series adds pack index v3 storing object IDs in both hash algorithms for SHA-1/SHA-256 interoperability.
- **Packfile lifecycle**: Patrick Steinhardt's six-patch series renames functions to `packfile_` prefixes and enforces fd limits process-wide.
- **Graph merge fix**: Dominik Maier's v2 fixes left-skewed merges losing edges; queued for `next`.
- **`GIT_COMMENT_STRING`**: Phillip Wood's v3 adds the comment string to `git var`; Junio C Hamano said "Looking good."
- **Remote-curl --no-thin**: Julian Maurin's v2 forwards `thin` to transport helpers so `git push --no-thin` works over smart HTTP; marked ready for `next`.
- **Filter-branch state-branch**: Dominik Maier's patch validates hex oids in `--state-branch` maps to prevent path traversal; Junio C Hamano said "Looks good. Thanks."
- **Cvsexportcommit**: Dominik Maier converted `system()` calls to list-form to avoid shell metacharacter issues.
- **`strbuf_getwholeline()`**: Junio C Hamano posted a six-patch series fixing the function not clearing its buffer on EOF, fixing bugs in shortlog, `clean -i`, and fast-import.
- **Submodule `^/` URLs**: Stanislav Aleksandrov's RFC resolves `^/` against the superproject remote root; Junio C Hamano is inclined to mark it ready for `next`.
- **T7527 fsmonitor**: Dirk Gouders reported failures bisected to the new Linux fsmonitor listener commit ce48de8b2c.
- **Push self-named group**: wheakerd reported `git push <name>` recurses into thousands of nested processes when a remote group lists a remote of its own name.
- **Combine-diff >32 parents**: Sami Jawhar reported wrong columns at 33 parents; Aniket Gupta posted a fix changing `1<<parent` to `1UL<<parent`.
- **Loose object sizes**: Elia Pinto's v2/v3 hardens loose-object size handling against truncation on 64-bit Windows.
- **Repack --filter-to-loose**: Adithya Chakilam's v2 adds `--filter-to-loose=<dir>` to write filtered-out objects as loose objects; Junio C Hamano flagged reachability concerns.
- **`cat-file` reflog**: Caspar Duregger's series reports out-of-range reflog selectors as missing instead of dying.
- **`setup` hash detection**: brian m. carlsson's v4 restructures hash selection so command-line wins and re-init with different hash is refused.
- **Submodule worktree config**: Yoichi NAKAYAMA's v3 makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled.
- **Status submodule URLs**: Alessio Attilio's v4 warns when `.gitmodules` and `.git/config` URLs differ, suggesting `git submodule sync`.
- **`git history` worktree safety**: Aniket Gupta's v2 refuses to rewrite branches used by other worktrees, fixing a bare-repository hole.
- **EXPENSIVE test lock**: Kaartic Sivaraam's v4 serializes EXPENSIVE tests via a PID-holding hard-link lock; Junio C Hamano called it "Very nice."
- **Read-cache size shortcut**: Curtis Allen Smith's commit removes the "different size means different content" shortcut for regular files when conversion is active; Torsten Bögershausen withdrew his v7 squash.
- **Tree-walk over-long names**: Kristofer Karlsson fixed t1600 EXPENSIVE tests failing on 64-bit platforms by storing name length as `size_t`.
- **Delta-islands**: Derrick Stolee fixed marking where revisited trees kept only first delta marks.
- **`--whitespace=fix` rebase**: Alessio Attilio posted a four-patch series supporting `--whitespace=fix` with `--interactive` rebase.
- **Multi-pack-index**: Justin Tobler posted a five-patch series removing global state from `git-multi-pack-index`.
- **Various documentation**: Julia Evans's `git diff` EXAMPLES rewrite, Jean-Noël Avila's synopsis conversions, and Kristoffer Haugsbakk's BreakingChanges manpage proposal all saw active review.