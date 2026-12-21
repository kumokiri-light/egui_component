# badge

表示状态或数量的小标签。支持变体、颜色、图标和加载状态。

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge>Solid</badge>
        <badge variant="surface">Surface</badge>
        <badge variant="outline">Outline</badge>
    </layout>
    <!-- color takes a color scale; the text supports interpolation. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge color="$theme.colors.green" :icon_left="circle_check">Done</badge>
        <badge variant="surface" color="$theme.colors.red">{{ count }} errors</badge>
        <badge variant="outline" color="$theme.colors.orange" :icon_right="list_checks">Review</badge>
    </layout>
    <!-- An icon-only badge needs aria_label. loading shows a spinner on spinner_side. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge variant="surface" :icon_left="heart" aria_label="Favorite" />
        <badge variant="outline" :loading="enabled">Syncing</badge>
        <badge variant="outline" :loading="enabled" spinner_side="end">Uploading</badge>
        <badge variant="surface" font.weight="regular" corner_radius="4">Custom style</badge>
    </layout>
    <!-- @click makes a badge a button that Tab reaches. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge variant="outline" @click="increment">Clicked {{ count }} times</badge>
    </layout>
</layout>
```

## 用法

`badge` 使用 Rust `badge` 组件绘制一个小的圆角标签，文字就是标签的内容，支持插值。徽章默认只用来显示信息；写了 `@click` 时，它和 avatar 一样变成按钮，Tab 能停在它上面，读屏器也读作按钮。

`variant` 为 `solid`、`surface` 或 `outline`（默认 `solid`），`color` 接受颜色色阶，例如 `$theme.colors.green`（默认 `primary`）。`:icon_left` 和 `:icon_right` 接受用 `.bind` 注册的图标，或在两个图标之间选择的 `cond ? a : b`；只有图标的徽章必须写 `aria_label`。

`loading` 会在徽章里显示加载动画，默认在开头，写 `spinner_side="end"` 时在末尾。`aria_label` 会替代文字作为读屏器读出的名称，支持插值。`variant`、`color`、`loading`、`spinner_side` 和 `aria_label` 也可以加冒号写成表达式，见[动态样式](dynamic-styling.md)。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `variant` | `solid`、`surface`、`outline` | `solid` | 外观预设。 |
| `color` | 色阶，例如 `$theme.colors.green` | `primary` | 上色。 |
| `icon_left` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 无 | 文字前的图标。 |
| `icon_right` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 无 | 文字后的图标。 |
| `loading` | `bool` | `false` | 显示转圈。 |
| `spinner_side` | `start`、`end` | `start` | 加载转圈替换哪一侧的图标。 |
| `aria_label` | 文字，可插值 | badge 文字 | 代替文字给屏幕阅读器读出的名称；只显示图标时必须设置。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@click` | 被点击；有它时 badge 成为 Tab 能聚焦的按钮。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `min_height` | 长度（`f32`） |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `font.family` | 文字，支持插值，比如字体名 |
| `font.size` | 长度（`f32`） |
| `font.weight` | 字重，例如 `medium` |
| `icon_size` | 长度（`f32`） |
| `icon_spacing` | 长度（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `palette.fill` | `$theme` 颜色 |
| `palette.text_color` | `$theme` 颜色 |
| `palette.stroke.width` | 长度（`f32`） |
| `palette.stroke.color` | `$theme` 颜色 |


