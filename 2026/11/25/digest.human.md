# Git mailing list daily digest for 2026/11/25

## Long threads

### Limited fetch for shallow clones

*Long thread: 88 replies so far from 7 participants over 68 days; 1 message that day.*

Harald Nordgren posted v16 of a series letting a shallow single-branch clone fetch only the branches local branches track, instead of every branch of a new remote. It adds `remote.<name>.fetchRefmap` as the configured default for `--refmap`, `remote.<name>.fetchUpstreams` so a refspec-less fetch also fetches local branches' upstreams, `git remote add --limited-fetch`, and a shallow-repo default to `--limited-fetch`. In v16, tags are followed when a refspec-less fetch stores refs through `--refmap` or `fetchRefmap`, and `--prune` with `--refmap` no longer prunes under the configured destinations.

### Deleting squash-merged branches

*Long thread: 75 replies so far from 7 participants over 58 days; 2 messages that day.*

Harald Nordgren posted v11 of a series adding `git branch --delete-integrated <pattern>`, which deletes branches whose changes landed upstream via squash or rebase merge even when their tips are unreachable, naming the upstream commit containing all changes. The series also extends `--dry-run` to `-d`/`-D` and makes `--dry-run` with non-deleting operations name that operation in its error.

### utf8 bounds fixes

*Long thread: 38 replies so far from 3 participants over 10 days; 3 messages that day.*

Dirk Gouders posted v6 fixing bounds handling in `utf8.c`: `utf8_strnwidth()` now respects its length argument and new `display_mode_esc_sequence_len_counted()` takes a length parameter. Junio C Hamano reviewed v6 and said all looks good.

### Repository in the notes tree

*Long thread: 36 replies so far from 5 participants over 26 days; 17 messages that day.*

Okhuomon Ajayi posted v5 of a preparatory series making `notes.[ch]` use the repository stored in `struct notes_tree` instead of `the_repository`, adding a `notes_tree_or_default()` helper and passing the repository to ref glob helpers and combine_notes callbacks.

### HTTP retry improvements

*Long thread: 35 replies so far from 4 participants over 26 days; 4 messages that day.*

Ravi Mistry posted v5 improving HTTP 429 retries: fixing off-by-one retry count and Retry-After timing, adding exponential backoff, configurable `http.retryStatusCodes`, `post_rpc()` retries for read-only services, and 10-second default `http.retryAfter`. Junio C Hamano said he would mark it ready for `next` barring objections.

## The day in brief
Several long-running series reached new revisions: limited fetch for shallow clones (v16), deleting squash-merged branches (v11), utf8 bounds fixes (v6), notes repository plumbing (v5), and HTTP retry handling (v5, marked ready for `next`).

## Notable threads

### Repack filtered objects as loose
Adithya Chakilam posted v2 adding `--filter-to-loose=<directory>` to `git repack`, writing filtered-out objects directly as loose objects for key-value object stores. Junio C Hamano flagged that the loose copy must respect reachability and that pointing the option at the source object directory can lose objects.

### Coverity overflow fixes

*Long thread: 25 replies so far from 6 participants over 43 days; 6 messages that day.*

Johannes Schindelin posted v3 of a series addressing Coverity overflow reports, including an approxidate relative-time multiplication fix. Junio C Hamano called that fix pedantic and pointed out a similar overflow in weekday-name handling.

### Missing promisor objects in pack-objects
Alessio Attilio posted v5 making `pack-objects` skip missing promisor objects instead of hitting a BUG during `index-pack --promisor` repacks after a filtered `--unshallow`. Junio C Hamano asked that the commit message describe the end-user trigger scenario.

## In brief
- Phillip Wood reviewed v4 allowing `-m`/`-F`/`-c`/`-C` with all `--fixup` variants, happy apart from `--fixup` with `-c` behaving like `-C`.
- Julian Maurin's patch forwards `thin` to remote helpers so `git push --no-thin` over smart HTTP works; Junio C Hamano called it clean.
- Jacob Keller reviewed a patch validating `submodule update --jobs` like `submodule.fetchJobs`; Junio C Hamano confirmed the diagnosis.
- Wonseok Oh posted v2 saving the null OID for unborn branches in the sequencer; both patches judged looking good.
- Harald Nordgren endorsed running EXPENSIVE tests one at a time to fix CI memory exhaustion.
- Tanga Joris posted v4 rejecting corrupt `diff --git` headers in `git apply`; Junio C Hamano said looking good.
- Junio C Hamano reviewed v2 fixing zip prefix stripping for extra/virtual files and deferring `--add-file` stat.
- Toon Claes verified v3 using `size_t` for convert buffer sizes; Junio C Hamano asked if v4 would be final. *Long thread: 20 replies so far from 6 participants over 36 days; 2 messages that day.*
