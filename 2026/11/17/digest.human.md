# Git mailing list daily digest for 2026/11/17

## The day in brief

Two new bug reports landed on the list: a combine-diff failure that mislabels deletion columns in octopus merges with many parents and drops all hunks at 64 parents, and an unbounded recursion in `git push` when a remote group names itself. The limited-fetch series for shallow clones also continued its debate over how an explicit `src:dst` refspec interacts with `remote.<name>.fetchRefmap`.

## Notable threads

### combine-diff deletion columns and missing hunks in octopus merges

Sami Jawhar reported a bug in `git diff-tree --cc` for octopus merges in combine-diff.c: at 33 parents the deletion of a line present in parents 2 and 33 is marked in columns 1 and 2 instead of 2 and 33; at 63 parents it is marked in columns 2 and 31 instead of 2 and 63; and at 64 parents the diff produces no hunks at all. He traced the cause to `baseend->parent_map |= 1<<parent;` in coalesce_lines() at combine-diff.c:249, which shifts an int rather than an unsigned long, so at 64 parents the shift is by 64, the width of unsigned long; give_context(), make_hunks(), and dump_sline() already use `1UL<<num_parent`.

### `git push` recursion when a remote group lists its own name

wheakerd reported that `git push <name>` recurses deeply when a remote group such as `remotes.origin = "origin member"` lists a remote of its own name, spawning thousands of nested `git push` processes--5,945 "Pushing to origin" lines and up to 5,898 concurrent processes in 12 seconds--where the same-named remote never receives the push while other members are pushed repeatedly; an unbounded run ended by itself with exit status 1. He traced the cause to `push_multiple()` in builtin/push.c spawning a child per group member while `add_remote_or_group()` in remote.c resolves the group name first, so the child for the same-named member expands the same group again. He noted `git push <group>` is new in 2.55.0, t/t5566-push-group.sh has no self-named group case, git-push(1) does not mention the restriction, and `fetch_multiple()` in builtin/fetch.c still passes no option to its children to prevent re-expansion, echoing a 2010/2013 fetch-side report of the same cycle.

### limited-fetch refmap debate in the shallow-clone fetch series

*Long thread: 83 replies so far from 6 participants over 60 days; 5 messages that day.*

Harald Nordgren's series "fetch: avoid fetching every branch of a new remote in a shallow repo" adds `remote.<name>.fetchRefmap` and `git remote add --limited-fetch` so that a shallow single-branch clone does not download every branch of a newly added remote. Today Phillip Wood argued that with `remote.<name>.fetchRefmap` configured, passing an explicit `src:dst` on the command line stores the ref in two places, which is confusing because users expect a command-line `src:dst` to override the `.fetch` config; he proposed that `--refmap` and `.fetchRefmap` be ignored when an explicit destination is given. Junio C Hamano disagreed, saying the command-line `src:dst` still overrides the `.fetch` config and that since `.fetchRefmap` is the default for `--refmap` rather than for the refspec, having `src:dst` also override `.fetchRefmap` would be confusing; he said he could accept a `--no-refmap` (or possibly `--refmap=""`) option to ignore the `.fetchRefmap` config. Phillip Wood countered that users are used to `src:dst` overriding config and agreed `--refmap=""` might work, and Junio clarified that he meant ignoring the `.fetchRefmap` config and was fine with a refspec carrying an explicit destination simply ignoring the refmap.

## In brief

- Adrian Ratiu analyzed the BUG() hit by linked-worktree submodules in validate_submodule_legacy_git_dir(), traced it to submodule_move_head() validating an on-disk path, and has a local fix he will send soon.
- Junio C Hamano accepted the v4 rerere subcommand series' backwards-incompatible change dropping `--[no-]rerere-autoupdate` and `--skip-locked` before the subcommand, and flagged a usage-message regression for `git rerere unknown`. *Long thread: 37 replies so far from 6 participants over 22 days; 5 messages that day.*
- Elia Pinto posted v2 of "loose object size checks and a few size truncations", widening sizes to size_t against LLP64 truncation; Junio C Hamano reviewed the five patches.
- Elia Pinto posted v2 widening 32-bit sizes and counts in diff and csum-file; Torsten Bögershausen reviewed 4/4 as "Looks good to me".
- **utf8_strnwidth bounds**: Gouders and Hamano discussed bounds in utf8_strnwidth(); Hamano favored adding a counted variant of display_mode_esc_sequence_len() over replacing it.

- Christian Couder submitted a 3-patch series allowing merge results over 2 GiB on 64-bit Windows by dropping the LONG_MAX check in xdl_do_merge().
- Adrian Ratiu acknowledged review fixes for the compatObjectFormat series and corrected his own patch 3/3, which also copies "tree " lines and mishandles empty mergetag headers.
