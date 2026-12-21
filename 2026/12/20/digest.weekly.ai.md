## The period in brief
The week of 2026/12/14 through 2026/12/20 saw heavy traffic across seven active days, with several topics reaching integration milestones while others sparked debate about project direction. Readers should not miss Patrick Steinhardt's proposal for an `AGENTS.md` file to govern AI-generated contributions, Junio C Hamano's executive decision to restrict object IDs to lowercase hex for Git 3.0, and the identification of gaps in Harald Nordgren's `fetchRefmap` series for shallow clones.

## Key developments

### AI-generated patches and proposed AGENTS.md guardrails
In the December "What's cooking" thread, Patrick Steinhardt described the strain that AI-generated patches place on the reviewer pool, saying he now ignores anything that looks AI-generated and that the volume of "vibecoded" series is unsustainable. He proposed sending an `AGENTS.md` file to the list that would direct agents to push back on contributors, forbid agents from writing code before the user explains the change, and bar them from writing commit messages or submitting on the user's behalf. Harald Nordgren affirmed the plan, and Patrick Steinhardt later agreed to make the file explicitly discourage blind agent use.

### Git 3.0: restrict hex object IDs to lowercase only
*Long thread: 32 replies so far from 7 participants over 145 days.*
Junio C Hamano reviewed v2 of brian m. carlsson's series removing Git's acceptance of uppercase hex in object IDs, finding three remaining `HEX_KIND_MIXED` uses that should be `HEX_KIND_OID` and a signedness issue in `parse_oid_prefix()`. He made an executive decision that the retroactive lowercase-only restriction is what Git wants for 3.0, and raised the open question of whether `fast-export` piped to `fast-import` can rewrite histories that recorded uppercase object names.

### Shallow clone fetchRefmap gaps
*Long thread: 100 replies so far from 7 participants over 93 days.*
Junio C Hamano reviewed Harald Nordgren's v17 series adding `remote.<name>.fetchUpstreams` and `remote.<name>.fetchRefmap` to prevent shallow single-branch clones from downloading every branch of a new remote. He judged the `fetchUpstreams` implementation good but identified several places where `remote->refmap` is still ignored, including `tracking_for_push_dest()`, `remote_tracking()`, `branch_pushes_to_upstream()`, `git remote rename`, and online `git remote show`.

### gc deletes reachable objects from partial clones with non-promisor remotes
Brian R. Miller reported a data-loss bug where `git gc` in a partial clone that also fetches from a non-promisor remote deletes objects still reachable from refs, because the reachability walk marks promisor objects UNINTERESTING and stops. He identified two failure modes in `index-pack --promisor`'s link protection and proposed fixes including treating a link as protected only if no non-promisor copy exists and running `repack_local_links()` before `final()`.

### Race in receive-pack object migration rejects correct pushes
Manthan Gupta reported and patched a race where receive-pack's migration of quarantined loose objects fails when a concurrent `git-prune-packed` removes the empty fan-out directory between directory creation and `finalize_object_file_flags()`, causing correct pushes to be rejected with "unable to migrate objects to permanent storage". The patch makes `finalize_object_file_flags()` handle ENOENT by recreating the last path component and retrying, with tests in `t/t5547-push-quarantine.sh`.

### XFile large-file exchange proposal meets maintainer resistance
Junio C Hamano pushed back hard on a three-patch series proposing an XFile subsystem for peer-to-peer large-file exchange between authorized devices, questioning whether a transfer daemon, relay, coordinator hub, custom cryptography, and Unicode database belong in Git core during a pre-release freeze. He criticized the 21,812-line monolithic first patch and flagged the mismatch between the cover letter sender "Jeq" and patch author "WENJIEQIU", while Patrick Steinhardt doubted anyone would review a 22,000-line code drop.

### pack-objects fix for missing objects when excluding promisor objects
Patrick Steinhardt posted v4 of a fix so `git pack-objects --exclude-promisor-objects-best-effort` tolerates missing objects in partial clones by replacing a blanket error check with a `switch` on `odb_read_object_info_extended()` that returns 0 only for `ODB_READ_NOT_FOUND`. Kaartic Sivaraam affirmed the code reads neatly, and Junio C Hamano marked the topic ready for `next`.

