# Git mailing list daily digest for 2026/12/04

## The day in brief

Patrick Steinhardt proposed a new `git-objects(1)` builtin with pack, unpack, optimize, and verify subcommands as a single entry point for pluggable object databases. Aman Ganapathy sent a cluster of `core.fsync` hardening patches covering reftable footers, symbolic refs, the commit index, and config loading in mktree, bisect, and remote. Adrian Ratiu and Eric W. Biederman debated how compatObjectFormat conversion should treat unknown commit headers.

## Notable threads

### New `git-objects` builtin for pluggable object databases

Patrick Steinhardt proposed an 8-patch series introducing a `git-objects(1)` builtin as a single entry point for object-database operations across pluggable backends, analogous to `git-refs(1)`. The series adds four subcommands: `git objects pack` generates packfiles from stdin revision lists with transport-relevant options like `--thin`, `--shallow`, and `--no-walk`; `git objects unpack` ingests packfiles transactionally with `--verify`, `--dry-run`, and `--max-input-size`; `git objects optimize` performs backend-agnostic maintenance with `--strategy=(gc|geometric)`; and `git objects verify` checks object database and content consistency with `--strict`. Supporting refactors convert `odb_generate_pack()` to an enum flag set, add `ODB_GENERATE_PACK_NO_WALK`, and rename `ODB_OPTIMIZE_INCREMENTAL` to `ODB_OPTIMIZE_GC`.

### reftable writer fsyncs the footer

Aman Ganapathy posted a patch moving the footer write in `reftable_writer_close()` ahead of the flush callback so the footer is covered by the fsync, plus a unit test asserting nothing is written after the flush. He reported that with `core.fsync=reference`, a crash right after `git update-ref` leaves the new table without its footer while `tables.list` already refers to it, so git acts as if there were no refs at all: `git for-each-ref` prints nothing and `git gc --prune=now` deletes every object. Patrick Steinhardt reviewed the diff as obviously good but asked why a corrupt reftable stack fails silently; Ganapathy traced the code showing `reftable_be_init()` saves the load error without printing and `refs_resolve_ref_unsafe()` returns NULL indistinguishable from a nonexistent ref, and asked whether `reftable_be_init()` should die on a corrupt stack.

### compatObjectFormat conversion of unknown commit headers

Adrian Ratiu's v3 series fixes compatObjectFormat conversion bugs found while testing sha1-sha256 interop with Jujutsu. Eric W. Biederman questioned patch 4/4's removal of a check deliberately added in 08a45903cb, arguing that any header holding an object ID must be known to the code or the commit cannot be converted, and that deliberately failing is better than generating a garbage commit. Ratiu explained the motivation: since jj v0.30, Jujutsu records a "change-id" header (a random 16-byte value, not an object ID) in every commit, and fetch/hash-object of such commits fails to convert while `commit --amend` copies unknown headers and records an unreadable compat ID. He proposed for v4 to fail on unknown headers only when they look like they hold an object ID and copy the rest, with both conversion paths using the same check.

### fsync symbolic refs in the files backend

Aman Ganapathy submitted a patch to `refs/files-backend.c` making `create_symref_lock()` flush and fsync the lock file so symbolic refs like HEAD are synced under `core.fsync=reference`. On XFS, a crash shortly after `git checkout` or `git clone` with `core.fsync=all` can leave `.git/HEAD` empty, making every command fail with "fatal: not a git repository". The patch adds a test in `t/t0600-reffiles-backend.sh` verifying that symref updates trigger a hardware-flush fsync event.

### Sync the index on `git commit -a` and pathspecs

Aman Ganapathy submitted a patch adding a `SYNC_LOCK` flag to `write_locked_index()` and using it in `builtin/commit.c` so that `git commit -a`, `git commit <paths>`, and interactive modes sync the repository index when `core.fsync` includes "index". Previously these paths wrote the index without `COMMIT_LOCK`, so the index was never synced even though `git add` followed by `git commit` syncs it; on XFS a crash could leave `.git/index` empty. Tests in `t/t7501-commit-basic-functionality.sh` verify the hardware flush occurs.

## In brief

- Aman Ganapathy submitted a patch loading the default config in `git mktree`, `git bisect`, and `git remote` so they respect `core.fsync`, fixing corruption where a crash could leave a branch pointing at a commit whose tree is an empty file.
- Harald Nordgren submitted a patch fixing `git history squash origin/main..HEAD` failing with "the revision range is empty" after a fetch moves the base past the fork point; D. Ben Knoble argued the fix adds too much mechanism and proposed treating the range as a commit set instead.
- Johannes Schindelin posted v4 of the 5-patch Coverity overflow series, adding weekday-logic overflow guards and converting `should_prune_worktree()` to `read_in_full_or_error()`. *Long thread (root 2026/10/14/06-09-26): 32 replies so far from 7 participants over 52 days; 6 messages that day.*
- Johannes Schindelin submitted a patch skipping the ODB transaction in `cache_tree_update()` for repair-only updates, fixing Git for Windows long-path test failures; Derrick Stolee gave an LGTM.
- Patrick Steinhardt reviewed the `strbuf_getwholeline()` EOF-clearing series, agreeing the strongest argument is aligning it with `strbuf_getwholeline_fd()`, and had nothing warranting a reroll.
- Patrick Steinhardt posted v3 of "Introduce pluggable commit graphs (pt.1)", extending test helpers to verify loaded layers and deriving split-graph bookkeeping from the passed-in chain. *Long thread (root 2026/11/16/13-07-36): 20 replies so far from 4 participants over 19 days; 1 message that day.*
- Patrick Steinhardt stated he is fine with v4 of the series making `git reflog expire` expire each reflog only once.
- Harald Nordgren posted v3 letting ccache cache objects built with the precompiled header via `pch_defines,time_macros` sloppiness and a `-fno-pch-timestamp` probe.
- Christian Sagstetter submitted a patch letting `git rev-parse --glob` take a separate pattern argument; Patrick Steinhardt questioned the localized fix since no other rev-parse option accepts both forms.
- Patrick Steinhardt reviewed the tests for making `feature.experimental` default new repositories to SHA-256 and stated he is happy with the version.
