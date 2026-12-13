# Git mailing list daily digest for 2026/12/12

## The day in brief

Abhishek Agarwal posted the third revision of a series that makes `git clone`, `git fetch`, and `git submodule update` reject negative `--jobs` values during option parsing by introducing `OPT__JOBS()` in the parse-options API. Yoichi NAKAYAMA sent a rerolled patch fixing `git submodule deinit` so that submodule names containing regexp metacharacters no longer leave stale configuration sections. Omri Sarig posted a fourth revision of documentation updates for `git-update-index` fixing a section-link typo and applying consistent backtick formatting.

## Notable threads

### clone, fetch, submodule update: reject negative --jobs

This series addresses the inconsistency where `git clone --recurse-submodules` and `git fetch` did not check `--jobs` for negative values, while `git submodule update --jobs`, `submodule.fetchJobs`, and `fetch.parallel` already rejected them. Abhishek Agarwal posted version 3, stating the series is not a fix for a regression in 2.98 and can wait until after the release. The new `OPT__JOBS()` macro always uses `-j` and `--jobs`, stores the value in an int, parses with `strtol_i()` so that `k`, `m`, and `g` suffixes are rejected, rejects negative values, and sets 1 for `--no-jobs`. The number of jobs is kept in an int from the command line and configuration through the run-command API in clone, fetch, submodule--helper, submodule.c, and submodule-config.c. `git hook run --jobs` is left unchanged because it uses -1 to mean the number of CPUs. For `git submodule update`, the negative check now happens during parsing with an `error:` message and exit code 129 instead of `fatal:` and 128.

### submodule deinit: handle regexp metacharacters in names

This patch fixes `git submodule deinit`, which internally calls `git config --get-regexp` to determine whether the configuration section for a submodule should be removed. Because the submodule name was included directly in the regular expression, names containing regexp metacharacters could cause the `submodule.<name>` section to remain in the configuration after deinit. Yoichi NAKAYAMA posted version 3, dropping an earlier commit that proposed rejecting `.` as a submodule name after concluding that the required changes across `validate_submodule_legacy_git_dir()`, `create_default_gitdir_config()`, and `check_submodule_name()` would be too large for the problem and that the current behavior causes no significant harm. The retained commit changes the internal `git config` call to use `--regexp "^submodule\\."` and parse the returned keys to match the submodule name exactly, fixing an issue observed when using Git with sharkdp/bat, and adds a test covering names containing `(`, `[`, `^`, and `$`.

### What's cooking in git.git (Dec 2026, #02)

This periodic report lists topics cooking in the Git maintainer's tree, noting that Git 2.98-rc1 has been tagged and the project is in feature freeze until the final release, with a tentative target date of Dec 22nd. Karthik Nayak suggested dropping the `kn/fast-import-tests` topic, a refactoring of the `t9300-fast-import.sh` test suite, from the cooking report because GitLab reviewers have been busy and he is currently on PTO, saying he will send in a new version when he is back at work.

### Downloading files/directories from remotes

This RFC proposes a convenient way to download individual files or directories from a remote without creating a local repository, with a proposed UX like `git download git@remote.example:repo.git HEAD Documentation/`, motivated by the desire to obtain subsets such as configuration examples or documentation. Current alternatives include `git archive --remote`, which requires the remote to support git-upload-archive, or combining shallow partial clone with sparse checkout, and a related StackOverflow question has over two million views. Jonatan Holmgren clarified that he is not proposing a protocol extension but intends to use existing shallow fetch and partial clone capabilities already supported by GitHub, GitLab, and Forgejo, and acknowledged the caching argument while stating the motivation is to provide a forge-independent alternative that uses less forge bandwidth than cloning everything at depth 1 and copying what is needed. brian m. carlson described the idea as interesting but said he would probably not use it since it does not meet a personal need, adding that he could take or leave the feature and hoping others would chime in.

### doc: update-index: update options and section formatting

This documentation patch updates `Documentation/git-update-index.adoc` to replace `[verse]` with `[synopsis]` in the SYNOPSIS block, backtick-quote all option terms in the OPTIONS section, convert single-quoted commands to backtick form, create links to referred sections, use "assume unchanged" and "skip-worktree" consistently, and use tabs before option descriptions. Omri Sarig posted version 4, which fixes the `USING_ASSUME_ANCHANGED_BIT` typo to `USING_ASSUME_UNCHANGED_BIT`, backtick-quotes previously unquoted commands and boolean `true` values, and removes old format quoting from the `ASSUME UNCHANGED` section title.
