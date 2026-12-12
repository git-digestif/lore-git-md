# Git mailing list daily digest for 2026/12/11

## The day in brief

Core-code fixes dominated the day: a commit-graph write-failure crash fix, a fast-import hardening against unsafe options from the input stream, and a report that `format-patch --base` prerequisite IDs ignore the indent heuristic. Long-running series also advanced, with v10 of `repo structure` revision filtering drawing a bug diagnosis and v2 of a git-gui auto-maintenance series posted. Smaller fsmonitor fixes were submitted, while refs and pattern-file patches were queued or reviewed.

## Notable threads

### commit-graph: do not expire graphs after a failed write

Philipp Lütje submitted a patch to `commit-graph.c` that skips `mark_commit_graphs()` and `expire_commit_graphs()` when `write_commit_graph_file()` fails. Since 8d84097f96, `write_commit_graph()` calls both even after a failed write; in split mode a failed base-graph rename leaves the final entry of `commit_graph_filenames_after[]` NULL, causing a NULL-pointer dereference in `expire_commit_graphs()`, and the expiry can delete graph layers still named by the on-disk chain. The dying process also leaves `commit-graph-chain.lock` behind, breaking every later split write. The patch also guards the cleanup loop against dereferencing unallocated filename arrays when `--split` is not used, and adds regression tests to `t5318` and `t5324`.

### format-patch --base prerequisite-patch-id ignores the indent heuristic

Miroslav Cimerman reported that `git format-patch --base` emits `prerequisite-patch-id` values that do not match `git patch-id --stable` of the prerequisite patches as format-patch prints them whenever the indent heuristic moves a hunk, so tools like "b4 shazam" cannot find the patches and the Sashiko review bot reported "Failed To Apply". He traced the cause to `diff_get_patch_id()` in `diff.c`, which sets `xpp.flags` to 0, computing the ID from a Myers diff without the indent heuristic (the default since 2.14) and ignoring `diff.algorithm` and `--diff-algorithm`, contradicting `git-format-patch(1)`. He provided a reproducer and stated he has a patch with tests making `prepare_bases()` pass format-patch's diff algorithm and indent heuristic to the ID, while renames and `-U<n>` still produce different IDs; he asked whether that is the desired direction.

### fast-import: disallow "option git allow-unsafe-features" from the input stream

Jeff King submitted a patch to `builtin/fast-import.c` that explicitly rejects `option git allow-unsafe-features` from the fast-import input stream by adding a `check_unsafe_option()` call in `parse_one_option()`. The option was previously accepted from the stream but silently did nothing -- a "scary near-miss" that only worked correctly by accident of early command-line parsing order. The patch adds a test in `t/t9300-fast-import.sh` verifying the option is rejected with "forbidden in input". King noted he had previously sent this to the security list as part of a series whose other patches were superseded by now-public commits.

### git-gui: run auto maintenance on commit

Wolfgang Faust posted v2 of a three-patch series replacing git-gui's "loose objects" prompt with automatic maintenance after each commit, as `git commit` does. Patch 1/3 adds a `prepare_auto_maintenance()` procedure to `git-gui/lib/commit.tcl` that runs `git maintenance run --auto --quiet --detach` between rerere and the post-commit hook, mirroring `prepare_auto_maintenance()` in `run-command.c` including the `gc.auto` fallback, and skipping when `gui.gcwarning` is false. Patch 2/3 removes the `hint_gc` dialog from `git-gui/git-gui.sh` and `git-gui/lib/database.tcl`, and patch 3/3 updates `Documentation/config/gui.adoc` to state that `gui.GCWarning` no longer controls a warning dialog but disables post-commit maintenance when false, retained only for legacy compatibility. Unlike `run_auto_maintenance()`, the GUI always detaches rather than honoring `maintenance.autoDetach`.

### repo: add revision filtering options to "repo structure"

*Long thread (root 2026/09/24/16-45-02): 26 replies so far from 5 participants over 79 days; 1 message that day.*

Mark C. Chu-Carroll's v10 of the patch adding `[<revs>...]` filtering to `git repo structure` was reviewed by Patrick Steinhardt, who diagnosed a bug in the "filter by both positive and negative revs" test: the revision walk surfaces objects excluded by negative revisions (marked `UNINTERESTING`) even though they should not be counted, and he provided a fix in `builtin/repo.c` to skip objects with the `UNINTERESTING` flag and set `prune_all_uninteresting`. Steinhardt also suggested using quoted `"$@"` instead of `$*` in the `filtered_object_type_disk_usage()` test helper, approved the positive-rev test, and noted the negative-revs test does not exercise the intended scenario because `test_commit_bulk()` creates no new blobs or trees, proposing an additional test that creates actual new trees and blobs. Earlier, the series had moved through v8-v10 addressing `--` handling, resource cleanup via a single exit path, and zlib-independent test sizes.

## In brief

- Ju Liu posted a two-patch series fixing `fsmonitor--daemon` memory leaks caused by `strintern()` pinning path strings forever in `hashmap.c`'s process-global map; a benchmark showed daemon RSS growing linearly from 9,184 KB to 14,656 KB over 10 rounds before the fix versus plateauing around 10.7 MB across 20 rounds after.
- James Sharpe submitted a patch fixing Linux fsmonitor descendant watches retaining stale path prefixes after a directory rename, replacing the old prefix in every affected watch path while retaining inotify descriptors, with a regression test.
- Junio C Hamano marked the v4 patch ignoring CRLF-empty and space-only lines in pattern files (`dir.c`) as ready for `next`, after Matt Hunter's review.
- Junio C Hamano queued the v3 patch freeing the wrapped ref iterator in `refs/debug` via `ref_iterator_free()` and marked it ready for `next`.
- Wyatt Holden reported benchmark results showing `orphaned_commit_warning()` costs about 406 ms in `prepare_revision_walk()` on a synthetic repo with 30,000 orphan commits, with only 1.68 ms in the counting loop.
- Christian Couder posted v3 of the 10-patch SHA-1/SHA-256 interoperability series, splitting pack index v3 into a separate series and fully removing `struct odb_source_loose` from `loose.{c,h}`. *Long thread (root 2026/10/23/07-25-45): 31 replies so far from 6 participants over 50 days; 9 messages that day.*
- Ravi Mistry posted v2 of the 7-patch series hardening `repack --drop-filtered` and supporting `--filter=blob:none`.
- Junio C Hamano questioned the premise of rejecting "." as a submodule name in `git submodule add`, noting `validate_submodule_legacy_git_dir()` already handles overlapping names.
- Junio C Hamano reviewed v4 of the tree-walk large-path-length series, judging it solid and suggesting patches 1/3 and 2/3 could be combined.
- Discussion continued on `OPT_JOBS()`: Abhishek Agarwal committed to making `--no-jobs` mean one job in v3, and Junio C Hamano said `--jobs=0` and `--jobs=1` should both select non-threaded mode.
- Toon Claes answered that `init.defaultRefStorageFormat` set directly takes precedence over `feature.experimental`, and agreed to document that individual keys can override experimental defaults.
- Junio C Hamano questioned whether checking `refs_reflog_exists()` after `for_each_reflog_ent()` fails could hide real read errors in the revision reflog-error series.
