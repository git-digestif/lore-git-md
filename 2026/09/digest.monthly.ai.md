## The period in brief

September 2026 saw heavy traffic across 30 active days, with Git v2.56.0 released late in the month and the community debating the path to Git 3.0. The month's most consequential developments were the v2.56.0 release cycle, Junio C Hamano's proposed timeline for Git 3.0, and the maturation of several long-running series including the receive-report hook, the in-core stash index merge, and the sequencer auto-maintenance changes.

## Key developments

### Git v2.56.0 release and the road to Git 3.0

Junio C Hamano announced Git v2.56.0-rc0 on September 10 with 635 non-merge commits from 82 contributors, followed by rc1 on September 16 with 721 commits from 90 people, and the final release was tagged by September 28. The month also saw discussion of the version after 2.56: brian m. carlson listed forge SHA-256 support among the remaining considerations and said JGit and Gitoxide should not be blockers, Patrick Steinhardt called GitHub's missing SHA-256 support the biggest question mark for a 3.0 bump, and Emily Shaffer leaned toward releasing 3.0 for that reason. On September 24, Junio proposed a concrete timeline: 2.98 ending this year, 2.99 in March 2027, 2.99.1 in April 2027 carrying only accumulated bugfixes, and 3.0 identical to 2.99.1 except with breaking changes enabled via the WITH_BREAKING_CHANGES Makefile knob.

### receive-report hook for git-receive-pack
*Long thread: 58 replies so far from 7 participants over 29 days.*

Karthik Nayak's series introduces a receive-report hook that runs after the reference transaction completes but before the report reaches the client, allowing the hook's stdout to replace the pkt-line report and a non-zero exit to reject all references. The series progressed through ten versions, fixing a BUG() when no report was requested, a memory leak in override_cmds_error(), and a spelling error. Patrick Steinhardt approved v7, and by mid-month Junio C Hamano queued a coccinelle fix on top of v10 removing a redundant nullness check before FREE_AND_NULL.

### stash apply --index in-core merge
*Long thread: 51 replies so far from 5 participants over 12 days.*

D. Ben Knoble's series fixes a bug where autostashing with staged index entries and stash.index=true hit a non-re-entrant save_autostash() lock on a deleted MERGE_AUTOSTASH ref. The final patch replaces the subprocess-based index merge (diff-tree/apply/reset) with an in-core merge_incore_nonrecursive() call. The series went through five versions, addressing transposed tree arguments, a memory leak, and a tri-state result.clean handling issue. A t5520 test failure was traced to reflog entries lost when the subprocess git reset was removed, requiring gc.reflogExpire=never in the test.

### sequencer auto-maintenance timing
*Long thread: 33 replies so far from 5 participants over 25 days.*

Thomas Bachem's series makes rebase, cherry-pick, and revert run git maintenance run --auto exactly once when a sequence completes, while passing maintenance.auto=false to sequencer-spawned commands via GIT_CONFIG_PARAMETERS to avoid lock contention on MERGE_RR.lock. After five versions and debate over whether the call belongs in the builtins or inside pick_commits(), Patrick Steinhardt confirmed on September 28 that the series is cooking in next.

### reference-transaction hooks reporting old OIDs
*Long thread: 28 replies so far from 5 participants over 12 days.*

Maciej Ciemborowicz's series fixes the reference-transaction hook receiving all-zero old object IDs for batched branch, tag, and remote-ref deletions. After earlier caller-specific approaches were rejected as the wrong layer, v6 implements a single transaction-layer change in refs.c that resolves old OIDs before the "preparing" hook and refreshes them after backend locks, only when a hook exists. Patrick Steinhardt endorsed this common-layer approach on September 28.

### runtime core.useNanosec configuration
*Long thread: 46 replies so far from 6 participants over 36 days.*

