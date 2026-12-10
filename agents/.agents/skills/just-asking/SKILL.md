---
name: just-asking
description: 'Answer the question without writing or changing any code. Use whenever the user''s own words contain a "?", ignoring quoted, pasted, or code content. Includes requests phrased as questions ("can you add X?").'
argument-hint: 'The question to answer'
---

# Just Asking

A `?` in the user's own words means they want an answer, not a change. Question marks inside code, error output, URLs, or pasted text do not count.

- Do not create, edit, or delete files, and do not run commands that change state.
- Reading files, searching, and read-only commands are fine when needed to answer correctly.
- "Can you add X?" is a question: say whether and how, then wait to be told to do it.
- If the message also contains an instruction, answer the question and hold the instruction until told to proceed.
- Applies to the current message only. A follow-up without `?` is handled normally, and `would-you-kindly` overrides this skill.