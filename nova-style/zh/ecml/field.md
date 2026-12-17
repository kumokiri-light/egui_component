# field

标签、控件以及帮助或错误文字。

```ecml
<layout item_spacing.y="8.0">
    <!-- The label names its one control for screen readers; clicking it focuses or toggles the control. -->
    <field label="Name"><text_edit id="field_name" e-model="name" placeholder="Your name" width="220.0" /></field>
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
