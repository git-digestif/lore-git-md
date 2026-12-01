## Long threads

### fetch: limited-fetch and refmap handling in shallow clones

*Long thread: 91 replies so far from 7 participants over 73 days.*

Harald Nordgren's series addresses the problem that adding a new remote to a shallow single-branch clone installs the default `+refs/heads/*` refspec, causing the next fetch to download every branch of that remote. The series introduces `remote.<name>.fetchRefmap` as a configured default for `--refmap`, `remote.<name>.fetchUpstreams` so a refspec-less fetch retrieves the upstreams of local branches, and `git remote add --limited-fetch`, which becomes the default in shallow repositories unless `-t` or `--mirror` is given. By month's end the series had reached v17, with Junio C Hamano reviewing the refmap semantics and requesting tests for destinationless refmap entries, tag following, and `--prefetch` interactions. Phillip Wood and Junio debated whether a command-line `src:dst` refspec should override or augment the configured refmap, settling on the refmap applying only to entries lacking a destination.

### branch: --delete-integrated for squash- and rebase-merged branches

*Long thread: 78 replies so far from 8 participants over 63 days.*

This series adds `git branch --delete-integrated <pattern>`, which works like `--delete-merged` but also deletes branches whose changes landed upstream through GitHub-style squash or rebase merges, naming the upstream commit in the output. Harald Nordgren posted v11 by month's end, incorporating fixes for a crash when a submodule path was replaced by regular files on both sides, making the file merge a plain text merge that ignores `.gitattributes` drivers, and extending `--dry-run` to `-d` and `-D`. Jasper Mayone confirmed the tests cover the keep cases and added a `Tested-by` trailer. D. Ben Knoble proposed unifying `--delete-merged` and `--delete-integrated` into a single option with modifiers, while Junio C Hamano questioned whether the opt-out helper should extend to `--delete-integrated`.

### repo: path keys for `git repo info`

*Long thread: 64 replies so far from 6 participants over 124 days.*

K Jayatheerth's GSoC series exposes repository paths through `git repo info` with keys such as `path.workingtree.*`, `path.superprojectworkingtree.*`, `path.index.*`, and `path.prefix`, and refactors `get_superproject_working_tree()` to take a `struct repository *`. After a month without review triggered Junio C Hamano's warning that the topic would be discarded, Justin Tobler and Phillip Wood reviewed the series, leading to v9 which renamed several keys, dropped `path.hooks` and `path.cdup` as outdated or redundant, and avoided hyphens in key names. Phillip Wood reviewed the v9 range-diff and said he would be happy for the series to be merged as-is, with test consolidation deferred to a planned follow-up series.

### notes: pass the repository through notes.[ch]

*Long thread: 47 replies so far from 5 participants over 28 days.*

Okhuomon Ajayi's preparatory series makes `notes.[ch]` and its direct callers work on the repository stored in `struct notes_tree` instead of `the_repository`, adding a `notes_tree_or_default()` helper and passing the repository to ref glob helpers and combine_notes callbacks. Christian Couder reviewed v6 and suggested commit-message improvements, leading to v7 by month's end. The display-notes globals and `notes-cache.c` functions remain for future series, and the `KEY_INDEX` and `SUBTREE_SHA1_PREFIXCMP` macros still read `the_hash_algo`.

### doc: new detached HEAD state guide

*Long thread: 47 replies so far from 5 participants over 55 days.*

Julia Evans's series rewrites the detached HEAD explanation into a standalone `git help detached-head` guide, dual-purpose with the DETACHED HEAD section of `git-checkout.adoc`. The thread debated how to describe HEAD for both users who detached by accident and advanced users exploring, with Junio C Hamano proposing a four-point explanation and Evans pushing back on the "developer's mindset" framing. By v7 the series included the agreed wording about making experimental commits without being on a branch, and D. Ben Knoble assessed it as possibly final, suggesting only minor tweaks about backtick-quoting and mentioning `git branch BRANCHNAME ID` to make detached commits findable again.

### builtin/rerere: convert to subcommands

*Long thread: 44 replies so far from 6 participants over 25 days.*

