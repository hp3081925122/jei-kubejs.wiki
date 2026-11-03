**English** | [中文](JEI-Textures-zh)

# JEI Textures

JEI ships its own GUI textures inside its jar. Every pack that uses this mod already has JEI installed, so you can draw these textures with [`texture`](Drawing#textures), [`progress`](Drawing#progress-bars) or `ctx.texture` and skip making your own.

## How to use one

Each texture is a separate small PNG. Pass the whole image: `u, v = 0, 0`, and the image size as both the drawn size and the texture size.

```js
// texture(x, y, path, u, v, w, h, texW, texH)
cat.texture(40, 20, 'jei:textures/jei/atlas/gui/icons/info.png', 0, 0, 16, 16, 16, 16)
```

The path is `jei:textures/jei/atlas/gui/` plus the file name in the tables below. Always pass `texW, texH`: these files are not 256 x 256, so the default would draw the wrong area.

These textures are drawn at their original size. Some JEI backgrounds are stretched by JEI itself with nine-slice scaling, but `texture` does not stretch, so a 64 x 64 background stays 64 x 64.

## Same path on 1.20.1 and 1.21.1

Use these if your script must run on both versions.

### Recipe parts

| File | Size | What it is |
|---|---|---|
| `slot.png` | 18 x 18 | Standard item slot |
| `output_slot.png` | 26 x 26 | Large output slot |
| `recipe_arrow.png` | 22 x 16 | Recipe arrow, empty (grey) |
| `recipe_arrow_filled.png` | 22 x 16 | Recipe arrow, filled (white). Good for `progress(..., 'left')`. |
| `recipe_plus_sign.png` | 13 x 13 | Plus sign |
| `icons/flame.png` | 14 x 14 | Lit flame. Good for `progress(..., 'bottom')`. |
| `icons/flame_empty.png` | 14 x 14 | Unlit flame |

`arrow`, `flame` and `plus` already draw these for you. Use the files directly when you need your own animation speed or direction.

### Brewing stand parts

| File | Size | What it is |
|---|---|---|
| `brewing_stand_background.png` | 64 x 60 | Brewing stand background with bottle outlines |
| `brewing_stand_arrow.png` | 7 x 27 | Downward progress arrow. Use `progress(..., 'top')`. |
| `brewing_stand_bubbles.png` | 11 x 28 | Rising bubbles. Use `progress(..., 'bottom')`. |
| `brewing_stand_blaze_heat.png` | 18 x 4 | Blaze powder fuel bar. Use `progress(..., 'left')`. |

### Small icons

| File | Size | What it is |
|---|---|---|
| `icons/info.png` | 16 x 16 | "i" information icon |
| `icons/tag_badge.png` | 9 x 9 | The `#` badge JEI shows on tag slots |
| `icons/list_badge.png` | 9 x 9 | Three horizontal lines (list) badge |
| `icons/recipe_transfer.png` | 7 x 7 | Small white `+`, used on JEI's recipe transfer button |
| `icons/recipe_bookmark.png` | 9 x 9 | White bookmark ribbon |
| `icons/bookmark_button_enabled.png` / `_disabled.png` | 16 x 16 | Bookmark button |
| `icons/history_button_enabled.png` / `_disabled.png` | 16 x 16 | History button |
| `icons/config_button.png` | 16 x 16 | Wrench (JEI config) |
| `icons/config_button_cheat.png` | 16 x 16 | Red wrench (cheat mode) |
| `icons/craftable_first.png`, `icons/bookmarks_first.png` | 16 x 16 | Sort-order icons. Very dark grey, made for a light button, hard to see on a dark background |
| `tab_selected.png` / `tab_unselected.png` | 24 x 24 | Category tab |

### Example: a brewing-style page using only JEI textures

```js
event.create('mypack:distill', cat => cat
  .title(Text.of('Distilling'))
  .icon('minecraft:brewing_stand')
  .size(64, 60)
  .texture(0, 0, 'jei:textures/jei/atlas/gui/brewing_stand_background.png', 0, 0, 64, 60, 64, 60)
  .progress(8, 0, 'jei:textures/jei/atlas/gui/brewing_stand_bubbles.png', 0, 0, 11, 28, 11, 28, 40, 'bottom')
  .progress(42, 2, 'jei:textures/jei/atlas/gui/brewing_stand_arrow.png', 0, 0, 7, 27, 7, 27, 400, 'top')
  .inputSlot('top', 24, 3)
  .inputSlot('bottle', 1, 36)
  .renderSlot('result', 47, 36)
  .catalyst('minecraft:brewing_stand'))
```

The background already has three bottle outlines along the bottom. Slot frames are drawn on top of it, so check the slot positions in game and adjust them if the frames and outlines do not line up.

## Different names on each version

On 1.21.1 these files have a `_v2` suffix, and on 1.20.1 they do not. A script that uses them works on only one version unless you pick the path per version.

| 1.20.1 | 1.21.1 | Size |
|---|---|---|
| `gui_background.png` | `gui_background_v2.png` | 64 x 64 |
| `single_recipe_background.png` | `single_recipe_background_v2.png` | 64 x 64 |
| `recipe_preview_background.png` | `recipe_preview_background_v2.png` | 64 x 64 |
| `button_enabled.png`, `button_disabled.png`, `button_highlight.png`, `button_pressed.png` | same names with `_v2` | 20 x 20 |
| `catalyst_tab.png` | `catalyst_tab_v2.png` | 28 x 28 |
| `recipe_catalyst_slot_background.png` | `recipe_catalyst_slot_background_v2.png` | 18 x 18 |
| `scrollbar_background.png` | `scrollbar_background_v2.png` | 14 x 50 |
| `scrollbar_marker.png` | `scrollbar_marker_v2.png` | 12 x 15 |
| `search_background.png` | `search_background_v2.png` | 20 x 20 |
| `icons/arrow_next.png`, `icons/arrow_previous.png` | `icons/arrow_next_v2.png`, `icons/arrow_previous_v2.png` | 9 x 9 → 9 x 7 |
| `icons/shapeless_icon.png` | `icons/shapeless_icon_v2.png` | 36 x 36 → 32 x 32 |

This list was taken from the JEI files this mod builds against (CurseForge file 8778011 for 1.20.1, 8792638 for 1.21.1). A later JEI update can rename files. If a texture shows as a purple and black checkerboard, the path no longer exists.

## Vanilla textures

Vanilla GUI textures work the same way, but their paths changed between versions. On 1.20.1 GUI parts live inside sheets such as `minecraft:textures/gui/container/furnace.png` (256 x 256). On 1.20.2 and later many were split into single files under `minecraft:textures/gui/sprites/...`, which do not exist on 1.20.1. Prefer the JEI textures above for scripts that must run on both versions.

## Looking at the files

Open the JEI jar with any zip tool and browse `assets/jei/textures/jei/atlas/gui/`.
