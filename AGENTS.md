# AGENTS.md

Claude Code skills shared across projects.

## Commands

- Validate manifests: `claude plugin validate .`
- Validate skills: `claude plugin validate --strict skills`

## Git

- Make atomic commits as you go, without asking.
- After the whole task is committed, run `/code-review medium` once (never for docs or tests) and fix the real problems.
- If a change is a two-way door, open its PR with auto-merge on.

## Conventions

- Write comments, documentation, and commit messages in English.
- Only write a code comment to state a constraint the code itself can't show - never to say what the next line does, or why your change is correct; that's you talking to the reviewer, not the next reader.
- Don't use feature flags or backwards-compatibility shims when you can just change the code.
