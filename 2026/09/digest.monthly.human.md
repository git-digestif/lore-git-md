## The period in brief

September 2026 saw heavy traffic across 30 active days, with Git v2.56.0 tagged by month's end and concrete planning for Git 3.0 underway. The month's most significant developments were the maturation of Karthik Nayak's `receive-report` hook series reaching v10, Thomas Bachem's sequencer auto-maintenance series cooking in `next`, and D. Ben Knoble's fix for the `stash.index=true` autostash bug. Readers should also note the extensive `--force-if-includes` push fixes, the reference-transaction hook old-OID reporting overhaul, and the runtime `core.useNanosec` conversion queued by Junio C Hamano.

## Key developments

### The `receive-report` hook for `git-receive-pack`
*Long thread: 58 replies so far from 7 participants over 29 days.*

Karthik Nayak's series introduces a `receive-report` hook that runs after the reference transaction completes but before the report reaches the client, reading the pkt-line report on stdin and replacing it with its stdout; a non-zero exit marks all references rejected. The series progressed through ten versions, addressing a `BUG()` when no report was requested, a leak in `override_cmds_error()`, and switching to an `enum report_status_version`. Patrick Steinhardt approved v7, and by month's end Junio C Hamano had queued a "receive-pack: coccinelle fix" patch on top of the v10 series removing a redundant nullness check.

### Git v2.56.0 release and the road to 3.0

Junio C Hamano announced Git v2.56.0-rc0 on September 10 (635 non-merge commits from 82 people) and v2.56.0-rc1 on September 16 (721 commits from 90 people), with the final release tagged by month's end. The discussion of what follows 2.56 drew concrete positions: brian m. carlsson said his gut reaction was that Git 3.0 might be the best choice, while Emily Shaffer leaned toward releasing 3.0, most concerned about GitHub's missing SHA-256 support, which Patrick Steinhardt also called the biggest question mark; Junio C Hamano proposed a timeline of 2.98 at year's end, 2.99 in March 2027, and 3.0 differing only in enabled breaking changes. Phillip Wood proposed a consequentialist approach to changing default config values.

### Sequencer auto-maintenance at sequence end
*Long thread: 33 replies so far from 5 participants over 25 days.*
Thomas Bachem's series makes rebase, cherry-pick and revert run `git maintenance run --auto` exactly once when a sequence completes, from `builtin/rebase.c` and `builtin/revert.c`, while passing `maintenance.auto=false` to sequencer-spawned commands via `GIT_CONFIG_PARAMETERS` to avoid lock contention on `MERGE_RR.lock`. After five versions and debate over placement (builtins versus inside the sequencer), Patrick Steinhardt confirmed by September 28 that the series is cooking in `next`.

### In-core index merge for `stash apply --index`
*Long thread: 51 replies so far from 5 participants over 12 days.*
D. Ben Knoble's series fixes a bug where autostashing with staged entries and `stash.index=true` hit a non-re-entrant `save_autostash()` lock, replacing the `diff-tree`/`apply --cached`/`reset` subprocess sequence in `builtin/stash.c` with an in-core `merge_incore_nonrecursive()` call. The series went through five versions, fixing transposed tree arguments, a memory leak, and tri-state `merge_result.clean` handling; a t5520 failure was traced to reflog entries lost when the subprocess `git reset` was removed.

### --force-if-includes push fixes
*Long thread: 23 replies so far from 6 participants over 27 days.*

Tyler Cipriani posted multiple series fixing `--force-if-includes` to consult the reflog of the ref actually being pushed rather than a same-named local branch, explicitly rejecting non-branch pushes and detached HEAD while allowing deletions. v6 defers reflog verification until after fast-forward rules are evaluated so valid fast-forward pushes with expired reflogs proceed. Aleksei Sviridkin posted a complementary fix initializing the cutoff timestamp to 0 when the remote-tracking ref has no reflog; on September 29 Junio C Hamano said he would replace the patch and mark it for `next`.

### Reference-transaction hooks receive old OIDs
*Long thread: 28 replies so far from 5 participants over 12 days.*
Maciej Ciemborowicz's series ensures the reference-transaction hook receives real old object IDs instead of all-zero values for batched branch, tag, and remote-ref deletions. After iterating through caller-specific approaches, v6 implements a single transaction-layer change in `refs.c` that resolves old OIDs before the "preparing" hook and refreshes them after backend locks, only when a hook exists. Patrick Steinhardt endorsed this common-layer approach as the proper fix.