Patrick Steinhardt's 13-patch series modernizes `git-rerere(1)` to use `OPT_SUBCOMMAND()` parsing like other Git commands, making forget, clear, status, remaining, diff, and gc proper subcommands. The conversion includes a documented backwards-incompatible change requiring options after the subcommand, so `git rerere --skip-locked gc` must become `git rerere gc --skip-locked`. By v5 the series documented the UI regression, fixed stale `diff` documentation, and NULL-terminated argv. Junio C Hamano accepted the breaking change and asked that the `gc` commit message describe the deliberate regression.

### credentialStore.lockTimeout config name

*Long thread: 43 replies so far from 5 participants over 76 days.*

Okhuomon Ajayi's Outreachy patch adds `credentialStore.lockTimeout` as the preferred name for credential lock retries, keeping `lockTimeoutMS` as a deprecated alias. She justified the unit-less name by noting that other millisecond-based file-lock settings such as `rerere.lockTimeout`, `reftable.lockTimeout`, and `core.filesRefLockTimeout` omit the unit, unlike the old `credentialStore.lockTimeoutMS`. Junio C Hamano reviewed v3, said it looks good, and marked the topic ready for `next`.

### worktree: treat a branch being rebased or bisected as checked out

*Long thread: 42 replies so far from 8 participants over 30 days.*

Jasper Mayone's series makes `git worktree remove` refuse a worktree mid-rebase, `git am`, bisect, or cherry-pick without `--force`, documents reading `%(worktreepath)` safely, and makes `%(worktreepath)` name the worktree rebasing or bisecting a branch. After Junio C Hamano objected to the `%(currentworktree)` patch and the removal of the `+` marker, Mayone agreed to drop patches 4/5 and stop the series at 3/5. Phillip Wood suggested using a hash map for `branch_checked_out_worktree()` lookups, which was incorporated in v5.

### utf8: bounds fixes in utf8_strnwidth() and ANSI escape handling

*Long thread: 38 replies so far from 3 participants over 10 days.*

Dirk Gouders's series fixes `utf8_strnwidth()` in `utf8.c` disregarding its `len` argument and corrects its comment, adding `display_mode_esc_sequence_len_counted()` that takes a length parameter and never reads past a buffer end. v6 used an array index in the `_counted` variant to avoid computing `s + len` and O(n^2) degradation, passing `SIZE_MAX` in the NUL-terminated wrapper. Junio C Hamano reviewed v6 and said all looks good, requiring only chronological sign-off and minor wording changes.

### http: exponential backoff, configurable retry status codes, post_rpc() retries

*Long thread: 35 replies so far from 4 participants over 26 days.*

Ravi Mistry's series closes gaps in HTTP 429 retry support: fixing an off-by-one retry count and Retry-After timing, adding exponential backoff without a Retry-After header, configurable `http.retryStatusCodes`, `post_rpc()` retries for read-only services only, and a 10-second default `http.retryAfter`. Patrick Steinhardt objected to retrying non-idempotent POSTs like pushes, leading v4 to restrict `post_rpc()` retries to read-only services. By v5 Junio C Hamano said he would mark it ready for `next` barring objections.

## The period in brief

November 2026 covered 30 active days of heavy, eventful traffic on the Git mailing list, with multiple long-running series reaching advanced review stages and several regressions surfacing in production. A reader should not miss the partial-clone regression that broke Kubernetes CI and Patrick Steinhardt's fix for the stale loose-object cache, Junio C Hamano's new policy of ejecting unreviewed topics from `seen` after a month, and the coordinated security release Git 2.56.1 addressing six CVEs.

## Key developments

### Partial clone lazy-fetch regression and fix

Patrick Ohly reported that `git merge` in a blobless partial clone failed with "not our ref" since commit 5946a564, breaking Kubernetes CI PR merges. Kristofer Karlsson traced the root cause to the loose object cache: writing a loose object did not update the cache, so existence checks wrongly reported newly written objects as missing, triggering a spurious promisor fetch. Patrick Steinhardt posted a two-patch fix adding `loose_cache_mark_seen()` to update the cache on each loose write, with a regression test in `t/t5616-partial-clone.sh` that Karlsson verified fails without the fix. Derrick Stolee and Junio C Hamano also reviewed it as looking good.

### Ejecting unreviewed topics from `seen`

