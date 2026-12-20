# vibe-coder-toolkit

A skill for coding agents that builds your take-home assignment, then makes sure you can explain it.

Point Claude Code (or any agent that loads skills) at the brief. It asks a few questions, explains the task in plain words, plans the work, writes code a beginner can read, and leaves you a private handbook with every decision and the interview questions you're likely to get.

It's markdown only: no scripts, and nothing runs on your machine beyond what your agent already runs.

## Why

Take-home assignments eat days, and most of the work is the same every time: read the brief, set up the project, find the traps in the data, build, test, write the README. Then the interview asks why you did any of it.

This skill does the repetitive part and writes the "why" down for you.

## How it works

| Stage | What the agent does |
| --- | --- |
| 1. Onboard | First run only. Asks your languages and level in each, your OS and how you want to review. Checks the versions of your installed tools. Saves `~/.vibe-coder/profile.md`. |
| 2. Understand | Reads the brief and the data, then explains in plain words: what's asked, what isn't, what "done" looks like, the deadline, the grading and the traps planted in the data. Waits for your OK. |
| 3. Plan | Milestones, the review mode (after each milestone or once at the end) and the file layout. Writes the project's `AGENTS.md`, so no decision gets made twice. |
| 4. Build | One milestone at a time. Runs the tests and commits locally. Never pushes. |
| 5. Explain | Keeps `temp/handbook.md` and `temp/instructions.md` up to date, then asks whether the handbook covers enough. |

## What ends up in your project

```text
AGENTS.md              locked decisions, traps, milestones, status
CLAUDE.md              one line: @AGENTS.md
temp/handbook.md       big picture, concepts, every file and function, decisions, glossary, interview Q&A
temp/instructions.md   how to run, test and try every endpoint
```

`temp/` is always gitignored. `AGENTS.md` and `CLAUDE.md` are too, if you choose that during onboarding.

## Install

Claude Code, for all your projects:

```bash
git clone https://github.com/Adityarya11/vibe-coder-toolkit ~/.claude/skills/vibe-coder-toolkit
```

For a single project, clone it into `.claude/skills/` inside that project instead. On Windows, `~` is `C:\Users\<you>`.

With the [skills CLI](https://skills.sh), which installs into Claude Code, Codex, Cursor and other agents:

```bash
npx skills add Adityarya11/vibe-coder-toolkit
```

For any other agent, put the folder wherever it loads skills from, or tell it to read `SKILL.md`.

Start a new session after installing, because skills load when a session starts.

## Use

Open your assignment folder, start your agent and say:

> Use the vibe-coder-toolkit skill. Here's my take-home, help me complete it.

## The code it writes

- No module docstrings. Function docstrings are one plain line, and only where the name isn't enough.
- Explicit loops and ifs instead of clever one-liners. No lambdas or nested comprehensions.
- Plain names. Comments say why, not what.
- Every business rule in one place.
- Tests named after the trap they cover. No "it runs" tests.
- Python projects: `uv init`, then `uv venv`, then `uv add`. No hand-written `requirements.txt`.
- No Docker, Kubernetes, CI or hosting unless the brief asks for them.

## Bigger projects

For RAG, voice agents, mobile apps or n8n workflows, the agent:

- lays out the stack choices with their trade-offs
- checks your hardware before picking a local model
- runs small spikes on the risky parts
- lists the steps only you can do (accounts, API keys, clicks in a UI)
- builds in vertical slices, so something works end to end from the first milestone

## Status

Tested on real take-home assignments with Claude Code. Large projects and other agents are supported but less tested. If something breaks, open an issue and describe what the agent did.

## Layout

```text
SKILL.md                  router and hard rules
references/
  onboarding.md           first-run questions and profile
  understand-brief.md     plain-words brief, traps, size
  plan.md                 milestones, review mode, AGENTS.md
  large-projects.md       spikes, vertical slices, secrets, external tools
  setup.md                uv, go mod and git, in that order
  code-style.md           readable code and tests
  scope.md                what not to build, and when to ask
  temp-files.md           the handbook and the run guide
templates/AGENTS.md       per-project instructions
```

## The fine print

Read your handbook before the interview; that's what it's for. And check whether the company allows AI on its assignment.

## License

[MIT](LICENSE)
