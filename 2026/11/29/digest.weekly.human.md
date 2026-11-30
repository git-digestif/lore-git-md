## Long threads

### fetch: limited-fetch and --refmap in shallow clones

*Long thread: 90 replies so far from 7 participants over 69 days.*

Harald Nordgren's series adds `git remote add --limited-fetch` with `remote.<name>.fetchUpstreams` and `remote.<name>.fetchRefmap` so a shallow single-branch clone fetches only the branches local branches track rather than every branch of a new remote. By v16, tags are followed when a refspec-less fetch stores refs through `--refmap` or `fetchRefmap`, and `--prune` with `--refmap` no longer prunes under configured destinations. Junio C Hamano's review of v16 raised corner cases: `filter_prefetch_refspec()` on the effective refmap would break `--refmap=` with `--prefetch`, patch 3/7 skips the `effective_refmap->nr` check, and a refmap entry with no destination triggers tag following without storing a ref. He requested tests for these cases, leaving the series in active review at the end of the week.

### branch: --delete-integrated for squash- and rebase-merged branches

*Long thread: 75 replies so far from 7 participants over 58 days.*

This series adds `git branch --delete-integrated <pattern>` to delete branches whose changes landed upstream via squash or rebase merges, naming the upstream commit that contains all changes. v11 extends `--dry-run` to `-d`/`-D` and makes `--dry-run` with non-deleting operations name that operation in its error. The discussion turned to extending `--dry-run` to branch create and rename; Harald Nordgren agreed with Junio C Hamano that this topic is probably the wrong place, and planned to add dry-run to the remaining operations afterward. The series stands with the dry-run extension accepted and the broader dry-run design deferred.

### notes: pass the repository through notes.[ch]

*Long thread: 47 replies so far from 5 participants over 28 days.*

Okhuomon Ajayi's preparatory series makes `notes.[ch]` and its direct callers use the repository stored in `struct notes_tree` instead of `the_repository`, adding a `notes_tree_or_default()` helper and passing the repository to ref glob helpers and combine_notes callbacks. v7 reworded a commit message per Christian Couder's review to reference the helper more directly and mark the `get_note()` -> `note_tree_find()` chain as an example. Display-notes globals and `notes-cache.c` remain for future series, and the `KEY_INDEX` and `SUBTREE_SHA1_PREFIXCMP` macros still read `the_hash_algo`. The series reached v7 with review feedback incorporated.

### utf8: bounds fixes in utf8_strnwidth() and ANSI escape handling

*Long thread: 38 replies so far from 3 participants over 10 days.*

Dirk Gouders' series fixes `utf8_strnwidth()` in `utf8.c` disregarding its `len` argument and adds counted variants of `display_mode_esc_sequence_len()` that never read past a buffer end. v6 uses an array index in the `_counted` variant to avoid computing `s + len` and O(n^2) degradation, passing `SIZE_MAX` in the wrapper for NUL-terminated strings. Junio C Hamano reviewed v6 and said all looks good, with earlier nits on sign-off order, test line length, and commit message wording addressed. The series appears ready to land.

### HTTP retry improvements

*Long thread: 35 replies so far from 4 participants over 26 days.*

Ravi Mistry's series closes four gaps in HTTP 429 retry support: an off-by-one retry count, no exponential backoff without `Retry-After`, no configurable retry status codes, and no retries in `post_rpc()`. v5 adds exponential backoff, configurable `http.retryStatusCodes`, `post_rpc()` retries for read-only services, and a 10-second default `http.retryAfter`. Junio C Hamano said he would mark it ready for `next` barring objections, having found patches 1/5 and 2/5 sound and confirmed the gzip header re-add in 4/5.

### Coverity-reported overflow fixes across archive, http, and date code

*Long thread: 27 replies so far from 7 participants over 44 days.*

Johannes Schindelin's five-patch series fixes Coverity-reported overflows: a zero-length guard in archive-tar's `get_path_prefix()`, `size_t` for the byte position in http's `fwrite_sha1_file()`, `write_in_full()` returning int status, a new `read_in_full_or_error()`, and `approxidate()` rejecting quantities above `INT_MAX`. v3 addressed caller issues Phillip Wood had found, with the status-return API called "a much nicer api". Junio C Hamano called the `approxidate` fix pedantic and pointed out a similar overflow in weekday-name handling, while Aniket Gupta separately reported that `approxidate` results before 1970 wrap via a negative `time_t` cast.

