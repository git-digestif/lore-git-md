## The period in brief

The week of 2026/11/16 through 2026/11/22 saw seven active days of steady traffic on the Git mailing list, with several long-running series reaching significant milestones. Harald Nordgren's limited-fetch series and `git branch --delete-integrated` both advanced to new versions addressing deep review feedback, while Junio C Hamano posted a fix for a long-standing `strbuf_getwholeline()` API bug. Notable new bug reports covered the Linux fsmonitor daemon missing moved directories and combine-diff mislabeling columns in octopus merges with many parents.

## Key developments

### Limited-fetch as the default in shallow repositories
*Long thread: 86 replies so far from 7 participants over 65 days.*

Harald Nordgren posted v15 of the series preventing shallow single-branch clones from downloading every branch of a newly added remote. The new version adds `remote.<name>.fetchUpstreams` so a `fetchRefmap` alone no longer changes what is fetched, makes `--refmap`/`fetchRefmap` skip refspecs that name their own destination, and has `git remote add` default to `--limited-fetch` in shallow repositories when neither `-t` nor `--mirror` is given. Earlier in the week, Phillip Wood and Junio C Hamano debated how an explicit command-line `src:dst` interacts with `remote.<name>.fetchRefmap`, agreeing that a refspec with an explicit destination should ignore the refmap.

### `git branch --delete-integrated` for squash-merged branches
*Long thread: 70 replies so far from 7 participants over 55 days.*

Harald Nordgren posted v10 of the series adding `git branch --delete-integrated <pattern>`, which deletes a branch when some upstream commit contains all of its changes even if the tip is unreachable, naming that commit in the output. The v10 changelog reports the file merge is now a plain text merge ignoring `.gitattributes` drivers, fixes for branches that replaced files or submodules with directories, `--dry-run` support with `-d` and `-D`, and the opt-out helper renamed to `opted_out_of_delete_merged()`. Junio C Hamano reviewed v9 in detail, objecting to the generic helper name and requesting test coverage for `--dry-run`, `--quiet`, and the `deleteMerged` opt-out, and confirmed v10 builds without warnings and passes all of t3200.

### Combine-diff fixes for merges with more than 32 parents

Sami Jawhar reported that `git diff-tree --cc` mislabels deletion columns in octopus merges with 33 or 63 parents and produces no hunks at 64 parents, tracing the cause to an `int` shift in `coalesce_lines()` at combine-diff.c:249. Aniket Gupta posted a two-patch fix changing `1<<parent` to `1UL << parent` and making merges too large for the masks print an error and skip the patch instead of showing wrong output, with tests using forty parents.

### Promisor-remote reply missing from protocol v2 fetch

Christian Couder posted v2 of an 8-patch series fixing the client not sending a `promisor-remote=...` reply with `fetch` protocol v2 commands, which it already did for `ls-refs` and `bundle-uri`. The series refactors capability writing in `connect.c` so only `write_command_and_capabilities()` does it, fixes `fetch-pack` to always send the reply covering HTTP servers and object-ID-only fetches, and documents the requirement in `Documentation/gitprotocol-v2.adoc`.

### `strbuf_getwholeline()` clearing its buffer on EOF

Junio C Hamano posted a six-patch series fixing a long-standing API bug where `strbuf_getwholeline()` returns EOF without clearing its output buffer, which had caused bugs in mailinfo, shortlog, `clean -i`, and fast-import. Patches 1 through 4 fix mailinfo leaking a stale last header and add failing tests demonstrating the other bugs; patch 5 clears the strbuf upon EOF, and patch 6 adds tests for infinite-loop scenarios that no longer occur.

### fsmonitor daemon does not watch directories moved into the working tree

John Mellor reported that on Linux, moving a directory into the working tree from outside leaves the directory itself unwatched, so edits to files directly inside it are invisible to `git status`, `git diff`, and related commands, while subdirectory edits are still detected. He traced the cause to `rename_dir()` in `compat/fsmonitor/fsm-listen-linux.c` returning without calling `add_watch(path)` for `IN_MOVED_TO|IN_ISDIR` events from outside the watch tree, and suggested calling `add_watch(path, data)` in that branch.

### credentialStore.lockTimeout config option
*Long thread: 43 replies so far from 5 participants over 76 days.*

Okhuomon Ajayi's Outreachy patch adds `credentialStore.lockTimeout` as the preferred name for the credential storage lock retry timeout, keeping `credentialStore.lockTimeoutMS` as a deprecated synonym to match other file-lock settings that are measured in milliseconds without spelling the unit. After earlier rounds of review, Junio C Hamano marked the topic ready for `next`.

### Submodule '^/' URLs resolved from the server root

Stanislav Aleksandrov's RFC proposes resolving a submodule URL starting with `^/` against the superproject's remote from the root of the server, keeping protocol, user, host, and port, with syntax borrowed from svn:externals. Junio C Hamano said he is inclined to perform the proposed squash and mark the topic ready for `next`, judging the review a strong enough endorsement, and asked heavy submodule users to speak up if they find the new behavior problematic.

## In brief