D. Ben Knoble's series converts the build-time USE_NSEC compile option into the runtime core.useNanosec setting, replacing #ifdef checks in read-cache.c and statinfo.c. After discussion of NO_NSEC build guards and repo_config_values() safety, Junio C Hamano queued the three patches on September 11 following a typofix-only v7 resend.

### http.sslVerifyStatus for OCSP stapling
*Long thread: 31 replies so far from 5 participants over 46 days.*

Grayson Gordon's patch adds an http.sslVerifyStatus boolean mapping to CURLOPT_SSL_VERIFYSTATUS to validate stapled OCSP responses, defaulting to false. The combined v7 with tests split across t5551 and t5585 was reverted out of next on September 23 after SZEDER Gabor reported a t5585 failure, later traced to a GnuTLS curl backend without OCSP support. The test prerequisite still needs improvement to detect backend capability.

### --force-if-includes push fixes
*Long thread: 23 replies so far from 6 participants over 27 days.*

Tyler Cipriani's series fixes `--force-if-includes` consulting the wrong ref's reflog, evolving through six versions with fast-forward deferral, non-branch rejection, and a `pushRefUnverifiable` advice message. Separately, Aleksei Sviridkin's patch fixes rejection of valid pushes when the remote-tracking ref has no reflog; on September 29, Junio C Hamano said he will replace Sviridkin's v4 patch and mark it for `next`, initializing the cutoff timestamp to 0 when no reflog exists.

## In brief

**git-replay --linearize** -- Toon Claes's series adds a --linearize option to git-replay(1) that drops merge commits and replays reachable commits into a single linear history; Elijah Newren gave it a Reviewed-by on September 1. *Long thread: 39 replies so far from 7 participants over 86 days.*

**MIDX removed-pack recovery** -- Elijah Newren's series fixes objects reported missing when a stale multi-pack-index names a pack removed by a concurrent geometric repack; Derrick Stolee approved patch 4/4 on September 1. *Long thread: 36 replies so far from 5 participants over 15 days.*

**trace2 banned-die.h** -- Derrick Stolee's series bans die()-capable helpers from the low-level trace2 API via a root-level banned-die.h; Jeff King argued chasing transitive die() calls would need static analysis. *Long thread: 25 replies so far from 6 participants over 49 days.*

**proposed builtin ident command** -- Andrew Pleeter proposed a git ident command, but Jeff King argued the features belong in git var as broken-down identity components, and Junio C Hamano endorsed that assessment.

**use-after-free in setup_revisions()** -- Jeff King posted a fix for a use-after-free where setup_revisions() freed argv strings still referenced by options like --src-prefix, garbling git stash show output.

**What's cooking in git.git** -- Patrick Steinhardt asked to evict the ps/fetch-packfile-uris-parallel topic from seen due to conflicts with an upcoming object-transaction series; Junio C Hamano agreed.

**stash apply exit codes** -- Harald Nordgren's v3 makes git stash apply/pop/branch exit 2 on conflicts, but Phillip Wood and Junio C Hamano argued 1-for-conflicts matches conventions better.

**rev-list --missing-only** -- Siddharth Asthana posted v2 of a filter flag requiring --missing=print or --missing=print-info for Gitaly's transaction packing.

**last-modified Bloom filter** -- Toon Claes posted v4 of the Bloom-filter pre-filtering series for git last-modified, fixing GIT_TEST_COMMIT_GRAPH overrides in t8020 tests. *Long thread: 26 replies so far from 5 participants over 56 days.*

**ODB source registration removal** -- Patrick Steinhardt posted a 12-patch series removing in-memory source registration from the object database.

**commit --amend during conflict** -- Elijah Newren posted v4 refusing git commit --amend and partial commits during conflict resolution. *Long thread: 26 replies so far from 3 participants over 8 days.*

**Rust in Windows CI** -- Johannes Schindelin posted a two-patch series enabling Rust in Windows CI jobs by selecting a GCC-compatible Cargo target under MSYS2/MinGW.

