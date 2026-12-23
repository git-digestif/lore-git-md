# Git mailing list daily digest for 2026/12/22

## The day in brief

Thomas Bachem reported that `git add` fails far more often while `git maintenance run` is active since 2.98.0, tracing the race to commit e928a32355 and noting that an existing push-race patch also fixes it. Gamma Draconis filed a bug report that migrating to the reftable backend silently drops valid references when a corrupt reference file is present. Ben Boeckel posted a four-patch series making `git describe` traverse commits by ancestry instead of commit date.

## Notable threads

### `git add` failures during maintenance since 2.98.0

Thomas Bachem reported a bug in the object database write path: since 2.98.0, `git add` fails much more frequently while `git maintenance run` is running, producing `error: unable to write file .git/objects/...: No such file or directory` and `fatal: failed to commit object transaction`. On his Mac, 46 of 500 calls failed versus 3 of 500 before commit e928a32355 ("object-file: create ODB transaction temporary directory eagerly"); on Linux, 7 of 1000 versus none of 1000. The maintenance loop only makes the race easy to hit: without it, a script adding and committing 50 new files 300 times still failed in 4 of 24 runs, and `git commit -a` and small fetches can fail the same way, though nothing is damaged and retrying succeeds. He identified the cause: after e928a32355, `git add` writes objects to a temporary directory, and when moving them to `objects/xx`, a repack or prune can remove that directory while it is empty with nothing recreating it. He stated that Manthan Gupta's patch for the same race in pushes also fixes this, with none of 1800 calls failing on either system, and asked whether Manthan plans to send a v2.

### reftable migration loses data on a corrupt reference

Gamma Draconis filed a bug report against the refs migration code: `git refs migrate --ref-storage-format=reftable` silently loses data when a corrupt reference file is present. Valid references sorted after the erroneous reference are missing from the resulting reftable, with exit code 0 and no error indication. The reporter states the bug remains in versions up to 2.98.0 and dates back to the feature's introduction, and cites a prior observation of the same behavior.

### `git describe` traversal by ancestry

Ben Boeckel posted a four-patch series changing `builtin/describe.c` and the commit-graph code so `git describe` traverses commits by ancestry instead of commit date, fixing incorrect tag selection when rapid commits share identical timestamps; the series reports the correct result (v9.3.0.rc1-54) where pre-patch code produced an incorrect answer (v9.2.6-4196). Patch 1 orders the describe walk by generation/ancestry and ignores v1 commit-graphs during the walk, with a 28x slowdown without a commit-graph but within measurement noise with a v2 graph. Patch 2 adds `const` qualifiers to commit-graph generation getter parameters. Patch 3 makes `describe` always use corrected commit dates for queue ordering regardless of `generationVersion`. Patch 4 keeps v1 commit-graphs enabled during the walk, reducing runtime on the reported VTK commit from 362.6 ms to 40.3 ms.

## In brief

- Junio C Hamano reviewed both patches of Patrick Steinhardt's v2 "guardrails for agents" series and said they look good, with wording suggestions; Karthik Nayak proposed further edits to the AGENTS.md text, while Theodore Tso argued reviewers should be able to use AI responsibly, which Junio C Hamano said is not in line with the current `Documentation/SubmittingPatches` policy. *Long thread: 19 replies so far from 6 participants over 6 days; 8 messages that day.*
- Junio C Hamano reviewed all five patches of Elia Pinto's v4 loose object size checks series and found them "Looking good" individually and "Looks good overall."
- Harald Nordgren posted v2 of his seven-patch series improving `git status` and `git push` hints when a push branch was rebased onto a newer upstream.
- Junio C Hamano and Ben Knoble both gave "Looks good to me" verdicts on Julia Evans's v8 detached HEAD state guide. *Long thread: 51 replies so far from 5 participants over 77 days; 2 messages that day.*
- Harald Nordgren posted v18 of the limited-fetch series, fixing `git push --force-with-lease`, `git branch --delete-merged`, `@{push}`, `git remote rename`, and `git remote show` for remotes that store refs through `fetchRefmap`. *Long thread: 104 replies so far from 7 participants over 95 days; 1 message that day.*