### Pluggable commit graphs, part 1
*Long thread: 31 replies so far from 4 participants over 33 days.*

Patrick Steinhardt's nine-patch v4 series refactors the interfaces for writing commit graphs as the first half of making commit graphs pluggable. Kaartic Sivaraam and Justin Tobler had reviewed the changes as good, and Junio C Hamano marked the topic for `next`.

## In brief

**commit-graph expiry after failed write** -- Junio C Hamano confirmed the root cause of a segfault that leaves `commit-graph-chain.lock` behind after a failed split write, and suggested rebuilding the fix on the in-flight pluggable commit-graph series.

**branch --delete-merged default** -- Harald Nordgren abandoned the proposal to make a bare `git branch --delete-merged` default to every upstream.

**history squash default** -- Harald Nordgren abandoned the proposal to make `git history squash` default to commits not in the upstream.

**fast-import dropping in-stream allow-unsafe-features** -- Jeff King posted v2 dropping support for `option git allow-unsafe-features` inside fast-import streams, with a test verifying the option now fails.

**commit-graph write --split fail cleanly** -- Patrick Lühne's series making `git commit-graph write --split` fail cleanly instead of writing wrong parent edges was queued by Junio C Hamano and reached v2. *Long thread: 20 replies so far from 5 participants over 6 days.*

**apply_negative_refspecs optimization** -- Nils Andre optimized `apply_negative_refspecs()` to index negative refspecs once, cutting a 40000-object-ID fetch from 0.66 to 0.04 seconds.

**credential-cache expired entries** -- Jeff King accepted the patch making `lookup_credential()` skip expired entries after suspend/resume testing confirmed the bug where monotonic poll timers diverge from wall-clock expirations.

**index-pack --promisor recopy** -- Nathan Moin Vaziri reported that in blob:none partial clones, `index-pack --promisor` recopies local objects into a new promisor pack on every fetch when a multi-pack-index covers a non-promisor pack.

**oversized binary hunks test** -- Aniket Gupta reported that the patch rejecting oversized binary hunks fails its test because `git apply` now reports "patch too large" before "corrupt binary patch".

**safe.host hardening** -- Junio C Hamano questioned the scope of the proposed `safe.host` hardening, and Matthew John Cheetham clarified the series establishes a client-server connection allowlist while brian m. carlsson objected that the control is trivially bypassable via SSH.

**git-gui auto maintenance** -- Johannes Sixt tentatively picked up the first two git-gui patches that run auto maintenance after each commit.

**SHA-1/SHA-256 interoperability** -- Patrick Steinhardt reviewed v3 of the series, suggesting renames like `odb_add_oid_map()`. *Long thread: 38 replies so far from 6 participants over 53 days.*

**git objects verify** -- Patrick Steinhardt posted v2 of the series introducing the `git objects` builtin with a `verify` subcommand; Junio C Hamano asked whether it should call `disable_replace_refs()` like `cmd_fsck()`.

**feature.experimental SHA-256** -- Toon Claes posted v4 making `feature.experimental` select SHA-256 as the default object format; Junio C Hamano gave the verdict "Looking good".

**.gitmodules removal staging** -- Alessio Attilio posted v2 of the series staging `.gitmodules` removal on `git rm --cached`, now parsing the staged blob directly with `git_config_from_mem()`.

**revision.c error handling** -- Patrick Steinhardt reviewed Aman Ganapathy's series stopping `revision.c` and `reachable.c` from ignoring errors when reading refs and reflogs.

**negative --jobs rejection** -- Abhishek Agarwal posted v4 of the series rejecting negative `--jobs` in clone, fetch, and submodule update; Junio C Hamano said the v4 round looks good. *Long thread: 22 replies so far from 3 participants over 16 days.*

**filter-branch state-branch validation** -- Dominik Maier posted v3 of the security fix validating hex oids in the state-branch map; Junio C Hamano marked the topic ready for `next`.

**fetch --prune-tags documentation** -- Orgad Shaneh posted v5 documenting that `--prune-tags` needs `--force` to update changed tags; Patrick Steinhardt said it is good enough as-is. *Long thread: 14 replies so far from 3 participants over 306 days.*