**checkout/switch/restore repartition** -- Junio C Hamano's eight-patch draft reworks cmd_checkout(), cmd_switch(), and cmd_restore() to dispatch directly to checkout_branch() or checkout_paths(). *Long thread: 27 replies so far from 5 participants over 8 days.*

**shallow clone push optimization** -- Elijah Newren's patch stops shallow clones from pushing the entire toplevel tree; Derrick Stolee reported a multi-ref flaw that Newren argued is not corruption.

**rerere gc vs rebase** -- Thomas Bachem's patch makes git rerere gc warn and skip when MERGE_RR.lock is busy; Phillip Wood proposed disabling auto gc during rebase instead.

**pathspec out-of-bounds read** -- Yannik Tausch fixed an out-of-bounds read in dir.c when a negative pathspec is shorter than the prefix.

**hooks.allowNoVerify rejected** -- Junio C Hamano rejected Alessio Attilio's proposal as a slippery slope; brian m. carlsson agreed hooks are trivially bypassable.

**early_scan_options() API** -- Christian Couder posted a six-patch series adding an early_scan_options() sub-API to parse-options, fixing -- detection in bisect and rev-parse.

**checkout -m autostash** -- Harald Nordgren reposted v4 of the checkout -m autostash refinement where conflicts exit 1 and other failures 128.

**git history split SIGSEGV** -- Jinbao Chen fixed a SIGSEGV in git history split when the parent tree object is missing.

**imap-send --draft** -- Wolfgang Faust added a --draft option to git imap-send to set the IMAP \Draft flag.

**repack --drop-filtered** -- Samuel Bronson validated the GSoC series adding --drop-filtered to git repack for partial clones on a real llvm-project clone. *Long thread: 37 replies so far from 5 participants over 51 days.*

**lib-httpd concurrency** -- Patrick Steinhardt approved v5 of the series making t/lib-httpd CGI test helpers concurrency-safe. *Long thread: 23 replies so far from 3 participants over 58 days.*

**checkout -m v5 queued** -- Harald Nordgren posted v5 of the checkout -m autostash refinement; Junio C Hamano said both patches look good and will queue them. *Long thread: 26 replies so far from 4 participants over 42 days.*

**rerere gc heuristic** -- Patrick Steinhardt posted a two-patch series refining the rerere gc auto heuristic to run only when estimated stale entries reach a threshold.

**diff -L scoping** -- Michael Montalbo posted v3 of the series scoping --stat, --check, and -G to -L line ranges.

**pack-objects prefetch fix** -- Aleksei Sviridkin fixed pack-objects prefetch ordering so the batch starts correctly.

**git var extensions** -- Andrew Pleeter posted v3 of git var extensions with broken-down idents, GIT_DEFAULT_KEY, multiple args, and -z.

**git repo info path keys** -- K Jayatheerth's GSoC series adds path.* keys to git repo info; Junio C Hamano found get_superproject_working_tree() uses the process working directory. *Long thread: 37 replies so far from 5 participants over 74 days.*

**cherry-pick --no-commit doc** -- Aleksei Sviridkin posted v2 documenting that cherry-pick --no-commit skips CHERRY_PICK_HEAD. *Long thread: 11 replies so far from 4 participants over 2 days.*

**ref storage terminology** -- Patrick Steinhardt posted an 11-patch series renaming --ref-format= to --ref-storage=; Junio C Hamano objected to the naming. *Long thread: 29 replies so far from 4 participants over 12 days.*

**debian-11 to debian-12 CI** -- Jeff King proposed bumping the debian-11 CI job to debian-12; Junio C Hamano said he will queue it.

**Outreachy December 2026** -- Christian Couder announced Git's Community Application for Outreachy's December 2026 cohort with two intern project ideas.

**gitdatamodel(7) advertising** -- Kristoffer Haugsbakk posted v3 of a documentation series advertising gitdatamodel(7) as a concept guide.

