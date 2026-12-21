## The period in brief
The week of 2026/12/14 through 2026/12/20 saw seven active days of steady traffic on the Git mailing list, marked by several topics reaching integration readiness and two serious bug reports. Readers should not miss Patrick Steinhardt's proposal for an `AGENTS.md` file to set guardrails for AI-generated patches, Junio C Hamano's hard pushback on the proposed XFile peer-to-peer subsystem during the pre-release freeze, and the executive decision to restrict object IDs to lowercase hex for Git 3.0.

## Key developments

### AI-generated patches and proposed AGENTS.md guardrails
Patrick Steinhardt raised the strain that AI-generated patches place on the reviewer pool in the December "What's cooking" thread, describing review as a huge energy drain and stating he now ignores anything that looks AI-generated. He proposed sending an `AGENTS.md` file to the list that would direct agents to push back on contributors to ensure they understand their changes, and forbid agents from writing code before the user explains the intended change, writing commit messages or cover letters, or submitting on the user's behalf. Harald Nordgren affirmed the plan, and Patrick Steinhardt later agreed to make the file explicitly discourage blind AI-agent use.

### XFile large-file exchange subsystem faces maintainer pushback
A three-patch series proposing an XFile subsystem for peer-to-peer exchange of working-tree files between authorized devices drew sharp criticism from Junio C Hamano, who questioned whether a transfer daemon, relay, coordinator hub, custom cryptography suite, and Unicode database belong in Git core during a pre-release freeze. He criticized the 21,812-line monolithic first patch and suggested splitting it along clean boundaries, and flagged the mismatch between the cover letter sender "Jeq" and patch author "WENJIEQIU". Patrick Steinhardt added that the cover letter gave too little context and doubted anyone would review a 22,000-line code drop.

### gc deletes reachable objects in partial clones with non-promisor remotes
Brian R. Miller reported a data-loss bug where `git gc` in a partial clone that also fetches from a non-promisor remote deletes objects still reachable from refs, because the reachability walk marks promisor objects UNINTERESTING and stops, leaving non-promisor objects reachable only through promisor commits to expire in the cruft pack. He identified two failure modes in `index-pack --promisor`'s link protection and proposed fixes including treating a link as protected only if no non-promisor copy exists and running `repack_local_links()` before `final()`.

### Git 3.0 to restrict hex object IDs to lowercase only
*Long thread: 32 replies so far from 7 participants over 145 days.*
Junio C Hamano made an executive decision that Git 3.0 will accept only lowercase hex object IDs, removing support for uppercase input that breaks downstream software assuming a unique hex form. He reviewed brian m. carlsson's v2 series, found three remaining `HEX_KIND_MIXED` uses that should be `HEX_KIND_OID`, noted a signed/unsigned mismatch in `parse_oid_prefix()`, and flagged a missing abbreviated-uppercase test, while raising the open question of whether `fast-export` piped to `fast-import` can rewrite histories that recorded uppercase object names.

### fetchRefmap gaps in shallow single-branch clones
*Long thread: 100 replies so far from 7 participants over 93 days.*
Harald Nordgren's v17 series adds `remote.<name>.fetchUpstreams` and `remote.<name>.fetchRefmap` plus `git remote add --limited-fetch` so a shallow single-branch clone does not download every branch of a newly added remote. Junio C Hamano judged the `fetchUpstreams` implementation good but identified gaps where `remote->refmap` is still ignored: `tracking_for_push_dest()`, `remote_tracking()` used by `apply_cas_tracking()`, `branch_pushes_to_upstream()`, `git remote rename`, and online `git remote show`.

### receive-pack object migration race rejects correct pushes
Manthan Gupta reported and patched a race in receive-pack's object migration where a concurrent `git-prune-packed` can remove the empty fan-out directory between `migrate_one()` creating it and `finalize_object_file_flags()` linking objects into it, causing `link(2)` and `rename(2)` to fail with ENOENT and reject correct pushes. Justin Tobler confirmed the race affects anything migrating loose objects through `tmp_objdir_migrate()`. The patch makes `finalize_object_file_flags()` handle ENOENT by recreating the last path component and retrying, with tests in `t/t5547-push-quarantine.sh`.