**identity mapping config** -- Junio C Hamano rejected Alessio Attilio's `[identity "<url-pattern>"]` proposal in favor of an `[includeIf "interacts:$url_pattern"]` condition matched against remote URLs, and Attilio later dropped a related inline `includeIf` proposal after confirming parser bugs.

**diff-delta 16-byte comparison** -- Daniel Lockyer's patch comparing candidate matches 16 bytes at a time via `memcmp()` was queued and marked ready for `next` by Junio C Hamano.

**difftool segfault fix** -- Ophir Bleicher posted v3 of the fix for a `git difftool` segfault on invalid paths; Patrick Steinhardt judged the version well.

**repack --filter-to-loose design** -- Christian Couder and Junio C Hamano discussed the design of `git repack --filter-to-loose`, where `--loosen-filtered` without `--filter-to` would die with "not implemented yet".

**worktree repair validation** -- Yoichi NAKAYAMA posted v4 of the `worktree repair` series adding validation of the worktree ID; Junio C Hamano identified a flaw in the backward scan that does not reject `.` or `..`.

**diff-lib sparse-index fix** -- Brett Wilson posted a fix processing a tree file versus a sparse-index directory as a deletion plus addition; Junio C Hamano queued the patch.

**log -m --follow=merges fix** -- Miklos Vajna posted v2 of a fix restoring the followed path between parents in `log_tree_diff()`; Junio C Hamano stated he will mark the topic ready for `next` unless others object.

**upload-pack wait-for-done** -- Sam Reis submitted a patch making `upload-pack` acknowledge `wait-for-done` requests even with no `have` lines, fixing a `git fetch --negotiate-only` failure.

**merges over 2 GiB on 64-bit Windows** -- Christian Couder's three-patch series converting remaining merge-result size callers to `size_t` was marked ready for `next` by Junio C Hamano.

**test httpd PassEnv** -- A test fix adding `PassEnv GIT_TEST_MAINT_AUTO_DETACH` to Apache config was marked for `next`.

**history worktree safety** -- Aniket Gupta posted v3 of the series refusing to rewrite branches used by other worktrees. *Long thread: 25 replies so far from 5 participants over 27 days.*

**sideband line sanitizing** -- Jim Carreer posted v2 holding back raw text of unfinished lines so ANSI sequences split across packet boundaries are sanitized once complete.

**grep -W hang fix** -- Daniel Lockyer submitted a fix for a hang in `git grep -W` when the last line contains only whitespace without a terminating newline.

**index-pack deferred checks** -- Junio C Hamano reviewed both patches fixing deferred object checks in `builtin/index-pack` for `--verify` and pluggable object databases, concluding "Looking good" and "Nicely done".

**beginner tutorial** -- Junio C Hamano reviewed the v3 beginner branches tutorial, finding the structure helpful but listing nits.

**git repo structure filtering** -- Mark C. Chu-Carroll posted v11 of the revision-filtering patch fixing a bug where objects named in negative filter queries were counted. *Long thread: 26 replies so far from 5 participants over 86 days.*

**PARSE_OPT_NONEG additions** -- Vansham Bhatia posted a series adding `PARSE_OPT_NONEG` to `git apply --directory`, `git apply --whitespace`, and `git diff --ignore-matching-lines`; Jeff King reviewed both patches as fine.

**bisect --onto option** -- Alejandro Colomar added a `--onto=newbase` option to git-bisect-rebase for backporting patch sets.

**imap-send patch withdrawn** -- Arya Fardmanesh withdrew his OpenSSL 4.1+ `ASN1_STRING` patch after confirming another submission addresses the issue.

**apply.c 11-byte comparison** -- Tanga Joris posted a patch making `apply.c` compare lines of exactly 11 bytes with `"diff --git "`. *Long thread: 21 replies so far from 5 participants over 65 days.*

**Commit-graph v2** -- Elijah Newren said v1 issues were addressed in v2 or resolved in discussion. *Long thread: 21 replies so far from 5 participants over 7 days.*

**manpage synopsis conversion** -- Jean-Noël Avila posted v3 converting the git-svn, git-fast-import, and git-fast-export manpages to synopsis style.

**release notes proofreading** -- Elijah Newren posted a seven-patch series proofreading the 2.98 release notes.

**l10n updates** -- Jiang Xin submitted l10n updates for Git 2.98.0, adding a Japanese translation and updating eleven others.