Junio C Hamano proposed a rule that topics unreviewed for N weeks are ejected from `seen`, with notices for those lingering over a month, and sent discard warnings for stalled series including the `git repo info` path keys and the reference-transaction hook fix. Patrick Steinhardt called the rule reasonable, noting evicted topics can be re-added if interest returns, and Phillip Wood suggested clarifying that ejected topics can return to lessen contributor worry. Junio agreed to add [Discarded] heading text stating removed topics "can be resubmit if they gained enough interest and showed good fit to the system in the future."

### Git 2.56.1 security release and v2.98.0-rc0

Junio C Hamano announced coordinated security releases Git 2.56.1 and maintenance tracks down to maint-2.43 addressing six CVEs, with Todd Zullinger noting the cited GitLab work item links appeared inaccessible to normal users. On the last day of the month, Junio announced Git v2.98.0-rc0, comprising 610 non-merge commits since v2.56.0 from 131 contributors, 71 of them new.

### Segfaults on valueless config settings

Thomas Bachem posted a 15-patch series fixing segfaults when settings such as `rebase.missingCommitsCheck`, `core.alternateRefsCommand`, `fetch.bundleCreationToken`, `grep.patternType`, `remote.*.tagOpt`, and `color.blame.*` are given without a value. Phillip Wood suggested warning and falling back to "ignore" for `rebase.missingCommitsCheck`, and v3 made `remote.*.tagOpt` and `color.blame.repeatedLines` warn and ignore a missing value while keeping errors elsewhere. By mid-month Junio C Hamano marked the topic ready for `next`.

### `git log --follow` performance regression

Justin Tobler benchmarked `git log --stat --follow` on linux.git, finding 23.5s with the change reverted, 335.9s at the regression, and 38.7s with v5 -- still a significant regression expected to cause server-side timeouts. Patrick Steinhardt agreed the cost was too high for GitLab deployments from master, and Miklos Vajna posted a patch making per-parent rename diffing opt-in via `--follow=merges`, with plain `--follow` behaving as before the regression. Junio C Hamano ejected the speedup topic and queued the opt-in patch, marking it ready for `next`.

### Hash algorithm detection for Git 3.0

brian m. carlsson posted a patch defaulting the repository hash algorithm to `GIT_HASH_DEFAULT` (SHA-256 in breaking-changes mode) so Git 3.0 picks SHA-256, but Junio C Hamano diagnosed that reinitializing an existing repository with a different hash algorithm would clobber the object format. Carlsson's v4 restructured `repository_format_configure()` so a command-line hash wins and re-initializing with a different hash is rejected, with tests covering each case. Junio said the changes look good and would replace the patch.

### splitIndex and skipHash corruption

Tanga Joris reproduced that with `core.splitIndex` and `index.skipHash` both enabled, index entries were lost or corrupted when the shared index was written as `sharedindex.000...`, crashing `git status`. Xing Xin posted a fix changing `do_write_index()` to take a `skip_hash` parameter so `write_shared_index()` always computes the hash, with benchmarks on a 100k-file repository showing index writes took 0.3-0.9ms with both features versus ~15-18ms with neither. Junio C Hamano endorsed always hashing the shared index as a good direction and asked whether concurrent-update detection still works when both features are active.

### Community voting process proposal

Emily Shaffer's document proposed a community voting process for decisions where consensus cannot be reached, with eligibility thresholds debated over commit counts and activity windows. Patrick Steinhardt argued that excluding long-inactive people is not necessarily unexpected since an informed vote requires community context, and that any human-override process must be fully transparent. Stéphane Glondu proposed Belenios as the voting platform, supporting Condorcet voting with an existing instance at vote.debian.net.

## In brief

**Geometric maintenance prunes commits without updating commit-graph** -- Christoph Weiss reported that under `geometric` maintenance, pruning commits without updating the commit-graph broke repository health checks after Forgejo switched from Git 2.52 to 2.54; Patrick Steinhardt proposed moving commit-graph generation into `odb_optimize()` to fix the bug once his pluggable series lands.

**fsmonitor/untracked-cache invalidation** -- Derrick Stolee posted a patch invalidating every untracked cache directory when fsmonitor fails or returns a trivial response, since entries could stay marked valid and `git status` could miss new untracked files; Ilia K posted v2 invalidating the whole cache when the worktree cannot be determined, and Junio C Hamano queued it after reverting an earlier merge to `next`.

