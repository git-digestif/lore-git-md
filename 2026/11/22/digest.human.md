# Git mailing list daily digest for 2026/11/22

## The day in brief

Harald Nordgren posted v15 of the limited-fetch series, making `git remote add` default to `--limited-fetch` in shallow repositories. Junio C Hamano sent a six-patch series fixing `strbuf_getwholeline()` leaving stale data in its buffer on EOF, which had caused bugs in mailinfo, shortlog, `clean -i`, and fast-import. He also said he is inclined to mark the submodule `^/` URL topic ready for `next`.

## Notable threads

### fetch: limited-fetch as the default in shallow repositories

*Long thread: 86 replies so far from 7 participants over 65 days; 1 message that day.*

This series addresses `git fetch` downloading every branch of a newly added remote in a shallow single-branch clone, which defeats the point of the shallow clone. Harald Nordgren posted v15, which adds `remote.<name>.fetchUpstreams` so a `fetchRefmap` alone no longer changes what is fetched, makes `--refmap`/`fetchRefmap` skip refspecs that name their own destination, lets `--refmap` work without command-line refspecs, fixes `git pull` merging every tracked branch, and has `--limited-fetch` set both `fetchRefmap` and `fetchUpstreams`. `git remote add` now defaults to `--limited-fetch` in a shallow repository when neither `-t`/`--track` nor `--mirror` is given, with `--no-limited-fetch` available to keep the previous wildcard behavior. Earlier, Phillip Wood and Junio C Hamano had debated how an explicit command-line destination interacts with the refmap, agreeing that a refspec with a destination should ignore the refmap while the refmap applies only to entries lacking one.

### strbuf_getwholeline() clearing its buffer on EOF

Junio C Hamano posted a six-patch series fixing a long-standing API bug in which `strbuf_getwholeline()` returns EOF without clearing its output buffer, a contract that proved error-prone and caused bugs in mailinfo, shortlog, `clean -i`, and fast-import. Patches 1 through 4 fix mailinfo leaking a stale last header into the commit log on header-only input and add failing tests demonstrating the shortlog, `clean -i`, and fast-import bugs; patch 5 clears the strbuf upon EOF, converting those tests to passing; patch 6 adds tests for infinite-loop scenarios in `clean -i` filter mode and fast-import merge parsing that no longer occur after the fix.

### submodule: '^/' URLs resolved from the server root

Stanislav Aleksandrov's RFC proposes resolving a submodule URL starting with `^/` against the superproject's remote from the root of the server, like `../` but absolute, keeping protocol, user, host, and port; the syntax comes from svn:externals. Junio C Hamano said he is inclined to perform the proposed squash and mark the topic ready for `next`, judging Jacob's review a strong enough endorsement that the design issues were thought through, and asked heavy submodule users to speak up if they find the new `^/` behavior problematic before he merges the topic down.

## In brief

- Stepan Koltsov skips `prep_exclude()` in `valid_cached_dir()` when fsmonitor is trusted, cutting `git status --untracked-files=all` from about 310 ms to about 65 ms in a warm tree of about 89,000 directories on macOS.
- Ophir Bleicher fixes a segmentation fault in `git difftool --dir-diff` on an invalid path such as `.git` by checking the cache entry returned by `make_transient_cache_entry()`.
- René Scharfe makes `git archive`'s `--no-add-file` and `--no-add-virtual-file` remove only the entries added by their respective positive forms instead of clearing the shared list.
- Dirk Gouders posts v5 of the utf8 bounds fixes, keeping the counted variant with an array index to avoid O(n^2) degradation and passing `SIZE_MAX` in the wrapper for NUL-terminated strings. *Long thread: 29 replies so far from 3 participants over 7 days; 8 messages that day.*
- Wonseok Oh revises the fast-import fix to die with "expected 'data n' command" at EOF after an inline `M`, which also fixes an infinite loop on an incomplete final `cat-blob` line.
- Jasper Mayone reports that v10 of `branch --delete-integrated` builds without warnings and passes all of t3200, including the union-merge and submodule-replacement cases. *Long thread: 70 replies so far from 7 participants over 55 days; 2 messages that day.*
- Dirk Gouders reports T7527 failing 2 of 70 tests, bisected to the Linux fsmonitor listener commit, with a "double remove of watch" BUG in `fsm-listen-linux.c`.
