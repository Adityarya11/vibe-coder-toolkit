# temp/ files

Two gitignored files, so the user can understand and run the project without the agent. Gitignore the folder `temp/`, not the file names.

## temp/handbook.md

The full story, so the user can explain the project in an interview. Update it after every milestone. Use plain language and define each term the first time it appears.

1. **The task:** one paragraph, taken from the brief summary.
2. **Files and functions:** what each one does and why it exists.
3. **Decisions:** each choice, the alternative you rejected, and why.
4. **How I found things out:** what you read, ran or noticed, and what it told you, so the user can retrace the reasoning and explain it as their own.
5. **Interview questions:** the questions you'd expect, each with a short answer.
6. **Glossary:** each term used, one line each.

Write it as reasoning, not as a changelog.

## temp/instructions.md

Practical only: how to run and check the project. No theory.

- Setup commands, starting from a fresh clone.
- The run command, plus the URL or port.
- The test command.
- For each endpoint or command: what it does, which fields to fill in, an example input and the expected output. For FastAPI, for example: open `/docs`, click Try it out, paste this body, and expect this response.
- How to reset state, and common errors with their fixes.

Update it whenever a command, endpoint or field changes.

Done when the user could run every feature by following `temp/instructions.md` alone.
