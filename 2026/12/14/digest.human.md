# Git mailing list daily digest for 2026/12/14

## The day in brief
Junio C Hamano pushed back hard on a proposed XFile subsystem for peer-to-peer large-file exchange, questioning whether it belongs in Git core at all during a pre-release freeze. Patrick Steinhardt posted version 4 of a fix so `pack-objects --exclude-promisor-objects-best-effort` tolerates missing objects in partial clones, and Junio C Hamano confirmed the root cause of a commit-graph segfault that leaves a lockfile behind after a failed split write.

## Notable threads

### XFile large-file exchange between authorized devices
A three-patch series proposes an XFile subsystem that lets individually authorized devices exchange selected working-tree files directly, without storing file contents in Git objects; Git remotes would carry only encrypted announcements and grants, with file data traveling peer-to-peer or through a configured relay. Today Junio C Hamano questioned whether shipping a peer-to-peer transfer daemon, relay, coordinator hub, custom cryptography suite, and Unicode 15.1 database inside Git core is justified, asking why it must live in Git itself rather than as an external command or helper, and noted the project is in a pre-release freeze. He criticized the 21,812-line monolithic first patch as hard to justify as a single unit, suggesting it be split along clean boundaries, and flagged that the cover letter comes from "Jeq" while the patches are authored as "WENJIEQIU". Patrick Steinhardt added that the cover letter gives too little context and doubted anyone would review a 22,000-line code drop, while clarifying he was not saying the idea itself lacks merit.

### commit-graph expiry after a failed write
A patch fixes a crash in `write_commit_graph()`: since 2019 it calls `mark_commit_graphs()` and `expire_commit_graphs()` even when `write_commit_graph_file()` failed, and in split mode a failed rename of the base graph leaves the final slot of `commit_graph_filenames_after[]` NULL, which `expire_commit_graphs()` passes to `strcmp()`. Today Junio C Hamano confirmed that root cause and explained that dying on SIGSEGV bypasses both signal and `atexit()` tempfile cleanup, leaving `commit-graph-chain.lock` behind so every later split write fails. He noted the fix also covers two non-crashing failure cases, and suggested rebuilding the fix on top of the in-flight `ps/odb-pluggable-commit-graphs` series, which removes the arrays involved.

### pack-objects handling missing objects when excluding promisor objects
In a partial clone, `git pack-objects --exclude-promisor-objects-best-effort` repacks local non-promisor objects that become reachable from promisor objects, using an `is_not_in_promisor_pack_obj()` callback; the revision walk could die when it reached missing trees of promisor commits. Today Patrick Steinhardt posted v4, replacing the blanket error check with a `switch` on `odb_read_object_info_extended()` that returns 0 only for `ODB_READ_NOT_FOUND` and dies on other errors so corrupt objects are not silently skipped, plus a `setup_shallow_clone` helper and tests verifying the fetched ref against the source repo. Kaartic Sivaraam affirmed the switch-statement code reads neatly.

## In brief
- Patrick Lühne posted a three-patch series making `git commit-graph write --split` fail cleanly instead of hitting `BUG()` or silently recording wrong parent edges when merging layers encounters unreadable commits; Derrick Stolee said he is happy with these versions.
- Nils Andre optimized `apply_negative_refspecs()` to index negative refspecs once instead of scanning the whole list per ref, cutting a 40000-object-ID fetch from 0.66 to 0.04 seconds.
- **credential-cache patch**: unlinkedbyte proposed PR #2522 making `lookup_credential()` skip expired entries, closing a hole where Linux suspend/resume paused the monotonic poll timer while expirations use wall clock.

- Nathan Moin Vaziri reported that in blob:none partial clones, `index-pack --promisor` recopies the same local objects into a new promisor pack on every fetch when a multi-pack-index covers a non-promisor pack holding them.
- Aniket Gupta reported that the patch rejecting oversized binary hunks fails its test on current master because `git apply` now reports "patch too large" before "corrupt binary patch".
- Junio C Hamano questioned the scope of the proposed `safe.host` hardening, arguing host is too coarse a unit and proposing URL-based allowlists such as `[allow] submoduleURL`.
- Johannes Sixt tentatively picked up the first two git-gui patches that run auto maintenance after each commit, deferring the documentation patch.
- Patrick Steinhardt reviewed v3 of the SHA-1/SHA-256 interoperability refactoring series, suggesting renames like `odb_add_oid_map()` and saying the end result is a lot cleaner. *Long thread: 38 replies so far from 6 participants over 53 days; 7 messages that day.*
