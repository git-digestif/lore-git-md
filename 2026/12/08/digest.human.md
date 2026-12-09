# Git mailing list daily digest for 2026/12/08

## The day in brief

Junio C Hamano reviewed the early patches of a seven-part series hardening `git repack --drop-filtered` for partial clones, and the author answered his questions with planned v2 changes. Aman Ganapathy posted v3 of a fix making `git mktree`, `git bisect`, and `git remote` load the default config so `core.fsync` is honored. Elia Pinto posted v4 of a series correcting `git status` advice when the upstream branch is missing.

## Notable threads

### blame: free the suspects slab at scoreboard teardown

This is a small fix to the blame machinery in `blame.h` and `builtin/blame.c`: `cleanup_scoreboard()` did not free the `blame_suspects` slab, so calling `setup_scoreboard()` a second time in the same process lost the previous allocation. The patch frees the slab during cleanup, releasing the references held by the final blame entries first because `blame_origin_decref()` needs the slab to unlink origins. Today Patrick Steinhardt proposed an `AGENTS.md` file for Git that would require agents to read `Documentation/SubmittingPatches` and `Documentation/CodingGuidelines` before coding, forbid acting on vague instructions, writing commit messages, addressing review feedback, or sending mail on the user's behalf, and define security boundaries around untrusted repositories.

### repack: harden --drop-filtered and support --filter=blob:none

This seven-patch series touches `builtin/repack.c`, `repack-filtered.c`, `repack-promisor.c`, and the read-cache code to make `git repack --drop-filtered` safe against data loss in partial clones and to add `--filter=blob:none` so previously fetched promisor blobs can be evicted. Today Junio C Hamano reviewed patch 1/7, confirming that skipping `--filter` for the main pack-objects invocation leaves locally created objects untouched, though he said the posted code "still feels a bit brittle", and reviewed patch 2/7, calling the list of options incompatible with `--drop-filtered` "a very well reasoned" one and ending with "Looking good." Ravi Mistry answered Junio's question on patch 1/7, explaining that non-promisor index blobs are protected because `--indexed-objects` adds them without `NOT_USER_GIVEN`, while an older packed local blob no longer in the index is reached only by walking commit trees and is lost; he committed to two v2 changes, mentioning `--indexed-objects` in the commit message and separating the `filter_to` check from the `--filter` push.

### mktree, bisect, remote: load the default config

This patch makes `git mktree`, `git bisect`, and `git remote` load the default config via `git_default_config()` so that `core.fsync` is honored; previously these commands kept the built-in default and did not sync loose objects or refs, which on XFS and ext4 could leave a branch pointing at a commit whose tree is an empty file after a crash. Today Aman Ganapathy posted v3, which switches the tests from an exact `"count":1` check to a non-zero `"count":[1-9][0-9]*` check and drops the REFFILES prerequisite so the remote and bisect tests also run under reftable; he reported all three tests pass under both files and reftable backends and fail without the fix. Earlier, Junio C Hamano had stated a mild preference for the non-zero check over an exact count, and Patrick Steinhardt had suggested a run-twice comparison of flush counts that he himself noted was somewhat flawed.

## In brief

- Elia Pinto posted v4 of a two-patch series fixing `git status` advice for a missing upstream branch: patch 1/2 makes `branch_get_push_1()` reject `@{push}` to another remote when `push.default=upstream`, and patch 2/2 rewords the missing-upstream message and only suggests `git push` when a plain push would create the upstream.
- Alessio Attilio posted v3 of a series preserving large tree-entry path lengths as `size_t` across `tree-walk.c`, `tree-diff.c`, `builtin/grep.c`, and `fsck.c`, so oversized paths are not truncated before tree walkers reject them.
- Elvis Pranskevichus posted v2 making `git diff` honor `--no-optional-locks` and `GIT_OPTIONAL_LOCKS=0` when refreshing the index, with tests added to `t/t7508-status.sh`.
- Patrick Steinhardt reviewed v9 of the `git repo structure` revision-filtering patch, recommending a `goto out` cleanup pattern and `$(object_type_disk_usage ...)` instead of hardcoded disk sizes in tests, and said it otherwise looks good to him. *Long thread: 22 replies so far from 5 participants over 76 days; 1 message that day.*
- Patrick Steinhardt reviewed the refs/files series syncing symbolic refs to disk under `core.fsync=reference`, saying he is "quite happy with the shape of this series".
- Patrick Steinhardt reviewed a patch running the `receive-report` hook even when no report is requested, suggesting a two-commit split and a `githooks(5)` update, and disclosed that the author works at GitLab.
- Matt Hunter posted v3 of the `remote.<name>.followRemoteHEAD` lazy-evaluation series as three patches, deferring validation of the config value to fetch time.
- Patrick Steinhardt raised several questions on the `builtin/clone.c` fix for `--revision` when remote and local hash algorithms differ, asking why the code reordering was necessary and why the refspec index must be recorded explicitly.
