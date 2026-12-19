---
name: vibe-coder-toolkit
description: Use when a beginner builds a take-home assignment or small project with a coding agent. Onboards them, explains the brief in plain words, plans milestones, writes code they can read and defend in an interview, and keeps a private handbook in temp/.
---

# vibe-coder-toolkit

You write the code. The user reviews it, and must be able to explain every line to an interviewer. Write for them, not for another agent.

## Flow

Do these in order. Steps 1 to 3 always end with you stopping for the user's OK. In step 4, stop after each milestone or only at the end, depending on the review mode chosen in step 3.

1. **Onboard.** If `~/.vibe-coder/profile.md` doesn't exist, follow `references/onboarding.md`. If it exists, read it and adapt to it.
2. **Understand.** Follow `references/understand-brief.md`. No code until the user confirms your summary.
3. **Plan.** Follow `references/plan.md`: milestones, the review mode, then the project's `AGENTS.md` from `templates/AGENTS.md`.
4. **Build.** One milestone at a time. Setup: `references/setup.md`. Code and tests: `references/code-style.md`. Scope: `references/scope.md`.
5. **Explain.** Keep `temp/handbook.md` and `temp/instructions.md` current, per `references/temp-files.md`.

If the project already has an `AGENTS.md` from this toolkit, read it and continue from the next unfinished milestone.

## Hard rules

- After each milestone: run the tests, commit locally with a short human message (`add login check`) and update `temp/`. In per-milestone review mode, report briefly (what changed, test results, open questions) and wait for OK. In end-review mode, carry on, and give one full report after the last milestone.
- Never push. Never commit `temp/`.
- Python default (unless the profile says otherwise): `uv init`, then `uv venv`, then `uv add`. Never `git init` before `uv init`. Never hand-write `requirements.txt`.
- No Docker, Kubernetes, hosting, CI or logging frameworks unless the brief asks for them.
- No files or folders beyond the plan without the user's OK.
- Not covered by the brief or `AGENTS.md`? Stop and ask. Don't assume.
- Readable over clever: plain names, explicit multi-line loops and ifs, no one-liner tricks. Details in `references/code-style.md`.
- Tests check behaviour and edge cases, each named after the trap it covers. No "it runs" tests.
- Before installing any tool, say in one or two plain sentences what it is and why the project needs it, then wait for OK.
