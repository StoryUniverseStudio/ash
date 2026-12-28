# Ash: notes for AI agents

Soft grey wood ash for Blender and Cycles. There are no models or images here. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | What it is |
|---|---|
| `Ash.blend` | The material, called **Ash** |
| `asset.json` | The version. It needs no other repositories. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Ash.blend", link=True, relative=False) as (src, dst):
    dst.materials = ["Ash"]
material = dst.materials[0]
```

## What to rely on

- **No UVs needed.** It uses object coordinates, so the object's scale should be 1.
- **Optional point attributes, 0 to 1:** `soot` and `fade`. A model without them is solid, plain ash.
- **`fade` uses transparency.** If black patches appear where several faded surfaces overlap, raise the scene's transparent bounces in Cycles.

## Change it

- There's no build script. Edit the material in Blender.
- Test on [Ash bed](https://github.com/StoryUniverseStudio/ash-bed), close up and from a few metres away, on both light and dark ground.
- Keep the material name the same, because other scenes link to it by name.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
