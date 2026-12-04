# Git mailing list daily digest for 2026/11/22

## The day in brief

Harald Nordgren posted v15 of the limited-fetch series, making `git remote add` default to `--limited-fetch` in shallow repositories so a new remote no longer pulls every branch. Junio C Hamano sent a six-patch series fixing `strbuf_getwholeline()` to clear its buffer on EOF, which resolves stale-buffer bugs in mailinfo, shortlog, `clean -i`, and fast-import. Stepan Koltsov submitted a patch that skips `prep_exclude()` when fsmonitor is trusted, cutting `git status` time in a large tree from about 310 ms to about 65 ms.

## Notable threads

### Limited fetch for new remotes in shallow clones

*Long thread (root 2026/09/19/14-47-26): 86 replies so far from 7 participants over 65 days; 1 message that day.*

This series addresses `git fetch` in a shallow single-branch clone: after `git remote add upstream <url>` sets the default `+refs/heads/*:refs/remotes/upstream/*` refspec, the next fetch downloads every branch of the remote, defeating the point of a shallow clone. The series lets a remote fetch only the branches that local branches track, via `remote.<name>.fetchUpstreams` (what to fetch) and `remote.<name>.fetchRefmap` (where to store it). Harald Nordgren posted v15, which adds `remote.<name>.fetchUpstreams` so a `fetchRefmap` alone no longer changes what is fetched, makes `--refmap`/`fetchRefmap` skip refspecs that name their own destination, lets `--refmap` work without command-line refspecs, fixes `git pull` merging every tracked branch, and has `--limited-fetch` set both config keys. `git remote add` now defaults to `--limited-fetch` in a shallow repository when neither `-t`/`--track` nor `--mirror` is given, with `--no-limited-fetch` keeping the previous wildcard behavior. Earlier, Phillip Wood and Junio C Hamano had debated how explicit command-line destinations interact with the refmap, agreeing that a refspec with a destination should ignore the refmap.

### strbuf_getwholeline() clearing its buffer on EOF

Junio C Hamano posted a six-patch series fixing the long-standing API bug where `strbuf_getwholeline()` returns EOF on `feof()` without clearing the output buffer, an error-prone contract that caused bugs in several commands. Patch 1 fixes mailinfo so `read_one_header_line()` returns -1 on EOF and `handle_body()` is not called with stale header data. Patches 2-4 add `test_expect_failure` tests demonstrating shortlog reusing a stale buffer on EOF, `clean -i` ask mode deleting remaining untracked items after an incomplete line, and fast-import re-parsing a heredoc delimiter at EOF. Patch 5 clears the strbuf upon EOF, converting those tests to `test_expect_success`, and patch 6 adds tests to t7301 and t9300 covering infinite-loop scenarios in `clean -i` filter mode and fast-import merge parsing that no longer occur.

### Skipping prep_exclude() when fsmonitor is trusted

Stepan Koltsov submitted a patch to `dir.c` that skips the `prep_exclude()` call in `valid_cached_dir()` when fsmonitor is enabled and the untracked cache entry is still valid, since fsmonitor already drops the cache entry when anything in the directory changes, including `.gitignore`. The patch also makes `invalidate_stale_dirs()` invalidate any directory that has a `.gitignore` after a trivial fsmonitor response, covering the case of a `.gitignore` edited while the daemon was not watching. On macOS with the builtin fsmonitor daemon in a tree of about 89,000 directories with a warm untracked cache, `git status --untracked-files=all` went from about 310 ms to about 65 ms, with time in `read_directory()` dropping from about 255 ms to about 8 ms.

### Submodule URLs with '^/' resolved from the server root

This RFC topic proposes resolving a submodule URL starting with `^/` against the superproject's remote from the root of the server, like `../` but absolute, so `https://host/me/super.git` with `^/org/lib.git` yields `https://host/org/lib.git` while keeping protocol, user, host, and port; the syntax comes from svn:externals. Unlike `../`, `^/` fails for superprojects cloned from a local path or without a remote. Junio C Hamano said he is inclined to perform the proposed squash and mark the topic ready for `next`, judging Jacob's review a strong enough endorsement that the design issues were thought through, and asked heavy submodule users to speak up if they find the new `^/` behavior problematic before he merges the topic down.

### T7527 fsmonitor--daemon test failures bisected to the Linux listener

Dirk Gouders reported that T7527 on origin/master fails 2 of 70 tests, with a `core.*` file in a temp directory causing `test_cmp` to fail. He specified that the core file shows `git fsmonitor--daemon run --detach -` failing with `BUG("double remove of watch for '%s'", w->dir);` at `compat/fsmonitor/fsm-listen-linux.c:144`, and reported that a bisect identified ce48de8b2c ("fsmonitor: implement filesystem change listener for Linux") as the first bad commit, adding the involved persons to Cc.

## In brief

- **difftool invalid path fix proposal**: Ophir Bleicher posted a patch adding a NULL check for make_transient_cache_entry() in builtin/difftool.c and a regression test in t/t7800-difftool.sh so git difftool --dir-diff handles an invalid .git path without crashing.

- **archive: separate --no-add-file and --no-add-virtual-file**: René Scharfe proposed making `git archive`'s `--no-add-file` and `--no-add-virtual-file` remove only their own entries instead of clearing the shared list, via `filter_string_list_func()`, with tests in `t/t5000-tar-tree.sh`.

- Dirk Gouders posted v5 of the utf8 bounds-fix series, keeping Junio C Hamano's functions while avoiding O(n^2) degradation by using an array index in the `_counted` variant and passing `SIZE_MAX` in the wrapper for NUL-terminated strings; Andy Koppe had flagged a build failure and test issues in v4 that were addressed. *Long thread (root 2026/11/16/18-56-59): 29 replies so far from 3 participants over 7 days; 8 messages that day.*
- Jasper Mayone reported that v10 of the `branch --delete-integrated` series built without warnings under `DEVELOPER=1`, passed all 215 t3200 tests, kept the v8 submodule case branch, and did not list a branch under `merge=union` with conflicting changes; Junio C Hamano questioned whether the renamed `opted_out_of_delete_merged()` helper would also need to support opting out of `delete_integrated()`. *Long thread (root 2026/09/29/07-30-30): 70 replies so far from 7 participants over 55 days; 2 messages that day.*
- Hussain Sitamouwala explained that `PARSE_OPT_NONEG` in the check-ref-format parse-options conversion came from Junio's v1 review question, and said he is waiting for feedback before preparing v3, asking that Fien Dora be credited if her tests are included.
- **Typo in http.extraheader docs patch**: Junio C Hamano noted brian m. carlsson's proposed text omitted 'used', reading 'should not be to pass credentials' for http.extraheader.

- Omri Sarig posted v2 of a patch adding backtick markers around option names in `Documentation/git-update-index.adoc`; Junio C Hamano suggested also formatting enumeration headers and command names and expressed a preference against too many narrow low-value patches.
- Dirk Gouders clarified that "three" in the gitcli doc patch counts three grammatical fixes, agreed to change "to" to "into" if accepted, and will send a v4.
- Junio C Hamano said he will pick up Ophir Bleicher's `setup.c` comment fix ("inexisting" to "non-existent") and mark the topic ready for `next`.
- Junio C Hamano said the `compat/win32/lazyload.h` comment typo fix looks good and will be picked up for `next`.
- Johannes Sixt objected to Ophir Bleicher's git-gui comment fix, stating the correct spelling is "occurrence", not "occurance".
