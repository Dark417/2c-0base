# {{PROJECT_NAME}}

> TODO: one line on what this project does. Created {{DATE}} from the `2c-0base` template.

## Index

- [1. What This Is](#1-what-this-is)
- [2. Directory Structure](#2-directory-structure)
- [3. How AI Tools Read This Project](#3-how-ai-tools-read-this-project)
- [4. Run It](#4-run-it)
<!-- base-only:start -->
- [5. Using This Base](#5-using-this-base)
<!-- base-only:end -->

---

## 1. What This Is

- **Purpose**: TODO, two lines at most.
- **Users**: TODO.
- **Status**: new.

## 2. Directory Structure

One shared set of instruction files, so every AI tool reads the same rules, skills, memory, history and context.

```text
{{PROJECT_NAME}}/
  README.md            human intro (this file)
  AGENTS.md            rules every AI agent follows; always loaded
  CLAUDE.md            pointer only: @ imports of the files below
  .gitignore
  .agents/
    rules/             always loaded
      ai-coding.md     how to work with AI on this project
      memory.md        durable facts and decisions (short)
    state/PROGRESS.md  where things stand; newest entry on top; read at every session start
    history.md         what happened, one entry per session, newest first; on demand
    skills/            project skills: <name>/SKILL.md; on task
  .chat-log/           what the user asked and what the agent did; committed
  scripts/
    session-start.sh   git state against GitHub + top Progress entry; run first in every session
    lane.sh            parallel lanes: worktree + branch + claimed draft PR per lane (new, list, done)
    hooks/             Claude Code hook scripts (chat log, push check)
  setup/
    claude-settings.json  Claude Code hooks; install as .claude/settings.json
  docs/
    index.md           router to context docs; on demand
    decisions.md       one row per decision, newest on top
```

- **Always loaded**: `AGENTS.md` and `.agents/rules/`.
  - Keep them short; every line costs tokens on every turn.
- **On demand**: `.agents/history.md` and `docs/`.
  - They can grow; the agent reads them only when the task needs them.
- **CLAUDE.md** has no rules of its own.
  - Claude Code reads `CLAUDE.md`, so it imports `AGENTS.md` and the two rule files with `@`.
- `.claude/settings.json` is committed (installed from `setup/claude-settings.json`); `.claude/skills` and `.claude/settings.local.json` are local.
  - Skill `project-init-update` (init mode) makes a local, git-ignored `.claude/skills` link to `.agents/skills`.
- Add code under `src/` (or your stack's convention) and list it here.

## 3. How AI Tools Read This Project

| Tool | Instructions | Rule files | Skills |
|---|---|---|---|
| Claude Code | `CLAUDE.md` | imported by `CLAUDE.md` | `.claude/skills` (link) |
| Codex | `AGENTS.md` | read by name | `.agents/skills` |
| Gemini CLI | `AGENTS.md` (needs `context.fileName`) | read by name | `.agents/skills` |
| Antigravity | `AGENTS.md` | auto-loaded from `.agents/rules/` | `.agents/skills` |
| Cline | `AGENTS.md` | read by name | `.claude/skills` (link) |

- `AGENTS.md` section 3 tells tools to read the rule files by name, skipping any already in context.
- User-level rules and skills load too.
  - Both layers are added together, not swapped; on a conflict the project wins (stated in `AGENTS.md`).
  - Skills with the same name at both levels resolve differently per tool, so never reuse a name.
- Keep the `CLAUDE.md` imports in step with the files in `.agents/rules/`.

## 4. Run It

Every command, mode and valid combination is in `AGENTS.md` section 4; agents run from there, and so can you.

<!-- base-only:start -->
## 5. Using This Base

This section is for the base only; skill `project-init-update` removes it from new projects.

- **What the base is**: an empty project skeleton at `D:\1X\2c-0base` with the files above, placeholders and no code.
- **Repo**: <https://github.com/Dark417/2c-0base> (public since 2026-12-11; ruleset on `main`: no force push, no deletion; direct pushes allowed for the base's own auto-push).
- **Base-only parts**: `BASE-ONLY.md` lists what projects never copy (whole files and marked blocks such as this section).
- **Placeholders**
  - `{{PROJECT_NAME}}`: the project name.
  - `{{DATE}}`: creation date, `YYYY-MM-DD`.
  - `TODO`: left for a human or an agent to fill in per project.
- **Start a project, fast path**: say `init-proj <name> <dest> [gh: <repo> <public|private>]`.
  - Example: `init-proj 3sequoia-drive D:\1X\3sequoia-drive gh: 3sequoia-drive public`.
  - The `project-init-update` skill copies the base, fills the placeholders, runs `git init` and commits.
  - With `gh:` it also creates the GitHub repo (private unless you say public) and pushes.
  - Any tool that loads the skill can run it: Claude Code, Codex, Gemini CLI, Antigravity, Cline.
- **Start a project, by hand**
  1. Copy `D:\1X\2c-0base` to the destination, without any `.git` folder.
  2. Replace `{{PROJECT_NAME}}` and `{{DATE}}` in every file.
  3. Delete this section and its Index line from `README.md`, plus everything listed in `BASE-ONLY.md`.
  4. Fill the `TODO`s in `README.md` and `AGENTS.md`.
  5. Run `git init -b main`, then commit.
  6. Optional: `gh repo create <repo> --private --source . --push`.
  7. Optional: link `.claude/skills` to `.agents/skills` for Claude Code and Cline.
- **Rules for an AI starting from the base**
  - Never copy over a non-empty folder.
  - Never create a GitHub repo unless asked; default to private.
  - Fill `AGENTS.md` first (stack, commands): it is what every tool reads.
  - Do not edit `D:\1X\2c-0base` while building a project.
- **Changing the base**
  - Edit the files in `D:\1X\2c-0base`, not in a project copy.
  - Keep the `CLAUDE.md` imports and the `AGENTS.md` load table in step.
  - Base-only content goes in `BASE-ONLY.md` (list or markers), never in the shared text.
  - Every change is committed and pushed (`BASE-ONLY.md` section 5).
<!-- base-only:end -->