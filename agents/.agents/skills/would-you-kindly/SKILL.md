---
name: would-you-kindly
description: 'Carry out an already-decided request exactly as asked, skipping checkpoints, and report in one line. Use whenever the user message contains "would you kindly", even if it ends with "?".'
argument-hint: 'The task to carry out'
---

# Would You Kindly

The phrase means the decision is made. Do the task; do not debate it. Applies to the current message only.

- **Scope.** Do exactly what was asked. No extra cleanups, renames, refactors, or suggestions.
- **Checkpoints.** Skip approval pauses defined by other skills, such as the per-comment stop in `whack-a-comment`, the verdict confirmation in `xiaolin-showdown`, or the interview in `uno-reverse`. Harness permission prompts still apply; if one blocks a step, say so in the report rather than working around it.
- **Judgment calls.** Make routine ones yourself. Ask, in one line and before starting, only if a different reading would produce materially different work.
- **Report.** One line: what was done and how it was verified. Add lines only for a failure, a blocked step, or a real problem you noticed while doing it.
- **Precedence.** Overrides `just-asking`. The scout proposal from the operating agreement still follows the one-line report when something qualifies.
