# Git mailing list daily digest for 2026/12/17

## The day in brief

Patrick Steinhardt raised the strain that AI-generated patches are placing on Git's reviewer pool and proposed sending an `AGENTS.md` file with guardrails for agents to the mailing list. In a separate thread, Junio C Hamano rejected a new identity-mapping config section in favor of an `includeIf` condition matched against remote URLs. Several long-running series also advanced with new revisions.

## Notable threads

### Review capacity and AI-generated patches in the "What's cooking" thread

In the December "What's cooking in git.git" thread, Patrick Steinhardt describes how reviewing has become a huge energy drain and extremely frustrating amid the onslaught of AI, leading him to ignore anything that looks AI-generated, and says it is not sustainable to teach the growing number of contributors who only send "vibecoded" prompts. He lays out the core capacity problem: the pool of reviewers has not grown while the volume of generated patch series has, spreading existing review capacity thinner and slowing advancement of individual series, alongside the personal frustration of investing review time without reciprocal attention for his own series. He explains his approach of writing down thoughts immediately and sending them, not treating his own opinion as authoritative outside his subsystems, picking his battles, and stopping review of a series when authors ignore feedback or churn through many iterations, which he says can essentially "DoS" a reviewer. He lists unanswered questions about how to respond, including whether to stop bothering with certain series, label them as AI slop, or require contributors to review a series not authored by themselves. He states he has an `AGENTS.md` file he wants to send to the mailing list soon for discussion to help contain the damage. Harald Nordgren affirmed the plan, saying "This is a good idea! Let's do this."

### Proposed `AGENTS.md` guardrails for AI agents

Patrick Steinhardt proposed adding an `AGENTS.md` file with guardrails for AI agents that is explicitly not an endorsement of agent use. The file directs agents to push back on contributors to ensure they understand their changes, and forbids agents from writing code before the user explains the intended change, writing commit messages, cover letters, or reviewer replies, or submitting and publishing on the user's behalf. It also provides security guidance that issues should only be reported with a reproducer that works within Git's security boundary and has been run and understood by the reporter.

### Identity mapping from remote URLs versus an `includeIf` condition

A patch proposing an `[identity "<url-pattern>"]` config section whose name and email provide a fallback identity for repositories with a matching remote URL drew a different direction from reviewers. Ben Knoble suggested generalizing the identity mapping into an `includeIf` criterion, asking whether the remote URL criterion could accept patterns, and called the patch description bloated. Junio C Hamano rejected the patch in its current form ("Not interested at all in the current form"), criticizing the unintelligible wall of text, and instead proposed an `[includeIf "interacts:$url_pattern"]` condition that matches a repository's local `remote.x.url`/`remote.x.pushurl` against a URL pattern, arguing that `includeIf` is already suited for this use case and user identity is not special enough to warrant a new incompatible mechanism. Ben Knoble affirmed agreement with that alternative, and Junio C Hamano confirmed they were on the same page.

## In brief

- Ophir Bleicher posted v3 of the fix for `git difftool` crashing on an invalid path in `builtin/difftool.c`; Patrick Steinhardt judged the updated commit message and regression test well and said he is happy with the version.
- Yoichi NAKAYAMA posted v4 of the five-patch `worktree repair` series, adding validation of the worktree ID and inferred gitdir path so repair cannot modify unrelated `.git` files and gitdirs.
- Brett Wilson posted a `diff-lib` fix for sparse-index dir/file conflicts, processing the file as a deletion and the sparse directory as an addition instead of tripping an assertion in `show_modified()`.
- Orgad Shaneh posted v5 documenting that `git fetch --prune-tags` needs `--force` to update changed tags, with the test extended to check that a tag deleted on the remote is pruned. *Long thread: 14 replies so far from 3 participants over 306 days; 9 messages that day.*
- Junio C Hamano said the v4 round of the series rejecting a negative `--jobs` in clone, fetch, and submodule update looks good as expected from the previous review discussion. *Long thread: 22 replies so far from 3 participants over 16 days; 1 message that day.*
- Daniel Lockyer posted v2 of the `diff-delta` change comparing candidate matches 16 bytes at a time via `memcmp()`, dropping an earlier patch whose speedup proved to be a GCC 13.3 artifact.
- Junio C Hamano reviewed the `credential-cache` patch that skips expired entries in `lookup_credential()`, concluding the three-line addition takes the fix in the right direction.
