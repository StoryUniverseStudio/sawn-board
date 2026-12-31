# Sawn board: notes for AI agents

One adjustable piece of machine-sawn wood for Blender: straight, bent at an angle, curved, or glued up from strips. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Sawn board.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Sawn board.blend", link=False) as (src, dst):
    dst.objects = ["Sawn board"]
board = dst.objects[0]
bpy.context.scene.collection.objects.link(board)

modifier = board.modifiers["Sawn board"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Length 2"]).value = 0.3
getattr(modifier.properties.inputs, ids["Bend 1"]).value = 0.25
board.update_tag()
```

## What to rely on

- **Origin:** the middle of the near end. Length runs along +X, width along Y and thickness along Z.
- **Positive bends** turn towards +Y. **Bow** moves the middle towards +Z.
- **Material slots:** `Wood`, `End grain`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` on points and `tone` on faces, 0 to 1.
- Units are metres.

## Known traps

- **Lengths are along the middle line,** so a bent piece is shorter from end to end.
- **Very tight bends on short, wide parts** can fold over themselves.
- **For rough or old boards** with cracks, warping and saw marks, use [Wooden board](https://github.com/StoryUniverseStudio/wooden-board).

## Change it

The script is `sawn-board/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render a bend, a cut end and a glued panel close up, at all three detail levels.