**promisor-remote reply missing from fetch** -- Christian Couder posted a series fixing a protocol v2 bug where the client omits the `promisor-remote=...` reply from `fetch`, failing with stateless servers such as Gerrit; v2 refactored client-side capability writing so `write_command_and_capabilities()` is the only function used across `ls-refs`, `bundle-uri`, and `fetch`.

**Reftable HEAD reflog stale value** -- 井上司 reported that with the reftable backend, a transaction updating a branch and pointing HEAD at it recorded the branch's old value in the HEAD reflog; he proposed `ref_transaction_resolve_new_oid()` so backends log a symref target's new value even when updated in the same transaction.

**`test-tool genbytes` for macOS CI** -- Kristofer Karlsson's series adds `test-tool genbytes <char> [<count>]` to replace slow `genzeros | tr` calls in tests such as t4205, which spent over 95 CPU-seconds in `tr(1)` on macOS; Junio C Hamano marked the topic ready for `next`.

**Root refs vs pseudorefs documentation** -- Andy Koppe's series stops calling root refs pseudorefs across the glossary, `git-ls-remote(1)`, `gitdatamodel(7)`, and tests; Patrick Steinhardt agreed the series looked sensible and ready.

**`git rerere` subcommand conversion** -- Patrick Steinhardt's series converts `git rerere` to `OPT_SUBCOMMAND()` parsing, accepting the backwards-incompatible option placement change.

**Coverity overflow fixes** -- Johannes Schindelin's five-patch series addresses Coverity-reported overflows in archive-tar, http, and date code, including changing `write_in_full()` to return `int` status and adding `read_in_full_or_error()`; Phillip Wood called the status-return API "a much nicer api".

**Packfile lifecycle improvements** -- Patrick Steinhardt's six-patch series renames packfile lifecycle functions to `packfile_` prefixes, adds `packfile_free()`, and enforces fd limits through a global `all_packfiles` list.

**SHA-1/SHA-256 interoperability pack index v3** -- A 13-patch series adds pack index v3 storing object IDs in both hash algorithms so packed objects can be mapped between them; Kaartic Sivaraam reviewed patches 1-5, and brian m. carlsson explained v2 cannot preserve the mapping and a later patch will force v3.

**`git repo structure` revision filtering** -- Mark C. Chu-Carroll's patch lets `git repo structure` take rev expressions limiting which objects are processed; v9 fixed command-line processing of `--` and non-revision args and cleaned up `revs` resources on error.

**Configurable orphaned commit checks** -- Wyatt Holden's series adds `checkout.orphanedCommitWarning` so checkout and switch can skip the orphaned-commit reachability check, which took about 193 seconds in an internal mono-repo.

**`git history` worktree safety** -- Aniket Gupta's patch makes `git history` refuse to rewrite branches used by other worktrees; v2 checks the current worktree's branch against other worktrees and finds branches via revision-walk decorations, addressing a bare-repository hole identified by Junio C Hamano.

**Submodule worktree-specific configuration** -- Yoichi NAKAYAMA's series makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled, keeping `submodule.<name>.gitdir` relative for linked worktrees.

**Status warning for out-of-sync submodule URLs** -- Alessio Attilio's series makes `git status` warn when a submodule's URL in `.gitmodules` differs from the cached `submodule.<name>.url`, suggesting `git submodule sync`.

**`--whitespace=fix` for interactive rebase** -- Alessio Attilio posted a four-patch series supporting `--whitespace=fix` with `--interactive` rebase by teaching the merge backend to compare whitespace-normalized records.

**`GIT_COMMENT_STRING` in `git var`** -- Phillip Wood's patch adds `GIT_COMMENT_STRING` to `git var` so scripts can query the comment string from `core.commentString` or `core.commentChar`; Junio C Hamano said "Looking very good. Will queue."

**EXPENSIVE test serialization** -- Kaartic Sivaraam's series serializes tests marked EXPENSIVE via a PID-holding hard-link lock in `t/test-lib.sh`, fixing memory exhaustion on 16GB CI runners; Junio C Hamano called it "Very nice."

**`strbuf_getwholeline()` EOF fix** -- Junio C Hamano posted a six-patch series fixing `strbuf_getwholeline()` not clearing its buffer on EOF, which had caused stale-buffer bugs in shortlog, `clean -i`, and fast-import.

