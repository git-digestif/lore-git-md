# Git mailing list daily digest for 2026/12/04

## The day in brief

Patrick Steinhardt proposed an eight-patch series introducing a new `git objects` builtin with `pack`, `unpack`, `optimize`, and `verify` subcommands as a single entry point for pluggable object databases. Aman Ganapathy sent crash-safety fixes covering the reftable footer fsync, symbolic refs, the index during `commit -a`, and commands that never loaded `core.fsync`. Adrian Ratiu and Eric W. Biederman debated how `object-file-convert` should treat unknown commit headers in `compatObjectFormat` repositories.

## Notable threads

### reftable writer fsync coverage for the table footer

Aman Ganapathy posted a patch to `reftable/writer.c` that moves the footer write in `reftable_writer_close()` ahead of the flush callback, so the footer is covered by the fsync that precedes the rename into place and the `tables.list` update. He reported that with `core.fsync=reference`, a crash right after `git update-ref` can leave the new table without its footer while `tables.list` already refers to it, making Git act as if there were no refs at all: `git for-each-ref` prints nothing and `git gc --prune=now` deletes every object, reproducible via `xfs_io -x -c shutdown`. The patch adds `test_reftable_readwrite__write_flush_after_footer`, which asserts nothing is written after the flush. Patrick Steinhardt reviewed it, asking why a corrupt reftable stack fails silently instead of dying, and otherwise called the diff obviously good. Ganapathy traced the silent failure through `reftable_be_init()` saving the load error without printing and `refs_resolve_ref_unsafe()` returning NULL indistinguishable from a nonexistent ref, and asked whether `reftable_be_init()` should die on a corrupt stack.

### New `git objects` builtin for pluggable object databases

Patrick Steinhardt proposed an eight-patch series introducing `git-objects(1)` as a single entry point for object-database operations across pluggable backends, analogous to `git-refs(1)`. The series adds the command skeleton with build integration and documentation, refactors `odb_generate_pack()` to use an enum flag set, and implements four subcommands: `git objects pack` to generate packfiles from stdin revision lists with options like `--thin`, `--shallow`, and `--no-walk`; `git objects unpack` to ingest packfiles transactionally with `--verify`, `--dry-run`, and `--max-input-size`; `git objects optimize` for backend-agnostic maintenance with `--strategy=(gc|geometric)`; and `git objects verify` to check object database and content consistency with `--strict` and `--progress`. It also renames `ODB_OPTIMIZE_INCREMENTAL` to `ODB_OPTIMIZE_GC`.

### compatObjectFormat conversion of unknown commit headers

Adrian Ratiu's v3 series fixes `compatObjectFormat` handling in `object-file-convert.c`, including a patch that copies unknown commit headers unchanged. Eric W. Biederman questioned dropping the deliberate check from 08a45903cb, arguing that any header holding an object ID must be known or the commit cannot be converted, and that deliberately failing is better than generating a garbage commit. Ratiu explained the motivation: since jj v0.30, Jujutsu records a `change-id` header (a random 16-byte value, not an object ID) in every commit, and `git fetch`/`hash-object` of such commits fails to convert while `git commit --amend` succeeds via `convert_commit_extra_headers()`, recording a compat ID Git cannot read back. He proposed for v4 to fail on unknown headers only when they look like they hold an object ID and copy the rest, with both conversion paths using the same check.

## In brief

- Patrick Steinhardt posted v3 of "Introduce pluggable commit graphs (pt.1)", extending `test-tool read-graph` to report loaded layers, verifying each layer's trailer hash against the chain file immediately on load, and deriving split-graph bookkeeping from the passed-in chain. *Long thread: 20 replies so far from 4 participants over 19 days; 1 message that day.*
- **Patch: fsync symbolic refs**: Aman Ganapathy proposed fsyncing symbolic refs like HEAD under core.fsync=reference in create_symref_lock() to prevent XFS crashes emptying .git/HEAD.

- Aman Ganapathy added a `SYNC_LOCK` flag so `git commit -a`, pathspec commits, and interactive modes sync the index when `core.fsync` includes "index".
- Aman Ganapathy made `git mktree`, `git bisect`, and `git remote` load the default config so they respect `core.fsync` and sync loose objects and refs.
- Johannes Schindelin posted v4 of the Coverity overflow fixes, adding over-/underflow guards to the weekday logic in `approxidate()` and converting `should_prune_worktree()` to `read_in_full_or_error()`. *Long thread: 32 replies so far from 7 participants over 52 days; 6 messages that day.*
- Harald Nordgren fixed `git history squash origin/main..HEAD` failing with an empty range after the base moved on, by walking from the fork point.
- Patrick Steinhardt reviewed the series making `strbuf_getwholeline()` clear its buffer on EOF, agreeing it aligns with `strbuf_getwholeline_fd()` and finding nothing warranting a reroll.
- Kaartic Sivaraam posted v6 of the patch serializing EXPENSIVE tests one at a time in test-lib, rewording the race-condition comment and stale-lock message. *Long thread: 25 replies so far from 5 participants over 16 days; 1 message that day.*
