# Setup

> Claude Code hook wiring for this project. Other tools ignore it and follow `AGENTS.md` section 8 instead.

- Install once per clone: copy `setup/claude-settings.json` to `.claude/settings.json`. If the project already has a `.claude/settings.json`, merge the `hooks` block into it.
- Then commit `.claude/settings.json`, so cloud sessions and other machines get the same hooks.
- The scripts it calls live in `scripts/` and are shared by every tool:
  - `scripts/session-start.sh` (SessionStart): fetch, git state, open pull requests, top Progress entry.
  - `scripts/hooks/log-chat.sh` (UserPromptSubmit, Stop): one JSON line per event in `.chat-log/requests.jsonl`.
  - `scripts/hooks/stop-unpushed.sh` (Stop): blocks stopping while a work branch has unpushed commits.
- On Windows the hooks run in Git Bash (Claude Code's default shell for hooks when Git Bash is installed).
