# Ash

Soft grey wood ash for Blender and Cycles. Use it for fireplaces, campfires and burnt ground.

This repository has one material, with no models. It uses no images, so it stays sharp however close you get.

![Ash with charcoal in it](images/preview.jpg)

## How to use it

1. Link or append **Ash** from `Ash.blend`.
2. Apply the object's scale. No UV map is needed.

[Ash bed](https://github.com/StoryUniverseStudio/ash-bed) is an adjustable heap of ash that already has everything set up.

### Optional: soot and soft edges

If your model has these point attributes, from 0 to 1, the material responds to them. Without them, it's plain, solid ash.

| Attribute | Shows |
|---|---|
| `soot` | Smoke black |
| `fade` | Breaks the ash up into specks until the ground shows through. 1 is invisible |

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Everything is made in the material.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.2:** `asset.json` now lists every material and its settings. The materials are the same
- **1.0.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.0:** first version
