# Large projects

Use this when the brief is large: more than a couple of days of work, several parts that must work together (for example STT, LLM and TTS), external services, or real stack choices to make. Small take-homes skip this file.

## Before planning

1. **Stack choices.** For each open choice (which STT, which vector database, a local model or an API), give 2 or 3 options, a recommendation, and the trade-off in one line each. The user picks; record the choice in `AGENTS.md`.
2. **Hardware.** If a model will run locally, check the GPU, its memory, and the RAM first, and pick models that fit.
3. **Spikes.** For each risky part (a model on this GPU, an API that must stream), write a short throwaway test, run it, record the result in the handbook, then delete the test. Ask before each spike.
4. **Only you can do this.** List everything the agent can't do: creating accounts and API keys, clicking through a web UI, running a phone emulator, speaking into a mic. Put step-by-step instructions in `temp/instructions.md`, and get these done early so they don't block a milestone.

## Vertical slices

- Milestone 1 is the thinnest path that works end to end, with stand-ins where needed (for example: recorded audio, then STT, then a fixed reply, then TTS).
- Each later milestone improves one part and keeps the whole thing running.
- Never build the parts separately and wire them together at the end.

## Secrets

Keys go in `.env` (gitignored) and are read from the environment. Commit a `.env.example` that lists the names only. Never print or log a key.

## External tools

- If the user has an MCP server or API connected for the tool (n8n, Supabase, Firebase...), use it.
- If not, write click-by-click steps in `temp/instructions.md` and wait for the user to confirm they're done.
- Export whatever can be exported into the repo (an n8n workflow as JSON, a database schema), so it's versioned and reviewable.

## Across sessions

Keep the Status section of `AGENTS.md` current: what's done, what's next, what's blocked. A new session starts by reading it.
