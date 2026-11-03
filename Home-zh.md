[English](Home) | **中文**

# JEI KubeJS

JEI KubeJS 让你用 KubeJS 客户端脚本新建 JEI 配方分类：页面布局、槽位、箭头和火焰、贴图、文字、悬停提示、滚动区、催化剂，以及容器界面上的点击区。不用写 Java。

| Minecraft | 加载器 | 依赖 |
|---|---|---|
| 1.21.1 | NeoForge 21.1+ | JEI 19.x、KubeJS 2101、Rhino |
| 1.20.1 | Forge 47+ | JEI 15.x、KubeJS 2001、Rhino、Architectury |

两个版本的脚本写法完全相同，本 Wiki 的每一页都同时适用于两个版本。

## 目录

- [快速上手](Getting-Started-zh)：安装、第一个分类、重载
- [分类](Categories-zh)：尺寸、图标、槽位、催化剂、点击区
- [绘制元素](Drawing-zh)：箭头、火焰、贴图、进度条、文字、提示、滚动区
- [配方](Recipes-zh)：手动添加配方，以及把一整个配方类型转成 JEI 页面
- [回调](Callbacks-zh)：`onDraw`、`onTooltip` 和 `ctx` 对象
- [JEI 自带材质](JEI-Textures-zh)：JEI 里现成的贴图，可以直接用，不用自己画
- [排错](Troubleshooting-zh)：日志信息、常见错误、版本差异

## 完整示例

[`examples/all_features.js`](https://github.com/hp3081925122/jei-kubejs/blob/main/examples/all_features.js) 用到了全部功能，复制到 `kubejs/client_scripts/` 就能看效果。
