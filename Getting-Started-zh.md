[English](Getting-Started) | **中文**

# 快速上手

## 安装

1. 按你的版本装好 JEI、KubeJS 和它们的前置（见[首页](Home-zh)）。
2. 把 JEI KubeJS 的 jar 放进 `mods/`。
3. 本模组只在客户端运行，服务端不用装。

## 脚本放哪里

脚本放在 `kubejs/client_scripts/`。两个事件（`registerCategories` 和 `registerRecipes`）都是客户端事件，写在 `server_scripts` 或 `startup_scripts` 里不会生效。

## 第一个分类

```js
// kubejs/client_scripts/altar.js
JEIKubeJSEvents.registerCategories(event => {
  event.create('mypack:altar', cat => cat
    .title(Text.of('祭坛'))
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

进入世界后，鼠标指着钻石按 **R**，或指着附魔台按 **U**，就能打开"祭坛"页面。

两个事件的分工：

- `registerCategories` 定义页面长什么样。每个分类有一个 id（`mypack:altar`）、一个尺寸和若干个有名字的槽位。
- `registerRecipes` 往页面里填内容。每条配方写明属于哪个分类，再按槽位名字放物品。
- 坐标单位是像素，从分类的左上角算起。

## 改完脚本怎么重载

1. 按 **F3+T** 重新加载客户端脚本。
2. 执行 **`/reload`**（或重新进入世界），让 JEI 重建页面。

单人存档里只执行 `/kubejs reload client_scripts` 不会让 JEI 重建，请用上面两步。

## 下一步

- [分类](Categories-zh)：分类的全部选项
- [配方](Recipes-zh)：把现有的配方类型（比如数据包加的配方）转成 JEI 页面
