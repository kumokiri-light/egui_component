# drawer

从窗口边缘滑出的面板。

```ecml
<layout item_spacing.y="8.0">
    <text>Name: {{ name }}</text>
    <button variant="outline" @click="open_drawer">Edit profile</button>
    <drawer e-model="drawer_open" side="right" width="360.0" aria_label="Profile">
        <!-- A #header replaces title's standard header, so aria_label names the drawer. -->
        <template #header>
            <text size="heading">Profile</text>
        </template>
        <layout item_spacing.y="8.0">
            <field label="Name"><text_edit e-model="name" /></field>
            <field label="Enabled"><switch e-model="enabled" /></field>
        </layout>
        <template #footer>
            <layout main_dir="right_to_left">
                <button @click="$close">Done</button>
            </layout>
        </template>
    </drawer>
</layout>
```

## 用法

`drawer` 使用 Rust `drawer` 组件从侧边滑入面板，关闭时带动画。

用法和 `dialog` 相同：`e-model` 打开它，每种关闭请求都写入 `false`；用 `title`，或 #`header` 加 `aria_label` 为它命名；子元素是会滚动的 `body`，`<template #footer>` 固定在底部。

`$close`、`close_on_escape`、`close_on_backdrop`、`close_aria_label`、`backdrop_color` 和 `frame`.* 与 `dialog` 相同。

`side` 为 `left` 或 `right`（默认），`width` 设置面板宽度，`animation_duration` 设置滑动时长（秒，`0.0` 表示不要动画）。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | 文字，可插值 | 无 | 绘制标准标题栏，并作为屏幕阅读器读出的名称。 |
| `aria_label` | 文字，可插值 | 无 | 用 `<template #header>` 替换标题时，屏幕阅读器读出的名称。 |
| `close_aria_label` | 文字 | `Close` | 关闭按钮给屏幕阅读器读出的名称。 |
| `close_on_escape` | `bool` | `true` | 按 Escape 关闭。 |
| `close_on_backdrop` | `bool` | `true` | 点击遮罩关闭。 |
| `backdrop_color` | `$theme` 颜色 | 半透明黑色 | 盖在后方页面上的颜色。 |
| `side` | `left`、`right` | `right` | 从哪一侧滑入。 |
| `width` | 长度（`f32`） | `320.0` | 面板宽度。 |
| `animation_duration` | 秒（`f32`） | `0.2` | 滑动所用时间；`0.0` 关闭动画。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `bool` | 是否打开；每次请求关闭都会写入 `false`。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `frame.fill` | `$theme` 颜色 |
| `frame.stroke.width` | 长度（`f32`） |
| `frame.stroke.color` | `$theme` 颜色 |
| `frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |


