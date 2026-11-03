[English](Recipes) | **中文**

# 配方

配方负责往分类的槽位、文字、提示里填内容，写在 `registerRecipes` 里。有两种写法：用 `event.add` 一条一条加，或者用 `event.fromRecipeType` 一次把整个配方类型转过来。

## 手动添加配方

```js
JEIKubeJSEvents.registerRecipes(event => {
  event.add('mypack:altar', r => r
    .slot('in', 'minecraft:diamond')
    .slot('fuel', '#minecraft:coals')
    .stack('out', '2x minecraft:nether_star')
    .slotTooltip('out', Text.gold('稀有产物'), '成功率 50%')
    .text('time', '需要 30 秒')
    .tooltip('info', Text.gray('祭坛必须保持点燃')))
})
```

| 方法 | 作用 |
|---|---|
| `slot(name, ingredient)` | 往槽位里放物品或标签（`'#minecraft:coals'`）。标签会在里面的物品之间轮换显示。不显示数量。 |
| `stack(name, ...stacks)` | 往槽位里放带数量和数据的物品（`'4x minecraft:diamond'`），传多个会轮换。适合输出槽。 |
| `text(name, text)` | 填分类里的 `text(...)` |
| `tooltip(name, ...lines)` | 填分类里的 `tooltipArea(...)` |
| `slotTooltip(name, ...lines)` | 在槽位里物品自己的提示下面追加几行，例如概率或条件。不要在槽位上叠一个 `tooltipArea` 来做这件事：鼠标在槽位上时 JEI 显示的是物品提示，不是提示区。 |
| `scrollText(name, ...lines)` | 填分类里的 `scrollText(...)` |
| `data(key, value)` | 存任意数据给回调用，回调里用 `ctx.recipe.getData(key)` 读取 |
| `skip()` | 丢掉这条配方，在 `fromRecipeType` 里用 |

没填的内容不会画出来：没填的槽位显示空格子，没填的文字什么都不显示。

`name` 必须是分类里定义过的槽位或元素名。写错的名字会在日志里报错并被忽略，这条配方的其他内容照常生效。

## 把整个配方类型转成 JEI 页面

`fromRecipeType` 会读取某个现有配方类型的全部配方，每条调用一次你的函数。配方类型可以是原版的、其他模组的，也可以是数据包加的。想把数据包里的配方显示到 JEI，又不想再手写一遍，就用这个。

```js
event.fromRecipeType('mypack:smelting_copy', 'minecraft:smelting', (recipe, r) => {
  if (recipe.output().isEmpty()) {
    r.skip()
    return
  }
  r.slot('in', recipe.input(0))
   .stack('out', recipe.output())
   .text('xp', `${Number(recipe.recipe().getExperience()).toFixed(1)} XP`)
})
```

- 第 1 个参数：你的分类 id。
- 第 2 个参数：配方**类型** id，例如 `'minecraft:smelting'` 或 `'create:crushing'`。不是某条配方的 id。
- 第 3 个参数：函数 `(recipe, r)`。`recipe` 是现有的配方（只读），`r` 是要填写的新 JEI 配方，方法和 `event.add` 里的一样。

### `recipe` 能拿到什么

| 方法 | 返回 |
|---|---|
| `id()` | 配方 id，例如 `minecraft:iron_ingot_from_smelting_raw_iron` |
| `inputs()` | 全部材料（列表） |
| `input(i)` | 第 `i` 个材料（从 0 开始），没有时返回空材料 |
| `output()` | 产物（带数量） |
| `recipe()` | 原版或模组的原始配方对象 |

`recipe()` 能拿到模组自己的字段和方法，比如熔炼类配方的 `getExperience()`、`getCookingTime()`。这些方法属于原版或那个模组，不同 MC 版本的方法名可能不同，两个版本都要用的话请先用 ProbeJS 分别确认。上面这 5 个方法在两个版本里完全相同。

### 出错时

- 函数处理某条配方时报错，只跳过这一条并记日志，其他配方照常添加。
- 配方类型不存在时，记日志并跳过。
- 每次调用后日志会输出 `[JEI KubeJS] 从 <类型> 读取 N 条配方，加入分类 <id> 共 M 条`，可以看到找到多少条、实际加了多少条。

### 数据包配方和服务端

1.20.1 和 1.21.1 的服务端会把全部配方同步给客户端，所以 `fromRecipeType` 能读到数据包配方和服务端 KubeJS 脚本加的配方。Minecraft 1.21.2 及以后不再同步，本模组也不支持那些版本。