**Combine-diff fixes for many parents** -- Aniket Gupta fixed `combine-diff.c` where `1<<parent` shifted an int rather than using `1UL<<parent`, causing wrong columns at 33 parents and no hunks at 64; the patch also reports an error for merges with more parents than the masks can hold.

**`--prune-tags` clobbering changed tags** -- Orgad Shaneh's v2 restores `--prune-tags` force-updating tags that changed on the remote by adding "+" to the implied refspec.

**`git apply` corrupt header rejection** -- Tanga Joris's series makes `git apply --check` report corrupt "diff --git" headers as errors instead of dying on an assertion.

**`git for-each-ref --no-format` segfault** -- Abhishek Agarwal fixed a segfault where `--no-format` set the format to NULL which `verify_ref_format()` dereferenced, assigning the default format after `parse_options()` when none remains.

**`git branch --delete-integrated` dry-run** -- Harald Nordgren extended `--dry-run` to work with `-d` and `-D`, with "Deleted"/"Would delete" messages printing from one table of templates.

**`git remote add --limited-fetch`** -- Harald Nordgren's series adds `--limited-fetch` which sets the refmap and upstreams config instead of a wildcard fetch refspec, becoming the default in shallow repositories.

**`credential-cache` daemon startup races** -- Farid Zakaria posted a two-patch series fixing races when two `git credential-cache store` commands run at once and each starts a daemon.

**`git describe` distance with skewed dates** -- Linus Torvalds' patch fixes `git describe` miscounting distance when commit dates are unreliable by using commit generation numbers.

**Connectivity check ignoring replace refs** -- Kristofer Karlsson's patch makes rev-list's `--connectivity-check` call `disable_replace_refs()` so it verifies the same original objects that fsck and prune read; Junio C Hamano endorsed it as absolutely the right thing to do.

**`git repo info` path keys** -- K Jayatheerth's GSoC series exposes repository paths via `git repo info` keys; v9 renamed keys to avoid hyphens and dropped `path.hooks` and `path.cdup`.

**`%gb` reflog placeholder** -- Harald Nordgren's series adds a `%gb` placeholder to pretty formats naming the branch HEAD was on when each reflog entry was recorded.

**`git range-diff --matched-only`** -- Harald Nordgren's patch adds `--matched-only` to show only commits that correspond on both sides.

**`git worktree remove` mid-operation refusal** -- Jasper Mayone's series makes `git worktree remove` refuse a worktree mid-rebase or bisect without `--force`.

**`git rerere` subcommand conversion** -- Patrick Steinhardt's series converts `git rerere` to proper subcommands with `OPT_SUBCOMMAND()`.

**`git credential` subcommand conversion** -- Wasswa Edson posted a series converting `git credential` dispatch to `OPT_SUBCOMMAND()`.

**`git var GIT_COMMENT_STRING`** -- Phillip Wood's patch lets scripts query the comment string via `git var`.

**`git ls-remote --show-object-format`** -- Adrian Ratiu's v2 prints the remote's object format as `object-format: <format>`; Junio C Hamano said "Looking good".

**`git maintenance` reflog expiration performance** -- Patrick Steinhardt's series fixes the auto-maintenance "reflog-expire" condition that spawned `git reflog expire` on every run, dropping `git maintenance run --auto` from 853.2ms to 18.6ms.

**`git repo structure` object counting speedup** -- Patrick Steinhardt's series makes `builtin/repo` parse commits only as needed and avoid fully parsing trees, reducing memory from 3.4 GiB to 0.7 GiB; marked ready for `next`.

**`git push` self-named remote group recursion** -- wheakerd reported that `git push <name>` recurses into thousands of nested processes when a remote group lists a remote of its own name.

**`git difftool --dir-diff` segfault** -- Ophir Bleicher proposed a fix for a segfault on invalid paths like `.git` by checking `make_transient_cache_entry()`.

**`git fast-import` EOF handling** -- Wonseok Oh's patch makes fast-import die on EOF after an inline `M` command instead of writing an uninitialized object ID.

**`git filter-branch` state-branch validation** -- Dominik Maier's patch requires non-empty lowercase-hex keys in a loaded `filter.map` so a malformed state branch cannot write outside the temp map directory.