**`git repo structure` memory fix** -- Patrick Steinhardt posted v2 of a two-patch series reducing memory usage when counting objects by only parsing objects as needed, cutting usage from 3.4 GiB to 0.7 GiB in a very large repository; Junio C Hamano said he would mark it ready for `next` though the status remains "Needs review". *Long thread: 9 replies so far from 4 participants over 4 days.*

**Optional `--follow` rename tracking** -- Miklos Vajna's series makes merge-following behavior optional through the `log.follow` configuration; Patrick Steinhardt reviewed v2 as looking good and Junio C Hamano said he would mark the topic ready for `next`.

**Rerere subcommand conversion** -- Junio C Hamano accepted the v4 series' backwards-incompatible change dropping `--[no-]rerere-autoupdate` and `--skip-locked` before the subcommand, flagging a usage-message regression for `git rerere unknown`. *Long thread: 37 replies so far from 6 participants over 22 days.*

**Worktree series retraction** -- Jasper Mayone agreed to stop the worktree series at 3/5, dropping `%(currentworktree)` and the branch-marking change after Junio C Hamano objected to not marking a branch being bisected. *Long thread: 42 replies so far from 8 participants over 30 days.*

**Partial-clone lazy-fetch bugs** -- לירון עדן reported that `index-pack` in a blobless partial clone lazily fetches REF_DELTA bases already in the pack being indexed, and Google -- Mergify reported a regression where a cherry-pick lazy-fetches a blob it just wrote; Patrick Steinhardt confirmed a fix is already in flight.

**Pluggable commit-graph series** -- Patrick Steinhardt posted a 12-patch series introducing pluggable commit graphs, moving storage path derivation into the "files" object database backend.

**`git push` recursion with self-named remote groups** -- wheakerd reported that `git push <name>` recurses deeply when a remote group lists a remote of its own name, spawning thousands of nested processes; the cause is `push_multiple()` expanding the same group again in the child process.

**Reflog expiration performance** -- Patrick Steinhardt posted a four-patch series fixing the `reflog-expire` auto-condition to evaluate reachability and optimizing the reftable backend to skip writing new tables on dry-run, addressing commands hanging roughly 800ms in foreground auto-maintenance. *Long thread: 9 replies so far from 4 participants over 1 day.*

**HTTP retry series** -- Ravi Mistry's v3 series drew objections from Patrick Steinhardt about retrying non-idempotent POSTs; Ravi agreed to restrict `post_rpc()` retries to read-only services in v4. *Long thread: 25 replies so far from 4 participants over 19 days.*

**`git repo structure` revision filtering** -- Mark C. Chu-Carroll posted v8 adding revision filtering to `git repo structure`; Junio C Hamano raised concerns about `PARSE_OPT_KEEP_ARGV0` and a `release_revisions()` leak. *Long thread: 20 replies so far from 5 participants over 56 days.*

**Linked-worktree submodule BUG** -- Adrian Ratiu analyzed the `BUG()` hit by linked-worktree submodules in `validate_submodule_legacy_git_dir()` and has a local fix he will send soon.

**Filter-branch state-branch validation** -- Dominik Maier submitted a patch validating hexadecimal object IDs when `--state-branch` loads an existing `filter.map` blob, preventing path traversal from malformed entries.

**cvsexportcommit shell injection** -- Dominik Maier fixed shell injection in `git-cvsexportcommit.perl` `-W` mode by switching to list-form `system()` calls for branch names containing metacharacters.

**Packfile delta header bounds** -- Dominik Maier replaced `get_delta_hdr_size()` with `decode_delta_hdr_size()` to bound reads on corrupt packfiles, returning -1 on EOF or overflow.

**ODB transaction temporary directory** -- Justin Tobler posted v2 making ODB transaction temporary directory creation eager for all transactions; Junio C Hamano said "Will queue".

**fsmonitor diff-lib optimization** -- Maik Riechert posted v2 making `check_removed()` skip the `has_symlink_leading_path()` check for `CE_FSMONITOR_VALID` entries, cutting `git diff HEAD` from 57ms to 26ms on 100,000 files; Junio C Hamano said he will queue it.

**Status upstream message** -- Elia Pinto posted v3 rewording the message for a missing upstream branch; Junio C Hamano approved the refactoring but identified an unresolved bug with `push.default=upstream`.

**ls-files untracked cache lock** -- Aniket Gupta reported that the series letting `git ls-files` reuse the untracked cache holds `index.lock` for a whole cold-cache scan, breaking concurrent `git add`; Tamir Duberstein's v4 takes the lock after `fill_directory()`.

**Fetch --prune-tags** -- Orgad Shaneh posted v2 making `--prune-tags` clobber changed tags as documented by prepending "+" to the implied `TAG_REFSPEC`.

**utf8_strnwidth bounds** -- Dirk Gouders posted v5 of the utf8 bounds fixes, keeping the counted variant with an array index to avoid O(n^2) degradation. *Long thread: 29 replies so far from 3 participants over 7 days.*

**Various small fixes** -- Stepan Koltsov skips `prep_exclude()` when fsmonitor is trusted; Ophir Bleicher fixes a segfault in `git difftool --dir-diff`; René Scharfe makes `git archive`'s `--no-add-file` remove only entries added by its positive form; Wonseok Oh revises the fast-import fix to die at EOF after an inline `M`; and brian m. carlsson documents that `http.extraheader` is not intended for credentials.