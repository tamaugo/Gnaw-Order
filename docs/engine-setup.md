# Engine setup (Godot 4.8)

Empty Godot project scaffold for **Gnaw & Order**. No gameplay scenes or scripts yet — those are the next coding block.

## Why

- Design brief locks **Godot**, runnable on **Linux** (dev/agents) with a later **macOS** demo path.
- Confirm the editor path before any gameplay code so later agents are not blocked on install discovery.

## What is installed

| Item | Location |
|---|---|
| Editor binary | `~/.local/share/godot/editors/Godot_v4.8-stable_linux.x86_64` |
| Symlinks on PATH | `~/.local/bin/godot`, `~/.local/bin/godot4` |
| Version | `4.8.stable.official.6b1d9928d` |
| Project file | repo root `project.godot` |

`~/.local/bin` is already on PATH via `~/.bashrc` / `~/.profile`.

Renderer: **Forward+**. Default window: 1280×720. Application name: **Gnaw & Order**.

## Verify

```bash
godot --version
# expect: 4.8.stable.official.6b1d9928d

cd /home/user/work/gnaw-and-order
godot --headless --editor --path . --quit
# expect: exit 0, project scan completes, .godot/ created
```

GUI smoke (no real display on tty sessions):

```bash
xvfb-run -a godot --editor --path . --quit
```

Notes from verification:

- Headless editor import is the reliable check on agent tty sessions (`DISPLAY` unset).
- Under Xvfb the editor reaches Vulkan via **llvmpipe**; ALSA has no card and falls back to the dummy audio driver.
- Running the game (`godot --path .`) fails until a main scene exists — expected for an empty scaffold.

## Not done yet

- macOS export templates / Mac demo export
- Main scene, cutaway lodge, any GDScript
- Commit / `.gitignore` for `.godot/` (decide when the repo is initialized)

## Source

Downloaded from the official `4.8-stable` Linux x86_64 zip on GitHub releases (`Godot_v4.8-stable_linux.x86_64.zip`). Non-mono (GDScript) build.