**`git cvsexportcommit` shell safety** -- Dominik Maier converted `system("git ... $go_back_to")` calls to list-form `system('git', ...)` since branch names can contain shell metacharacters.

**`git log --graph` left-skewed merges** -- Dominik Maier fixed `graph_insert_into_new_columns()` so a merge's second parent no longer swallows the column to its left; queued for `next`.

**`git archive --add-file` stat deferral** -- Dominik Maier deferred `--add-file` stat until after option parsing and fixed an out-of-bounds pointer advance in `write_zip_entry()`.

**`git repack --filter-to-loose`** -- Adithya Chakilam's series adds `--filter-to-loose=<dir>` to write filtered-out objects directly as loose objects; Junio flagged that pointing at the source object directory can lose objects.

**`git pack-objects` missing promisor objects** -- Alessio Attilio's v5 makes `pack-objects` skip missing promisor objects instead of hitting a BUG during `index-pack --promisor` repacks after a filtered `--unshallow`.

**`git bundle-uri` unresolvable relative URIs** -- Aniket Gupta's v5 drops a bundle from the list when its relative URI cannot be resolved instead of killing the clone.

**`git submodule` `^/` URLs** -- Stanislav Aleksandrov's RFC resolves submodule URLs starting with `^/` against the superproject remote's root; Junio inclined to mark it ready for `next`.

**`git submodule update --jobs` validation** -- Abhishek Agarwal proposed making `--jobs=0` use `online_cpus()` and rejecting negative values.

**`git switch`/`checkout` tracking-config failure** -- 井上司 proposed writing tracking config before the worktree update and removing it if a later step fails, to avoid leaving unrelated staged changes.

**`git init` default hash algorithm** -- brian m. carlsson confirmed `git init` with `WITH_BREAKING_CHANGES=1` still defaulted to sha1 and had a patch running through CI.

**`git config --global` reading both home and XDG** -- Delilah Ashley Wu's series makes `git config --global` read both `$HOME/.gitconfig` and `$XDG_CONFIG_HOME/git/config`.

**`git stash` index load optimization** -- Phillip Wood's seven-patch series removes duplicate index loads and refreshes in `git stash push` and `git stash create`.

**`git merge --no-overwrite-ignore`** -- Aniket Gupta's patch adds a `preserve_ignored` bit so `git merge --no-overwrite-ignore` aborts instead of overwriting ignored files during real merges.

**`git cat-file` out-of-range reflog selectors** -- Caspar Duregger's series makes `git cat-file --batch-check` report out-of-range reflog selectors as missing instead of dying.

**`git ls-files` untracked cache reuse** -- Tamir Duberstein's series lets `git ls-files` reuse the untracked cache and write pending updates back, taking the index lock after `fill_directory()`.

**`git status` push branch rebased onto newer upstream** -- Aniket Gupta's series makes `git status` and `git push` recognize when a push branch was rebased cleanly onto a newer upstream and suggest `git push --force-with-lease`.

**`git remote-curl --no-thin`** -- Julian Maurin's patch forwards the `thin` option to transport helpers so `git push --no-thin` over smart HTTP works; marked ready for `next`.

**`git var GIT_COMMENT_STRING`** -- Phillip Wood's v3 lets scripts query the comment string via `git var`.

**`git commit --fixup` message sources** -- Erik Cervin-Edin's v5 makes all four message sources work consistently with all `--fixup` variants.

**`git history` worktree safety** -- Aniket Gupta's v2 refuses to rewrite branches used by other worktrees, checking the current worktree's branch against others.

**`git apply` corrupt headers** -- Tanga Joris's v4 rejects corrupt `diff --git` headers in `git apply`.

**`git reflog expire` single loop** -- Laveesh Bansal's v3 expires each reflog only once, skipping already-processed reflogs with a strset.

**`git worktree add` HEAD read skip** -- Maik Riechert's v2 uses `get_worktrees_without_reading_head()` to cut detached `git worktree add --no-checkout` time with 200 linked worktrees.

**`git submodule deinit` regexp metacharacters** -- Yoichi NAKAYAMA fixed `git submodule deinit` for names with regexp metacharacters and rejecting "." as a submodule name.

**`git diff` EXAMPLES anchors** -- Julia Evans retracted an accidental synopsis swap; reviewers agreed anchors should work in both Asciidoctor and AsciiDoc.

