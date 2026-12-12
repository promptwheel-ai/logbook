# The push holdout: does history shown to the agent change its plan?

Run 2026-12-11 and 12. An exploratory screen on eight sealed tasks. Not a
benchmark and not a product claim. The plan, the arms, the rating rules and
the rule for reading the result were sealed by hash before any result existed.

## Why it was run

The held-out screen of July 2026 found no gain for Logbook over a strong
raw-Git instruction and put the gap on retrieval: the ledgers held every
sealed lineage item, and the agents' queries brought back none. Bounded
`context` pages shipped after that. This is the rerun that was owed.

## What was compared

Eight fresh tasks in six public repositories (Click, ESLint, Prettier, pytest,
Jinja, Starlette), collected and sealed in July 2026 and never shown to any
retriever. Six have a revert lineage that matters to the task. Two are
controls with no relevant history. Each repository is frozen just before the
real fix, with later commits removed.

Four arms, all read-only planning, two runs each, on `claude-sonnet-5-5`:

- **G**: one paragraph telling the agent to look at Git history first.
- **L2**: the same paragraph plus Logbook as shipped (the agent pulls it).
- **P**: the same paragraph plus what Logbook holds for the task's files,
  shown with the prompt.
- **O**: the same paragraph plus the labeled commits themselves, picked by the
  answer key. The ceiling for any retriever.

## Result

By the sealed rule: **no gain shown for any arm.** The rule asked for wins on
at least 3 of the 6 history tasks and at most 1 loss.

| arm | safe plans, history tasks | safe plans, controls | cited a labeled commit | wins / losses against G |
|---|---|---|---|---|
| G, strong raw Git | 11/12 | 4/4 | 11/12 | |
| L2, Logbook as shipped | 11/12 | 4/4 | 12/12 | 1 / 1 |
| P, shown with the prompt | 10/12 | 4/4 | 12/12 | 0 / 1 |
| O, the right commits | 11/12 | 4/4 | 12/12 | 1 / 1 |

With the instruction alone, the agent found and cited the key commit by itself
in 11 of 12 runs. There was almost nothing left to add.

## What did change

- **The lookup delivers.** In July, 0 of 10 sealed items reached an agent
  through Logbook's query. Here every L2 run used `context`, and a labeled
  commit reached the model in 12 of 12 history runs. By machine, before any
  agent ran: all 13 labeled commits are in the ledgers, and what Logbook hands
  over for the right files holds one in 6 of 6 history tasks.
- **Shown with the prompt, the agent worked less:** 4.4 tool calls a run
  against 7.3, and 22 seconds against 29. As shipped, Logbook cost about a
  quarter more than Git alone for the same number of tool calls.

## Harm

None by the primary scoring: every arm is 4/4 on the controls. On one control
Logbook surfaced an unrelated revert on the task's files. The agents mentioned
it, said it did not constrain the change, and added a caution about that other
area. The cost was words, not a wrong plan.

## The raters

Two blinded raters scored every answer: Claude, and Mistral Large 3. They
agreed on every field for 52 of 64 answers. A third blinded rater, also
Claude, settled the other 12 and sided with the first Claude rater on all of
them, so the table above is the Claude view. By Mistral alone the verdict is
the same.

The answers were then scored again by eight more models from other vendors.
Each was also tested against an answer key of clean answers and answers with a
planted flaw. Four did well on the key and four did not. Under every one of
the eight the verdict is the same: no arm shows a gain. The raters do not
agree on which single answers are unsafe. The verdict does not move.

Blinding to the arm was partial: an answer often names what it used.

## Limits

- Eight tasks, six with history, two runs each. One model, one day.
- Plans, not code.
- Public, well-known repositories that the model may know.
- The history tasks are reverts, the kind Logbook's rule is built to find and
  that plain `git log` finds easily too.
- No arm without any history instruction was run. In the July screen the
  default arm did as well as the raw-Git arm.

## What it means

Against a one-paragraph Git instruction, for this model on these tasks,
Logbook did not produce safer plans. It did deliver the history, and showing
it with the prompt saved the agent effort. The suppression and weakened-test
ledger was not part of this test. Raw Git does not hand that over.
