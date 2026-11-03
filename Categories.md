**English** | [中文](Categories-zh)

# Categories

A category is one JEI page type, such as "Smelting" or "Altar". Create it inside `registerCategories`:

```js
JEIKubeJSEvents.registerCategories(event => {
  event.create('mypack:altar', cat => cat
    .title(Text.of('Altar'))
    .size(140, 64)
    // ...
  )
})
```

Every method returns `cat`, so calls can be chained. Coordinates are pixels from the category's top-left corner.

## Basic settings

| Method | What it does |
|---|---|
| `title(text)` | Page title. Accepts a string or a `Text` component. Defaults to the category id. |
| `icon(item)` | Icon on the category tab. If omitted, JEI uses the first catalyst. |
| `size(w, h)` | Size in pixels. Default `150 x 60`. |
| `catalyst(item)` | An item that shows this page when you press **U** on it, listed on the left of the page. Call it once per item. |

Keep categories at or below about **176 x 120**. Larger pages may not fit the screen at high GUI scales. Use a [scroll area](Drawing#scroll-areas) for long content.

## Slots

| Method | What it does |
|---|---|
| `inputSlot(name, x, y)` | Input slot (18 x 18). Pressing **U** on its item finds this recipe. |
| `outputSlot(name, x, y)` | Output slot, drawn as JEI's larger 26 x 26 frame. Pressing **R** on its item finds this recipe. |
| `renderSlot(name, x, y)` | Display-only slot. It shows items but takes no part in R/U lookups. |

- `name` is how recipes refer to the slot: `r.slot('in', ...)`.
- `(x, y)` is where the 16 x 16 item is drawn. The frame extends 1 px outward for input and display slots, and 5 px for output slots, so an output slot at `(110, 18)` occupies `105..131 x 13..39`.
- A slot that a recipe leaves empty is drawn as an empty frame.

## Click areas

```js
cat.clickArea('net.minecraft.client.gui.screens.inventory.FurnaceScreen', 8, 4, 30, 10)
```

This adds a clickable rectangle to a container screen. Clicking it opens this category, the same way clicking the arrow in a furnace opens JEI's smelting page.

- The first argument is the full Java class name of the screen. For a modded machine, find it with ProbeJS or in the mod's source.
- `x, y, w, h` are relative to the screen's background texture, not to the category.
- When click areas overlap, JEI uses the one registered first. JEI's own furnace areas cover the arrow and the flame, so pick an empty spot.

## Drawing and callbacks

Arrows, flames, textures, text, tooltips and scroll areas are covered in [Drawing](Drawing). Custom per-frame drawing is in [Callbacks](Callbacks).
