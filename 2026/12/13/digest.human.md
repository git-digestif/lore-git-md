# Git mailing list daily digest for 2026/12/13

## The day in brief

Jim submitted a sideband patch that sanitizes whole lines rather than individual packets, fixing ANSI color sequences split across multiple packet boundaries. Junio C Hamano said he will take the v3 submodule deinit fix as a standalone patch and weighed in on where submodule name validation belongs. Kaartic Sivaraam pressed on error-handling details in the pack-objects promisor exclusion fix.

## Notable threads

### pack-objects: handle missing objects when excluding promisor objects

This patch touches `pack-objects` and the partial-clone promisor machinery: when `git index-pack` indexes a pack from a promisor remote whose objects reference local non-promisor objects, `git pack-objects --exclude-promisor-objects-best-effort` repacks them into a promisor pack, and the revision walk must not die on missing trees. Today Kaartic Sivaraam questioned whether `is_not_in_promisor_pack_obj()` should return 0 only for the `ODB_READ_NOT_FOUND` case rather than for any non-zero return from `odb_read_object_info_extended()`, so that corrupt objects (`ODB_READ_ERROR`) are not accidentally skipped, and asked to be corrected if he misunderstood. He also suggested extracting the shared setup steps in the partial-clone tests into a helper function, and asked whether the new test should verify the lookup against the source repository as the looped test above it did.

### submodule deinit: handle regexp metacharacters in names

This fix changes `git submodule deinit`, which internally calls `git config --get-regexp` with the submodule name embedded in the regular expression, so names containing metacharacters could leave the `submodule.<name>` section behind; the patch changes the arguments so the name is not part of the pattern. Today Junio C Hamano reported that this v3 round is identical to v2 1/2 of the earlier series, so he will take it as a standalone patch. On the related "submodule add: reject '.' as submodule name" discussion, he agreed that with `extensions.submodulePathConfig` disabled the rejection of "." belongs in `validate_submodule_legacy_git_dir()` rather than `check_submodule_name()`, because making the latter fail cascades into `fsck_gitmodules_fn()` and `name_and_item_from_var()`, which would make `git fsck` and `transfer.fsckObjects=true` reject historical repositories and stop `git submodule status` from recognizing the submodule.

### sideband: sanitize split lines as a whole

This patch changes `demultiplex_sideband()` in the sideband demultiplexer: senders cut output into packets without regard to content (receive-pack relays hook output in 128-byte reads), so an ANSI color sequence straddling a packet boundary was displayed as "^[" plus plain text. Jim's patch keeps the start of an unterminated line raw in "scratch" and sanitizes the whole line once terminated, or before "scratch" is shown on a remote error, flush, or EOF; a line complete within one packet is still sanitized in place. Because a line can now exceed one packet, the length parameters of `handle_ansi_sequence()`, `strbuf_add_sanitized()`, and `maybe_colorize_sideband()` change from `int` to `size_t`. Keyword highlighting now sees whole lines, so a keyword at the start of a packet continuing a previous line is no longer highlighted and a keyword split across packets is now recognized. Tests in `t/t0070-fundamental.sh` and `t/t5409-colorize-remote-messages.sh` cover color sequences split across packets, sanitization of partial lines before error display, and keyword highlighting only at line starts.

## In brief

- Jeq posted a three-patch "xfile" series (PR #2521) adding large-file exchange between authorized devices, with `git xfile` commands, authenticated peer transfers, and working-tree protections; patch 3/3 temporarily backports long tree-entry path fixes so the base passes t1600.13-15.
- Aniket Gupta asked Patrick Steinhardt and Phillip Wood whether the early worktree check in the "git history" rewrite patch can remain in the current patch with further checks deferred, and whether he may send v3. *Long thread: 25 replies so far from 5 participants over 21 days; 1 message that day.*
- Junio C Hamano criticized the v3 2/4 commit message for clone's negative `--jobs` rejection as incoherent, offered a rewrite, and asked whether the `git-clone(1)` SYNOPSIS should document `--no-jobs`.
- **Junio reviewed READ_INDEX_READ_ONLY**: Junio C Hamano explained the flag skips FSMN tweaks and sparsity conversion to leave on-disk index state untouched, concluding "OK."

- Junio C Hamano approved Omri Sarig's v4 documentation formatting for `git-update-index`, calling it solid and clean.
- Oswald Buddenhagen noted that gpush already persists topic names with commits and that standardizing this in Git would need to piggyback on the change-id discussion, with trailers as the fallback.
- Vansham Bhatia resubmitted the t6407 patch writing `git ls-files -s` output to a file before piping to sed so a git crash is not hidden; CI passes.
- Rezanur Rahman Tomal asked whether recording a zero-OID reflog entry for dangling symbolic-reference updates would be desirable, citing TODOs in the files and reftable backends.
