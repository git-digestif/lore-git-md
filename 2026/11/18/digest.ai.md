# Git mailing list daily digest for 2026/11/18

## The day in brief

Junio C Hamano flagged a potential crash in the new `git branch --delete-integrated` code when a gitlink path is replaced by regular files on both sides. Patrick Steinhardt's reflog-expiration performance series and Ravi Mistry's HTTP retry series both drew substantive review, with Mistry agreeing to restrict POST retries to read-only services. Adrian Ratiu's submodule linked-worktree series and Mark C. Chu-Carroll's `git repo structure` filtering patch also advanced with review feedback.

## Notable threads

### `git branch --delete-integrated` for squash-merged branches

*Long thread (root 2026/09/29/07-30-30): 59 replies so far from 7 participants over 51 days; 1 message that day.*

This series adds `--delete-integrated` to `git branch` so that branches merged via GitHub "Squash and merge" or "Rebase and merge" -- whose tips are unreachable from upstream -- are treated as merged when some upstream commit contains all their changes, naming that commit in the output. Earlier revisions refined index reading and added tests for branches whose changes did not land. Today Junio C Hamano noted that `collect_branch_changes()` records the branch mode but never the base path's mode, and asked whether a gitlink path replaced by different regular files on both branch and upstream would make `change_state_at()` return `CHANGE_NEEDS_MERGE`, sending `merge_keeps_upstream()` to `read_mmblob()` the gitlink commit and crash -- "Or am I misreading the code flow?"

### Submodule linked worktrees in recursive checkout

Adrian Ratiu posted a 3-patch series fixing crashes (`BUG()`) and broken submodules when a submodule is a linked worktree of its repository during recursive checkout, a problem reported by Andreas Wendleder. Patch 1/3 makes `validate_submodule_legacy_git_dir()` return an error instead of `BUG()`; patch 2/3 shows the `extensions.submodulePathConfig` suggestion only when the extension is disabled; patch 3/3 adds `validate_submodule_gitfile_dir()` to accept a git dir at `<common-dir>/worktrees/<id>`. Junio C Hamano reviewed all three patches, suggesting the new comment in 1/3 state why the git dir and submodule name must match, pointing out a similar unconditional message in `builtin/submodule--helper.c:clone_submodule()`, and questioning whether the worktree check in 3/3 belongs outside the `submodule_uses_gitfile()` branch. Ratiu agreed the `BUG()`-to-error switch makes sense and will drop the comment addition in v2.

### Reflog expiration performance

*Long thread (root 2026/11/18/09-30-59): 9 replies so far from 4 participants over 1 day; 10 messages that day.*

Patrick Steinhardt posted a 4-patch series after noticing commands hanging roughly 800ms because auto-maintenance spawned `git reflog expire`: the reflog-expire auto-condition treated every entry as unreachable, overcounting prunable entries. The series fixes the auto-condition to only consider `gc.reflogExpire` and optimizes the reftable backend to skip writing tables on dry-run and no-op expires. Karthik Nayak called patch 1/4 a nice find and said the changes look sensible; Toon Claes asked about consistent use of `GIT_MAX_RAWSZ` versus `rawsz` and agreed the undercounting tradeoff in 3/4 is worthwhile; Junio C Hamano asked whether `--dry-run` already discarded written data, i.e. whether 1/4 is performance-only.

### HTTP 429 retry handling and exponential backoff

*Long thread (root 2026/10/31/15-57-00): 25 replies so far from 4 participants over 19 days; 10 messages that day.*

Ravi Mistry's v3 series addresses gaps in HTTP 429 retry support: an off-by-one retry count and Retry-After Trace2 timing, exponential backoff when no Retry-After header is present, a configurable `http.retryStatusCodes`, retries for POST requests in `post_rpc()`, and a patch 5/5 defaulting `http.retryAfter` to 10 seconds. Today Patrick Steinhardt reviewed all five patches: he objected to pushing per-server configuration onto users in 3/5, and to retrying non-idempotent POSTs such as `git-receive-pack` in 4/5. Mistry replied that he will restrict `post_rpc()` retries in v4 to read-only services (`git-upload-pack` and `git-upload-archive`) with a push test, defended the configurable status codes with 429 remaining the default, and agreed an explicit `Retry-After: 0` should be honored, planning to inspect the header when `CURLINFO_RETRY_AFTER <= 0`.

