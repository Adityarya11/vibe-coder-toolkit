# AGENTS.md: {project name}

You are building this for {user}. They review the code and don't write it, but they must explain every line in an interview, so write code they can read quickly.

- Brief: `{brief file}`. Read it once. Expected outputs: `{samples file}`.
- Deadline: {date, time, timezone}. Budget: about {N} hours.
- Everything below has been decided with {user}. Don't re-decide it, and don't re-scan the data for traps; they are listed here. If something isn't covered, stop and ask.

## Workflow

1. Review mode: {after each milestone | at the end}. After each milestone: run the tests, commit locally with a short human message, and update `temp/handbook.md` and `temp/instructions.md`. Then, in per-milestone mode, report briefly (what changed, test results, open questions) and stop for OK. In end mode, continue, and give one full report at the end.
2. Never push. Never commit `temp/`{, `AGENTS.md` or `CLAUDE.md`}.
3. Build only what the brief asks for. No new files or dependencies without OK.

## Stack and layout

{language, framework, test runner}

```text
{file}    {one line on what it holds}
```

Run: `{command}`.

## Code style

- No module docstrings. Function docstrings are one plain line, and only where the name isn't enough.
- Plain names, explicit multi-line loops and ifs, no clever one-liners.
- Comments explain why. All business rules live in `{module}`.

## Contract (never change it)

{input and output shapes, error format, fixed "now", date formats}

## Rules

{access, privacy and business rules}

## Data traps

{record ID: what's wrong and how we handle it}

## Feature rules

{one short paragraph per endpoint or command: inputs, refusals, output, sorting, empty case}

## Tests

{file, rough count, what to cover; each test named after its trap}

## README

{one page: how to run it, findings, decisions and trade-offs, what's next}

## Milestones

1. {milestone}

## Status

{done, next, blocked; keep it current}

Delete any section the project doesn't need.
