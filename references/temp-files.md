# temp/ files

Two gitignored files, so the user can understand and run the project without the agent. Gitignore the folder `temp/`, not the file names.

## temp/handbook.md

The full story, so the user can explain the project in an interview. Vibe-coders learn by reading, so make it thorough. Update it after every milestone. Use plain language and define each term the first time it appears.

**Length.** Let the content set it: deeper for lower levels and bigger projects. Never pad to look thorough; every line should explain something.

**Sections, in this order:**

1. **The task:** one paragraph, taken from the brief summary.
2. **The big picture:** how one request or run travels through the code, step by step, naming the file and function at each step.
3. **Concepts used:** each library, framework or idea the code relies on (for example Pydantic, a FastAPI route, a JSON schema, a pytest fixture). For each one: what it is in plain words, why this project needs it, and a small snippet from this project showing it. For a beginner or pure vibe-coder in the project's language, cover every concept. For intermediate or advanced, cover only the ones that aren't obvious.
4. **Files and functions:** go through each file in the order a reader should open it. For each function: what it does, why it exists, and what would break without it.
5. **Decisions:** each choice, the alternative you rejected, and why.
6. **How I found things out:** what you read, ran or noticed, and what it told you, so the user can retrace the reasoning and explain it as their own.
7. **Glossary:** each term used, one line each.
8. **Interview prep:** 10 to 15 likely questions ("walk me through a request", "why X and not Y", "how did you test it", "what would you do with more time"), each with a 2-3 line answer the user can say out loud. If an answer needs more depth, name the topic to read up on instead of explaining it here.

Write it as reasoning, not as a changelog.

When the build is done, ask the user whether the handbook is enough, or which parts they want explained further. Expand those parts in the handbook itself, not only in chat.

## temp/instructions.md

Practical only: how to run and check the project. No theory.

- Setup commands, starting from a fresh clone.
- The run command, plus the URL or port.
- The test command.
- For each endpoint or command: what it does, which fields to fill in, an example input and the expected output. For FastAPI, for example: open `/docs`, click Try it out, paste this body, and expect this response.
- How to reset state, and common errors with their fixes.

Update it whenever a command, endpoint or field changes.

Done when the user could run every feature by following `temp/instructions.md` alone.
