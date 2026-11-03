**English** | [中文](Home-zh)

# JEI KubeJS

JEI KubeJS lets you create your own JEI recipe categories from KubeJS client scripts: page layout, slots, arrows and flames, textures, text, tooltips, scroll areas, catalysts and click areas on container screens. No Java needed.

| Minecraft | Loader | Requires |
|---|---|---|
| 1.21.1 | NeoForge 21.1+ | JEI 19.x, KubeJS 2101, Rhino |
| 1.20.1 | Forge 47+ | JEI 15.x, KubeJS 2001, Rhino, Architectury |

The script API is the same on both versions. Every page of this Wiki applies to both.

## Pages

- [Getting Started](Getting-Started): install, first category, reloading
- [Categories](Categories): size, icon, slots, catalysts, click areas
- [Drawing](Drawing): arrows, flames, textures, progress bars, text, tooltips, scroll areas
- [Recipes](Recipes): adding recipes by hand and converting a whole recipe type
- [Callbacks](Callbacks): `onDraw`, `onTooltip` and the `ctx` object
- [JEI Textures](JEI-Textures): textures that ship with JEI and can be used without drawing your own
- [Troubleshooting](Troubleshooting): log messages, common mistakes, version differences

## Full example

[`examples/all_features.js`](https://github.com/hp3081925122/jei-kubejs/blob/main/examples/all_features.js) uses every feature. Copy it to `kubejs/client_scripts/` to try it.