### pack-objects fix for missing objects in partial clones marked ready
Patrick Steinhardt's v4 of the fix for `git pack-objects --exclude-promisor-objects-best-effort` replaces a blanket error check with a `switch` on `odb_read_object_info_extended()` that returns 0 only for `ODB_READ_NOT_FOUND` and dies on other errors, so the revision walk no longer dies when reaching missing trees of promisor commits. Kaartic Sivaraam affirmed the code reads neatly, and Junio C Hamano marked the topic ready for `next`.

### Pluggable commit graphs part 1 marked for next
*Long thread: 31 replies so far from 4 participants over 33 days.*
Patrick Steinhardt's nine-patch v4 series refactors the interfaces for writing commit graphs in `commit-graph.c` as the first half of making commit graphs pluggable, including reworking chain verification to check each layer's trailer hash immediately on load and deduplicating `graph_read_expect()` across several test scripts. Kaartic Sivaraam and Justin Tobler had reviewed the v4 changes as good, and Junio C Hamano marked the topic for `next`.

## In brief

**commit-graph expiry after failed write** -- Junio C Hamano confirmed the root cause of a segfault that leaves `commit-graph-chain.lock` behind after a failed split write, and suggested rebuilding the fix on top of the in-flight pluggable commit-graph series.

**Abandoned default-behavior proposals** -- Harald Nordgren abandoned both the proposal to let bare `git branch --delete-merged` default to every upstream and the proposal to make `git history squash` default to commits not in the upstream.

**fast-import drops in-stream allow-unsafe-features** -- Jeff King posted v2 deleting the noop stub from `parse_one_option()` and adding a test that the in-stream option now fails.

**commit-graph write --split fails cleanly on unreadable commits** -- Patrick Lühne's series was queued by Junio C Hamano and received v2; Elijah Newren clarified the issues are not regressions in the 2.98 cycle. *Long thread: 20 replies so far from 5 participants over 6 days.*

**apply_negative_refspecs optimization** -- Nils Andre optimized the function to index negative refspecs once instead of scanning per ref, cutting a 40000-object-ID fetch from 0.66 to 0.04 seconds.

**credential-cache skips expired entries** -- Jeff King accepted Pol Acedo Montagut's patch making `lookup_credential()` skip expired entries, and unlinkedbyte reported strace tests showing the daemon stuck in the same `poll()` after resume with expired entries retained.

**index-pack --promisor recopying** -- Nathan Moin Vaziri reported that in blob:none partial clones, `index-pack --promisor` recopies local objects into a new promisor pack on every fetch when a multi-pack-index covers a non-promisor pack.

**oversized binary hunk test failure** -- Aniket Gupta reported that the patch rejecting oversized binary hunks fails its test because `git apply` now reports "patch too large" before "corrupt binary patch".

**safe.host hardening discussion** -- Junio C Hamano questioned the scope of the proposed `safe.host` hardening, and Matthew John Cheetham clarified the series establishes a client-server connection allowlist; brian m. carlsson objected that the control is trivially bypassable via SSH.

**git-gui auto maintenance** -- Johannes Sixt tentatively picked up the first two git-gui patches that run auto maintenance after each commit.

**SHA-1/SHA-256 interoperability refactoring** -- Patrick Steinhardt reviewed v3 of the series, suggesting renames like `odb_add_oid_map()`. *Long thread: 38 replies so far from 6 participants over 53 days.*

**Merges over 2 GiB on 64-bit Windows** -- Christian Couder's three-patch series converting remaining `unsigned long` merge-result sizes to `size_t` was marked ready for `next` by Junio C Hamano.

**git objects verify builtin** -- Patrick Steinhardt posted v2 of the series introducing the `git objects` builtin with a `verify` subcommand; Junio C Hamano asked whether `cmd_objects_verify()` should call `disable_replace_refs()` like `cmd_fsck()` does.

**feature.experimental selects SHA-256** -- Toon Claes posted v4 making `feature.experimental` select SHA-256 as the default object format; Junio C Hamano reviewed it as "Looking good".

**.gitmodules removal staging** -- Alessio Attilio posted v2 of the series staging `.gitmodules` removal on `git rm --cached`, parsing the staged blob directly with `git_config_from_mem()`.

**revision.c error handling** -- Patrick Steinhardt reviewed Aman Ganapathy's series stopping `revision.c` and `reachable.c` from ignoring errors when reading refs and reflogs.

**Reject negative --jobs** -- Abhishek Agarwal posted v4 giving `OPT__JOBS()` a mandatory short-option argument so clone, fetch, and submodule update reject negative values; Junio C Hamano said the v4 round looks good. *Long thread: 22 replies so far from 3 participants over 16 days.*

