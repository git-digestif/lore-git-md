# Git mailing list daily digest for 2026/12/15

## The day in brief
Patrick Steinhardt posted v2 of the series introducing the `git objects` builtin, adding a `git objects verify` subcommand. Patrick Lühne's three-patch series making `git commit-graph write --split` fail instead of recording wrong parent edges was queued after review. Christian Couder posted v3 of a series allowing merge results over 2 GiB on 64-bit Windows.

## Notable threads

### `git objects` builtin gains a `verify` subcommand
The series introduces a `git objects` builtin as a single entry point for object-database functionality in the context of pluggable object storage, mirroring the `git refs` command. Patrick Steinhardt posted v2 of the nine-patch series. The new `git objects verify [--strict] [--[no-]progress]` subcommand verifies object database consistency and object contents, explicitly excluding connectivity checks, which remain the domain of `git fsck --connectivity-only`. Other v2 changes: `git objects optimize` now reports progress by default and initializes its options via the new `odb_optimize_options_init()` to honor default and gc-specific configuration; `git objects pack --shallow-boundary` accepts an `<object-id>` instead of a `<rev>`; the `NO_WALK` pack generation avoids writing `--not` and an empty line when there are no boundary objects; `ODB_OPTIMIZE_INCREMENTAL` was renamed to `ODB_OPTIMIZE_GC`; and unpack tests now disable bitmaps for thin packs and compare object lists for robustness with alternative backends.

### commit-graph: fail instead of writing wrong parents when merging layers

*Long thread (root 2026/12/14/16-14-24): 14 replies so far from 5 participants over 2 days; 13 messages that day.*

When `git commit-graph write --split` merges layers and a commit cannot be looked up, Git either aborts with `BUG()` or, with base layers retained, silently records a wrong parent edge; at GitHub such edges formed cycles that later crashed `git multi-pack-index write --bitmap` and made `git branch --contains` return wrong answers. Patrick Lühne's three-patch series replaces the `BUG()` with `die()`, adds tests demonstrating the wrong edges, and rejects cached parent positions pointing into rewritten layers. Elijah Newren clarified that the issues are not regressions in the 2.98 cycle and can wait until after the release. Junio C Hamano queued the series for `seen`. Patrick Steinhardt reviewed all three patches, agreeing that dying is the best action for unlookupable commits, identifying the root cause as the commit-graph data slab being a global variable, and suggesting the position check move into `find_commit_pos_in_graph()`; Patrick Lühne agreed to squash the test and fix commits, quote commands with backticks, and move the condition in the next version. Derrick Stolee defended the test-then-fix pattern but still recommended squashing in v2.

### Allow merges with results over 2 GiB on 64-bit Windows
The series builds on earlier work that made xdiff merge results use `size_t` via `mmfile_t`, converting remaining `unsigned long` arguments so the `LONG_MAX` check in `xdl_do_merge()` can be dropped. Christian Couder posted v3, adding a new patch 2/3 so that `create_file()` and its callees in `apply.c` use `size_t`, preventing `git apply --3way` from silently writing a truncated file on LLP64 platforms when a merge result is 4 GiB or more. Earlier in the day Patrick Steinhardt flagged an unnecessary loop around `write_in_full()` in `write_buf_to_worktree()` and a potential `SSIZE_MAX` overflow; Christian Couder argued the scenario is impossible on LLP64 where the series matters and that both fixes belong in a separate series.

### fast-import drops in-stream "allow-unsafe-features"
Jeff King posted v2 of the patch dropping support for `option git allow-unsafe-features` inside fast-import input streams. The noop stub in `parse_one_option()` is deleted, and the in-stream option now aborts with "does not support option: allow-unsafe-features" regardless of whether `--allow-unsafe-features` was passed on the command line; a new test verifies the failure.

### branch --delete-merged default upstream proposal abandoned
Harald Nordgren abandoned the patch that would have let a bare `git branch --delete-merged` consider every upstream instead of requiring a `**` pattern.

## In brief
- Harald Nordgren abandoned the proposal to make `git history squash` default to the commits not in the upstream.
- Junio C Hamano queued Omri Sarig's v5 documentation update for `git-update-index` and marked the topic ready for `next`.
- Patrick Steinhardt approved Aman Ganapathy's v5 patch making `git mktree`, `git bisect`, and `git remote` load the default config so `core.fsync` is honored, and Junio C Hamano queued it.
- Toon Claes posted v4 of a series making `feature.experimental` select SHA-256 for new repositories, with patch 1/2 deferring experimental defaults until all config is read; Junio C Hamano reviewed patch 1/2 and asked whether an unset `ref_storage_format` should default to FILES at that point.
- Abhishek Agarwal posted v4 of a series adding `OPT__JOBS()` to the parse-options API so `git clone`, `git fetch`, and `git submodule update` reject a negative `--jobs` during parsing, with `--no-jobs` meaning one job. *Long thread (root 2026/12/02/17-13-26): 21 replies so far from 3 participants over 14 days; 3 messages that day.*
- Alessio Attilio posted v2 of a series staging `.gitmodules` removal on `git rm --cached`, parsing the staged blob in memory and dying on an unreadable or non-blob staged `.gitmodules`.
- Patrick Steinhardt reviewed Aman Ganapathy's five-patch series propagating errors from reading refs and reflogs in `revision.c` and `reachable.c`, proposing `die(NULL)` over `exit(128)` and objecting to `handle_one_reflog()` treating a nonexistent reflog as success.
- Patrick Steinhardt reviewed the patch stopping commit-graph expiry after a failed write, calling destructive operations after a failed write scary and suggesting the NULL-guard fix be split into a preparatory commit.
- Daniel Lockyer posted a two-patch series speeding up candidate matching in `create_delta()` in `diff-delta.c`, reporting a 1.30x speedup on `pack-objects` with bit-for-bit identical output.
- Johannes Schindelin announced Git for Windows 2.98.0-rc2, which ships Git v2.98.0-rc2 and cURL v8.24.0, with faster launchers and MSYS2 programs that run inside Windows AppContainer sandboxes and under system-wide Mandatory ASLR.
- Harald Nordgren abandoned the `hn/reflog-operations` and `hn/status-compare-branches-default` topics and requested reviews for `hn/branch-delete-merged-squash`.
- Harald Nordgren explained that in v12 of the branch-deletion series branches are deleted first and "Deleted branch" is printed only for a branch that is already gone. *Long thread (root 2026/09/29/07-30-30): 85 replies so far from 8 participants over 78 days; 1 message that day.*
