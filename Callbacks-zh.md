[English](Callbacks) | **中文**

# 回调

回调让脚本按自己的逻辑绘制或添加提示，比如一个长度由配方数据决定的魔力条。

```js
event.create('mypack:library', cat => cat
  // ...
  .onDraw(ctx => {
    let mana = ctx.recipe.getData('mana')
    if (mana != null) {
      ctx.fill(4, 24, 18, 3, 0x2040A0)
      ctx.text(4, 28, Text.of(`${mana}`), 0x2040A0)
    }
  })
  .onTooltip(ctx => {
    if (ctx.isHovered(4, 24, 18, 12)) {
      ctx.tooltip(Text.aqua(`魔力：${ctx.recipe.getData('mana')}`))
    }
  }))

// 写在 registerRecipes 里
event.add('mypack:library', r => r.slot('book', 'minecraft:enchanted_book').data('mana', 500))
```

| 回调 | 什么时候调用 |
|---|---|
| `onDraw(ctx => ...)` | 每帧调用，在页面其他元素画完之后 |
| `onTooltip(ctx => ...)` | 鼠标在分类范围内时调用，用 `ctx.tooltip(...)` 加提示行 |
| `scrollPanel(..., ctx => ...)` | 每帧调用，画在面板里（见[绘制元素](Drawing-zh#滚动面板)） |

## `ctx` 对象

坐标相对于分类（在 `scrollPanel` 里相对于面板内容）。

| 成员 | 说明 |
|---|---|
| `ctx.recipe` | 正在绘制的配方。`ctx.recipe.getData(key)` 读取 `r.data(key, value)` 存的值。 |
| `ctx.mouseX`、`ctx.mouseY` | 鼠标位置 |
| `ctx.isHovered(x, y, w, h)` | 鼠标在矩形内时为 `true` |
| `ctx.tick` | 游戏时间（刻），自己做动画用，例如 `ctx.tick % 40` |
| `ctx.text(x, y, text[, color[, shadow]])` | 画文字 |
| `ctx.fill(x, y, w, h, color)` | 画实心矩形。`0xRRGGBB` 为不透明，要半透明写 `0xAARRGGBB`。 |
| `ctx.item(stack, x, y)` | 画物品图标（只能看，不能点击查询） |
| `ctx.texture(tex, x, y, u, v, w, h[, texW, texH])` | 画贴图的一块区域。参数和 [`texture`](Drawing-zh#贴图) 相同，只是贴图写在第一个 |
| `ctx.tooltip(text)` | 加一行提示（只在 `onTooltip` 里有效） |
| `ctx.graphics` | Minecraft 原始的 `GuiGraphics`，用来做上面没有的绘制。在 `onTooltip` 里为 `null`。 |

在 `onTooltip` 里调用绘制方法不会有效果，在 `onDraw` 里调用 `ctx.tooltip` 也不会有效果。

## 性能和报错

- `onDraw` 对每条可见的配方每帧都会调用。不要在里面查注册表或构建大列表，应该在 `registerRecipes` 里算好，用 `r.data(...)` 传进来。
- 回调报错后，这个分类的该回调会被停用，错误只记一次日志，避免刷屏。下次重载（F3+T 后 `/reload`）后恢复。
