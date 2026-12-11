# {{PROJECT_NAME}} - Agent Rules

> Rules every AI agent follows in this project. Humans: see `README.md`.

## Index

- [1. Project](#1-project)
- [2. Core Rules](#2-core-rules)
- [3. What Loads When](#3-what-loads-when)
- [4. Commands](#4-commands)
- [5. Housekeeping](#5-housekeeping)
- [6. Memory, History, Context](#6-memory-history-context)
- [7. Skills](#7-skills)
- [8. Branches and Sessions](#8-branches-and-sessions)

---

## 1. Project

- **What**: TODO, one line.
- **Stack**: TODO (language, framework, datastore).
- **Layout**: see `README.md` section 2; update it when the layout changes.

## 2. Core Rules

These apply to every task. The detail is in `.agents/rules/ai-coding.md`.

- **Think before coding**: state assumptions; if the request has two readings, ask.
- **Simplicity first**: the least code that solves it; nothing unrequested.
- **Surgical changes**: every changed line traces to the request; no drive-by cleanup.
- **Goal-driven**: define a check that can pass or fail, and run it before saying done.
- **Stop and ask** before any of these:
  - deleting files, force-pushing, dropping data;
  - adding a dependency;
  - touching anything outside this folder;
  - handling secrets or credentials;
  - an ambiguity that changes the design.

## 3. What Loads When

| File | Loaded | How |
|---|---|---|
| `AGENTS.md` | always | every tool |
| `.agents/rules/*.md` | always | Claude Code imports them, Antigravity auto-loads them |
| `.agents/history.md` | on demand | read the top 3 entries when resuming work |
| `docs/index.md`, `docs/*` | on demand | read the index, then only the docs the task touches |
| `.agents/skills/*` | on task | name and description always; body when the task matches |

- Tools that do not load `.agents/rules/*.md` themselves (Codex, Gemini CLI, Cline) must read those files by name.
  - Skip any file whose content is already in your context.

## 4. Commands

| Task | Command |
|---|---|
| Install | TODO |
| Run | TODO |
| Test | TODO |

- **This section is the one place that says how to run this project.** An agent that needs to run, test or check something reads it and runs the command directly, without reading code first.
- Every change that adds or changes a command, module, mode, parameter or environment variable updates this section in the same change.
- It lists every way to run: the command, what it does, when to use it, its parameters, and which combinations are valid (and which are not).
- Written so a person can follow it too; `README.md` links here and does not repeat it.

| Mode, parameter or variable | Values | Combine with |
|---|---|---|
| TODO | TODO | TODO |

## 5. Housekeeping

- Stay inside this project folder unless asked.
- Never commit secrets: `.env`, keys, tokens. Keep a `.env.example` instead.
- Changing the stack, commands or layout updates `README.md` and this file in the same change.
- Adding or removing a file in `.agents/rules/` updates the `CLAUDE.md` imports in the same change.
- Explicit task instructions beat this file; this file beats user-level rules.

## 6. Memory, History, Context

- **Memory** (`.agents/rules/memory.md`): one line per durable fact about this project.
  - Examples: a decision and why, a gotcha, a command that works.
  - Keep it under about 50 lines; prune lines that went stale.
  - Facts about the user belong at user level, not here.
- **History** (`.agents/history.md`): after a work session, add an entry at the top.
  - Entry: date, what changed, what is next.
- **Context** (`docs/`): specs, designs, API notes, decisions.
  - Add every new doc to `docs/index.md` with a "read when" line.
- All three are committed: no secrets, no personal data.

## 7. Skills

- Project skills live in `.agents/skills/<name>/SKILL.md`, shared by every tool.
- User-level skills (for example `coding-workflow`) still apply when installed.
- Never give a project skill the same name as a user-level skill; tools resolve duplicates differently.
  - Exception: skills that ship with the base template (`update-base-project`); the template copy is the source of truth.

## 8. Branches and Sessions

Plain idea: one session, one branch, one pull request into `main`. Applies once the project has a git remote.

- **Branches follow sessions, not devices**: no long-lived branch per device or per phase; `main` is the integration branch.
- **Start of a session** (any device): `git fetch`, then branch from the latest `main` as `<tool>/<topic>` (for example `claude/<topic>`). Never resume a stale branch.
- **End of a session**: push the branch, open a pull request into `main`, merge it once the check command is green.
  - A session that ends red stays a draft pull request; the next session continues on that same branch.
- **One device at a time.** If two must run together, split the tasks first and write the split down where both sessions read it.
- **Push rules**: push only a named work branch; never `main`, never forced.