# Git mailing list daily digest for 2026/12/08

## The day in brief

Several series reached new revisions today: Elia Pinto's fix for `git status` advice on missing upstream branches, Matt Hunter's lazy evaluation of `remote.<name>.followRemoteHEAD`, and Aman Ganapathy's change making `mktree`, `bisect`, and `remote` honor `core.fsync`. Review continued on Ravi Mistry's `repack --drop-filtered` hardening series, and Elvis Pranskevichus extended `--no-optional-locks` handling to `git diff`.

## Notable threads

### status: reword message for a missing upstream branch

This two-patch series in `remote.c` and the status/checkout advice fixes a case where `git status` suggests `git push` even though the push would fail: with `push.default=upstream` and a push remote other than the branch's remote, `@{push}` still resolved to the upstream. Elia Pinto posted v4, rebased on master to include `eb26c3a044`, adding a new 1/2 that makes `branch_get_push_1()` return an error in that situation so `@{push}` follows `git push`, with tests in `t1514-rev-parse-push.sh`. Patch 2/2 rewords the missing-upstream message to "Your branch is set up to track '%s', which does not exist." and only suggests `git push` when `push_creates()` determines a plain push would create the upstream, with tests in `t6040-tracking-info.sh`.

### remote.<name>.followRemoteHEAD lazy evaluation

Matt Hunter posted v3 of this series, which prevents errors from a misconfigured `remote.<name>.followRemoteHEAD` in commands that never consult it, wrapping up work anticipated by `fetch.followRemoteHEAD`. The series is now three patches: a refactor moving the choice between a remote's setting and the `fetch.followRemoteHEAD` fallback into the `get_follow_remote_head()` helper, Colin Hinton's patch deferring validation of the config value until fetch time (storing the raw string, moving the settings enum to `builtin/fetch.c`, and dropping `FOLLOW_REMOTE_UNCONFIGURED`), and a documentation fix using angle brackets in `warn-if-not-<branch>`. Hunter noted the topic now merges cleanly to master, next, and seen.

### mktree, bisect, remote: load the default config

Aman Ganapathy posted v3 of this fix for commands that never load the default config and therefore ignore `core.fsync`: `git mktree`, `git bisect`, and `git remote` kept the built-in default, so even with `core.fsync=all` the tree written by mktree and the refs written by bisect and `remote rename` were not synced, which on XFS and ext4 could leave a branch pointing at a commit whose tree is an empty file. The patch loads the default config in all three. Earlier, Junio C Hamano had preferred a non-zero `"count":[1-9][0-9]*` check over an exact count, and Patrick Steinhardt had suggested comparing flush counts across runs; v3 adopts the non-zero check and drops the REFFILES prerequisite so the tests also run under reftable, and Ganapathy reports all three tests pass under both backends and fail without the fix.

### repack: harden --drop-filtered and support --filter=blob:none

This seven-patch series in `builtin/repack.c`, `repack-filtered.c`, and related files fixes safety and usability issues in `git repack --drop-filtered` and adds `--filter=blob:none` so partial clones can evict previously fetched promisor blobs. Junio C Hamano reviewed patch 1/7, confirming that skipping the filter for the main pack-objects invocation leaves locally created objects untouched, though he called the posted code "still feels a bit brittle", and reviewed patch 2/7, calling the incompatible-options list "a very well reasoned" and ending with "Looking good." Ravi Mistry answered Junio's question on 1/7: non-promisor index blobs are protected because `--indexed-objects` adds them without `NOT_USER_GIVEN`, while an older packed local blob no longer in the index is lost; he committed to v2 changes mentioning `--indexed-objects` in the commit message and separating the `filter_to` check.

### diff: honor --no-optional-locks when refreshing the index

Elvis Pranskevichus posted v2 of this fix in `builtin/diff.c`: when `git diff` finds paths whose stat information changed but contents did not, it takes the index lock to write refreshed stat info, ignoring `--no-optional-locks` even though `git status` honors it. The patch adds a `use_optional_locks()` check to `refresh_index_quietly()`, updates the `GIT_OPTIONAL_LOCKS` entry in `Documentation/git.adoc` to cover both status and diff, and adds tests to `t/t7508-status.sh` verifying that both `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0` prevent the lock.

## In brief

- Alessio Attilio posted v3 of a series widening path-length handling to `size_t` across tree-walk and its callers, so oversized tree entry paths are not truncated before walkers reject them; `emit_path()` in `tree-diff.c` now keeps the saved base length as `size_t`.
- **Patrick Steinhardt reviews clone --revision fix**: Patrick Steinhardt reviewed Andrei Șova's SHA-256 `clone --revision` fix, questioning the empty prefix list's cost with many refs, the signed/unsigned comparison, why the tags code needed reordering, and the explicit refspec index.

- Patrick Steinhardt reviewed v9 of Mark C. Chu-Carroll's revision filtering for `git repo structure`, suggesting a `goto out` cleanup pattern and `$(object_type_disk_usage ...)` instead of hardcoded disk sizes, and otherwise called it good. *Long thread (root 2026/09/24/16-45-02): 22 replies so far from 5 participants over 76 days; 1 message that day.*
- Junio C Hamano posted a test patch marking a `t6120-describe.sh` test as expected to fail without a commit-graph; Kristofer Karlsson found the `env_override` placement broken and noted `GIT_TEST_COMMIT_GRAPH` overrides `core.commitGraph=false`. *Long thread (root 2026/10/31/06-55-03): 22 replies so far from 8 participants over 39 days; 3 messages that day.*
- Patrick Steinhardt reviewed Daniel Pfeifer's transport-helper dry-run patch, proposing a "push-done" capability instead; Pfeifer agreed to investigate it and move tests into `t5801`.
- Patrick Steinhardt reviewed Olivier Campeau's patch to always run the `receive-report` hook, explaining GitLab's use case, suggesting a two-commit split and a `githooks(5)` update.
- Christian Couder started preparing v3 of the pack index v3 series, agreeing to split it into ODB-layer and packfile-format parts per Patrick Steinhardt's suggestion. *Long thread (root 2026/10/23/07-25-45): 23 replies so far from 6 participants over 47 days; 1 message that day.*
- Harald Nordgren posted v4 letting ccache cache objects built with the precompiled header, moving `-fno-pch-timestamp` into `config.mak.dev` for clang9+ developer builds.
- Onur Gündüz submitted a patch to `object-name.c` rejecting reflog dates containing a closing brace, so failed peels like `HEAD@{1}^{tag}` are not misread as dates.
- Julian Maurin submitted a patch making `remote-curl` match option names exactly with `xstrncmpz()`, so abbreviated names like `th` are "unsupported".
- Junio C Hamano reviewed Iliass Ayaou's patch passing `--untracked-files=normal` to the status check in `worktree remove`, calling it "very sound" and "looks very good".
- Patrick Steinhardt reviewed Aman Ganapathy's series syncing symbolic refs to disk under `core.fsync=reference`, saying he is "quite happy with the shape of this series".
