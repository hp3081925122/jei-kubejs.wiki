[English](JEI-Textures) | **中文**

# JEI 自带材质

JEI 的 jar 里自带一套 GUI 贴图。用本模组的整合包一定装了 JEI，所以可以直接用 [`texture`](Drawing-zh#贴图)、[`progress`](Drawing-zh#进度条) 或 `ctx.texture` 画这些贴图，不用自己画。

## 用法

每个贴图都是一张单独的小 PNG。画整张图时，`u, v` 写 `0, 0`，绘制尺寸和贴图尺寸都写图片的实际大小。

```js
// texture(x, y, 路径, u, v, w, h, texW, texH)
cat.texture(40, 20, 'jei:textures/jei/atlas/gui/icons/info.png', 0, 0, 16, 16, 16, 16)
```

路径是 `jei:textures/jei/atlas/gui/` 加上下表里的文件名。一定要写 `texW, texH`：这些图片都不是 256 x 256，不写的话会按默认值画错区域。

贴图按原始尺寸绘制。JEI 自己会用九宫格把某些背景拉伸，但 `texture` 不会拉伸，64 x 64 的背景画出来就是 64 x 64。

## 1.20.1 和 1.21.1 路径相同的贴图

脚本要在两个版本都能用的话，请用这些。

### 配方部件

| 文件 | 尺寸 | 是什么 |
|---|---|---|
| `slot.png` | 18 x 18 | 普通物品格 |
| `output_slot.png` | 26 x 26 | 大号输出格 |
| `recipe_arrow.png` | 22 x 16 | 配方箭头，空（灰色） |
| `recipe_arrow_filled.png` | 22 x 16 | 配方箭头，满（白色），适合 `progress(..., 'left')` |
| `recipe_plus_sign.png` | 13 x 13 | 加号 |
| `icons/flame.png` | 14 x 14 | 燃烧的火焰，适合 `progress(..., 'bottom')` |
| `icons/flame_empty.png` | 14 x 14 | 熄灭的火焰 |

`arrow`、`flame`、`plus` 画的就是这几张图。需要自定义动画速度或方向时，再直接用文件。

### 酿造台部件

| 文件 | 尺寸 | 是什么 |
|---|---|---|
| `brewing_stand_background.png` | 64 x 60 | 酿造台背景，带三个药瓶轮廓 |
| `brewing_stand_arrow.png` | 7 x 27 | 向下的进度箭头，用 `progress(..., 'top')` |
| `brewing_stand_bubbles.png` | 11 x 28 | 上升的气泡，用 `progress(..., 'bottom')` |
| `brewing_stand_blaze_heat.png` | 18 x 4 | 烈焰粉燃料条，用 `progress(..., 'left')` |

### 小图标

| 文件 | 尺寸 | 是什么 |
|---|---|---|
| `icons/info.png` | 16 x 16 | "i" 信息图标 |
| `icons/tag_badge.png` | 9 x 9 | JEI 在标签槽位上显示的 `#` 角标 |
| `icons/list_badge.png` | 9 x 9 | 三条横线的列表角标 |
| `icons/recipe_transfer.png` | 7 x 7 | 白色小 `+`，JEI 配方转移按钮上用的 |
| `icons/recipe_bookmark.png` | 9 x 9 | 白色书签 |
| `icons/bookmark_button_enabled.png` / `_disabled.png` | 16 x 16 | 书签按钮 |
| `icons/history_button_enabled.png` / `_disabled.png` | 16 x 16 | 历史记录按钮 |
| `icons/config_button.png` | 16 x 16 | 扳手（JEI 设置） |
| `icons/config_button_cheat.png` | 16 x 16 | 红色扳手（作弊模式） |
| `icons/craftable_first.png`、`icons/bookmarks_first.png` | 16 x 16 | 排序图标。颜色是很深的灰色，原本画在浅色按钮上，放在深色背景上几乎看不见 |
| `tab_selected.png` / `tab_unselected.png` | 24 x 24 | 分类标签页 |

### 示例：只用 JEI 贴图做一个酿造风格的页面

```js
event.create('mypack:distill', cat => cat
  .title(Text.of('蒸馏'))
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

背景下方已经画了三个药瓶轮廓，槽位的格子会叠在上面。请进游戏看一下格子和轮廓有没有对齐，没对齐就微调槽位坐标。

## 两个版本文件名不同的贴图

下面这些文件在 1.21.1 带 `_v2` 后缀，1.20.1 没有。脚本用了它们就只能在一个版本里用，除非按版本分别写路径。

| 1.20.1 | 1.21.1 | 尺寸 |
|---|---|---|
| `gui_background.png` | `gui_background_v2.png` | 64 x 64 |
| `single_recipe_background.png` | `single_recipe_background_v2.png` | 64 x 64 |
| `recipe_preview_background.png` | `recipe_preview_background_v2.png` | 64 x 64 |
| `button_enabled.png`、`button_disabled.png`、`button_highlight.png`、`button_pressed.png` | 同名加 `_v2` | 20 x 20 |
| `catalyst_tab.png` | `catalyst_tab_v2.png` | 28 x 28 |
| `recipe_catalyst_slot_background.png` | `recipe_catalyst_slot_background_v2.png` | 18 x 18 |
| `scrollbar_background.png` | `scrollbar_background_v2.png` | 14 x 50 |
| `scrollbar_marker.png` | `scrollbar_marker_v2.png` | 12 x 15 |
| `search_background.png` | `search_background_v2.png` | 20 x 20 |
| `icons/arrow_next.png`、`icons/arrow_previous.png` | `icons/arrow_next_v2.png`、`icons/arrow_previous_v2.png` | 9 x 9 → 9 x 7 |
| `icons/shapeless_icon.png` | `icons/shapeless_icon_v2.png` | 36 x 36 → 32 x 32 |

这份列表来自本模组构建时使用的 JEI 文件（1.20.1 用 CurseForge 文件 8778011，1.21.1 用 8792638）。以后的 JEI 更新可能改名。如果贴图显示成紫黑格子，说明这个路径已经不存在了。

## 原版贴图

原版 GUI 贴图也能这样用，但两个版本的路径不同。1.20.1 的 GUI 部件都在 `minecraft:textures/gui/container/furnace.png` 这类 256 x 256 的整张图里；1.20.2 以后很多部件拆成了 `minecraft:textures/gui/sprites/...` 下的单独文件，这些文件在 1.20.1 里不存在。脚本要两个版本通用的话，优先用上面的 JEI 贴图。

## 自己翻看这些文件

用任意解压工具打开 JEI 的 jar，进入 `assets/jei/textures/jei/atlas/gui/` 就能看到。