### Revision filtering in `git repo structure`

*Long thread (root 2026/09/24/16-45-02): 20 replies so far from 5 participants over 56 days; 4 messages that day.*

Mark C. Chu-Carroll posted v8 of the patch adding `[<revs>...]` filtering to `git repo structure`, which summarizes repository contents for diagnosing performance issues; with revs given, the object set is limited by the rev specification. The only v8 change is a SHA1 prerequisite for the new tests, after Junio C Hamano reported they break with SHA-256 due to hardcoded 40-hex-digit constants. Today Junio also noted that hardcoding `.disk_size` values would make the tests brittle across zlib implementations, and raised three concerns: `PARSE_OPT_KEEP_ARGV0 | PARSE_OPT_KEEP_UNKNOWN_OPT` without `PARSE_OPT_KEEP_DASHDASH` would lose `--`; `included_revision_args` should initialize from `revs.rev_input_given` rather than `argc > 1`; and the unrecognized-argument error path leaks `revs` resources because `release_revisions()` is not called.

## In brief

- John Mellor reported that with the Linux built-in fsmonitor daemon, moving a directory into the working tree from outside leaves edits to files directly inside it invisible to `git status` and friends, because `rename_dir()` in `compat/fsmonitor/fsm-listen-linux.c` skips `add_watch(path)` for the directory itself; he suggested calling it in that branch.
- Tanga Joris's series makes `git apply --check` report corrupt `diff --git` headers as errors instead of dying on an assertion; Junio C Hamano argued `find_header()` should diagnose a bogus `diff --git` line as corrupt input, which Joris agreed would simplify the series in a v4.
- Maik Riechert posted a patch making `check_removed()` in diff-lib.c return immediately for `CE_FSMONITOR_VALID` entries, skipping `has_symlink_leading_path()`; Junio C Hamano said it looks OK assuming the flag is trustworthy.
- Pushkar Singh posted v4 making manual `git maintenance` fail non-zero when `objects/maintenance.lock` is held while `--auto`/`--schedule` skip non-fatally, passing `--no-auto-maintenance` to prefetch child fetches, and adding a Trace2 `lock/skip` event.
- Patrick Steinhardt called the short-stream case in Elia Pinto's loose-object size check "certainly fishy" and asked about the opposite case; Junio C Hamano answered it is when the initial 32-byte inflation unpacks both header and payload.
- Elia Pinto posted v2 using `size_t` when receiving and verifying packs to fix 4GiB+ truncation on LLP64; Patrick Steinhardt asked whether `parse_object_buffer()` and `fsck_object()` notice when inspecting only a prefix of a large object.
- Junio C Hamano called Elia Pinto's `size_t` tree-size patches "looks good" and "sounds good to me", noting 2/2 alone does not fix end-to-end 4GiB truncation on Windows.
- Dirk Gouders posted v2 of a utf8 bounds-fix series adding `display_mode_esc_sequence_len_counted()`; Junio C Hamano affirmed 4/4 as "Well spotted, and nicely done", and Andy Koppe noted the `utf8_strnwidth()` comment also wrongly says "null-terminated".
- Noam Cohen posted a patch making `git ls-tree -z --format` output `%(path)` verbatim like `git ls-files`; Junio C Hamano called it "trivially correct".
- Patrick Steinhardt acknowledged review findings on his v4 `builtin/rerere` subcommand series -- stale `diff` documentation, an unknown-subcommand usage regression he will fix, and a `CALLOC_ARRAY` sizing fix that Junio C Hamano refined to allocate one extra element for the terminating NULL. *Long thread (root 2026/10/27/10-46-43): 41 replies so far from 6 participants over 23 days; 4 messages that day.*