### read-cache: do not trust a size change when conversion is active

*Long thread: 23 replies so far from 7 participants over 323 days.*

This long-running topic changes `ie_modified()` in `read-cache.c` so the shortcut "a different on-disk size means different content" is not applied to regular files when line-ending conversion or input filters are active; instead the file is converted and re-hashed. Torsten Bögershausen posted v7 squashing earlier work, but Junio C Hamano objected that it removed the shortcut unconditionally for symlinks, breaking symlink handling and the `GIT_WINDOWS_NATIVE` `MAX_PATH` workaround. Torsten then withdrew v7, and Junio agreed that keeping only Curtis Allen Smith's original commit is the best way forward.

### packfile lifecycle improvements

*Long thread: 18 replies so far from 4 participants over 7 days.*

Patrick Steinhardt's six-patch series renames packfile lifecycle functions to `packfile_` prefixes, adds `packfile_free()`, and enforces fd limits through a global `all_packfiles` list. Toon Claes agreed `packfile_free()` should be NULL-safe and suggested LRU-explicit names for `unuse_one_window()` and `close_one_pack()`, while Junio C Hamano argued the `do_not_close` bit could be removed and that public `*_free()` helpers should be NULL-safe. The series is in early review with naming and fd-accounting details under discussion.

## The period in brief

The week of 2026/11/23 through 2026/11/29 saw heavy traffic across all seven days, with several long-running series reaching new revisions and a few landing or being queued. Readers should not miss Harald Nordgren's limited-fetch work for shallow clones reaching v16 with open `--refmap` questions, the convergence of the 323-day read-cache size-shortcut thread on keeping Curtis Allen Smith's commit, and Junio C Hamano marking Ravi Mistry's HTTP retry series ready for `next`.

## Key developments

### history: refuse to rewrite branches used by other worktrees

Aniket Gupta's patch makes `git history` refuse to rewrite local branches that another worktree has checked out, matching `git branch -f` and `git rebase --update-refs`. Phillip Wood reviewed it as useful, and Junio C Hamano identified a bare-repository hole where HEAD points at a branch checked out in another worktree. Aniket confirmed the repro and posted v2, which asks other worktrees whether they use the current branch and finds branches via revision-walk decorations; Junio reviewed v2 as solid with tests covering worktree, bare repository, rebase, bisect, advice, and `--dry-run` cases.

### graph: do not fuse merge parents with the column to their left

Dominik Maier's fix for `git log --graph` stops left-skewed merges with three or more parents from losing the second parent's edge by adding an `idx < 0` condition in `graph_insert_into_new_columns()`. The patch includes 3- and 4-parent octopus tests in `t/t4215-log-skewed-merges.sh`. Junio C Hamano confirmed the guard, suggested rephrasing the commit message, and queued the patch, marking the topic ready for `next`.

### var: add GIT_COMMENT_STRING

Phillip Wood's patch adds `GIT_COMMENT_STRING` to `git var` so scripts can query the comment string from `core.commentString` or `core.commentChar` without parsing config output. v3 with documentation cross-references drew "Looking good" from Junio C Hamano, who said "Will queue", with Kristoffer Haugsbakk agreeing.

### remote-curl: honor --no-thin when pushing

Julian Maurin's patch forwards the `thin` option to transport helpers and teaches `remote-curl` to honor it, so `git push --no-thin` to a smart HTTP remote no longer sends a thin pack, avoiding lazy promisor fetches from shallow treeless partial clones. v2 added that use case to the commit message; Junio C Hamano explained the `--objects-edge-aggressive` behavior and said he will replace the patch and mark the topic ready for `next`.

### read-cache: hash the shared index even with index.skipHash

