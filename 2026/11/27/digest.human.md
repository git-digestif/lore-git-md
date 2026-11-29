# Git mailing list daily digest for 2026/11/27

## Long threads

### notes: pass the repository through notes.[ch]

*Long thread: 47 replies so far from 5 participants over 28 days; 5 messages that day.*

This preparatory series makes the code in `notes.[ch]` and its direct callers work on the repository stored in `struct notes_tree` instead of `the_repository`: it stores the repository in the notes tree, uses it when reading, writing and pruning notes, and passes it to the ref glob helpers and the combine_notes callbacks, while the display-notes code and the `notes-cache.c` functions are left for future series. Earlier, Okhuomon Ajayi posted v5 with a new `notes_tree_or_default()` helper and v6 with rewritten commit messages after review from Junio C Hamano and Christian Couder. Today Christian Couder reviewed v6, suggesting the third patch's commit message reference the helper more directly and mark the `get_note()` -> `note_tree_find()` chain as an example, and Okhuomon Ajayi posted v7 with that commit message reworded accordingly.

## The day in brief

Okhuomon Ajayi posted v7 of the notes repository-passing series with the reviewed commit-message fix, while Xing Xin argued with benchmark data that the shared index should always be hashed when `index.skipHash` and split index are both set, a direction Junio C Hamano endorsed. Kaartic Sivaraam posted v3 of the EXPENSIVE-test locking change with a hard-link scheme that Junio reviewed as "Very nice", and Alessio Attilio posted v3 of the stale-submodule-URL warning addressing all of Junio's review points.

## Notable threads

### read-cache: hash the shared index even with index.skipHash

The patch fixes a bug where, with `index.skipHash` and `core.splitIndex` both set, the shared index is written as `sharedindex.<null OID>`, so on re-read the entries moved there are lost and `git status` reports them as deleted and untracked. Today Xing Xin conceded the log message overstates the benefit since the split index file is small, laid out three ways to resolve the conflict, and reported benchmarks on a 100k-file repository showing that with both features index writes took 0.3-0.9ms versus ~15-18ms with neither; he leans toward always hashing the shared index, deviating from the configuration only where the index format forces it. Junio C Hamano agreed the justification is a good one for the commit message and documentation, and called going the route of the patch a good direction.

### test-lib: run EXPENSIVE tests one at a time

The change makes the test suite serialize tests marked EXPENSIVE, which require multi-gigabyte memory, because `prove --jobs` running several at once exhausts memory on 16GB CI runners and has hung sanitizer jobs in `t1007`. Today Kaartic Sivaraam posted v3, replacing the mkdir-based lock with a hard-link file recording the owner's PID, fixing a race where a waiter could remove a newly-taken lock, a deadlock from a killed script, and stale locks, with a fallback that runs the test anyway if the lock cannot be created. Junio C Hamano said never deadlocking must remain a strong guarantee but allowing multiple expensive tests to run simultaneously is sufficient, praised the hard-link scheme, and concluded "Very nice."

### status: report when submodule URLs are out of sync

The series makes `git status` warn when a submodule's URL in `.gitmodules` differs from the cached `submodule.<name>.url` in `.git/config`, suggesting `git submodule sync`, while suppressing the warning when the populated submodule has a custom remote URL. Today Alessio Attilio posted v3 addressing Junio C Hamano's review: switching to the string config helpers, avoiding double resolution of already-resolved URLs, adding a `check_submodule_urls` flag so the warning runs only from `git status`, emitting on stderr in long, short and porcelain formats, and respecting pathspec and `--ignore-submodules`.

## In brief

- Tuomas Ahola's series keeps `command-list.txt` in sync with the guides in `Documentation/Makefile` via `lint-manpages.sh`; after Junio C Hamano found a heredoc bug where `MAN7_TXT` was never evaluated, they agreed v5 will pass the guides from `Documentation/Makefile` as command-line parameters.
- Aniket Gupta posted v2 of "history: refuse to rewrite branches used by other worktrees", now checking the current worktree's branch against other worktrees and finding branches via revision-walk decorations.
- Torsten Bögershausen resent v6 of the read-cache series that removes the "different size implies different content" shortcut for regular files when line-ending conversion or input filters are active.
- Nahid Hasan posted v2 shell-quoting branch and remote names in suggested `git push` commands, which Junio C Hamano reviewed as cleanly addressing the v1 points.
- In Phillip Wood's RFC to make `sq_quote_buf_pretty()` prettier, Nahid hasan Sagor reported that the proposed code drops a leading `~`, which Junio C Hamano confirmed.
- **Submodule worktree-config fixes**: Yoichi NAKAYAMA confirmed the `is_submodule_active()` name-vs-path bug and will fix it; duplicate `submodule.<name>.gitdir` entries are fixed using `repo_config_set_multivar_in_file_gently()`.
