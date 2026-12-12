# Game bootstrap (#1)

Run `godot --path .` from the repository root with [Godot 4.8](engine-setup.md).
A 1280×720 window should open directly on a brown lodge mound with a dark
entrance and a reflection in the river. Close the window to quit.

[`project.godot`](../project.godot) starts [Main](../scenes/main.tscn),
which instances [Lodge](../scenes/lodge.tscn). The static shapes in Lodge
can be replaced by the cutaway and scrolling camera in #2 without changing
the entry point. There are no gameplay controls yet.

## Smoke test

From the repository root, launch the configured main scene without a display.

```bash
godot --headless --path . --quit-after 2
```

To exercise the renderer on Linux without a desktop, run the game under Xvfb.

```bash
xvfb-run -a godot --path . --audio-driver Dummy --quit-after 5
```

Both commands should exit automatically with status 0 and no errors or
missing-node warnings in the output. Check the log even on success because
Godot can return 0 when a child scene fails to load.
