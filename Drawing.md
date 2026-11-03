**English** | [中文](Drawing-zh)

# Drawing

These methods are called on `cat` inside `event.create(...)`. Coordinates are pixels from the category's top-left corner. Elements are drawn in the order you add them.

## JEI built-in shapes

| Method | Size | What it draws |
|---|---|---|
| `arrow(x, y)` | 24 x 17 | JEI's recipe arrow, empty |
| `arrow(x, y, ticks)` | 24 x 17 | Animated arrow that fills once every `ticks` ticks (20 ticks = 1 second) |
| `flame(x, y)` | 14 x 14 | Full flame |
| `flame(x, y, ticks)` | 14 x 14 | Burning flame that empties once every `ticks` ticks |
| `plus(x, y)` | 13 x 13 | Plus sign |

## Textures

```js
cat.texture(x, y, texture, u, v, w, h)
cat.texture(x, y, texture, u, v, w, h, texW, texH)
```

Draws the rectangle `(u, v, w, h)` of a texture file at `(x, y)`.

- `texture` is a resource path such as `'minecraft:textures/gui/container/furnace.png'` or `'kubejs:textures/gui/altar.png'`. Your own textures go in `kubejs/assets/kubejs/textures/...`.
- `texW, texH` is the size of the whole image file. It defaults to `256 x 256`, which is right for most vanilla GUI sheets. For a small single image, pass its real size, for example `16, 16`.
- JEI already ships many ready-made textures (slots, arrows, buttons, brewing stand parts). See [JEI Textures](JEI-Textures).

## Progress bars

```js
cat.progress(x, y, texture, u, v, w, h, ticks)
cat.progress(x, y, texture, u, v, w, h, ticks, from)
cat.progress(x, y, texture, u, v, w, h, texW, texH, ticks, from)
```

Same as `texture`, but the image is revealed gradually and repeats every `ticks` ticks.

`from` is the side the fill starts from: `'left'` (default), `'right'`, `'top'` or `'bottom'`.

```js
// JEI's brewing stand bubbles, rising every 3 seconds (same path on 1.20.1 and 1.21.1)
cat.progress(52, 20, 'jei:textures/jei/atlas/gui/brewing_stand_bubbles.png', 0, 0, 11, 28, 11, 28, 60, 'bottom')
```

## Text

| Method | What it does |
|---|---|
| `label(x, y, text[, color[, shadow]])` | Fixed text, the same on every recipe |
| `text(name, x, y[, color[, shadow]])` | A text slot that each recipe fills with `r.text(name, '...')` |

- `color` is `0xRRGGBB`, for example `0x7F3FBF`. The default is JEI's dark grey `0x404040`. Add an alpha byte (`0x80RRGGBB`) for transparency.
- `shadow` is `true` or `false` (default `false`).
- Text is not clipped. Long text draws outside the category, so keep it short or use `scrollText`.

## Tooltips

| Method | What it does |
|---|---|
| `tooltip(x, y, w, h, ...lines)` | Fixed tooltip shown when the mouse is over the rectangle |
| `tooltipArea(name, x, y, w, h)` | A tooltip area that each recipe fills with `r.tooltip(name, ...lines)` |

```js
cat.tooltip(70, 18, 24, 17, Text.of('Ritual in progress'), Text.gray('Stand on the altar'))
```

For tooltips that depend on the mouse position or on recipe data, use [`onTooltip`](Callbacks).

## Scroll areas

Both use JEI's own scroll bar. Mouse wheel and dragging work as on other JEI pages.

### Scrolling text

```js
cat.scrollText('desc', 26, 2, 132, 36)        // in the category
r.scrollText('desc', 'Line 1', 'Line 2', ...) // in each recipe
```

Lines wrap to the width. A scroll bar appears only when the text is taller than the area.

### Scroll panel

```js
cat.scrollPanel(x, y, w, h, contentHeight, ctx => {
  ctx.text(0, 0, Text.of('Drawn inside the panel'))
})
```

- `contentHeight` is the total height of what you draw. If it is larger than `h`, the panel scrolls.
- Coordinates inside the callback are relative to the top-left of the content, not the category.
- The callback receives the same `ctx` as [`onDraw`](Callbacks).
- Items drawn with `ctx.item(...)` in a panel are display only. Put items players should be able to look up into slots.