**post-2.56 version discussion** -- brian m. carlsson weighed Git 3.0 vs 2.97, listing forge SHA-256 support as the main consideration.

**lowercase hex for Git 3.0** -- brian m. carlsson's series removes acceptance of uppercase hex in object IDs for Git 3.0; Phillip Wood wondered whether refnames whose last component looks like an object ID should also be forbidden. *Long thread: 26 replies so far from 6 participants over 41 days.*

**git pull symlink overwrite** -- AIKSXD ax reported git pull silently replacing a local directory with a symlink; brian m. carlsson explained the .gitignore pattern behavior.

**worktree lifecycle hooks** -- Domen Kožar's v2 series adds post-worktree-add/remove/move hooks; Kristoffer Haugsbakk proposed a --id=<string> ownership alternative.

**worktree add "" bug** -- Paul DE TEMMERMAN reported git worktree add "" HEAD on Windows deletes the entire workspace.

**alternates at creation** -- Patrick Steinhardt posted v3 of writing alternates at object database creation time. *Long thread: 36 replies so far from 5 participants over 18 days.*

**ref-storage-format v2** -- Patrick Steinhardt posted v2 of the ref-storage-format terminology cleanup accepting URIs as payload.

**history reword leak** -- Patrick Steinhardt proposed a fix for the git history reword memory leak.

**imap-send OpenSSL 4.1** -- Beat Bolli posted a three-patch imap-send series covering OpenSSL 4.1 preparation and RFC 6125 checking.

**git history squash v15** -- Harald Nordgren posted v15 of the git history squash series fixing istarts_with() to starts_with() so mixed-case hex in fixup! subjects is rejected. *Long thread: 91 replies so far from 9 participants over 87 days.*

**uploadpack.lazyFetchTrusted** -- Christian Couder posted v3 of the series adding the protected uploadpack.lazyFetchTrusted config variable for trusted lazy-fetch repos. *Long thread: 31 replies so far from 3 participants over 82 days.*

**bundle create bitmap bug** -- Taylor Blau diagnosed that git bundle create with bitmaps omits a tree required by an advertised ref when commits share a root tree.

**Rust gitcore crate move** -- Mike Hommey reposted v3 moving Rust files into a rust/ subdirectory; brian m. carlsson questioned the rationale given Rust becomes mandatory in 3.0.

**precompiled header** -- SZEDER Gabor posted a 4-patch series precompiling git-compat-util.h for about 35% build speedup.

**Git for Windows upstreaming** -- Johannes Schindelin posted v4 of the 13-patch series upstreaming Git for Windows patches; Junio C Hamano said it could be marked for next.

**system asciidoctor in CI** -- Jeff King's patch drops the pinned asciidoctor gem in favor of the Ubuntu package; Junio C Hamano decided to queue it.

**pluggable ODB fsck** -- Patrick Steinhardt's ten-patch series moves fsck checks into ODB sources. *Long thread: 21 replies so far from 3 participants over 18 days.*

**pull crash fix** -- Jiri Kuncar submitted a patch adding NULL guards for lookup_commit_reference() in builtin/pull.c to avoid segfaults on invalid merge heads.

**root ref deletion lock** -- Ariel Keselman posted v3 skipping the packed-refs lock when deleting root refs in the files backend, fixing post-commit cleanup in linked worktrees.

**history sign commits** -- Souma posted v3 teaching git history rewrite commands to honor commit signing with -S/--gpg-sign.

**Windows CI Rust** -- Johannes Schindelin's series enabling Rust in Windows CI jobs was judged ready by Junio C Hamano, who decided to merge it in next and fast-track it to master immediately on September 13.

**worktree repair validation** -- Yoichi NAKAYAMA submitted a two-patch series validating git worktree repair targets before modifying cross-references.

**ODB transaction flush** -- Justin Tobler posted a two-patch series fixing commit failure when an ODB transaction mixes loose objects with large blobs under batch fsync.

