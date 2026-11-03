[English](Categories) | **中文**

# 分类

一个分类就是一种 JEI 页面，比如"熔炼"或"祭坛"。在 `registerCategories` 里创建：

```js
JEIKubeJSEvents.registerCategories(event => {
  event.create('mypack:altar', cat => cat
    .title(Text.of('祭坛'))
    .size(140, 64)
    // ...
  )
})
```

每个方法都返回 `cat`，可以链式调用。坐标单位是像素，从分类左上角算起。

## 基本设置

| 方法 | 作用 |
|---|---|
| `title(text)` | 页面标题，可以写字符串或 `Text` 组件。不写时显示分类 id。 |
| `icon(item)` | 分类标签页上的图标。不写时 JEI 用第一个催化剂当图标。 |
| `size(w, h)` | 尺寸（像素），默认 `150 x 60`。 |
| `catalyst(item)` | 催化剂：对这个物品按 **U** 会显示本页面，页面左侧也会列出它。有几个就调用几次。 |

分类尺寸建议不超过 **176 x 120** 左右，否则在较大的 GUI 缩放下可能放不下。内容多时请用[滚动区](Drawing-zh#滚动区)。

## 槽位

| 方法 | 作用 |
|---|---|
| `inputSlot(name, x, y)` | 输入槽（18 x 18）。对里面的物品按 **U** 能查到这条配方。 |
| `outputSlot(name, x, y)` | 输出槽，用 JEI 的 26 x 26 大格子。对里面的物品按 **R** 能查到这条配方。 |
| `renderSlot(name, x, y)` | 只显示的槽位：显示物品，但不参与 R/U 查询。 |

- `name` 是配方里引用槽位用的名字，例如 `r.slot('in', ...)`。
- `(x, y)` 是 16 x 16 物品图标画的位置。输入槽和只显示槽的格子向外多出 1 像素，输出槽多出 5 像素。比如 `(110, 18)` 的输出槽实际占 `105..131 x 13..39`。
- 配方没填的槽位会画成空格子。

## 界面点击区

```js
cat.clickArea('net.minecraft.client.gui.screens.inventory.FurnaceScreen', 8, 4, 30, 10)
```

在某个容器界面上加一块可点击的区域，点击后打开本分类，效果和点熔炉界面里的箭头打开 JEI 熔炼页一样。

- 第一个参数是界面的完整 Java 类名。模组机器的类名可以用 ProbeJS 查，或者看那个模组的源码。
- `x, y, w, h` 相对于界面背景贴图的左上角，不是相对于分类。
- 点击区重叠时，JEI 用先注册的那个。JEI 自己在熔炉的箭头和火焰上已经放了点击区，请选空白的地方。

## 绘制和回调

箭头、火焰、贴图、文字、提示、滚动区见[绘制元素](Drawing-zh)；每帧自定义绘制见[回调](Callbacks-zh)。
