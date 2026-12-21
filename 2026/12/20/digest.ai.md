# Git mailing list daily digest for 2026/12/20

## The day in brief

Junio C Hamano's review of the v2 series restricting hex object IDs to lowercase only ended in an executive decision that the retroactive restriction is what Git wants, alongside a list of remaining `HEX_KIND_MIXED` call sites to fix. He also mapped out several refmap-awareness gaps in the v17 limited-fetch series for shallow clones. Smaller fixes advanced in review as well: credential-cache now skips expired entries, and `git apply`/`git diff` `--no-` forms that crashed now fail with normal errors.

## Notable threads

### Restricting hex object IDs to lowercase in Git 3.0

*Long thread (root 2026/07/29/23-32-09): 32 replies so far from 7 participants over 145 days; 4 messages that day.*

This series changes Git's object ID parser so that Git 3.0 accepts only lowercase hex object IDs, because accepting uppercase lets software assume a unique hex form and can lead to security problems. Reviewing v2 today, Junio C Hamano found three remaining `HEX_KIND_MIXED` uses that should become `HEX_KIND_OID`: `tmp-objdir.c:is_loose_object_shard()` still matches shards with `isxdigit()`, the full-object-name branch of `load_subtree()` in `notes.c` still parses with `HEX_KIND_MIXED`, and `builtin/index-pack.c:repack_local_links()` still parses full hex lines with `HEX_KIND_MIXED`. In `parse_oid_prefix()` he noted that `val` is still declared signed `int` while `hexval()` returns `unsigned int`, suggesting `unsigned int val`. He flagged a hard-tab indentation nit in `Documentation/BreakingChanges.adoc` and suggested the new test in `t/t1503-rev-parse-verify.sh` also exercise an abbreviated uppercase prefix. He made an executive decision that the retroactive lowercase-only restriction is what Git wants, and raised the open question of whether `fast-export` piped to `fast-import` can rewrite history that recorded textual object names in uppercase.

### Limited fetch of tracked branches in shallow clones

*Long thread (root 2026/09/19/14-47-26): 100 replies so far from 7 participants over 93 days; 3 messages that day.*

This v17 series lets a remote added to a shallow single-branch clone fetch only the branches that local branches track, via `remote.<name>.fetchUpstreams`, `remote.<name>.fetchRefmap`, and a `git remote add --limited-fetch` option. Today Junio C Hamano judged the `fetchUpstreams` implementation and `@{push}` intent in patch 5/7 to look good, but identified gaps where code still ignores `remote->refmap`: `tracking_for_push_dest()` does not check negative refspec items after falling back to the refmap, `remote_tracking()` (used by `apply_cas_tracking()`) reads only `remote->fetch` so `git push --force-with-lease` can reject pushes to existing remote branches as "stale info" when `remote.<name>.fetch` is empty, `builtin/branch.c:branch_pushes_to_upstream()` maps the push destination only through `remote->fetch`, `git remote rename` ignores `.refmap`, and online `git remote show` reports none of the branches tracked through `fetchRefmap`. He confirmed that the three v17 changes are reflected in patches 2/7 and 3/7.

### credential-cache serving expired credentials after suspend

This patch fixes `builtin/credential-cache--daemon.c` so that `lookup_credential()` skips expired entries, because each entry's expiration is computed from the wall clock while `poll()` measures its timeout against the monotonic clock, which does not advance while the machine is suspended. Today Jeff King called the change "obviously correct" and accepted the patch's approach, while proposing an alternative of calling `check_expirations()` right after waking from `poll()`. unlinkedbyte reported strace tests showing the daemon still sitting in the same `poll()` after resume with expired entries held in memory, and offered a separate credential-wiping hardening, which Jeff King declined as not meaningful against an adversary who can examine memory.

### Refusing --no- option forms that crash

This two-patch series adds `PARSE_OPT_NONEG` to `git apply --directory`, `git apply --whitespace`, and `git diff --ignore-matching-lines` so their `--no-` forms are refused with a normal error instead of crashing with "BUG: option callback does not expect negation". Today Vansham Bhatia posted the series with tests in `t/t4013-diff-various.sh`, `t/t4124-apply-ws-rule.sh`, and `t/t4128-apply-root.sh`, noting that `git am` and `git rebase --no-whitespace` hit the same crash and now show the normal error. Jeff King reviewed both patches, calling them a strict improvement over the `BUG()` and agreeing the semantics could be loosened later if anyone cares.

### imap-send compatibility with OpenSSL 4.1+

This patch adds a wrapper in `imap-send.c` selecting `ASN1_STRING_get_length()` on OpenSSL 4.1+ and falling back to `ASN1_STRING_length()` on older versions, keeping `DEVELOPER=1` builds working. Today Junio C Hamano noted another patch already addresses this issue, and Arya Fardmanesh withdrew his submission after confirming the duplicate.

## In brief

- Alejandro Colomar added a `--onto=newbase` option to `git-bisect-rebase` for backporting a patch set to an old release, and argued the tool should remain distinct from `git-rebase(1)`.
- Elijah Newren confirmed on the commit-graph wrong-parents thread that all issues raised on v1 are either addressed in v2 or resolved in discussion. *Long thread (root 2026/12/14/16-14-24): 21 replies so far from 5 participants over 7 days; 1 message that day.*
- Tanga Joris posted a patch making `apply.c` compare lines of exactly 11 bytes with `"diff --git "`, so a trailing `"diff --git "` without a newline at end of input is rejected. *Long thread (root 2026/10/17/15-17-02): 21 replies so far from 5 participants over 65 days; 1 message that day.*
- Jean-Noël Avila posted v3 of the series converting the `git-svn`, `git-fast-import`, and `git-fast-export` manpages to synopsis style and moving git-svn configuration to `Documentation/config/svn.adoc`.
- Jiang Xin submitted l10n updates for Git 2.98.0 adding a Japanese translation and updating eleven others, plus l10n CI improvements; Junio C Hamano thanked him for supplying the release material a day early.
- Elijah Newren posted a seven-patch series tidying the 2.98 release notes: removing duplicate entries, fixing tense, articles, number agreement, and punctuation.
- Ravi Mistry requested reviews or feedback on the v2 `repack --drop-filtered` series, especially patch 5/7.
- Attilio Alessio said he will wait for further review comments before sending the next iteration of the `git rm --cached` `.gitmodules` series.