### Runtime `core.useNanosec` configuration
*Long thread: 46 replies so far from 6 participants over 36 days.*
D. Ben Knoble's series converts the build-time `USE_NSEC` compile option into the runtime `core.useNanosec` setting, replacing `#ifdef` checks in `read-cache.c` and `statinfo.c`. After discussion of `NO_NSEC` guards and `repo_config_values()` safety, Junio C Hamano queued the three patches on September 11 following a typofix-only v7 resend.

### Unifying ref storage format terminology
*Long thread: 29 replies so far from 4 participants over 12 days.*
Patrick Steinhardt's 13-patch series renames `--ref-format=`, `GIT_REFERENCE_BACKEND`, and `init.defaultRefFormat` to consistent `ref-storage-format` equivalents across init, clone, refs, submodule, rev-parse and help, keeping old names as hidden aliases and accepting `format://payload` URIs. v3 added hidden `OPT_ALIAS()` support; Junio C Hamano found the series in very good shape by mid-month.

## In brief

**git-replay `--linearize`** -- Toon Claes's series adds a `--linearize` option to drop merge commits and replay into linear history; Elijah Newren reviewed v9 as "good to go" with a Reviewed-by trailer. *Long thread: 39 replies so far from 7 participants over 86 days.*

**MIDX removed-pack recovery** -- Elijah Newren's series fixes objects reported missing when a stale multi-pack-index names a pack removed by concurrent geometric repack; Derrick Stolee approved patch 4/4. *Long thread: 36 replies so far from 5 participants over 15 days.*

**trace2 banned-die.h** -- Derrick Stolee's series bans die()-capable helpers from the low-level trace2 API via a root-level `banned-die.h`; Jeff King argued transitive die() chasing needs static analysis but is not opposed to the header meanwhile. *Long thread: 25 replies so far from 6 participants over 49 days.*

**git history squash** -- Harald Nordgren posted v15 of the series adding `git history squash <revision-range>`, fixing `istarts_with()` to `starts_with()` so mixed-case hex in `fixup!` subjects is rejected. *Long thread: 91 replies so far from 9 participants over 87 days.*

**repack `.keep` race fix** -- Qin ShiCheng's series stops `git repack -d` from deleting packs whose objects were never copied when a `.keep` appears mid-run, handing pack-objects repack's startup snapshot via `--keep-pack-from-file`.

**http.sslVerifyStatus OCSP** -- Grayson Gordon's patch adds `http.sslVerifyStatus` mapping to `CURLOPT_SSL_VERIFYSTATUS`; reverted from `next` after SZEDER Gábor reported a t5585 test failure, which he later confirmed was due to a GnuTLS curl backend without OCSP support. *Long thread: 31 replies so far from 5 participants over 46 days.*

**uploadpack.lazyFetchTrusted** -- Christian Couder's v4 adds a protected config letting server operators mark trusted repos for lazy fetching, with a `GIT_INTERNAL_LAZY_FETCH_DEPTH` recursion limit. *Long thread: 31 replies so far from 3 participants over 82 days.*

**git repo info path keys** -- K Jayatheerth's GSoC series adds seven `path.*` keys to `git repo info`; v6 refactored `get_superproject_working_tree()` to take a `struct repository *`, and v7 made the superproject bug fix its own commit. *Long thread: 37 replies so far from 5 participants over 74 days.*

**rerere lock handling** -- Thomas Bachem's v5 makes rerere writers wait `rerere.lockTimeout` for `MERGE_RR.lock`, adds `git rerere gc --auto` that skips held locks, and lets conflict-time callers warn and continue. *Long thread: 21 replies so far from 4 participants over 29 days.*

**repack --drop-filtered** -- GSoC series adds `--drop-filtered` to reclaim space in partial clones by dropping promisor blobs above a size threshold; Samuel Bronson validated it on a real llvm-project clone. *Long thread: 37 replies so far from 5 participants over 51 days.*

**checkout/switch/restore refactor** -- Junio C Hamano's eight-patch draft repartitions the monolithic `checkout_main()` so commands dispatch directly to `checkout_branch()` or `checkout_paths()`. *Long thread: 27 replies so far from 5 participants over 8 days.*

**last-modified Bloom filter** -- Toon Claes's series speeds up `git last-modified` with Bloom filter pre-filtering showing ~1.95x-3.74x speedups; Patrick Steinhardt reviewed v4. *Long thread: 26 replies so far from 5 participants over 56 days.*

