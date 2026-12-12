# Revert detection: a subject that says so

Before extractor version 10, a commit was a revert when its subject held
`revert`, `rollback`, `undo` or `back out` anywhere. That flagged
"undo: the last edit is kept in a journal" (a feature), "docs: list the
undocumented flags" and "test: cover refundOrder error paths" (the letters
only). Each one landed on the do-not-retry list.

A commit is now a revert when its subject says the commit reverts something:

| shape | example |
|---|---|
| git's own subject | `Revert "feat: add the cache"` |
| a revert type or scope | `revert: hold the change back`, `chore(revert): ...` |
| a revert tag | `[Rollback] Use checkpoint count` |
| a revert verb leads, after labels | `fix: revert ioredis to 5.8.2`, `DBZ-2913 Revert ...`, `Rolled back b38dd75` |
| revert or back out leads after a free-text label | `http readme: reverted unintentional whitespace` |
| the verb names what it reverts | `Fix #478 by reverting #473`, `Automated rollback of commit 17e06c1...` |

The verbs are revert, roll back, back out and undo, in their tenses.

## Measured

On the saved event records of 2,500 top GitHub repositories (7,312,366
commits, subjects cut at 110 characters):

| | old | new |
|---|---|---|
| commits flagged | 58,444 | 51,324 |
| flagged by this pattern only | 7,752 | 632 |

Git's own `Revert "..."` subjects (28,558) are taken as reverts without reading.
The rest was read by hand, one reader, about 500 sampled subjects:

- A revert verb leading the subject is a real revert in about 97 of 100
  (revert 98, back out 100, rollback 91, undo 87).
- The 632 the old pattern missed ("Rolled back ...", "Backed out changeset
  ...", "Undid ...") are real in 39 of 40.
- Of the 7,752 the new pattern drops, 237 hold the word past the cut and
  cannot be read here. Of the other 7,515, about 22 in 100 are real reverts
  and about 78 are features or prose ("Add undo/redo.", "fix rollback bug").

So on these repositories the old pattern was right about 88 times in 100 and
the new one about 98, and the new one keeps about 97 in 100 of the real
reverts the old one found.

On twelve private repositories whose subjects are plain sentences written by
coding agents, the old pattern flagged 78 commits and about 32 were reverts.
The new one flags 31, all reverts, and misses one.

## Honest scope

- The counts are exact. The shares come from one person reading samples of
  subjects, not diffs.
- A revert told in other words is missed: "Take out: the new wording",
  "X and revert Y".
- A feature can still lead with the verb: "Undo button added" counts.
- The commit body is not read. Git's "This reverts commit ..." line would
  catch some rewritten subjects, and a squash body that quotes an inner
  revert would be a new false lead. In 75 local repositories, 49 commits
  carry that line and the subject rule misses 6: three real reverts told in
  plain words, and three squash bodies.
- A subject is repository-controlled text. Every loop in the pattern is
  bounded, and a test holds it to linear time on hostile subjects.
