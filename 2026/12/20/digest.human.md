# Git mailing list daily digest for 2026/12/20

## The day in brief

Junio C Hamano's review of the v2 "lowercase-only hex object IDs" series ended in an executive decision that the restriction is what Git wants, alongside a short list of remaining fixups. He also mapped out the places where the new `fetchRefmap` configuration is still ignored by push and remote-inspection code. Jeff King accepted the credential-cache expired-entry fix after suspend/resume testing confirmed the bug.

## Notable threads

### Git 3.0: restrict hex object IDs to lowercase only

*Long thread: 32 replies so far from 7 participants over 145 days; 4 messages that day.*

This series removes Git's acceptance of uppercase hex in object IDs for Git 3.0, since Git has always emitted lowercase and mixed-case input breaks downstream software that assumes a unique hex form and can create security problems. Earlier, brian m. carlsson posted v2, restoring lowercasing in `parse_oid_prefix()` and fixing earlier review nits. Today Junio C Hamano reviewed the v2 patches: he found three remaining `HEX_KIND_MIXED` uses that should be `HEX_KIND_OID` (`tmp-objdir.c:is_loose_object_shard()`, the full-object-name branch of `notes.c:load_subtree()`, and `builtin/index-pack.c:repack_local_links()`), noted that `val` in `parse_oid_prefix()` is still a signed `int` while `hexval()` returns `unsigned int`, and flagged a hard-tab indentation in `Documentation/BreakingChanges.adoc` plus a missing abbreviated-uppercase test. He made an executive decision that the retroactive lowercase-only restriction is what Git wants, and raised the open question of whether `fast-export` piped to `fast-import` can rewrite histories that recorded uppercase object names.

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread: 100 replies so far from 7 participants over 93 days; 3 messages that day.*

Harald Nordgren's v17 series adds `remote.<name>.fetchUpstreams` and `remote.<name>.fetchRefmap` plus `git remote add --limited-fetch`, so a shallow single-branch clone does not download every branch of a newly added remote. Earlier iterations fixed destinationless refmap entries, `--prefetch` with empty refmaps, and copying of unmapped refs. Today Junio C Hamano judged the `fetchUpstreams` implementation good but identified gaps where `remote->refmap` is still ignored: `tracking_for_push_dest()` misses negative refspec checks, `remote_tracking()` (used by `apply_cas_tracking()`) reads only `remote->fetch` so `git push --force-with-lease` reports stale info when fetch is empty, `branch_pushes_to_upstream()` maps only through `remote->fetch`, `git remote rename` ignores `fetchRefmap`, and online `git remote show` lists no fetchRefmap-tracked branches.

### credential-cache: do not return expired credentials

Pol Acedo Montagut's patch makes `lookup_credential()` in `builtin/credential-cache--daemon.c` skip expired entries, fixing credentials that survive past their timeout across suspend/resume because `poll()` uses the monotonic clock while expirations use the wall clock. Today Jeff King called the change "obviously correct" and accepted the approach, while proposing an alternative of calling `check_expirations()` right after `poll()` wakes; unlinkedbyte reported strace tests showing the daemon stuck in the same `poll()` after resume with expired entries retained, and Jeff King declined a separate credential-wiping hardening as not meaningful against an adversary who can examine memory.

## In brief

- Vansham Bhatia posted a two-patch series adding `PARSE_OPT_NONEG` to `git apply --directory`, `git apply --whitespace`, and `git diff --ignore-matching-lines` so their `--no-` forms error normally instead of crashing; Jeff King reviewed both patches as fine.
- Alejandro Colomar added a `--onto=newbase` option to git-bisect-rebase for backporting patch sets to old releases, released in man-pages-6.21.
- Arya Fardmanesh withdrew his imap-send OpenSSL 4.1+ `ASN1_STRING` patch after confirming another submission already addresses the issue.
- Tanga Joris posted a patch making `apply.c` compare lines of exactly 11 bytes with `"diff --git "`, so a trailing `"diff --git "` without a newline is rejected. *Long thread: 21 replies so far from 5 participants over 65 days; 1 message that day.*
- **Commit-graph v2**: Elijah Newren said that, as far as he could tell, v1 issues were addressed in v2 or resolved in discussion. *Long thread: 21 replies so far from 5 participants over 7 days; 1 message that day.*

- Jean-Noël Avila posted v3 converting the git-svn, git-fast-import, and git-fast-export manpages to synopsis style and moving git-svn configuration to `config/svn.adoc`.
- Elijah Newren posted a seven-patch series proofreading the 2.98 release notes.
- Jiang Xin submitted l10n updates for Git 2.98.0, adding a Japanese translation and updating eleven others plus l10n CI improvements; Junio C Hamano thanked him for the early material.