**advice.defaultBranchName --global hint** -- Vsevolod Myalitsin's series makes the advice suggest global config scope; Junio C Hamano posted a simpler v5 adding `--global` to all advice squelch messages. *Long thread: 25 replies so far from 4 participants over 9 days.*

**alternates at ODB creation** -- Patrick Steinhardt's series refactors `init_db()` into `create_repository()` and writes alternates at creation time via `odb_source_create_on_disk()`. *Long thread: 36 replies so far from 5 participants over 18 days.*

**shallow clone push optimization** -- Elijah Newren's v3 stops shallow clones from pushing the entire toplevel tree, adding `push.shallowExcludeBoundary` tri-state option and advice for multi-ref pushes.

**incremental connectivity check** -- Kristofer Karlsson's opt-in `transfer.connectivityCheck=incremental` runs verification inside rev-list with up to ~190x speedup reported.

**reftable reflog timezone fix** -- Patrick Steinhardt's series fixes reftable storing timezones as HHMM instead of signed minutes per spec, adding `tz_to_minutes()` helpers.

**gitmergeconflicts(7) guide** -- Julia Evans's seven-patch series adds a new guide linked from merge, rebase, revert, cherry-pick and pull pages. *Long thread: 21 replies so far from 6 participants over 7 days.*

**safe strbuf API RFC** -- Derrick Stolee proposed a `strbuf-safe` API that cannot reach `die()` to prevent trace2 recursion; Junio C Hamano identified a memory leak in `srealloc()`.

**git-p4 shell metachar fix** -- Anupam Mediratta submitted a patch replacing the shell-based `diff-tree | apply` pipeline with argument-vector subprocesses, preventing execution of `$(command)` in `--commit` values.

**reflog expire defaults swapped** -- Pushkar Singh's v3 fixes `reflog.h` swapping reachable (90 days) and unreachable (30 days) expiry defaults since Git 2.50.

**ODB transaction packfile flush** -- Justin Tobler's series fixes commit failures when transactions mix loose objects with large blobs under `core.fsyncMethod=batch`.

**commit-reach repository fix** -- Orestis Floros's patch passes `struct repository *` into `can_all_from_reach()` so superproject/submodule merges parse commits in the caller's repository.

**upload-pack shallow-info order** -- Royce Remer's v2 swaps `send_wanted_ref_info()` and `send_shallow_info()` so shallow fetches with `uploadpack.allowRefInWant` work.

**pull crash on invalid merge head** -- Jiri Kuncar's v2 adds NULL guards for `lookup_commit_reference()` in `builtin/pull.c`.

**bundle bitmap tree omission** -- Taylor Blau diagnosed `git bundle create` with bitmaps omitting a tree required by an advertised ref when commits share a root tree.

**cruft-less MIDX fixes** -- Taylor Blau posted four fixes for cruft-less MIDX reachability corner cases that can fail bitmap generation.

**submodule merge "repository corrupt"** -- Philippe Blain bisected superproject merges reading commits from the wrong submodule to commit-graph lookup changes.

**sparse-checkout clobbering** -- Webstrand reported `git checkout` with sparse-checkout overwriting untracked in-cone files instead of aborting.

**worktree repair validation** -- Yoichi NAKAYAMA's series validates cross-references before modifying worktree administrative data.

**early_scan_options API** -- Christian Couder's series adds an `early_scan_options()` sub-API to parse-options, fixing `--` detection in bisect and rev-parse and `--allow-unsafe-features` in fast-import; v2 reuses the command's `struct option` array via a `PARSE_OPT_EARLY` flag and converts `git fast-import`'s hand-rolled scan so `--allow-unsafe-features` after `--depth 5` is no longer silently ignored.

**Windows CI Rust enablement** -- Johannes Schindelin's series enables Rust in Windows CI jobs; Junio C Hamano judged v4 ready on September 13 and decided to merge it in `next` and fast-track it to `master`, and a follow-up fixed the GitLab CI cargo invocation.

**Git for Windows upstreaming** -- Johannes Schindelin's 13-patch series upstreams patches needed for the UCRT64 switch, which Junio C Hamano said could be marked for `next`.

**Coverity fixes** -- Johannes Schindelin's seven-patch series fixes issues reported after v2.56.0-rc0 including `writev_in_full()` overflow and rerere failure handling.

