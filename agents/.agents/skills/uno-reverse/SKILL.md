---
name: uno-reverse
description: 'Interview the user with one structured form about the decisions still open before implementation, with a recommended answer for each, then proceed. Use when the user says "ask me", "interview me", or "what''s left to decide".'
argument-hint: 'The task about to be implemented'
---

# Uno Reverse

The agent turns the questions around: one form, every open decision, before any code is written.

- **One form.** Put every open decision in a single `ask_user` call. It reads like a checklist and avoids ping-pong. Do not ask one question at a time. A second form is allowed only when an answer changes which questions exist; say so when presenting the first.
- **Only real decisions.** A field is a choice with more than one reasonable answer that the agent cannot settle itself. Preferences the agent can pick on its own stay out of the form.
- **Facts are the agent's job.** Anything that can be looked up (in the repo, the tools, the environment) is never a field; find it first and put it in a description as evidence. Only the decisions go to the user.
- **A default on every field.** The default is the agent's recommendation. The description carries the one-line evidence for it, not a restatement of the options.
- **Record and move on.** After the answers, echo a decision table (decision, choice, reason) and do not reopen those decisions later in the session. A declined field means the default stands.
- **Precedence.** `would-you-kindly` skips the interview; the decision is already made. `just-asking` is independent: a `?` means answer rather than act for that message and does not trigger this skill by itself. No fixed order with `prototype`: run before one to settle what needs no running code, or after one on what it surfaced.
