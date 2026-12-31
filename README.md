# Sawn board

One adjustable piece of machine-sawn wood for Blender: straight, bent at an angle, curved, or glued up from strips.

![A straight board, two bent pieces, a curved rail and a glued panel](images/preview.jpg)

- **Bent like real sawn wood:** the grain runs straight on through the bends, as it does when a shape is cut from a wide plank
- **Glued panels:** any number of strips, each with its own grain
- **Clean machine finish:** crisp edges, with rubbing and dents if you want them
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Sawn board.blend`, or append the **Sawn board** object to your scene. Select it and change the settings in its **Sawn board** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Wood** and **End grain** go with [Varnished oak](https://github.com/StoryUniverseStudio/wood-oak-varnished), or your own.

The origin is the middle of its near end. It runs along X, and its first bend turns in the XY plane. Made and tested in Blender 5.3. Older versions haven't been tested.

For old, rough or hand-made boards, use [Wooden board](https://github.com/StoryUniverseStudio/wooden-board) instead.

## Settings

| Setting | What it does |
|---|---|
| Length 1, 2, 3 | Up to three straight parts. 0 leaves one out |
| Bend 1, Bend 2 | The angles between them |
| Width, Thickness | The size of the wood |
| Taper | How much narrower the far end is |
| Cut 1, Cut 2 | Slants the ends, for angled joints |
| Bow | Curves it along its length |
| Edge radius | How rounded the edges are |
| Strips | How many pieces are glued side by side |
| Grain angle | Tilts the grain |
| Seed | Different grain and wear for each number |
| Edge wear, Knocks | Rubbed edges, and dents |
| Wood, End grain | The materials |
| Point spacing | Raise it on big panels to keep files small |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "straight-board:Hero"
```

| Piece | Length | Width × thickness |
|---|---|---|
| Straight board | 45 cm | 45 × 22 mm |
| Bent leg | 78 cm, bent 20° | 45 × 30 mm |
| Chair runner | 54 cm, bent 14° | 45 × 30 mm |
| Curved rail | 40 cm, curved 22 mm | 115 × 20 mm |
| Glued panel | 70 cm, six strips | 550 × 19 mm |

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

It's a common way to make modern chairs and desks. The common sizes are typical ones, not measured from any piece.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The wood in the pictures is [Varnished oak](https://github.com/StoryUniverseStudio/wood-oak-varnished).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
