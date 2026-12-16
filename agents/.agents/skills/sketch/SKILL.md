---
name: sketch
description: 'Write just enough code, without running it, for the user to see which files change and the general structure, so they can decide whether to go in that direction at all. Use when the user asks for a "sketch".'
argument-hint: 'What to sketch and what structure it must show'
---

# Sketch

A sketch shows the shape of a change; it does not work yet. Write a little code that should compile, then stop. Nothing is run.

- **Show the shape.** The point is which files are touched or added and how the pieces fit: signatures, types, module boundaries, and call sites. Keep bodies short; a stub or `TODO` is fine for logic that is not needed to see the structure.
- **Should compile.** Write real, syntactically and type-correct code against the real interfaces, so the structure is honest. Do not leave dangling references or invented APIs.
- **Run nothing.** No tests, no scripts, no build, and no compiler, type-checker, or linter. Reading and editing files only.
- **No scaffolding.** No tests, no CI or job wiring, no docs beyond a short module docstring. The repository's usual conventions for finished work do not apply.
- **Leave it uncommitted.**
- **Close with a summary.** List the files changed or added and the structure in a few lines, the design choice made and the alternatives, what is stubbed or missing, and that nothing was run or compiled.
- **Precedence.** `would-you-kindly` still skips checkpoints, but the file list and the closing summary stay; they are the deliverable, not a pause. No fixed order with `uno-reverse`: whichever trigger the user used runs.