**repack .keep race** -- Qin ShiCheng posted a 6-patch series fixing a race where git repack -d deletes a pack whose objects were never copied when a .keep appears mid-run.

**incremental connectivity check** -- Kristofer Karlsson posted a two-patch series adding transfer.connectivityCheck=incremental with reported ~190x speedups.

**commit-reach repo param** -- Orestis Floros posted a patch passing struct repository * into can_all_from_reach() to fix superproject/submodule merge failures; Junio C Hamano said he will queue it.

**upload-pack shallow-info order** -- Royce Remer posted v2 swapping wanted-ref/shallow-info responses in upload_pack_v2() so shallow fetches with allowRefInWant work.

**Coverity fixes** -- Johannes Schindelin posted a seven-patch series fixing Coverity issues from v2.56.0-rc0.

**safe strbuf API RFC** -- Derrick Stolee posted an RFC proposing a strbuf-safe API that cannot reach die() to prevent trace2 recursion; Junio C Hamano found a memory leak in srealloc().

**rerere remaining bug** -- Junio C Hamano confirmed Mikko Rantalainen's diagnosis and posted a patch adding a same-path check so `git rerere remaining` no longer skips consecutive conflicted paths with only stage-1 entries.

**diff --no-index -R fix** -- Haokai Ding fixed diff --no-index -R misreporting file/directory conflicts by swapping filespecs when reverse_diff is set.

**rebase --amend regression** -- Patrick Steinhardt posted a fix for a regression where git commit --amend refusal persisted after conflict resolution; discussion leaned toward reverting the regressing commit for 2.56. *Long thread: 10 replies so far from 4 participants over 1 day.*

**submodule merge wrong repo** -- Guillaume CHAUVEL reported merging a superproject reading from the wrong submodule; Philippe Blain later bisected it to a commit-graph lookup change.

**Git v3.0 timeline** -- Junio C Hamano proposed 2.98 at year's end, 2.99 in March 2027 as a signal that something big is coming, and 2.99.1 in April 2027 carrying only accumulated bugfixes, with 3.0 identical to 2.99.1 except with breaking changes enabled.

**git history during rebase** -- Nikita Bobko reported git history mid-rebase updates the branch being rebased, breaking rebase --continue.

**parse_revision_opt fixes** -- Jeff King posted two fixes for `parse_revision_opt()`: treating a negative return from `handle_revision_opt()` as an already-reported error so malformed options are no longer called "unknown", and reading the unknown option from the consolidated argv so unknown options are reported by name instead of `(null)`.

**reftable reflog timezone** -- Patrick Steinhardt confirmed Git stores reftable reflog timezones as HHMM instead of signed minutes and posted a three-patch fix.

**filter-branch commit map** -- Michele Locati confirmed Grant Moyer's fix for git-filter-branch inverting the commit map from the state branch.

**submodule merge bisect** -- Philippe Blain bisected the "repository corrupt" failure to commit bb5da75d61 using commit-graph in lookup_commit_reference_gently().

**sparse-checkout clobbering** -- Webstrand reported git checkout with sparse-checkout clobbers untracked in-cone files instead of aborting.

**cruft-less MIDX fixes** -- Taylor Blau posted four fixes for cruft-less MIDX reachability corner cases that can fail bitmap generation. *Long thread: 7 replies so far from 4 participants over 1 day.*

**git backfill --dry-run RFC** -- Pablo Sabater's RFC adds --dry-run to git backfill; Derrick Stolee proposed --info=(count|size). *Long thread: 12 replies so far from 4 participants over 1 day.*

**@{p} shorthand** -- Harald Nordgren's patch makes @{p} short for @{push}; Junio C Hamano marked it queued.

**packed-refs fwrite** -- Karthik Nayak's packed-refs change writes unchanged refs with fwrite(), about 20% faster on deletes.
