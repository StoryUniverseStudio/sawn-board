# Sawn board: notes for AI agents

One adjustable piece of machine-sawn wood for Blender: straight, bent at an angle, curved, or glued up from strips. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | What it is |
|---|---|
| `Sawn board.blend` | One adjustable object |
| `Sawn board - *.blend` | The ready-made ones, as plain meshes |
| `source/sawn_board.py` | The node group. **This is the master** |
| `source/build.py` | The ready-made list, and rebuilds every `.blend` here |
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

- **Ready-made objects:** `Straight board`, `Bent leg`, `Chair runner`, `Curved rail`, `Glued panel`.
- **Origin:** the middle of the near end. Length runs along +X, width along Y and thickness along Z.
- **Positive bends** turn towards +Y. **Bow** moves the middle towards +Z.
- **Material slots:** `Wood`, `End grain`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` on points and `tone` on faces, 0 to 1.
- Units are metres.

## Known traps

- **Objects in the shared files sit in a row,** so set the location after appending.
- **Lengths are along the middle line,** so a bent piece is shorter from end to end.
- **Very tight bends on short, wide parts** can fold over themselves.
- **For rough or old boards** with cracks, warping and saw marks, use [Wooden board](https://github.com/StoryUniverseStudio/wooden-board).

## Change it

1. Edit `source/sawn_board.py`, or `READY_MADE` in `source/build.py`. New settings go last.
2. Run `blender -b --factory-startup --python-exit-code 1 -P source/build.py`. It stops if any surface has gaps.
3. Render a bend, a cut end and a glued panel close up.
4. Keep object names, setting names and origins the same, because other models depend on them. If one has to change, make it a new major version.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