**git var extensions** -- Andrew Pleeter's v9 adds broken-down ident components, multiple variables per call, and `-z` output; `GIT_SIGNING_KEY` was dropped.

**pathspec prefix with exclusions** -- Yannik Tausch's v4 fixes out-of-bounds reads when negative pathspecs are shorter than the common prefix; marked ready for `next`.

**commit --amend during conflict** -- Elijah Newren's series refuses `--amend` and partial commits during conflict resolution; discussion leaned toward reverting the regressing commit for 2.56.

**git history signing** -- Souma's v3 adds `-S`/`--gpg-sign` to `git history` rewrite commands honoring `commit.gpgSign`.

**shallow repo fetch config** -- Harald Nordgren's v4 adds `remote.<name>.refmap` and `git remote add --limited-fetch` for shallow repositories.

**branch --delete-merged squash** -- Harald Nordgren's patch makes `--delete-merged` treat squash-merged branches as merged.

**worktree lifecycle hooks RFC** -- Domen Kozar and Maciej Ciemborowicz proposed hooks for worktree add/remove/move events.

**git ident proposal** -- Andrew Pleeter proposed a `git ident` command; Jeff King argued those features belong in `git var` as broken-down identity components rather than another specialized command, and Junio C Hamano endorsed that assessment.

**hooks.allowNoVerify rejected** -- Junio C Hamano rejected Alessio Attilio's proposal as a slippery slope.

**rerere remaining bug** -- Junio C Hamano confirmed Mikko Rantalainen's diagnosis and posted a patch fixing `check_one_conflict()` skipping consecutive conflicted paths with only stage-1 entries.

**stash.index autostash redundant entry** -- Eli Barzilay reported the bug that D. Ben Knoble's series addresses.

**GIT_WORK_TREE for hooks** -- Phil Sainty reported post-checkout hooks in worktrees see `GIT_DIR` but not `GIT_WORK_TREE`.

**parse_revision_opt fixes** -- Jeff King posted two fixes for `parse_revision_opt()` so unknown options report the option name instead of `(null)` and malformed options are no longer called "unknown"; Junio C Hamano reviewed the series and said both patches make sense.

**xdiff size_t** -- Jeff King's series consolidates `mmbuffer_t` into `mmfile_t` using `size_t`. *Long thread: 17 replies so far from 4 participants over 2 days.*

**merge-ll tempfile cleanup** -- Jeff King's v3 uses the tempfile API for external driver files, and Junio C Hamano said he would mark it for `next`.

**diff --no-index -R fix** -- Haokai Ding fixed file/directory conflicts reporting both paths as deleted or added.

**dir.c nested repo** -- Rene Scharfe's v2 fixes excluded directories containing nested repositories on prefix match.

**pack-objects promisor abort** -- L Naude reported `pack-objects --exclude-promisor-objects-best-effort` aborting on missing promised trees in `tree:0` partial clones.

**filter-branch commit map** -- Grant Moyer's fix for inverted commit maps from state branches gained a Tested-by from Michele Locati.

**credential/libsecret** -- Daniel Marti's v2 loads secrets explicitly via `secret_item_load_secret_sync()`.

**git-contacts stdin** -- Brigham Campbell's v4 reads patch contents from stdin via `-`.

**winansi die_lasterr** -- Yongqiang Tian's v3 fixes `va_list` passing in `compat/winansi.c`.

**Outreachy December 2026** -- Christian Couder submitted Git's community application with two project ideas.

**debian-12 CI bump** -- Jeff King proposed bumping the debian-11 CI job to debian-12; Junio C Hamano said he will queue the patch.

**checkout -m autostash** -- Harald Nordgren's v5 makes conflicts exit 1 and other failures 128; queued.

**rev-list --missing-only** -- Siddharth Asthana's v2 adds a filter flag requiring `--missing=print`.

**git history split NULL tree** -- Jinbao Chen's v2 guards against NULL tree in `write_ondisk_index()`.

**imap-send --draft** -- Wolfgang Faust added a `--draft` option setting the IMAP `\Draft` flag.

**pack-objects prefetch** -- Aleksei Sviridkin fixed prefetch ordering so batches start correctly.

**midx-write empty entries** -- Pia Park's v2 skips writes with no object entries.

**fetch-pack trace2** -- Ted Nyman's patch adds a Trace2 region around packfile URI downloads; Junio C Hamano decided to queue it.

**pluggable ODB consistency checks** -- Patrick Steinhardt's v3 moves fsck checks into ODB sources.

