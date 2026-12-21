# segmented_control

在并排的几个选项中选一个。

```ecml
<layout item_spacing.y="12.0">
    <!-- The model takes the value of the chosen choice; labels support interpolation. -->
    <segmented_control e-model="filter">
        <choice value="all">All {{ total }}</choice>
        <choice value="active">Active {{ remaining }}</choice>
        <choice value="completed">Completed {{ done }}</choice>
    </segmented_control>
    <text size="sm" color="$theme.colors.fg.subtle">filter = {{ filter }}</text>
    <!-- :icon shows an icon before the text. A choice with an icon and no text shows
         the icon alone and is named by aria_label. The kinds mix in one group. -->
    <segmented_control e-model="filter" color="$theme.colors.green" animation="bouncy"
                       :disabled="!enabled">
        <choice value="all" :icon="list_checks">All</choice>
        <choice value="active" :icon="circle" aria_label="Active" />
        <choice value="completed" :icon="circle_check" aria_label="Completed" />
    </segmented_control>
</layout>
```

## 用法

`segmented_control` 使用 Rust `segmented_control` 组件，通过 `e-model` 编辑 `String` `model`。每个 `<choice value="...">` 是一个选项：选中它会把它的 `value` 写入 `model`，元素内的文字是选项标签，支持插值。

`value` 不能重复。`choice` 的规则见 `select` 页面：可以用 `e-for` 重复、用 `e-if` 按条件显示，也可以放进 `<template>` 分组。`model` 与所有 `value` 都不匹配时，没有选项被选中。整个分组是一个 Tab 停靠点，方向键移动选择。

`disabled` 和 `:disabled` 可以禁用它。

选项可以带图标。`:icon` 接受用 `.bind` 注册的图标（如 `icon::lucide::HOUSE`），也可以写 `cond ? a : b` 二选一，图标画在文字前面。有图标但没有文字的选项只显示图标，是一个正方形，必须写 `aria_label` 供读屏器朗读；某一帧图标为 `none` 时，它把这个标签当作文字显示。纯图标、图标加文字和纯文字的选项可以放在同一个分组里。有文字的选项以文字为名，不接受 `aria_label`；`select` 的选项不接受图标。

`color` 设置指示块的颜色色阶，如 `$theme.colors.red`（默认 primary）。`animation` 设置指示块滑到新选项的方式：`smooth`、`snappy`（默认）、`bouncy`，或 `none` 直接跳过去。两者都可以加冒号写表达式。选项排在一条底槽上，底槽由下面的 `track_*` 字段设置。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `color` | 色阶，例如 `$theme.colors.red` | `primary` | 指示块的颜色。 |
| `animation` | `smooth`、`snappy`、`bouncy`、`none` | `snappy` | 指示块如何滑到新选项。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `String` | 选中项的 `value`。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `selected.palette.fill` | `$theme` 颜色 |
| `selected.palette.hover_fill` | `$theme` 颜色 |
| `selected.palette.active_fill` | `$theme` 颜色 |
| `selected.palette.text_color` | `$theme` 颜色 |
| `selected.palette.stroke.width` | 长度（`f32`） |
| `selected.palette.stroke.color` | `$theme` 颜色 |
| `selected.metrics.min_height` | 长度（`f32`） |
| `selected.metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `selected.metrics.icon_size` | 长度（`f32`） |
| `selected.metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `selected.metrics.icon_spacing` | 长度（`f32`） |
| `selected.font.family` | 文字，支持插值，比如字体名 |
| `selected.font.size` | 长度（`f32`） |
| `selected.font.weight` | 字重，例如 `medium` |
| `unselected.palette.fill` | `$theme` 颜色 |
| `unselected.palette.hover_fill` | `$theme` 颜色 |
| `unselected.palette.active_fill` | `$theme` 颜色 |
| `unselected.palette.text_color` | `$theme` 颜色 |
| `unselected.palette.stroke.width` | 长度（`f32`） |
| `unselected.palette.stroke.color` | `$theme` 颜色 |
| `unselected.metrics.min_height` | 长度（`f32`） |
| `unselected.metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `unselected.metrics.icon_size` | 长度（`f32`） |
| `unselected.metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `unselected.metrics.icon_spacing` | 长度（`f32`） |
| `unselected.font.family` | 文字，支持插值，比如字体名 |
| `unselected.font.size` | 长度（`f32`） |
| `unselected.font.weight` | 字重，例如 `medium` |
| `track_fill` | `$theme` 颜色 |
| `track_stroke.width` | 长度（`f32`） |
| `track_stroke.color` | `$theme` 颜色 |
| `track_corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `track_inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `item_spacing` | 长度（`f32`） |



## `<choice>` 的属性

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `value` | 文字 | 必填 | 选中时 model 取的值；在同组内唯一。 |
| `icon` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 无 | 文字前的图标；在 `select` 里不可用。 |
| `aria_label` | 文字，可插值 | 无 | 只显示图标的选项给屏幕阅读器读出的名称。 |


