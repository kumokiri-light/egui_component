# card

把相关内容放在一起的面板。

```ecml
<layout item_spacing.y="16.0">
    <!-- In a vertical parent a card spans the width. Its children stack top-down;
         nest a layout for spacing or another direction. -->
    <card size="sm">
        <layout item_spacing.y="8.0">
            <text font_weight="semi_bold">size = sm</text>
            <text size="sm" color="$theme.colors.fg.subtle">The theme sets the padding, corner radius, background and border.</text>
        </layout>
    </card>
    <!-- In a row a card fits its content; :size picks the size from state. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <card :size="enabled ? 'lg' : 'sm'">
            <text>:size follows the switch</text>
        </card>
        <switch size="sm" e-model="enabled" aria_label="Large card" />
    </layout>
</layout>
```

## 用法

`card` 用 Rust `card` 组件的主题边框包住子元素：内边距、圆角、背景和描边都由主题决定。`size` 可以是 `sm`、`md`（默认）或 `lg`，加冒号时也可以写表达式，例如 `:size="enabled ? 'lg' : 'sm'"`。

`card` 把子元素从上到下排列；需要间距或其他方向时，在里面嵌套 `layout`。与块级元素类似，`card` 在纵向父布局中占满可用宽度，在横向行里则贴合内容。带 `id` 的 `card` 会把 `response` 交给 Rust 侧的 `View::response`，其 `rect` 覆盖整个卡片。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `size` | `sm`、`md`、`lg` | `md` | 内边距和圆角的预设。 |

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


