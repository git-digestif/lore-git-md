# Git mailing list daily digest for 2026/12/11

## The day in brief

Jeff King hardened `git fast-import` against accepting the unsafe `allow-unsafe-features` option from the untrusted input stream, while Philipp Lütje fixed a commit-graph crash and stale lock file that followed a failed split write. Wolfgang Faust rerolled his git-gui series that replaces the loose-objects prompt with automatic maintenance after each commit.

## Notable threads

### fast-import: disallow allow-unsafe-features from the input stream

Jeff King submitted a patch to `builtin/fast-import.c` that explicitly disallows `option git allow-unsafe-features` in the fast-import input stream. The option and feature parsers accept input both from the command line, which is trusted, and from the input stream, which may not be; the `--allow-unsafe-features` override is meant to be available only from the command line, and today that holds mostly by accident because the option is parsed up front for ordering reasons and only stubbed in `parse_one_option()`. The patch adds a `check_unsafe_option()` call in that stub so the stream form is rejected, closing what King called a scary near-miss in which the option was accepted from the stream but silently did nothing, and adds a test in `t/t9300-fast-import.sh` verifying the rejection with "forbidden in input". He noted he had previously sent the patch to the security list and that it is not urgent, but makes the code less likely to surprise somebody.

### commit-graph: skip expiry after a failed write

Philipp Lütje submitted a patch to `commit-graph.c` that skips `mark_commit_graphs()` and `expire_commit_graphs()` when `write_commit_graph_file()` fails. Since commit 8d84097f96, `write_commit_graph()` runs the expiry pass even after a failed write; in split mode, when the base graph rename fails, the final entry of `commit_graph_filenames_after[]` is still NULL, and `expire_commit_graphs()` dereferences it, crashing the process and leaving `commit-graph-chain.lock` behind so that every later split write (and, with `fetch.writeCommitGraph`, every later `git fetch`) dies on the stale lock. The patch also guards the cleanup loop against dereferencing unallocated filename arrays when `--split` is not used, and adds regression tests to `t/t5318` and `t/t5324` covering a failed rename, the missing lock file, and preservation of stale and current graph files.

### git-gui: run auto maintenance after each commit

Wolfgang Faust posted version 2 of a three-patch series that replaces git-gui's "loose objects" prompt with automatic maintenance after each commit, as `git commit` does. Patch 1/3 adds a `prepare_auto_maintenance()` procedure to `git-gui/lib/commit.tcl` that runs `git maintenance run --auto --quiet --detach` between rerere and the post-commit hook, mirroring the `maintenance.auto`/`gc.auto` handling of `prepare_auto_maintenance()` in `run-command.c` and skipping when `gui.gcwarning` is false. Patch 2/3 removes the `hint_gc` dialog and its scheduled invocation from `git-gui/git-gui.sh` and `git-gui/lib/database.tcl`, and patch 3/3 updates `Documentation/config/gui.adoc` to state that `gui.GCWarning` no longer controls a warning dialog but disables the post-commit maintenance when false, retained only for legacy compatibility. The cover letter notes that, unlike `run_auto_maintenance()`, the GUI always detaches rather than honoring `maintenance.autoDetach`.

## In brief

- Ravi Mistry posted v2 of a seven-patch series hardening `git repack --drop-filtered` against data loss and adding `--filter=blob:none` support so partial clones can evict previously fetched promisor blobs; only patches 1 and 4 changed since v1.
- Ju Liu posted a two-patch series fixing `fsmonitor--daemon` memory leaks caused by `strintern()` pinning path strings in `hashmap.c`'s process-global map forever, with a benchmark showing daemon RSS growing from 9,184 KB to 14,656 KB over 10 rounds before the fix and plateauing near 10.7 MB after.
- Miroslav Cimerman reported that `git format-patch --base` emits prerequisite-patch-id values that do not match `git patch-id --stable` of the printed patches whenever the indent heuristic moves a hunk, because `diff_get_patch_id()` in `diff.c` sets `xpp.flags` to 0; he has a patch with tests and asks if that is the desired direction.
- Patrick Steinhardt reviewed v10 of Mark C. Chu-Carroll's revision filtering for `git repo structure` and diagnosed a bug in the negative-revs test where UNINTERESTING objects are still counted, supplying a fix in `builtin/repo.c` to skip them and set `prune_all_uninteresting`. *Long thread: 26 replies so far from 5 participants over 79 days; 1 message that day.*
- Wyatt Holden reported benchmarks from a synthetic repository showing that skipping `orphaned_commit_warning()` cuts whole-checkout time from a 506 ms median to 85 ms, with about 406 ms spent in `prepare_revision_walk()` before the counting loop.
- Patrick Steinhardt approved the v4 patch making `git mktree`, `git bisect`, and `git remote` load the default config to honor `core.fsync`, suggesting only that the mktree test use `core.fsync=objects` to stay object-backend independent.
- Junio C Hamano questioned rejecting "." as a submodule name in `git submodule add`, noting `validate_submodule_legacy_git_dir()` already handles overlapping names and that without `extensions.submodulePathConfig` a "." name would overlap every other submodule.
- Abhishek Agarwal reported that with Git 2.56.0 `git clone --recurse-submodules --no-jobs` hits a BUG() because 0 reaches `submodule--helper update`, and committed to making `--no-jobs` equivalent to `--jobs=1` in v3 of the `OPT_JOBS()` series while leaving `--jobs=0` as is.
