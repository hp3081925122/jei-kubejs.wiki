[English](Home) | **中文**

# JEI KubeJS

JEI KubeJS 让你用 KubeJS 客户端脚本创建自己的 JEI 配方分类：页面布局、槽位、流体槽、箭头和火焰、贴图、文字、提示、滚动区、催化剂，以及容器界面上的点击区，不用写 Java。

两个版本有少数地方写法不同（主要是多人游戏里读取配方 JSON），所以各有一套页面，选你的版本：

| Minecraft | 加载器 | 前置 | 服务端 |
|---|---|---|---|
| [1.21.1](1.21.1-Getting-Started-zh) | NeoForge 21.1+ | JEI 19.x、KubeJS 2101、Rhino | 不用装 |
| [1.20.1](1.20.1-Getting-Started-zh) | Forge 47+ | JEI 15.x、KubeJS 2001、Rhino、Architectury | 可选，只有多人游戏要用 `recipe.json()` 时才装 |

## 1.21.1 NeoForge

- [快速上手](1.21.1-Getting-Started-zh)：安装、第一个分类、重载
- [分类](1.21.1-Categories-zh)：尺寸、图标、槽位、流体槽、催化剂、点击区
- [绘制元素](1.21.1-Drawing-zh)：箭头、火焰、贴图、进度条、文字、提示、滚动区
- [配方](1.21.1-Recipes-zh)：手动添加、转换配方类型、复制 JEI 分类、读取配方 JSON
- [回调](1.21.1-Callbacks-zh)：`onDraw`、`onTooltip` 和 `ctx` 对象
- [JEI 自带材质](1.21.1-JEI-Textures-zh)：JEI 里现成的贴图
- [排错](1.21.1-Troubleshooting-zh)：日志信息、常见错误、从另一个版本移植

完整示例：[`examples/all_features.js`](https://github.com/hp3081925122/jei-kubejs/blob/main/examples/all_features.js)

## 1.20.1 Forge

- [快速上手](1.20.1-Getting-Started-zh)：安装、第一个分类、重载
- [分类](1.20.1-Categories-zh)：尺寸、图标、槽位、流体槽、催化剂、点击区
- [绘制元素](1.20.1-Drawing-zh)：箭头、火焰、贴图、进度条、文字、提示、滚动区
- [配方](1.20.1-Recipes-zh)：手动添加、转换配方类型、复制 JEI 分类、读取配方 JSON
- [回调](1.20.1-Callbacks-zh)：`onDraw`、`onTooltip` 和 `ctx` 对象
- [JEI 自带材质](1.20.1-JEI-Textures-zh)：JEI 里现成的贴图
- [排错](1.20.1-Troubleshooting-zh)：日志信息、常见错误、从另一个版本移植

完整示例：[`examples/all_features.js`](https://github.com/hp3081925122/jei-kubejs/blob/1201forge/examples/all_features.js)
