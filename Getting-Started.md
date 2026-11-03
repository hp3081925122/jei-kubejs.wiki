**English** | [中文](Getting-Started-zh)

# Getting Started

## Install

1. Install JEI, KubeJS and their dependencies for your version (see [Home](Home)).
2. Put the JEI KubeJS jar in `mods/`.
3. The mod only runs on the client. A server does not need it.

## Where scripts go

Put scripts in `kubejs/client_scripts/`. Both events (`registerCategories` and `registerRecipes`) are client events and do nothing in `server_scripts` or `startup_scripts`.

## Your first category

```js
// kubejs/client_scripts/altar.js
JEIKubeJSEvents.registerCategories(event => {
  event.create('mypack:altar', cat => cat
    .title(Text.of('Altar'))
    .icon('minecraft:enchanting_table')
    .size(120, 40)
    .inputSlot('in', 10, 12)
    .outputSlot('out', 95, 12)
    .arrow(50, 12, 100)
    .catalyst('minecraft:enchanting_table'))
})

JEIKubeJSEvents.registerRecipes(event => {
  event.add('mypack:altar', r => r
    .slot('in', 'minecraft:diamond')
    .stack('out', '2x minecraft:nether_star'))
})
```

Enter a world, hover a diamond and press **R**, or hover an enchanting table and press **U**. The "Altar" page opens.

How it fits together:

- `registerCategories` defines what a page looks like. Each category has an id (`mypack:altar`), a size and named slots.
- `registerRecipes` fills pages with content. Each recipe names its category and puts items into slots by name.
- Coordinates are in pixels from the top-left corner of the category.

## Reloading after an edit

1. Press **F3+T** to reload client scripts.
2. Run **`/reload`** (or rejoin the world) so JEI rebuilds its pages.

In single player, `/kubejs reload client_scripts` alone does not rebuild JEI. Use the two steps above.

## Next

- [Categories](Categories) for every category option
- [Recipes](Recipes) to turn an existing recipe type (for example one added by a datapack) into a JEI page