**create_repository out-param** -- Patrick Steinhardt's series makes the repository parameter a pure out-parameter.

**Meson improvements** -- Patrick Steinhardt's series speeds clean builds from ~6.8s to ~5.0s.

**git backfill --dry-run RFC** -- Pablo Sabater proposed `--dry-run` for `git backfill`; Derrick Stolee proposed `--info=(count|size)`.

**checkout -m MERGE_LABELS** -- Phillip Wood's series reuses original conflict labels via `.git/MERGE_LABELS`.

**@{p} shorthand** -- Harald Nordgren's patch makes `@{p}` short for `@{push}`; queued.

**packed-refs fwrite** -- Karthik Nayak's change writes unchanged refs with `fwrite()`, ~20% faster on deletes.

**git blame ignore-revs file** -- Ravi Mistry proposed defaulting to `.git-blame-ignore-revs`.

**worktree add "" bug** -- Paul DE TEMMERMAN reported `git worktree add "" HEAD` on Windows deletes the workspace.

**pull symlink/dir** -- AIKSXD ax reported `git pull` replacing a local directory with a symlink.

**l10n updates** -- Jiang Xin submitted PR adding Afrikaans and Brazilian Portuguese and updating eight languages for 2.56.0.

**name-rev doc** -- jyotish kumar posted a documentation patch updating `git name-rev` `--annotate-stdin` and `--name-only` descriptions from "SHA-1" to "object ID"; brian m. carlson and Junio C Hamano reviewed it as complete.

**remote set-head doc** -- Matthias Goergens clarified `git remote set-head` changes are local only.

**trailer cmd doc** -- Kristoffer Haugsbakk proposed fixing `trailer.<key-alias>.cmd` examples.

**CI leak-sanitizer** -- Harald Nordgren's patch stops leak-sanitizer scripts at first failure.

**test modernization** -- Mark C. Chu-Carroll's series modernizes t40* tests.

**macOS gettext link** -- Harald Nordgren submitted a patch to remove the no-op `brew link --force gettext` from macOS CI, and later confirmed that patch remains relevant.

**CI dependency warnings** -- Harald Nordgren scoped perforce/git-lfs/JGit warnings to relevant platforms.

**RUNTIME_PREFIX OpenBSD** -- Brad Smith submitted a patch enabling `RUNTIME_PREFIX` on OpenBSD via `getexecpath()`; Junio C Hamano asked why the new method should replace the one OpenBSD ports already use and which versions it applies to.

**sha1dc C port** -- Scott Chacon posted a four-patch series porting sha1dc to C claiming ~2.7x faster SHA-1.

**Rust sha1dc option** -- Johannes Schindelin proposed a compile-time option for the Rust `sha1dc` crate.

**http curl creds** -- Jeff King's patch handles curl 8.23.0 stripping credentials from `CURLINFO_EFFECTIVE_URL`.

**git -C alias worktree** -- Maya Barriault reported `git -C` via alias from a worktree sets wrong `GIT_DIR`.

**governance doc** -- Junio C Hamano described the community as loosely knit volunteers.

**fetch.followRemoteHEAD** -- Colin Hinton's v3 defers validation to `do_fetch()`.

**git replay -S** -- Patrick Monette added signing to `git replay`.

**tempfile registration** -- Royce Remer registers temporary pack files with the tempfile subsystem.

**git log --follow doc** -- Tamir Duberstein's v5 clarifies `--follow` single-file limitation.

**perf p5551 fix** -- Jon Simons fixed repeated runs by passing `--no-deref`.

**mailmap** -- Kristoffer Haugsbakk mapped addresses to `code@khaugsbakk.name`.

**exact_oid fetch-pack** -- Nathan Froyd's patch sets `exact_oid` in `builtin/fetch-pack.c`.

**git stash create -u/-a** -- Kazumasa Shigeta's patch exposes flags; Phillip Wood objected to exit status change.

**not a git repository verbose** -- Kaartic Sivaraam's RFC v2 makes the "not a git repository" error state its reason for explicit `--git-dir`.

**gitdatamodel(7) docs** -- Kristoffer Haugsbakk's v3 advertises the data model guide.

**format-patch range-diff-notes** -- Kristoffer Haugsbakk's series adds `--range-diff-notes=<ref>` and `--no-range-diff-notes`.

**git log -L trailing lines** -- Kristofer Karlsson's patch trims trailing empty lines from `-L` ranges.

