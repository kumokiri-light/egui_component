# select

从控件下方展开的列表中选一个选项。

```ecml
<layout item_spacing.y="12.0">
    <!-- Static choices: the model takes the chosen value, the trigger shows its label. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <select e-model="filter" size="sm" width="180.0">
            <choice value="all">All</choice>
            <choice value="active">Active</choice>
            <choice value="completed">Completed</choice>
        </select>
        <text size="sm" color="$theme.colors.fg.subtle">filter = {{ filter }}</text>
    </layout>
    <!-- e-for repeats a choice per row and :value takes the row's value, like <option v-for>.
         picked_project is an Option<String> model: None shows the placeholder. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <select e-model="picked_project" hint_text="Pick a project" width="240.0" :invalid="!has_picked_project">
            <choice e-for="p in projects" :value="p.name">{{ p.name }} ({{ p.open }} open)</choice>
        </select>
        <button size="sm" variant="ghost" :disabled="!has_picked_project" @click="clear_picked_project">Clear</button>
    </layout>
</layout>
```

## 用法

`select` 使用 Rust `select` 组件，通过 `e-model` 编辑 `String` 或 `Option<String>` `model`。选项和 `segmented_control` 一样写成 `<choice>`：`value` 是选中时写入的值，文字是标签。

`choice` 可以像 `Vue` 的 `<option v-for>` 一样用 `e-for` 重复，并用 `:value` 取这一行的值；也可以用 `e-if` 按条件显示，或放进 `<template>` 分组。触发器显示选中项的标签；`model` 与所有选项都不匹配或为 `None` 时，显示 `hint_text`。

`size`、`color`、`width` 和 `popup_max_height` 设置样式，`disabled` 和 `invalid` 设置状态，`aria_label` 为它提供读屏器读出的名称。常量 `value` 重复会在加载时报错；循环产生的重复在绘制时报告，只保留第一个。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | 尺寸预设。 |
| `color` | 色阶，例如 `$theme.colors.green` | `primary` | 上色。 |
| `width` | 长度（`f32`） | 按内容决定 | 固定宽度。 |
| `popup_max_height` | 长度（`f32`） | `200.0` | 超过这个高度时弹出层滚动。 |
| `hint_text` | 文字，可插值 | 无 | 没有内容时显示。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `invalid` | `bool` | `false` | 画出无效边框，并告诉屏幕阅读器值无效。 |
| `aria_label` | 文字，可插值 | 无 | 屏幕阅读器读出的名称；不会画出来。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `String` 或 `Option<String>` | 选中项的 `value`。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `min_height` | 长度（`f32`） |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `font.family` | 文字，支持插值，比如字体名 |
| `font.size` | 长度（`f32`） |
| `font.weight` | 字重，例如 `medium` |
| `icon_size` | 长度（`f32`） |
| `icon_spacing` | 长度（`f32`） |
| `palette.fill` | `$theme` 颜色 |
| `palette.hover_fill` | `$theme` 颜色 |
| `palette.focus_fill` | `$theme` 颜色 |
| `palette.text_color` | `$theme` 颜色 |
| `palette.hint_text_color` | `$theme` 颜色 |
| `palette.stroke.width` | 长度（`f32`） |
| `palette.stroke.color` | `$theme` 颜色 |
| `palette.hover_stroke.width` | 长度（`f32`） |
| `palette.hover_stroke.color` | `$theme` 颜色 |
| `palette.focus_stroke.width` | 长度（`f32`） |
| `palette.focus_stroke.color` | `$theme` 颜色 |
| `palette.invalid_stroke.width` | 长度（`f32`） |
| `palette.invalid_stroke.color` | `$theme` 颜色 |
| `arrow_icon_size` | 长度（`f32`） |
| `arrow_icon_color` | `$theme` 颜色 |
| `popup_gap` | 长度（`f32`） |
| `popup_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `popup_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `popup_frame.fill` | `$theme` 颜色 |
| `popup_frame.stroke.width` | 长度（`f32`） |
| `popup_frame.stroke.color` | `$theme` 颜色 |
| `popup_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `item_hover_fill` | `$theme` 颜色 |
| `item_corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |



## `<choice>` 的属性

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `value` | 文字 | 必填 | 选中时 model 取的值；在同组内唯一。 |
| `icon` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 无 | 文字前的图标；在 `select` 里不可用。 |
| `aria_label` | 文字，可插值 | 无 | 只显示图标的选项给屏幕阅读器读出的名称。 |


