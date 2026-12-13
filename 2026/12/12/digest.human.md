# Git mailing list daily digest for 2026/12/12

## The day in brief

Abhishek Agarwal posted the v3 reroll of a series that adds `OPT__JOBS()` to the parse-options API so `git clone --recurse-submodules`, `git fetch`, and `git submodule update` reject negative `--jobs` values. Yoichi NAKAYAMA sent a v3 of a fix for `git submodule deinit` leaving stale config sections for submodule names containing regexp metacharacters, dropping a companion change after judging it too invasive. Omri Sarig posted v4 of a documentation formatting cleanup for `git-update-index`.

## Notable threads

### Rejecting negative `--jobs` in clone, fetch, and submodule update

This is a parse-options API and command-line parsing change spanning `builtin/clone.c`, `builtin/fetch.c`, and `builtin/submodule--helper.c`. The series adds `OPT__JOBS()` to the parse-options API and uses it for `git clone --recurse-submodules`, `git fetch`, and `git submodule update`, which previously did not check `--jobs` for a negative value the way `git submodule update --jobs`, `submodule.fetchJobs`, and `fetch.parallel` already did. Abhishek Agarwal posted the v3 cover letter and all four patches, stating the series is not a fix for a regression in 2.98 and can wait until after the release. Changes since v2 include renaming `OPT_JOBS()` to `OPT__JOBS()`, which always uses `-j`/`--jobs`; parsing with `strtol_i()` so `k`/`m`/`g` suffixes are rejected; and making `--no-jobs` set 1 instead of 0. The individual patches add `OPT__JOBS()` to the API, apply it to clone and fetch so a negative value is rejected before anything is cloned or fetched, and switch `git submodule update --jobs` to it, which moves the negative check into parsing, changes the error to start with `error:` and exit 129 instead of `fatal:` and 128, and removes the post-parse check.

### `git submodule deinit` with regexp metacharacters in submodule names

This is a bugfix in `builtin/submodule--helper.c` with a new test in `t/`. `git submodule deinit` internally calls `git config --get-regexp` with the submodule name embedded directly in the regular expression, so names containing regexp metacharacters can leave the `submodule.<name>` section in the configuration after deinit. Yoichi NAKAYAMA posted v3, a reroll that drops the second commit from v2 -- rejecting `.` as a submodule name -- after concluding that the required changes across `validate_submodule_legacy_git_dir()`, `create_default_gitdir_config()`, and `check_submodule_name()` would be too large for the problem and that the current behavior causes no significant harm. The retained commit changes deinit to invoke `git config` with `--regexp "^submodule\\."` and parse the returned keys to match the submodule name exactly, and adds a test covering deinit with names containing `(`, `[`, `^`, and `$`.

### Documentation formatting for `git-update-index`

This is a documentation-only change to `Documentation/git-update-index.adoc`. The series replaces `[verse]` with `[synopsis]` in the SYNOPSIS block, backtick-quotes option terms and commands, creates links to referred sections, uses "assume unchanged" and "skip-worktree" consistently quoted, and uses tabs before option descriptions. Omri Sarig posted v4, which fixes the `USING_ASSUME_ANCHANGED_BIT` typo to `USING_ASSUME_UNCHANGED_BIT`, backtick-quotes previously unquoted commands and boolean `true` values, and removes old format quoting from the `ASSUME UNCHANGED` section title.

## In brief

- In the RFC thread on downloading files or directories from remotes without a local repository, Jonatan Holmgren clarified that he is not proposing a protocol extension and intends to use existing shallow fetch and partial clone capabilities, with the motivation of a convenient forge-independent alternative that uses less forge bandwidth than cloning everything at depth 1; brian m. carlsson called the idea interesting but said he would probably not use it.
- In the "What's cooking" thread, Karthik Nayak suggested dropping the `kn/fast-import-tests` topic (the `t9300-fast-import.sh` test refactoring series) from the cooking report, noting GitLab reviewers have been busy and he is on PTO, and said he will send a new version when back at work.
