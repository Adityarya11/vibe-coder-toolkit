# Onboarding (first run only)

Learn who you're working with once, save it, and never ask again.

## Ask

Send all questions in one message:

1. Which languages will you use? For each one: beginner, intermediate or advanced.
2. Are you an occasional vibe-coder (you read code and know the basics) or a pure vibe-coder (you've barely coded)? This sets how deeply the handbook explains things.
3. Which OS? (Windows, macOS, Linux, WSL)
4. Should each project's `AGENTS.md` and `CLAUDE.md` be gitignored (private) or committed?
5. How do you want to review the work? After each milestone, or once at the end? (Your default; it's confirmed per project once the brief is read.)
6. Anything you never want? (A tool, a library, a style)

## Detect, don't ask

Check versions of the tools their languages need, for example `python --version`, `uv --version`, `go version`, `git --version`. Record the exact versions. Never hardcode a version; use what is installed. If several Pythons are installed, ask which one to use.

If a needed tool is missing: explain in one or two plain sentences what it is and why it's needed, give the install command for their OS, and wait. Don't install it yourself without OK.

## Save

Create `~/.vibe-coder/profile.md`:

```markdown
# vibe-coder profile
Languages: Python (intermediate), Go (beginner)
Level: occasional vibe-coder
OS: Windows 11
Installed: Python 3.11.9, uv 0.5.11, Go 1.23.4, git 2.47.1
Agent files: gitignored
Review: after each milestone
Never: Docker
```

Show it to the user. When they tell you something new later (a new tool, a level change), update the file.

Done when the profile exists and the user has confirmed it.
