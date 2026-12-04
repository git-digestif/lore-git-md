# Git mailing list daily digest for 2026/11/25

## The day in brief

Three series reached new revisions today: Ravi Mistry posted v5 of the HTTP retry and backoff series, which Junio C Hamano said he will mark ready for `next`; Harald Nordgren posted v16 of the limited-fetch work for shallow clones; and Alessio Attilio posted v5 of the pack-objects missing-promisor fix. Smaller fixes also advanced, including utf8 bounds fixes that Junio approved for replacement and an imap-send readability patch he queued.

## Notable threads

### http: exponential backoff, configurable status codes, and post_rpc() retries

*Long thread: 35 replies so far from 4 participants over 26 days; 4 messages that day.*

This five-patch series in the HTTP transport addresses four gaps left by the earlier HTTP 429 retry support: an off-by-one retry count and Retry-After Trace2 timing, no exponential backoff when Retry-After is absent, transient 5xx errors not retried, and read-only HTTP POSTs not retried. Ravi Mistry posted v5, whose changes since v4 are documentation and a test for `http.retryStatusCodes` (an empty value disables retries for all status codes, and listing 401 or 404 has no effect) and clearing slot results before each request in `post_rpc()` and `probe_rpc()` so a failed `start_active_slot()` does not report stale status from the previous attempt. Junio C Hamano reviewed the v5 cover letter, accepted the "handled separately" wording for 401/404, and said he will mark the topic ready for `next` unless he hears objections in a few days.

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread: 88 replies so far from 7 participants over 68 days; 1 message that day.*

This series changes `git remote add` and fetch refspec handling so that a shallow single-branch clone does not download every branch of a newly added remote; `--limited-fetch` sets `remote.<name>.fetchRefmap` and `remote.<name>.fetchUpstreams`, and `git remote add` defaults to it in a shallow repository. Harald Nordgren posted v16, revising patches 1, 2, 3, and 5: tag following now runs when a refspec-less fetch stores refs through `--refmap` or `fetchRefmap`, while `--refmap=""` stores nothing and follows no tags; `--refmap` without command-line refspecs is rejected again when the remote has nothing configured to fetch, such as a bare URL; `--prune` with `--refmap` and no command-line refspecs no longer prunes under the destinations in `remote.<name>.fetch`; and the docs now state that a refspec with non-empty `<dst>` is not mapped.

### pack-objects: handle missing promisor objects

This single-patch fix in the pack-objects code addresses a BUG in `is_not_in_promisor_pack_obj` hit during a filtered fetch in a partial clone: after a filtered `--unshallow` or `--deepen`, index-pack `--promisor` repacks local links into promisor packs, and the walk can reach a promisor commit whose tree is missing. Alessio Attilio posted v5, which expands the in-code comment at the `return 0` to state that this is the best-effort pass repacking local links from an incoming promisor pack, that a missing object cannot be packed so it is skipped, and that if it was not actually promised its data was already absent and later access still needs a remote to provide it; the commit message now says "repacks".

## In brief

- Dirk Gouders posted v6 of the utf8 bounds-related fixes and doc fix in `utf8.c`; Junio C Hamano reviewed it and said "All looks good. Will replace. Thanks." *Long thread: 38 replies so far from 3 participants over 10 days; 3 messages that day.*
- Harald Nordgren posted v11 of `git branch --delete-integrated`, which deletes branches whose changes landed upstream via squash or rebase merge; v11 makes `--dry-run` with non-deletion operations name that operation in the error. *Long thread: 75 replies so far from 7 participants over 58 days; 2 messages that day.*
- Adithya Chakilam posted v2 of `git repack --filter-to-loose=<directory>`, which streams filtered-out objects into `unpack-objects` as loose objects; Junio C Hamano's review raised a data-loss hazard when the destination is the source's own object directory and noted patch 2 only handles `blob:limit` filters.
- Johannes Schindelin posted v3 of the Coverity overflow fixes across `archive-tar.c`, `http.c`, `wrapper.c`, and `date.c`; Junio C Hamano called the `write_in_full()` status-return change "a great simplification" and flagged a similar overflow in `approxidate_alpha()`'s weekday handling. *Long thread: 25 replies so far from 6 participants over 43 days; 6 messages that day.*
- Junio C Hamano reviewed Harald Nordgren's `imap-send.c` header-loop readability patch, judged it "looks good to me", and said he will queue it.
- Phillip Wood reviewed the series allowing `-m`/`-F`/`-c`/`-C` with all `--fixup` variants of `git commit`, approving the 1/3 refactor but objecting to plain `--fixup` with `-c` behaving like `-C`.
- Okhuomon Ajayi posted v5 of the preparatory series passing the repository through `notes.[ch]`, adding `notes_tree_or_default()` and fixing `copy_note()`'s NULL handling. *Long thread: 36 replies so far from 5 participants over 26 days; 17 messages that day.*
