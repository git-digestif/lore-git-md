# Git mailing list daily digest for 2026/11/19

## The day in brief

Dominik Maier sent three hardening patches covering `git-filter-branch` state-branch loading, `git-cvsexportcommit` `-W` mode, and packfile delta header parsing. Justin Tobler posted v2 of a series making ODB transaction temporary directory creation eager, which Junio C Hamano said "Will queue". Several other fixes and refactors advanced across `mv`, ewah bitmaps, fsmonitor diff, status upstream messaging, and fetch refmap handling.

## Notable threads

### filter-branch: validate hex OIDs in state-branch map

Dominik Maier submitted a patch to `git-filter-branch.sh` that validates hexadecimal object IDs when `--state-branch` loads an existing `filter.map` blob. The patch reads lines with `IFS= read -r line`, requires `$from_commit` to be non-empty lowercase hex and `$to_commit` to contain only lowercase hex digits and spaces (allowing empty for pruned commits) before writing `../map/$from_commit`, and dies with "Unable to load state from $state_branch:filter.map" on invalid entries. This prevents a malformed or untrusted state branch containing empty keys, slashes, backslashes, or `..` segments from writing outside `$tempdir/map`. Tests in `t/t7003-filter-branch.sh` reject path-traversing `../../escaped` and backslash entries.

### cvsexportcommit: avoid shell in -W git calls

Dominik Maier submitted a patch to `git-cvsexportcommit.perl` fixing shell injection in `-W` mode. Previously, `$go_back_to` read from `git symbolic-ref HEAD` was passed unquoted to single-argument `system("git checkout $go_back_to")` and `system("git symbolic-ref HEAD $go_back_to")`, so a branch name containing shell metacharacters such as `;` would invoke `/bin/sh -c` and execute unintended tokens. The patch chomps `$go_back_to` and switches both calls to list-form `system('git', ...)`, and adds a test in `t/t9200-git-cvsexportcommit.sh` verifying a branch named `topic;false` is restored correctly.

### packfile: bound delta header size reads

Dominik Maier submitted a patch to the packfile code replacing `get_delta_hdr_size()` with `decode_delta_hdr_size()`, which returns -1 on EOF, unterminated varints, or size_t shift overflow. Previously, `get_size_from_delta()` inflated up to 20 bytes into a stack buffer and `get_delta_hdr_size()` could read uninitialized stack bytes or one byte past the buffer on a corrupt local packfile. The patch bounds the read top by `stream.total_out` in `get_size_from_delta()`, updates `patch_delta()` to check the new return value, and adds tests in `t/t5300-pack-object.sh` for unterminated, out-of-bounds, and truncated varint cases.

## In brief

- Dominik Maier posted a patch adding validation to `ewah_read_mmap()` to reject corrupt `.bitmap` files: non-zero `buffer_size` fitting the mmap length, RLW header literal word counts within `buffer_size`, rlw offset pointing to the final header, plus clamped `next_word()`/`rlwit_init()`, with tests in `t/t5310-pack-bitmaps.sh`.
- Dominik Maier fixed `git mv -f` so a forced overwrite of an existing target beyond a symlinked leading path still runs `has_symlink_leading_path()` and other destination checks, with a test in `t/t7001-mv.sh`.
- Justin Tobler posted v2 of the 6-patch series making ODB transaction temporary directory creation eager for all transactions; Patrick Steinhardt said the changes look sensible, and Junio C Hamano said "Will queue".
- Maik Riechert posted v2 of "diff-lib: skip leading path check for fsmonitor-valid entries", reporting `git diff HEAD` on 100,000 files drops from 57ms to 26ms; Junio C Hamano corrected the explanation of the S_ISDIR check and said he will queue the patch.
- Elia Pinto posted v3 of "status: reword message for a missing upstream branch"; Junio C Hamano approved the refactoring but identified an unresolved bug with push.default=upstream and a differing pushRemote.
- Phillip Wood agreed that a refspec with an explicit destination should ignore the refmap; Junio C Hamano questioned whether that agreement was understood correctly regarding bare `master` versus explicit destinations. *Long thread: 85 replies so far from 6 participants over 62 days; 2 messages that day.*
- Patrick Steinhardt proposed moving commit-graph generation into `odb_optimize()` to fix geometric maintenance pruning commits without updating the commit-graph, and will send a fix once his pluggable commit-graph series lands.
- Jasper Mayone agreed to stop the worktree series at 3/5, dropping `%(currentworktree)` and the branch-marking change. *Long thread: 42 replies so far from 8 participants over 30 days; 1 message that day.*