Xing Xin's patch fixes a bug where, with `index.skipHash` and `core.splitIndex` both set, the shared index is written as `sharedindex.<null OID>`, causing entries to be lost on re-read and `git status` to report them as deleted and untracked. v2 changes `do_write_index()` to take a `skip_hash` parameter while `write_shared_index()` always computes the hash. Xing reported benchmarks on a 100k-file repository showing index writes took 0.3-0.9ms with both features versus ~15-18ms with neither, and Junio C Hamano endorsed always hashing the shared index as a good direction, asking whether concurrent-update detection still works when both features are active.

### test-lib: run EXPENSIVE tests one at a time

Kaartic Sivaraam's change serializes tests marked EXPENSIVE, which require multi-gigabyte memory, because `prove --jobs` running several at once exhausts memory on 16GB CI runners. v4 replaces the mkdir-based lock with a hard-link file recording the owner's PID, fixing races, deadlocks, and stale locks, with new `t0000` subtests for stale-lock takeover and lock release. Junio C Hamano praised the hard-link scheme and concluded "Very nice" and later "Very nicely done".

### status: report when submodule URLs are out of sync

Alessio Attilio's series makes `git status` warn when a submodule's URL in `.gitmodules` differs from the cached `submodule.<name>.url` in `.git/config`, suggesting `git submodule sync`. v4 splits the work into three patches, suppresses the warning only with `--ignore-submodules=all`, and emits on stderr in long, short and porcelain formats. Junio C Hamano called the iteration "a very pleasant read" while flagging that directly iterating the index needs care under a sparse index and noting a possible worktree-path inconsistency in `is_submodule_populated_gently()`.

### commit: allow -m/-F/-c/-C for all --fixup variants

Erik Cervin-Edin's v5 series changes `builtin/commit.c` so all four message sources work consistently with plain `--fixup`, `--fixup=amend:`, and `--fixup=reword:`. Junio C Hamano gave "Looking good" on the preparatory refactor, pointed out a leftover `echo` setup in 2/3, and agreed on 3/3 that keeping the editor on for `--fixup` with `-c` is desirable, asking whether the combination needs a new test in `t7500`.

### SHA-1/SHA-256 interoperability: pack index v3

This 13-patch series adds pack index v3, which stores object IDs in both hash algorithms so packed objects can be mapped between them. Kaartic Sivaraam reviewed patches 1-5, raising issues in 4/5 and 5/13 such as `odb.h` including `loose.h` and per-directory map reloading. Junio C Hamano warned that 07/13's compat conversion runs even when `opts.version < 3`, which could regress v2 indexing; brian m. carlson explained v2 cannot preserve the mapping and a later patch will force v3.

### pack-objects: handle missing objects when excluding promisor objects

Sami Jawhar confirmed that in a partial clone, `git pack-objects --exclude-promisor-objects-best-effort` hits a BUG when the revision walk reaches missing trees of promisor commits, reproducing on v2.56.1 and master with a depth-2 clone of a merge commit after `git fetch --filter=tree:0 --unshallow`. Alessio Attilio's v5 makes `pack-objects` skip missing promisor objects instead of dying, with Junio C Hamano asking that the commit message describe the end-user trigger scenario.

## In brief

