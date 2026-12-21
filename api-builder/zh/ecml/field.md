# field

标签、控件以及帮助或错误文字。

```ecml
<layout item_spacing.y="8.0">
    <!-- The label names its one control for screen readers; clicking it focuses or toggles the control. -->
    <field label="Name"><text_edit id="field_name" e-model="name" hint_text="Your name" width="220.0" /></field>
    <field label="Enabled"><switch e-model="enabled" /></field>
    <!-- A field names a segmented_control's group too. -->
    <field label="Show">
        <segmented_control e-model="filter">
            <choice value="all">All</choice>
            <choice value="active">Active</choice>
            <choice value="completed">Completed</choice>
        </segmented_control>
    </field>
    <!-- vertical puts the label above; label_style.* takes text's styling attributes. -->
    <field label="Volume: {{ volume_percent }}%" direction="vertical"
           label_style.size="sm" label_style.color="$theme.colors.fg.subtle">
        <slider e-model="volume" min="0.0" max="1.0" width="220.0" />
    </field>
</layout>
```

## 用法

`field` 使用 Rust `field` 组件绘制一个标签和一个控件：`text_edit`、`select`、`slider`、`switch`、`checkbox`、`segmented_control` 或 Rust 控件。

标签像 HTML 的 `label` 一样为读屏器命名控件，点击标签会聚焦控件，或切换 `switch` 和 `checkbox`；放在 `field` 里的 `segmented_control` 整组也会有名称。`label` 必填，支持插值。

`direction` 为 `horizontal`（默认，标签在左）或 `vertical`（标签在上）。`label_width` 设置水平标签的宽度（默认 `120.0`）。

`label_style.size`、`font_weight`、`color`、`underline`、`strikethrough`、`truncate` 和 `font_family` 用 `text` 的取值设置标签样式；`checkbox` 也用 `label_style`.* 设置它的文字。

控件每次都会绘制，所以 `e-if` 要写在 `field` 上，而不是控件上。ECML 没有 `class`：要复用带样式的 `field`，就把它封装成组件。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `validate` | 校验函数名，循环内可写 `alias.name` | 无 | 在 Rust 注册的校验函数，字段显示它返回的错误。 不支持 `:` 写法。 |
| `label` | 文字，可插值 | 必填 | 控件的名称；点击时聚焦控件。 |
| `direction` | `horizontal`、`vertical` | `horizontal` | 标签在左侧还是上方。 |
| `label_width` | 长度（`f32`） | `120.0` | 左侧标签的宽度。 |
| `label_style.size` | 字号，同 `text` | `md` | 标签文字大小。 |
| `label_style.font_weight` | `thin` 到 `black` | 随字号 | 标签字重。 |
| `label_style.color` | `$theme` 颜色 | 文字颜色 | 标签颜色。 |
| `label_style.underline` | `bool` | `false` | 标签下划线。 |
| `label_style.strikethrough` | `bool` | `false` | 标签删除线。 |
| `label_style.truncate` | `bool` | `false` | 标签过长时以省略号结尾。 |
| `label_style.font_family` | 字体名，同 `font::set_default` | 默认字体 | 标签字体。 |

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


