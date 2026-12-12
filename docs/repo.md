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

After the first push, register the checkout so Orca can manage worktrees:

```bash
/home/user/.orca/cli/bin/orca repo add --path /home/user/work/gnaw-and-order --json
```

## Verify

```bash
git remote -v
git status
gh repo view tamaugo/Gnaw-Order
```
