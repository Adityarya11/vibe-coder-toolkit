# Setup

Get an empty project running before writing any features. As you run each command, explain it in one line.

## Python (default: uv)

1. `uv init` creates `pyproject.toml`, and also a git repo and `.gitignore` if there isn't one yet. Never run `git init` before this.
2. `uv venv` creates `.venv/` inside the project. If several Pythons are installed, pass the one from the profile: `uv venv --python 3.11.9`.
3. `uv add fastapi uvicorn` installs packages and records them in `pyproject.toml` and `uv.lock`. Use `uv add --dev pytest` for dev-only tools.
4. Run everything through `uv run`, for example `uv run pytest`.

Never hand-write `requirements.txt`. If the brief requires one, generate it: `uv export --format requirements-txt --no-hashes -o requirements.txt`.

## Go

1. `go mod init <module-name>` creates `go.mod`.
2. Prefer the standard library. Run `go get <package>` only for what the plan needs.
3. Run `git init` only if there's no repo yet.

## Other languages

Use the language's standard project tool (npm, cargo...). If you're not sure which one, ask. Same order as above: the project tool first, git after.

## Every project

- `.gitignore`: add `temp/` (the folder, not the file names), the environment folder (`.venv/`, `node_modules/`), and `AGENTS.md` and `CLAUDE.md` if the profile says they're private.
- Create `temp/handbook.md` and `temp/instructions.md` (see `temp-files.md`).
- Commit: `set up project`.

Done when the run command works on the empty app and `git check-ignore temp/handbook.md` prints the path.
