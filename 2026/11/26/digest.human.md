# Git mailing list daily digest for 2026/11/26

## The day in brief

Review activity concentrated on the SHA-1/SHA-256 pack index v3 series, with detailed feedback on its object-database and packfile changes, and on the v16 fetch refmap series for shallow clones. Junio said he would mark the remote-curl `--no-thin` push fix ready for `next` unless somebody objects.

## Notable threads

### SHA-1/SHA-256 interoperability, part 3: pack index v3

*Long thread: 12 replies so far from 5 participants over 35 days; 9 messages that day.*

This 13-patch series adds support for reading and writing pack index v3, which stores object IDs in both the main and the compatibility hash algorithms so packed objects can be mapped between algorithms, touching the object database (`odb/`, `object-file.c`) and the packfile code (`pack-write.c`, `packfile.c`). Today Kaartic Sivaraam reviewed patches 01/13 through 05/13, questioning a non-NULL check in patch 01, noting imperative-mood nits in patches 02 and 03, and raising several issues in patch 04: an `odb.h` include of `loose.h` that creates a dependency on the loose backend, an unnecessary include in `odb/source-files.c`, a double-reload risk with `ODB_MAP_OID_RELOAD`, and `int flags` where enum types should be used in new wrappers. In patch 05 he suggested clearer naming and asked whether two loose-object-map functions become dead code. Junio C Hamano reviewed patch 07/13, warning that computing compat OIDs even when `opts.version < 3` would regress v2 indexing, and pointing out that `append_obj_to_pack()` does not populate `.compat_oid` and that `create_object_entry()` in pack-objects unconditionally looks up compat OIDs and dies even when writing v2 to stdout. brian m. carlsson answered that index v1/v2 cannot be used in a repository with compatibility object IDs because the mapping would be lost, and that a later patch will force v3 when a compatibility algorithm is in use; he also defended the "let's" phrasing in patch 03. Junio acknowledged the clarification as making sense.

### fetch: avoid fetching every branch of a new remote in a shallow repo

*Long thread: 90 replies so far from 7 participants over 69 days; 2 messages that day.*

This v16 series lets a shallow single-branch clone fetch only the branches that local branches track, via `remote.<name>.fetchUpstreams`, `remote.<name>.fetchRefmap`, and `git remote add --limited-fetch`, changing refspec and refmap handling in the fetch and remote code. Today Junio C Hamano reviewed v16 3/7 and 2/7: he asked whether calling `filter_prefetch_refspec()` on `effective_refmap` breaks `--refmap=` and `remote.<name>.fetchRefmap=` when combined with `--prefetch`, noted the new code does not check `effective_refmap->nr`, and argued that in 2/7 `if (orefs)` is insufficient to decide tag following because destinationless refmap entries such as `--refmap=refs/heads/main` produce `orefs` entries with `peer_ref == NULL` and trigger tag following without storing a ref; he requested tests for those cases.

### remote-curl: honor --no-thin when pushing

This patch forwards the "thin" option through `transport-helper.c` to remote helpers and teaches remote-curl to honor it, so `git push --no-thin` to a smart HTTP remote no longer sends a thin pack. Today Julian Maurin posted v2, whose only changes are in the commit message: it adds the use case of pushing from a shallow, treeless partial clone (`--filter=tree:0`) to an HTTPS remote, where a thin push lazily fetches each advertised tip's missing tree from the promisor, plus a Helped-by trailer. Junio C Hamano said the use case makes the motivation immediately clear, explained that a thin pack in a shallow repository passes `--objects-edge-aggressive` to the internal rev-list walk while dropping `--thin` avoids those lazy promisor fetches, and said he will replace the topic and mark it ready for `next` unless somebody objects.

## In brief

- Junio C Hamano reviewed the graph fix for left-skewed octopus merges, confirmed the `idx < 0` guard is correct, and queued the patch, marking the topic ready for `next`.
- Phillip Wood posted v2 of `var: add GIT_COMMENT_STRING`; Junio C Hamano suggested doc tweaks and concluded "Looking very good. Will queue."
- Xing Xin posted a fix so the shared index is hashed even with `index.skipHash`; Junio C Hamano questioned whether forcing the hash against the user's preference is the better direction and asked for pros and cons.
- **Plain --fixup with -c**: Erik proposed that `-c` with plain `--fixup` keep opening the editor rather than behave like `-C`; Phillip Wood agreed a reroll was preferable.

- Christian Couder posted v2 of the promisor-remote crash fix for `ls-remote` outside a repository, adding a `struct repository *repo` parameter and NULL checks.
- Christian Couder raised design questions about `--filter-to-loose` writing filtered-out objects as loose objects, proposing to separate how filtered objects are handled from where they are written.