- **bundle-uri: do not die on unresolvable relative URIs** -- Aniket Gupta's v5 drops a bundle from the list when its relative URI cannot be resolved, reporting the error instead of killing the clone; Derrick Stolee said the version looks good.
- **submodule: make '^/' work like '../' but with an absolute path** -- D. Ben Knoble's RFC resolves `^/` URLs against the superproject's remote from the server root; Junio C Hamano objected to calling `^/` an "absolute path" for scp-style URLs and identified a parsing flaw in `skip_bracketed_host()`.
- **filter-branch: validate hex oids in state-branch map** -- Dominik Maier's patch requires non-empty lowercase-hex keys and hex-only values so a malformed state branch cannot write outside the temp map directory; Junio C Hamano gave "Looks good. Thanks."
- **cvsexportcommit: avoid shell in -W git calls** -- Dominik Maier converted single-argument `system()` calls to list-form to handle branch names with shell metacharacters; Junio C Hamano called the rewrite trivially correct and gave "Looks good. Thanks."
- **repack: --filter-to-loose** -- Adithya Chakilam's v2 adds `--filter-to-loose=<directory>` to write filtered-out objects as loose objects; Junio C Hamano flagged that the loose copy must respect reachability and that pointing at the source object directory can lose objects.
- **submodule: support worktree-specific configuration** -- Yoichi NAKAYAMA's v3 makes submodule settings worktree-specific when `extensions.worktreeConfig` is enabled; Junio C Hamano identified a symlink asymmetry in `submodule_git_dir_matches_current_worktree()` and suggested `strbuf_realpath_forgiving()`.
- **setup: fix hash algorithm detection** -- brian m. carlsson posted v4 restructuring `repository_format_configure()` so a command-line hash wins; Junio C Hamano flagged a pointless `hash_algo` check and a test-script failure.
- **submodule: linked worktrees in recursive checkout** -- Adrian Ratiu posted v2 replacing a `BUG()` with an error and centralizing `extensions.submodulePathConfig` advice.
- **cherry-pick onto unborn branch** -- Phillip Wood reviewed Wonseok Oh's fix clearing the saved HEAD OID as a good immediate fix, tracing the uninitialized-variable use to a 2016 commit.
- **fast-import: die on EOF after inline M command** -- Wonseok Oh posted v2 preventing an uninitialized object ID from being written.
- **submodule update --jobs validation** -- Jacob Keller reviewed a patch validating `--jobs` like `submodule.fetchJobs`; Junio C Hamano confirmed the diagnosis.
- **corrupt diff headers** -- Tanga Joris posted v4 rejecting corrupt `diff --git` headers in `git apply`; Junio C Hamano said looking good.
- **ls-remote crash outside repo** -- Christian Couder posted v2 fixing a crash when the server advertises promisor remotes; `promisor_remote_reply()` now takes a repository argument.
- **--filter clarification** -- Christian Couder clarified that `--filter` writes filtered-out objects to a separate pack and `--filter-to` only picks its location.
- **command-list.txt sync** -- Tuomas Ahola's series keeps `command-list.txt` in sync with guides in `Documentation/Makefile`; v5 will pass guides as command-line parameters after a heredoc bug was found.
- **shell-quoting push commands** -- Nahid Hasan posted v2 shell-quoting branch and remote names in suggested `git push` commands; Junio C Hamano reviewed it as clean.
- **sq_quote_buf_pretty RFC** -- In Phillip Wood's RFC, Nahid hasan Sagor reported the proposed code drops a leading `~`, which Junio C Hamano confirmed.
- **submodule worktree-config fixes** -- Yoichi NAKAYAMA confirmed the `is_submodule_active()` name-vs-path bug and will fix it; duplicate `submodule.<name>.gitdir` entries are fixed using `repo_config_set_multivar_in_file_gently()`.
- **worktree add performance** -- Maik Riechert changed `add_worktree()` to use `get_worktrees_without_reading_head()`, cutting detached `git worktree add --no-checkout` with 200 linked worktrees from 11.13 ms to 6.77 ms (files backend) and 18.86 ms to 7.60 ms (reftable).
- **export-subst refactor** -- René Scharfe moved the per-path `export-subst` attribute value out of `struct archiver_args`; Junio C Hamano agreed the old `convert` name was misleading and said the patch looks good.
- **dir: ignore CRLF-empty lines** -- Aniket Gupta posted v2 skipping `add_pattern()` for trimmed-empty lines in pattern files; Matt Hunter reviewed it favorably.
- **fsck: report actual object count** -- Aniket Gupta posted v2 reporting the actual object count in the verbose "Checking connectivity" message via a new `get_object_count()`.
- **submodule deinit regexp metacharacters** -- Yoichi NAKAYAMA submitted a two-patch series fixing `git submodule deinit` for names with regexp metacharacters and rejecting "." as a submodule name.
- **config: safe suggested 'set' command** -- Phillip Wood reviewed v2 of making the suggested `set` command safe to paste and said it looks fine.
- **.gitignore documentation** -- Matt Hunter proposed a condensed rewrite of the bracketed-character-class bullet; Junio C Hamano agreed it improves on his version but suggested rephrasing negation and slash exclusion as features.