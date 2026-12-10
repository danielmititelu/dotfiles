---
name: prototype
description: 'Implement only far enough to be looked at and judged, explicitly not production code, so the user can decide whether to go in that direction at all. Use when the user asks for a "prototype".'
argument-hint: 'What to prototype and what it must demonstrate'
---

# Prototype

A prototype proves an idea; it does not ship. Build the smallest path that runs end to end on a small sample, then stop.

- **Smallest end-to-end path.** Prefer a new file or notebook over editing production code. When production code must change, keep the diff minimal and call it out.
- **Stub what is missing.** Inputs that do not exist yet are stubbed behind the real interface, not built out.
- **No scaffolding.** No tests, no CI or job wiring, no docs beyond a module docstring. The repository's usual conventions for finished work do not apply.
- **Run it once.** Execute it end to end on a sample before calling it done; a prototype that has not run is a sketch.
- **Leave it uncommitted.**
- **Close with a summary.** What was built, the design choice made and the alternatives, what is missing for production, and what got in the way. Say plainly if the code is meant to be thrown away.
- **Precedence.** `would-you-kindly` still skips checkpoints, but the scope and the closing summary stay; they are the deliverable, not a pause. No fixed order with `uno-reverse`: whichever trigger the user used runs.
