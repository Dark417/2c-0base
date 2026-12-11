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
| `.agents/state/PROGRESS.md` | every session start | the top entry only; `scripts/session-start.sh` prints it |
| `.agents/history.md` | on demand | read the top 3 entries when resuming work |
| `docs/decisions.md` | on demand | before changing something a decision covers |
| `docs/index.md`, `docs/*` | on demand | read the index, then only the docs the task touches |
| `.agents/skills/*` | on task | name and description always; body when the task matches |

- Tools that do not load `.agents/rules/*.md` themselves (Codex, Gemini CLI, Cline) must read those files by name.
  - Skip any file whose content is already in your context.
- **Large projects**: a subfolder may have its own `AGENTS.md` (or `CLAUDE.md`) for rules that only apply there. Claude Code loads it only when it works with files in that folder; other tools read it by name.
  - Claude Code only: rules in `.claude/rules/*.md` with `paths:` frontmatter load only for matching files.
  - Keep each always-loaded file under 200 lines.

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
- **Progress** (`.agents/state/PROGRESS.md`): where things stand now. Newest entry on top; agents read only the top entry.
  - Add a new entry with every task commit, in the same commit. Never edit an older entry.
  - The top entry must stand alone: every field filled, no "same as above". Format: the file's header.
- **History** (`.agents/history.md`): what happened. One entry per session, on top: done, decisions, next.
- **Decisions** (`docs/decisions.md`): one row per decision an agent or the user made, newest on top, with the reason.
- **Chat log** (`.chat-log/`): what the user asked and what the agent did, per request. Committed. Skill `project-chat-log`.
- **Task detail** (numbers, measurements, what was tried) goes in the task's notes in the task list, not in Progress or History.
- **Context** (`docs/`): specs, designs, API notes, decisions.
  - Add every new doc to `docs/index.md` with a "read when" line.
- All of these are committed: no secrets, no keys, no tokens.

## 7. Skills

- Project skills live in `.agents/skills/<name>/SKILL.md`, shared by every tool.
- User-level skills (for example `coding-workflow`) still apply when installed.
- Never give a project skill the same name as a user-level skill; tools resolve duplicates differently.
  - Exception: skills that ship with the base template (`update-base-project`, `project-chat-log`); the template copy is the source of truth.

## 8. Branches and Sessions

Plain idea: trunk-based. `main` plus one short branch per session; every change reaches `main` through a pull request. Applies once the project has a git remote.

- **Two levels**: `main` (integration) and session branches. No phase, device or develop branches.
  - Phases are tags, not branches: `p<n>-done` when the phase review passes; `played-p<n>` after the user plays or checks it.
- **Branch name**: `<agent>/p<phase>-<topic>-<x.y>`, where `<x.y>` is the first task of the session in that phase. Examples: `claude/p2-heights-2.5`, `codex/p3-gateway-3.1`, `antigravity/p2-review-2.9`.
  - The device is not in the name; it goes in the Progress entry. Cloud sessions whose branch name the harness picks keep that name.
- **One open work pull request per project.** Sessions are sequential (the user guarantees it); if two overlap anyway, the later session merges the earlier one's branch before its own merge.
- **Start of a session** (every tool, every device): run `sh scripts/session-start.sh` first; Claude Code runs it for you from a hook. It prints the work branch and that branch's top Progress entry, whatever branch your editor opened.
  - Work pull request labelled `needs-review`: on the PC, review it (skill `review-code`), fix, merge, then start a new branch from `main`.
  - Work pull request open (draft): `git switch <its branch>` and continue there.
  - No work pull request: branch from the latest `origin/main` with a new name.
- **During the session**: after every task whose check passes, commit and push. The first push opens a draft pull request into `main`; later pushes add to it.
- **Git hooks** (`.githooks/`, installed by `scripts/session-start.sh`, active in every tool): `pre-commit` refuses a commit that changes code without a new Progress entry; `post-commit` pushes the work branch. Never bypass them with `--no-verify`.
- **Before merging**: `git fetch`; if `origin/main` moved, merge it into your branch (never rebase) and run the check again. Merge only when it is green.
- **Review**: entry points on the PC (Claude Code, a Claude chat linked to the PC, Codex, Gemini, Antigravity) run skill `review-code` before merging. A cloud session cannot (the reviewers live on the PC): it labels its pull request `needs-review` and does not merge.
- **Run limits**: an unattended run stops at the end of a phase or after 2 hours, whichever comes first, and also when every remaining task is blocked. On stopping: a new top Progress entry, everything pushed, and the stop reason plus what the user must do in its "For the user" line and in the run's last message.
- **End of a session**: clean working tree, everything pushed, a new top entry in `.agents/state/PROGRESS.md`, a new top entry in `.agents/history.md`.
- **Push rules**: push only your session branch; never `main`, never forced, never rebase a branch that was pushed.
- **GitHub (optional, public repos only)**: a ruleset on `main` (pull request required, no force push, no deletion) enforces this for every tool. Skill `project-init-update` adds it when it creates a public repo.
