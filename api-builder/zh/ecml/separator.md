# separator

分隔内容的细线。

```ecml
<layout item_spacing.y="12.0">
    <text>Above</text>
    <!-- In a top_down layout the line runs across, the full available width by default. -->
    <separator />
    <text>Between</text>
    <!-- ratio sets the length as a share of the available length, from 0 to 1. -->
    <separator ratio="0.5" />
    <!-- In a row the line runs top to bottom. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <text>Left</text>
        <separator />
        <text>Right</text>
    </layout>
</layout>
```

## 用法

`separator` 使用 Rust `separator` 组件，沿父布局的主轴画一条线：在 `top_down` 布局里是横线，在横向行里是竖线。`ratio` 是 `0.0` 到 `1.0` 之间的 `f32`（默认 `1.0`），按可用长度的比例设置线的长度。`separator` 不接受子元素。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `ratio` | `0.0` 到 `1.0` | `1.0` | 长度占可用空间的比例。 |


