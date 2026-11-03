[English](Drawing) | **中文**

# 绘制元素

下面的方法都在 `event.create(...)` 里对 `cat` 调用。坐标单位是像素，从分类左上角算起。元素按添加顺序绘制。

## JEI 自带图形

| 方法 | 尺寸 | 画什么 |
|---|---|---|
| `arrow(x, y)` | 24 x 17 | JEI 配方箭头（空） |
| `arrow(x, y, ticks)` | 24 x 17 | 动画箭头，每 `ticks` 刻填满一次（20 刻 = 1 秒） |
| `flame(x, y)` | 14 x 14 | 满火焰 |
| `flame(x, y, ticks)` | 14 x 14 | 燃烧动画，每 `ticks` 刻烧完一次 |
| `plus(x, y)` | 13 x 13 | 加号 |

## 贴图

```js
cat.texture(x, y, texture, u, v, w, h)
cat.texture(x, y, texture, u, v, w, h, texW, texH)
```

把贴图文件里 `(u, v, w, h)` 这一块画到 `(x, y)`。

- `texture` 是资源路径，例如 `'minecraft:textures/gui/container/furnace.png'` 或 `'kubejs:textures/gui/altar.png'`。自己画的贴图放在 `kubejs/assets/kubejs/textures/...`。
- `texW, texH` 是整张图片的尺寸，默认 `256 x 256`，原版大部分 GUI 贴图都是这个尺寸。单独的小图要写真实尺寸，比如 `16, 16`。
- JEI 自带了很多现成的贴图（槽位、箭头、按钮、酿造台部件），见 [JEI 自带材质](JEI-Textures-zh)。

## 进度条

```js
cat.progress(x, y, texture, u, v, w, h, ticks)
cat.progress(x, y, texture, u, v, w, h, ticks, from)
cat.progress(x, y, texture, u, v, w, h, texW, texH, ticks, from)
```

参数和 `texture` 一样，区别是图片会逐渐显示出来，每 `ticks` 刻循环一次。

`from` 是从哪一侧开始填充：`'left'`（默认）、`'right'`、`'top'`、`'bottom'`。

```js
// JEI 的酿造台气泡，每 3 秒往上冒一次（1.20.1 和 1.21.1 路径相同）
cat.progress(52, 20, 'jei:textures/jei/atlas/gui/brewing_stand_bubbles.png', 0, 0, 11, 28, 11, 28, 60, 'bottom')
```

## 文字

| 方法 | 作用 |
|---|---|
| `label(x, y, text[, color[, shadow]])` | 固定文字，每条配方都一样 |
| `text(name, x, y[, color[, shadow]])` | 文字位，每条配方用 `r.text(name, '...')` 填内容 |

- `color` 写 `0xRRGGBB`，例如 `0x7F3FBF`。默认是 JEI 的深灰色 `0x404040`。要半透明就写成 `0x80RRGGBB`。
- `shadow` 是 `true` 或 `false`（默认 `false`）。
- 文字不会自动裁剪，太长会画到分类外面。请写短一些，或者改用 `scrollText`。

## 悬停提示

| 方法 | 作用 |
|---|---|
| `tooltip(x, y, w, h, ...lines)` | 固定提示，鼠标移到这个矩形里时显示 |
| `tooltipArea(name, x, y, w, h)` | 提示区，每条配方用 `r.tooltip(name, ...lines)` 填内容 |

```js
cat.tooltip(70, 18, 24, 17, Text.of('仪式进行中'), Text.gray('需要站在祭坛上'))
```

提示内容要跟着鼠标位置或配方数据变化时，用 [`onTooltip`](Callbacks-zh)。

## 滚动区

两种滚动区都用 JEI 原生滚动条，滚轮和拖动的用法和 JEI 其他页面一样。

### 滚动文字

```js
cat.scrollText('desc', 26, 2, 132, 36)       // 写在分类里
r.scrollText('desc', '第一行', '第二行', ...)  // 写在每条配方里
```

文字按宽度自动换行，超出高度时才出现滚动条。

### 滚动面板

```js
cat.scrollPanel(x, y, w, h, contentHeight, ctx => {
  ctx.text(0, 0, Text.of('画在面板里'))
})
```

- `contentHeight` 是你要画的内容的总高度，大于 `h` 时面板可以滚动。
- 回调里的坐标相对于内容左上角，不是相对于分类。
- 回调拿到的 `ctx` 和 [`onDraw`](Callbacks-zh) 的一样。
- 面板里用 `ctx.item(...)` 画的物品只能看，不能点击查询。需要查询的物品请放进槽位。