**ls-files untracked cache** -- Tamir Duberstein's v2 reuses the untracked cache.

**shallowHistory advice** -- Harald Nordgren's v2 adds advice for `<ref>~N` stopping at shallow boundaries.

**git history during rebase** -- Nikita Bobko reported `git history` mid-rebase breaks `rebase --continue`.

**Git for Windows 2.56.0-rc0** -- Johannes Schindelin announced the release dropping Windows 8.1 support.

**setup_revisions use-after-free** -- Jeff King posted a patch for a use-after-free garbling `git stash show` prefix output.

**What's cooking** -- Patrick Steinhardt asked to evict `ps/fetch-packfile-uris-parallel`.

**system asciidoctor** -- Jeff King's patch drops pinned asciidoctor for the system package; queued.

**history commit-buffer leak** -- Kaartic Sivaraam's v3 fixes an AddressSanitizer leak in `builtin/history.c`.

**packed-refs lock skip** -- Ariel Keselman's v3 skips the packed-refs lock for root-ref deletions; Junio C Hamano said he will queue it and mark it for `next`.

**merge-ll cleanup** -- Michal Koutny's patch cleans up temporaries after Ctrl+C.

**global-config forward-slash** -- Delilah Ashley Wu proposed dropping the forward-slash patch.

**Rust CARGO_BUILD_TARGET** -- James Le Cuirot's v3 respects `CARGO_BUILD_TARGET`.

**Rust gitcore crate move** -- Mike Hommey's v5 moves Rust files into `rust/` subdirectory.

**precompiled header** -- SZEDER Gabor's v2 precompiles `git-compat-util.h` for ~35% build speedup.

**CMake/Perl Windows fixes** -- Johannes Schindelin fixed UCRT64 defines and Perl test failures.

**doc lint** -- Jean-Noel AVILA argued against extending lint regex to commands.

**cocci free** -- Rene Scharfe noted GCC/Clang differences on `if (!E);`.

**fetch --prune-tags** -- Orgad Shaneh pinged about tag content verification.

**git var v8** -- Andrew Pleeter's v8 prints `VARIABLE=value` pairs for multi-variable queries.

**status --ignored bisect** -- Rene Scharfe bisected a partial-pathspec match bug to 95c11ecc73.

**repack .keep clarification** -- Qin ShiCheng clarified the production failure involved pushes seconds apart.

**upload-pack ordering** -- Junio noted the wanted-ref/shallow-info bug existed since original implementation.

**GitLab CI cargo** -- Junio noted "cargo: command not found" failure.

**check_signature slen** -- Johannes Schindelin defended keeping `slen` parameter.

**GitHub cache** -- Junio grumbled about stale Actions workflow page.

**strbuf-safe objection** -- Phillip Wood objected to "safe" name and identified `st_add3()` die.

**branch -m hook** -- Maciej Ciemborowicz reported `git branch -m` doesn't report to hook.

**RFC withdrawn** -- Yashwanth Sai withdrew AI co-authored RFC.

**LESS=FRX** -- brian m. carlsson explained pager behavior.

**GitLab CI build** -- Johannes Schindelin noted `build:mingw64` should be renamed.

**diff --no-index** -- Junio will queue Haokai Ding's fix.

**refs copy/rename** -- Junio reviewed Maciej's transaction patch.

**--fixup -m/-F** -- Erik Cervin-Edin's v3 allows message flags for all `--fixup` variations.

**copy/rename rework** -- Maciej acknowledged transaction property doesn't compose.

**stash init_ui_merge_options** -- D. Ben Knoble queued the change.

**remote add refspec** -- Harald Nordgren's v2 uses `+:` refspec; rejected.

**ref copy/rename v2** -- Maciej posted v2 routing through transaction API.

**git-p4 exit status** -- Junio noted dropped exit-status check.

**reflog expire v2** -- Pushkar Singh reposted v2.

**stash leak** -- Phillip Wood spotted memory leak in stash patch.

**EXTRA_CPPFLAGS** -- SZEDER advised adding `-Wno-invalid-pch`.

**t4205 cmp** -- Tamir Duberstein used `cmp` for huge comparison.

**default config values** -- Phillip Wood proposed `core.defaults` setting.

**What's cooking** -- Junio noted 2.56 tagged, next is 2.98.

**repo structure ref-type** -- Patrick Steinhardt objected to ref-type filter flags.
