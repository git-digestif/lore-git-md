## The period in brief

The week of 2026/11/16 through 2026/11/22 saw seven active days of heavy traffic on the Git mailing list, with several long-running series reaching new milestones. Readers should not miss Harald Nordgren's v15 of the limited-fetch series for shallow clones, v10 of his `git branch --delete-integrated` series, Aniket Gupta's fix for combine-diff on octopus merges with more than 32 parents, and Junio C Hamano's six-patch fix for `strbuf_getwholeline()` leaving stale data on EOF.

## Key developments

### Limited-fetch as the default in shallow repositories
*Long thread: 86 replies so far from 7 participants over 65 days.*

Harald Nordgren posted v15 of the series preventing `git fetch` from downloading every branch of a newly added remote in a shallow single-branch clone. The new version adds `remote.<name>.fetchUpstreams` so a `fetchRefmap` alone no longer changes what is fetched, makes `--refmap`/`fetchRefmap` skip refspecs that name their own destination, and has `git remote add` default to `--limited-fetch` in shallow repositories when neither `-t` nor `--mirror` is given. Earlier in the week Phillip Wood and Junio C Hamano agreed that a refspec with an explicit destination should ignore the refmap.

### `git branch --delete-integrated` for squash-merged branches
*Long thread: 70 replies so far from 7 participants over 55 days.*

Harald Nordgren advanced his series adding `git branch --delete-integrated <pattern>` from v8 through v10, which deletes a branch when some upstream commit contains all of its changes even if the tip is unreachable. v9 fixed a crash when a submodule was replaced by files on both sides, and v10 made the file merge a plain text merge ignoring `.gitattributes` drivers, fixed detection of branches that replaced a file with a directory, and added tests for `--dry-run`, `--quiet`, and the `branch.<name>.deleteMerged` opt-out. Junio C Hamano reviewed v9 in detail and objected to a generic helper name, which the author renamed to `opted_out_of_delete_merged()`.

### Combine-diff fixes for octopus merges with many parents

Sami Jawhar reported that `git diff-tree --cc` mislabels deletion columns in octopus merges at 33 and 63 parents and produces no hunks at 64 parents, tracing it to an `int` shift in `coalesce_lines()`. Aniket Gupta posted a two-patch fix changing `1<<parent` to `1UL << parent` and making merges too large for the masks print an error and skip the patch instead of showing wrong output, with tests using forty parents.

### `strbuf_getwholeline()` clearing its buffer on EOF

Junio C Hamano posted a six-patch series fixing a long-standing API bug where `strbuf_getwholeline()` returns EOF without clearing its output buffer, which had caused bugs in mailinfo, shortlog, `clean -i`, and fast-import. Patches 1 through 4 fix mailinfo leaking a stale last header and add failing tests for the other bugs; patch 5 clears the strbuf on EOF; patch 6 adds regression tests for infinite-loop scenarios.

### Promisor-remote reply missing from protocol v2 fetch

Christian Couder posted v2 of an 8-patch series fixing the client not sending a `promisor-remote=...` reply with `fetch` protocol v2 commands, which it already did for `ls-refs` and `bundle-uri`. The series refactors capability writing in `connect.c` so only `write_command_and_capabilities()` does it, fixes `fetch-pack` to always send the reply, and documents the requirement in `Documentation/gitprotocol-v2.adoc`.

### fsmonitor daemon does not watch directories moved into the working tree

John Mellor reported that on Linux, moving a directory into the working tree from outside leaves it unwatched, so edits to files directly inside are invisible to `git status` and can be silently discarded by `git checkout`. He traced the cause to `rename_dir()` in `compat/fsmonitor/fsm-listen-linux.c` returning without calling `add_watch()` for `IN_MOVED_TO|IN_ISDIR` events from outside the watch tree.

### `credentialStore.lockTimeout` config option
*Long thread: 43 replies so far from 5 participants over 76 days.*

Okhuomon Ajayi's Outreachy patch adds `credentialStore.lockTimeout` as the preferred name for the credential storage lock retry timeout, keeping `credentialStore.lockTimeoutMS` as a deprecated synonym to match other lock timeout settings that omit the unit. Junio C Hamano reviewed the patch as looking good and marked the topic ready for `next`.

### Pluggable commit graphs

Patrick Steinhardt posted a 12-patch series introducing pluggable commit graphs, moving storage path derivation into the "files" object database backend.

## In brief

- **Optional `--follow` rename tracking**: Miklos Vajna's series makes merge-following behavior optional through `log.follow`; Patrick Steinhardt reviewed v2 as good, and Junio C Hamano said he would mark it ready for `next`.

- **Faster `git repo structure`**: Patrick Steinhardt posted v2 of a two-patch series reducing memory from 3.4 GiB to 0.7 GiB when counting objects; Junio said he would mark it ready though status remains "Needs review". *Long thread: 9 replies so far from 4 participants over 4 days.*

- **rerere subcommand conversion**: Junio C Hamano accepted the backwards-incompatible change dropping `--[no-]rerere-autoupdate` and `--skip-locked` before the subcommand. *Long thread: 37 replies so far from 6 participants over 22 days.*

- **Worktree series stopped at 3/5**: Jasper Mayone retracted patches 4/5 and 5/5 after Junio objected to not marking a branch being bisected. *Long thread: 42 replies so far from 8 participants over 30 days.*

