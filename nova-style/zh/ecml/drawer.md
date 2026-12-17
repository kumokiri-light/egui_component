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

## 样式字段

组件 Rust `Style` 的每个字段都是一个属性，属性名就是字段路径，在 `size`、`variant` 和 `color` 构造的预设之上生效。`Stroke` 写成 `.width` 和 `.color`；`corner_radius` 和边距可以写整体，也可以写单个部分（如 `.nw`、`.left`），单个部分优先于整体。

颜色是 `$theme` 颜色，长度为 `f32`，圆角为 `u8`，边距为 `i8`。每个字段也都可以加冒号写表达式。`focus_ring` 交给主题设置。这个标签接受：

```text
frame.inner_margin (.left, .right, .top, .bottom)
frame.outer_margin (.left, .right, .top, .bottom)
frame.fill
frame.stroke.width
frame.stroke.color
frame.corner_radius (.nw, .ne, .sw, .se)
```
