**English** | [中文](Troubleshooting-zh)

# Troubleshooting

## Finding errors

Search the client log (`logs/latest.log`) for `[JEI KubeJS]`. A mistake in a script only skips the broken category, recipe or element. The game does not crash, and everything else still loads.

Log messages are currently in Chinese. The common ones:

| Log message | Meaning |
|---|---|
| `配方指向不存在的分类 <id>，已跳过` | A recipe names a category that was never created. Check the id in `event.add` / `fromRecipeType`. |
| `分类 <id> 没有槽位 '<name>'，已忽略` | The recipe uses a slot name the category does not define |
| `分类 <id> 没有文字 / 提示区域 / 滚动文字区 '<name>'` | `r.text` / `r.tooltip` / `r.scrollText` uses a name not defined with `text` / `tooltipArea` / `scrollText` |
| `配方类型 <type> 不存在，已跳过` | Wrong recipe type id in `fromRecipeType`, or the mod that adds it is missing |
| `处理配方 <id> 时脚本出错，已跳过` | Your `fromRecipeType` function threw for this recipe |
| `从 <type> 读取 N 条配方，加入分类 <id> 共 M 条` | Information: N recipes found, M added |
| `分类 <id> 尺寸 WxH 超过 176x120` | The page may not fit at GUI scale 3 or 4. Consider a scroll area. |
| `分类 <id> 的槽位 '<name>' 在 (x, y) 超出分类范围` | A slot frame sticks out of the category |
| `分类 <id> 的元素 <type> 起点在分类范围外` | An element starts outside the category |
| `分类 <id> 既没有 icon 也没有 catalyst` | The category tab has no icon |
| `分类 <id> 的 onDraw / onTooltip 回调出错，已停用` | Your callback threw. It is off until the next reload. |
| `分类 <id> 的槽位 '<name>' 重复定义` | Two slots share a name. The later one wins. |

## Common problems

**My category does not appear.**
- The script must be in `kubejs/client_scripts/`.
- After editing, press F3+T and then run `/reload`.
- A category with no recipes is hidden by JEI. Check that recipes were added.

**A texture is a purple and black checkerboard.**
The path does not exist on this Minecraft or JEI version. See [JEI Textures](JEI-Textures) for paths that work on both versions.

**A texture shows the wrong part of the image.**
Pass `texW, texH`. Without them the image is assumed to be 256 x 256.

**My click area opens a different page.**
It overlaps a click area that was registered earlier, usually JEI's own. Move it to an empty spot on the screen.

**Text runs outside the page.**
Text is not clipped. Shorten it, make the category wider, or use `scrollText`.

**`recipe.recipe().someMethod()` works on one version but not the other.**
Methods on the original recipe object belong to vanilla or to that mod and can be renamed between Minecraft versions. Check them with ProbeJS on each version.

## Version differences

The script API is identical on 1.20.1 Forge and 1.21.1 NeoForge. The only things that can differ are outside this mod:

- Texture paths of vanilla and JEI (see [JEI Textures](JEI-Textures))
- Methods of vanilla and mod recipe objects returned by `recipe.recipe()`
- Screen class names used in `clickArea`, if a mod renamed them

## Type hints

ProbeJS reads this mod's classes directly, so autocompletion for `cat`, `r`, `recipe` and `ctx` works after you regenerate ProbeJS's types.
