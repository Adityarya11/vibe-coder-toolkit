# Plan

Turn the confirmed brief into milestones and a project `AGENTS.md`, so no later session has to re-decide anything.

## Milestones

- Aim for 4 to 8. Each one should be small enough to review in one sitting and end in something you can run or test.
- Usual order: setup, then data and core logic, then the main features, then tests (if graded), then the README, then a final self-review against the brief.
- For each milestone, write one line on what it adds and one line on how you'll check it.

## Stack and layout

- Use the language the brief requires. If it doesn't require one, use the language the user knows best (from the profile).
- List every file with one line on what it holds. Use as few files as possible while keeping the rules in one place.
- Give one run command.

## Write AGENTS.md

Fill in `templates/AGENTS.md` at the project root with every decision the user confirmed, the trap list with record IDs, the contract and the milestones. A fresh session should be able to continue from `AGENTS.md` alone, without re-reading the data.

For Claude Code, also create `CLAUDE.md` containing only `@AGENTS.md`. Claude Code reads `CLAUDE.md` and doesn't follow plain markdown links.

If the profile says agent files are private, add `AGENTS.md` and `CLAUDE.md` to `.gitignore`.

## Wait

Show the milestones, the file list and `AGENTS.md`. Stop until the user agrees.

Done when `AGENTS.md` exists and the user has approved the milestones.
