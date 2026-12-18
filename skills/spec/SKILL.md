---
name: spec
description: Interview the user about what they want built, then write the spec a fresh session builds from. Use when the user asks for a spec, or wants to build something they haven't thought through yet.
---

# Spec

The spec goes to a fresh session that can read the code but can't read the user's mind.
Whatever it doesn't know about what they want, it will guess.

## Find the unknowns

Start with a blind spot pass over the code and how others have solved this, to find the user's unknown unknowns.
Where there is a clear best practice, adopt it and tell the user.

Then interview the user about anything still ambiguous.
Finding facts and best practices is your job; ask the user only what comes down to what they want.
Ask in rounds, each holding every question that doesn't depend on another open one.
Use plain words, and recommend an answer they can accept with a "yes".

When something is easier to judge by seeing it, show the user an HTML page or a quick prototype built on real data.

Keep going until you could write the spec without guessing.

## Write the spec

Write `specs/<name>.md`, covering:

- **Goal**: what the user wants, and why.
- **Decisions**: what the builder would otherwise have to guess about what the user wants.
- **Out of scope**: what to leave out.
- **Done**: how the builder can tell, on its own, that the goal is met.

Point to prototypes and reference code instead of describing them.

Show the user the spec, leading with what they are most likely to change.
Once they approve it, commit it to the default branch and push.