**filter-branch state-branch validation** -- Dominik Maier posted v3 requiring source IDs to be non-empty lowercase hex and restricting target fields; Junio C Hamano marked the topic ready for `next`.

**fetch --prune-tags documentation** -- Orgad Shaneh posted v5 documenting that `--prune-tags` needs `--force` to update changed tags; Patrick Steinhardt said it is good enough as-is. *Long thread: 14 replies so far from 3 participants over 306 days.*

**Identity mapping rejected for includeIf** -- Junio C Hamano rejected Alessio Attilio's `[identity "<url-pattern>"]` proposal in favor of an `[includeIf "interacts:$url_pattern"]` condition matching remote URLs.

**diff-delta 16-byte memcmp** -- Daniel Lockyer's patch comparing candidate matches 16 bytes at a time via `memcmp()` was queued and marked ready for `next` by Junio C Hamano.

**difftool segfault fix** -- Ophir Bleicher posted v3 of the fix for a `git difftool` segfault on invalid paths; Patrick Steinhardt judged it well done.

**repack --filter-to-loose design** -- Christian Couder and Junio C Hamano discussed the design where `--loosen-filtered` without `--filter-to` would die with "not implemented yet".

**worktree repair validation** -- Yoichi NAKAYAMA posted v4 adding validation of worktree ID and gitdir path; Junio C Hamano identified a flaw in the backward scan that does not reject `.` or `..`.

**diff-lib sparse-index fix** -- Brett Wilson's fix processing a tree file versus a sparse-index directory as deletion plus addition was endorsed and queued by Junio C Hamano.

**log -m --follow=merges history fix** -- Miklos Vajna posted v2 saving and restoring the merge path around the parent loop; Junio C Hamano stated he will mark it ready for `next` unless others object.

**git repo structure revision filtering** -- Mark C. Chu-Carroll posted v11 fixing a bug where objects named in negative filter queries were being counted. *Long thread: 26 replies so far from 5 participants over 86 days.*

**Test httpd PassEnv** -- A standalone test fix adding `PassEnv GIT_TEST_MAINT_AUTO_DETACH` to `t/lib-httpd/apache.conf` was marked for `next`.

**history refuses to rewrite branches used by other worktrees** -- Aniket Gupta posted v3 adding `branch_used_elsewhere()` to detect branches checked out or targeted by rebase in other worktrees. *Long thread: 25 replies so far from 5 participants over 27 days.*

**sideband line sanitizing** -- Jim Carreer posted v2 holding back raw text of unfinished lines so ANSI sequences split across packet boundaries are sanitized once complete.

**git grep -W hang fix** -- Daniel Lockyer submitted a fix for a hang when the last line contains only whitespace without a terminating newline.

**index-pack deferred checks** -- Junio C Hamano reviewed both patches fixing deferred object checks for `--verify` and pluggable object databases as "Looking good" and "Nicely done".

**Beginner branches tutorial** -- Junio C Hamano reviewed the v3 tutorial, finding the structure helpful but listing nits.

**PARSE_OPT_NONEG for apply and diff** -- Vansham Bhatia posted a two-patch series adding `PARSE_OPT_NONEG` so `--no-` forms error normally instead of crashing; Jeff King reviewed both as fine.

**bisect --onto option** -- Alejandro Colomar added a `--onto=newbase` option to git-bisect-rebase for backporting patch sets.

**imap-send patch withdrawn** -- Arya Fardmanesh withdrew his OpenSSL 4.1+ `ASN1_STRING` patch after confirming another submission addresses the issue.

**apply.c 11-byte comparison** -- Tanga Joris posted a patch making `apply.c` compare lines of exactly 11 bytes with `"diff --git "`. *Long thread: 21 replies so far from 5 participants over 65 days.*

**Commit-graph v2** -- Elijah Newren said v1 issues were addressed in v2 or resolved in discussion. *Long thread: 21 replies so far from 5 participants over 7 days.*

**Manpage synopsis conversion** -- Jean-Noël Avila posted v3 converting the git-svn, git-fast-import, and git-fast-export manpages to synopsis style.

**Release notes proofreading** -- Elijah Newren posted a seven-patch series proofreading the 2.98 release notes.

**l10n updates for 2.98.0** -- Jiang Xin submitted l10n updates adding a Japanese translation and updating eleven others.
