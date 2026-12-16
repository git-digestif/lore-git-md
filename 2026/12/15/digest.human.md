# Git mailing list daily digest for 2026/12/15

## The day in brief

Harald Nordgren abandoned two of his proposals: letting a bare `git branch --delete-merged` default to every upstream, and making `git history squash` default to the commits not in the upstream. Jeff King posted v2 of a patch dropping support for the in-stream `option git allow-unsafe-features` in `git fast-import`, and Patrick Steinhardt posted v2 of the series introducing the `git objects` builtin with a new `verify` subcommand.

## Notable threads

### `branch --delete-merged` defaulting to every upstream

This patch would change `builtin/branch.c` so that a bare `git branch --delete-merged` considers every upstream instead of requiring the user to type `**` as the pattern, with the default applying only when the option comes last so that `git branch --dry-run --delete-merged` still previews the cleanup. Harald Nordgren abandoned the patch today.

### `history squash` defaulting to commits not in the upstream

This proposal would make `git history squash` with no range argument default to the commits on the current branch that its upstream does not have, restoring the behavior the subcommand had when it started as `git rebase --squash` before moving to `git history`. Harald Nordgren abandoned the proposal today, after Patrick Steinhardt had written that assuming the user's intention could be too magical and hard to recover from.

### fast-import dropping in-stream `allow-unsafe-features`

This patch to `builtin/fast-import.c` drops support for `option git allow-unsafe-features` inside fast-import input streams, on the grounds that the stream is untrusted by default and the command-line flag is what marks it as trusted. Jeff King posted v2 today: it deletes the noop stub from `parse_one_option()` and adds a test verifying that the in-stream option now fails with "does not support option: allow-unsafe-features". He also confirmed that the v2 patch aborts on the in-stream option regardless of whether `--allow-unsafe-features` was passed on the command line, agreeing with Patrick Steinhardt's earlier suggestion.

## In brief

- Christian Couder posted v3 of "Allow merges with results over 2 GiB on 64-bit Windows", adding a new patch 2/3 so that `create_file()` and its callees in `apply.c` use `size_t`, preventing `git apply --3way` from silently writing a truncated file on LLP64 when a merge result is 4 GiB or more.
- Patrick Lühne's three-patch series making `git commit-graph write --split` fail cleanly instead of writing wrong parent edges when merging layers was queued by Junio C Hamano, who noted it merges cleanly to `seen`; Patrick Steinhardt reviewed all three patches, and Elijah Newren clarified the issues are not regressions in the 2.98 cycle. *Long thread: 14 replies so far from 5 participants over 2 days; 13 messages that day.*
- Patrick Steinhardt posted v2 of the series introducing the `git objects` builtin, adding the `git objects verify` subcommand to verify object database consistency and object contents, with connectivity checks remaining the domain of `git fsck --connectivity-only`.
- Toon Claes posted v4 of a two-patch series making `feature.experimental` select SHA-256 as the default object format for new repositories, with patch 1/2 deferring experimental defaults until after all config is read so a later `feature.experimental=false` overrides an earlier `true`.
- Alessio Attilio posted v2 of the series staging `.gitmodules` removal on `git rm --cached`, now parsing the staged `.gitmodules` blob directly with `git_config_from_mem()` and dying on an unreadable or non-blob staged `.gitmodules`.
- Patrick Steinhardt reviewed Aman Ganapathy's five-patch series stopping `revision.c` and `reachable.c` from ignoring errors when reading refs and reflogs, proposing `die(NULL)` over `exit(128)` and objecting to `handle_one_reflog()` signaling success for a nonexistent reflog.
- Abhishek Agarwal posted v4 of "clone, fetch: reject a negative --jobs", giving `OPT__JOBS()` a mandatory short-option argument so `git clone`, `git fetch`, and `git submodule update` all reject negative `--jobs` values during parsing. *Long thread: 21 replies so far from 3 participants over 14 days; 3 messages that day.*
- Patrick Steinhardt reviewed the patch stopping `commit-graph` from expiring graphs after a failed write, agreeing with the fix but calling the proposed comment too verbose and suggesting the NULL-guard be fixed at the root by keeping the count and arrays in sync.