- **Partial-clone lazy-fetch bugs**: לירון עדן reported `index-pack` lazily fetching REF_DELTA bases already in the pack, and Google Mergify reported a cherry-pick lazy-fetching a blob it just wrote, with Patrick Steinhardt confirming a fix is in flight.

- **`git push` recursion with remote groups**: wheakerd reported unbounded recursion when a remote group lists its own name, spawning thousands of nested processes.

- **Reflog expiration performance**: Patrick Steinhardt posted a four-patch series fixing `git maintenance run --auto` spawning `git reflog expire` on every run by correcting the auto-condition in `builtin/gc.c`. *Long thread: 9 replies so far from 4 participants over 1 day.*

- **HTTP retry series**: Ravi Mistry's v3 adds exponential backoff and `http.retryStatusCodes`; Patrick Steinhardt objected to retrying non-idempotent POSTs, and the author agreed to restrict retries to read-only services in v4. *Long thread: 25 replies so far from 4 participants over 19 days.*

- **`git repo structure` revision filtering**: Mark C. Chu-Carroll posted v8 adding revision filtering; Junio raised concerns about `PARSE_OPT_KEEP_ARGV0` and a `release_revisions()` leak. *Long thread: 20 replies so far from 5 participants over 56 days.*

- **Linked-worktree submodule BUG**: Adrian Ratiu traced the `validate_submodule_legacy_git_dir()` crash to `submodule_move_head()` and posted a three-patch fix series.

- **filter-branch state-branch validation**: Dominik Maier added hex OID validation when loading `--state-branch` to prevent path traversal.

- **cvsexportcommit shell injection**: Dominik Maier switched `-W` mode to list-form `system()` calls to prevent shell metacharacters in branch names.

- **Packfile delta header bounds**: Dominik Maier replaced `get_delta_hdr_size()` with `decode_delta_hdr_size()` returning -1 on corrupt input.

- **ewah bitmap validation**: Dominik Maier added checks to `ewah_read_mmap()` to reject corrupt `.bitmap` files.

- **`git mv -f` symlink fix**: Dominik Maier fixed forced overwrite beyond a symlinked leading path to still run destination checks.

- **ODB transaction eager temp dir**: Justin Tobler posted v2 making temporary directory creation eager; Junio C Hamano said "Will queue".

- **fsmonitor diff-lib optimization**: Maik Riechert posted v2 skipping the leading path check for fsmonitor-valid entries, cutting `git diff HEAD` from 57ms to 26ms on 100,000 files; Junio will queue it.

- **Status upstream message**: Elia Pinto posted v3 rewording the missing upstream branch message; Junio approved but noted an unresolved `push.default=upstream` bug.

- **ls-files untracked cache lock**: Aniket Gupta reported the series holding `index.lock` during cold-cache scans; Tamir Duberstein's v4 takes the lock after `fill_directory()`.

- **`git clone --revision` with SHA-256**: Andrei Șova submitted a fix for refspec creation before the destination hash algorithm was set.

- **`--cherry-mark` performance**: Aniket Gupta reported `git status` slowing from 60ms to 500ms on diverged branches.

- **Config backslash-continued lines**: Dominik Maier posted a patch skipping backslash-continued lines when matching sections; Junio flagged a possible breaking change.

- **`git history` worktree check**: Aniket Gupta asked about refusing to update a branch checked out in another worktree.

- **`fetch --prune-tags` clobber**: Orgad Shaneh posted v2 prepending "+" to the implied `TAG_REFSPEC` so changed tags are force-updated as documented.

- **Submodule worktree-specific settings**: Yoichi NAKAYAMA posted v2 making submodule settings worktree-specific with `extensions.worktreeConfig`.

- **Reflog expire each reflog once**: Laveesh Bansal posted v3 using a strset to skip already-processed reflogs.

- **Cherry-pick unborn branch abort**: Wonseok Oh cleared the saved HEAD OID to null when HEAD cannot be resolved so `--abort` reports the correct message.

- **Submodule foreach options**: William Hatfield asked about design acceptability for `--reverse-traversal` and `--include-superproject`.

- **Submodule `^/` URLs**: Stanislav Aleksandrov's RFC resolves `^/` URLs from the server root; Junio is inclined to mark it ready for `next`.

- **fsmonitor status optimization**: Stepan Koltsov skips `prep_exclude()` when fsmonitor is trusted, cutting `git status` from 310ms to 65ms on 89,000 directories.

- **difftool segfault fix**: Ophir Bleicher checks the cache entry from `make_transient_cache_entry()` to avoid a segfault on invalid paths.

- **Archive `--no-add-file` fix**: René Scharfe makes the negative forms remove only their respective entries.

- **utf8 bounds fixes**: Dirk Gouders posted v5 keeping the counted variant with an array index. *Long thread: 29 replies so far from 3 participants over 7 days.*

- **fast-import EOF fix**: Wonseok Oh revised the fix to die with "expected 'data n' command" at EOF after an inline `M`.

- **fsmonitor T7527 failure**: Dirk Gouders reported 2 of 70 tests failing, bisected to the Linux fsmonitor listener commit with a "double remove of watch" BUG.