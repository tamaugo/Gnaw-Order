# GitHub repo

## Remote

- **URL:** https://github.com/tamaugo/Gnaw-Order
- **Local path:** `/home/user/work/gnaw-and-order`
- **Default branch:** `main`

## What’s in the first commit

Design + engine scaffold only:

- `DESIGN_BRIEF.md` (locked requirements; overrides `handoff`)
- `handoff`, `decisions.json`, `decisions.html` (history / decision board)
- `docs/` (block docs; see [`README.md`](README.md))
- `project.godot` (empty Godot 4.8 project)
- `.gitignore` (ignores `.godot/` and common editor noise)

No root `README.md` on purpose — leave existing design/docs as the reading path.

## Orca

Registered as a managed git repo:

| Field | Value |
|---|---|
| Orca repo id | `b8ecf846-e8f0-4d3c-95e0-5fe013863bf7` |
| Main worktree | `b8ecf846-e8f0-4d3c-95e0-5fe013863bf7::/home/user/work/gnaw-and-order` |
| Display name | `gnaw-and-order` |

Child worktrees for Astra (etc.) can use:

```bash
/home/user/.orca/cli/bin/orca worktree create --repo id:b8ecf846-e8f0-4d3c-95e0-5fe013863bf7 --name <task> --no-parent --json
```

## Verify

```bash
git remote -v
git status
gh repo view tamaugo/Gnaw-Order
```
