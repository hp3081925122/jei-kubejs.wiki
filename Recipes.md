**English** | [中文](Recipes-zh)

# Recipes

Recipes fill a category's slots, texts and tooltips. Add them inside `registerRecipes`. There are two ways: one recipe at a time with `event.add`, or a whole recipe type at once with `event.fromRecipeType`.

## Adding recipes by hand

```js
JEIKubeJSEvents.registerRecipes(event => {
  event.add('mypack:altar', r => r
    .slot('in', 'minecraft:diamond')
    .slot('fuel', '#minecraft:coals')
    .stack('out', '2x minecraft:nether_star')
    .slotTooltip('out', Text.gold('Rare result'), '50% chance')
    .text('time', 'Takes 30 s')
    .tooltip('info', Text.gray('The altar must stay lit')))
})
```

| Method | What it does |
|---|---|
| `slot(name, ingredient)` | Puts an item or a tag (`'#minecraft:coals'`) into a slot. Tags cycle through their items. Counts are ignored. |
| `stack(name, ...stacks)` | Puts item stacks with counts and data into a slot (`'4x minecraft:diamond'`). Several stacks cycle. Use it for outputs. |
| `text(name, text)` | Fills a `text(...)` element of the category |
| `tooltip(name, ...lines)` | Fills a `tooltipArea(...)` |
| `slotTooltip(name, ...lines)` | Adds lines below the tooltip of the item in a slot, for example chances or conditions. Use this instead of a `tooltipArea` on top of a slot: JEI shows the item's tooltip there, not the area's. |
| `scrollText(name, ...lines)` | Fills a `scrollText(...)` |
| `data(key, value)` | Stores any value for your callbacks: read it with `ctx.recipe.getData(key)` |
| `skip()` | Drops this recipe. Used inside `fromRecipeType`. |

Anything you leave out is not drawn: an unfilled slot shows an empty frame, an unfilled text shows nothing.

The `name` must match a slot or element defined in the category. A wrong name is logged and ignored, and the rest of the recipe still works.

## Converting a whole recipe type

`fromRecipeType` reads every recipe of an existing type and calls your function once per recipe. The type can be vanilla, from another mod, or added by a datapack. This is the way to show a datapack's recipes in JEI without writing them twice.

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

- Argument 1: your category id.
- Argument 2: the recipe type id, for example `'minecraft:smelting'` or `'create:crushing'`. This is the recipe **type**, not a recipe id.
- Argument 3: a function `(recipe, r)`. `recipe` is the existing recipe (read-only). `r` is the new JEI recipe you fill in, with the same methods as in `event.add`.

### What `recipe` provides

| Method | Returns |
|---|---|
| `id()` | The recipe id, for example `minecraft:iron_ingot_from_smelting_raw_iron` |
| `inputs()` | All ingredients, as a list |
| `input(i)` | Ingredient number `i` (starting at 0). Returns an empty ingredient if there is none. |
| `output()` | The result item stack |
| `recipe()` | The original recipe object from vanilla or the mod |

`recipe()` gives you the mod's own fields and methods, such as `getExperience()` or `getCookingTime()` on cooking recipes. Those methods belong to vanilla or to that mod, so their names can differ between Minecraft versions. Check them with ProbeJS before using them on both 1.20.1 and 1.21.1. The five wrapper methods above are the same on both versions.

### Errors

- If the function throws for one recipe, that recipe is skipped and the error is logged. The other recipes are still added.
- A recipe type that does not exist is logged and skipped.
- After each call the log prints how many recipes were found and how many were added (`[JEI KubeJS] 从 <type> 读取 N 条配方，加入分类 <id> 共 M 条`). Log messages are currently in Chinese; see [Troubleshooting](Troubleshooting) for translations.

### Datapack recipes and the server

On 1.20.1 and 1.21.1 the server sends all recipes to the client, so `fromRecipeType` sees datapack recipes and server-side KubeJS recipes too. Minecraft 1.21.2 and later stopped doing this; this mod does not target those versions.
