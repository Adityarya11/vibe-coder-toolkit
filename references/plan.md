# Plan

Turn the confirmed brief into milestones and a project `AGENTS.md`, so no later session has to re-decide anything.

## Milestones

- Large project? Follow `large-projects.md` first: stack choices, spikes, then vertical slices.
- Aim for 4 to 8. Each one should be small enough to review in one sitting and end in something you can run or test.
- Usual order: setup, then data and core logic, then the main features, then tests (if graded), then the README, then a final self-review against the brief.
- For each milestone, write one line on what it adds and one line on how you'll check it.

## Review mode

Now that the size of the job is known, confirm how the user reviews:

- **After each milestone:** you stop after every milestone and wait for OK. Suggest this for larger projects.
- **At the end:** you go through all the milestones and stop once, with a full report. Suggest this when the job is small, around three milestones or fewer.

Start from the profile's `Review` default and recommend a change only if the project's size calls for it. Either way, still run the tests, commit and update `temp/` after each milestone.

## Stack and layout

- Use the language the brief requires. If it doesn't require one, use the language the user knows best (from the profile).
- List every file with one line on what it holds. Use as few files as possible while keeping the rules in one place.
- Give one run command.

## Write AGENTS.md

Fill in `templates/AGENTS.md` at the project root with every decision the user confirmed, the trap list with record IDs, the contract, the review mode and the milestones. A fresh session should be able to continue from `AGENTS.md` alone, without re-reading the data.

For Claude Code, also create `CLAUDE.md` containing only `@AGENTS.md`. Claude Code reads `CLAUDE.md` and doesn't follow plain markdown links.

If the profile says agent files are private, add `AGENTS.md` and `CLAUDE.md` to `.gitignore`.

## Wait

Show the milestones, the review mode, the file list and `AGENTS.md`. Stop until the user agrees.

Done when `AGENTS.md` exists and the user has approved the milestones.