**`git send-email` IMAP folder** -- Harald Nordgren posted v5 accepting From, Date and Subject headers in any order and case-insensitively.

**`git branch --delete-integrated`** -- Harald Nordgren's v11 adds the option to delete squash-merged branches, with `--dry-run` support and fixes for submodule-to-file replacements.

**`git repo info` path keys** -- K Jayatheerth's v9 renamed keys and dropped two after review.

**`git fetch` limited-fetch** -- Harald Nordgren's v17 adds `remote.<name>.fetchRefmap` and `--limited-fetch` for shallow clones.

**`git rerere` subcommands** -- Patrick Steinhardt's v5 converts to `OPT_SUBCOMMAND()` with documented UI regression.

**`git credential-store` lockTimeout** -- Okhuomon Ajayi's v3 adds `credentialStore.lockTimeout` as preferred name; marked ready for `next`.

**`git detached-head` guide** -- Julia Evans's v7 adds the standalone guide; Junio asked for a final pass before merging to `next`.

**`git utf8` bounds fixes** -- Dirk Gouders's v6 fixes `utf8_strnwidth()` length handling; Junio said all looks good.

**`git http` retry improvements** -- Ravi Mistry's v5 adds exponential backoff and configurable retry codes; ready for `next`.

**`git notes` repository passing** -- Okhuomon Ajayi's v7 stores repository in `struct notes_tree`.

**`git worktree` mid-operation** -- Jasper Mayone's series trimmed to 3 patches after dropping `%(currentworktree)`.

**`git test-tool genbytes`** -- Kristofer Karlsson's v4 adds the helper for macOS CI speed; ready for `next`.

**`git root refs vs pseudorefs`** -- Andy Koppe's v4 stops calling root refs pseudorefs; Junio said "looked all sensible".

**`git read-cache` size shortcut** -- Curtis Allen Smith's commit kept after Torsten Bögershausen withdrew v7, fixing the size-change shortcut under CRLF conversion.

**`git splitIndex` skipHash** -- blanet's v2 always hashes the shared index even with `index.skipHash`.

**`git pack index v3`** -- 13-patch series for SHA-1/SHA-256 interoperability.

**`git repo structure` filtering** -- Mark C. Chu-Carroll's v9 accepts rev expressions.

**`git geometric maintenance`** -- Christoph Weiss reported commit-graph not updated after pruning.

**`git fsmonitor` untracked cache** -- Ilia K's v2 invalidates cache on trivial response.

**`git promisor-remote` fetch reply** -- Christian Couder's v2 fixes missing reply in protocol v2.

**`git reftable` HEAD reflog** -- 井上司's patch fixes stale value via `ref_transaction_resolve_new_oid()`.

**`git describe` generation numbers** -- Linus Torvalds' fix for skewed commit dates.

**`git connectivity-check` replace refs** -- Kristofer Karlsson's patch ignores replace refs.

**`git credential-cache` races** -- Farid Zakaria's two-patch fix for daemon startup races.

**`git shallow-clone` hint** -- Harald Nordgren's patch adds hint for `<rev>~N` failures.

**`git community voting`** -- Emily Shaffer's proposal with Belenios platform suggested.

**`git 3.0 lowercase hex`** -- brian m. carlsson's v2 removes uppercase hex acceptance.

**`git reference-transaction hooks`** -- Maciej Ciemborowicz's v6 resolves old OIDs in common layer.

**`git Rust gitcore` move** -- Mike Hommey's patch moved to `rust/` subdirectory but was dropped.

**`git repo info` path keys GSoC** -- K Jayatheerth's series under review pressure then v9.

**`git branch --delete-integrated`** -- Harald Nordgren's series for squash-merged branches.

**`git fetch limited`** -- Harald Nordgren's series for shallow clone limited fetch.

**`git notes repository`** -- Okhuomon Ajayi's series passing repository through notes.

**`git detached HEAD doc`** -- Julia Evans's guide rewrite.

**`git rerere subcommands`** -- Patrick Steinhardt's conversion.

**`git credentialStore lockTimeout`** -- Okhuomon Ajayi's rename.

**`git worktree rebasing`** -- Jasper Mayone's series.

**`git utf8 bounds`** -- Dirk Gouders's fixes.

**`git http retry`** -- Ravi Mistry's series.