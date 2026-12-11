# Base-Only Content

> What in this template belongs to the base itself and must never reach a project. Skill `project-init-update` reads this file in both modes (init and update) and skips everything listed here.

## Index

- [1. Why](#1-why)
- [2. Whole Files](#2-whole-files)
- [3. Marked Blocks](#3-marked-blocks)
- [4. Adding Something Base-Only](#4-adding-something-base-only)
- [5. Publishing](#5-publishing)

---

## 1. Why

The base holds general rules, docs and structure for every coding project. A few parts only make sense here:

- **The base's own identity**: its GitHub repo URL, its local path, how to change it.
- **Owner-only notes**: anything that should not show up in another repo, even a public one.

Projects copy the rest; these parts stay behind.

## 2. Whole Files

Files and folders that are never copied into a project. The init script reads the list inside the fenced block below, one path per line, relative to the base root.

```base-only-files
BASE-ONLY.md
```

## 3. Marked Blocks

Parts of a shared file that stay in the base. Wrap them in markers; the script deletes the block, markers included, when it copies the file.

```markdown
<!-- base-only:start -->
...base-only text...
<!-- base-only:end -->
```

| File | Block | Holds |
|---|---|---|
| `README.md` | Index line `5. Using This Base` | Link to the section below |
| `README.md` | Section `5. Using This Base` | Repo URL, local path, how to start a project, how to change the base |

- Markers work in Markdown files only (HTML comments); a non-Markdown file that is base-only goes in section 2 instead.

## 4. Adding Something Base-Only

1. A whole file: add its path to the block in section 2.
2. Part of a file: wrap it in the markers and add a row to the table in section 3.
3. Test with a dry copy: `python "$env:USERPROFILE\.claude\skills\project-init-update\scripts\init_proj.py" probe "$env:TEMP\probe"`, check the result, then delete `$env:TEMP\probe`.

## 5. Publishing

- The base is a private GitHub repo; its URL is in `README.md` section 5.
- Every change is committed and pushed, whichever AI tool or editor made it. One script, `~/.claude/hooks/push-2c-0base.sh`, does it (commit what changed, push what the remote lacks), started three ways:
  - **Any tool, any editor**: Windows scheduled task `2c-0base-push`, every 10 minutes, hidden.
  - **Any commit**: the repo's `.git/hooks/post-commit` pushes at once (local only, not in git).
  - **Claude Code**: the Stop hook also runs it after every turn, so no 10-minute wait.
- Nothing to do by hand; to push at once from another tool, commit (the post-commit hook pushes).
- Push errors: `~/.claude/hooks/push-2c-0base.log`.
- Base-only still means "not copied into projects"; it does not hide content from the base repo itself. Never commit secrets here.
