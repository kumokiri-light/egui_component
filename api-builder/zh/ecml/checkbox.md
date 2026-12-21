# checkbox

开关一个选项，可以带标签。

```ecml
<layout item_spacing.y="10.0">
    <checkbox e-model="enabled">Enabled</checkbox>
    <checkbox size="sm" e-model="enabled">Small: enabled = {{ enabled }}</checkbox>
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <checkbox size="lg" e-model="enabled" />
        <text>Large, without a label</text>
    </layout>
    <checkbox disabled="true" e-model="enabled">Disabled</checkbox>
    <!-- indeterminate shows a dash; it does not change the value. -->
    <checkbox e-model="enabled" :indeterminate="!enabled" color="$theme.colors.red">Mixed until checked</checkbox>
</layout>
```

## 用法

`checkbox` 通过 `e-model` 编辑 `bool` `model`，支持 `size`（`sm`、`md`、`lg`）、`color`（色阶，默认 `primary`）、`disabled` 和 `indeterminate`，也都可以加冒号写成表达式。

`indeterminate` 用一条横线表示部分选中，与 HTML 相同：它不改变值，点击会勾选。元素内的文字会作为标签显示，并支持插值；没有文字时只绘制复选框本身。`aria_label` 会替代标签作为读屏器读出的名称，例如用 `todo` 的标题为没有文字的行内复选框命名，见[动态样式](dynamic-styling.md)的示例。

`label_style.size`、`font_weight`、`color`、`underline`、`strikethrough` 和 `font_family` 用 `text` 的取值设置文字样式。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `size` | `sm`、`md`、`lg` | `md` | 尺寸预设。 |
| `color` | 色阶 | `primary` | 选中时方框的颜色。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `indeterminate` | `bool` | `false` | 为部分选中的分组显示横线；点击后变为选中。 |
| `aria_label` | 文字，可插值 | 标签文字 | 代替文字给屏幕阅读器读出的名称。 |
| `label_style.size` | 字号，同 `text` | `md` | 标签文字大小。 |
| `label_style.font_weight` | `thin` 到 `black` | 随字号 | 标签字重。 |
| `label_style.color` | `$theme` 颜色 | 文字颜色 | 标签颜色。 |
| `label_style.underline` | `bool` | `false` | 标签下划线。 |
| `label_style.strikethrough` | `bool` | `false` | 标签删除线。 |
| `label_style.font_family` | 字体名，同 `font::set_default` | 默认字体 | 标签字体。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `bool` | 是否选中。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `icon_width` | 长度（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `checked_fill` | `$theme` 颜色 |
| `stroke.width` | 长度（`f32`） |
| `stroke.color` | `$theme` 颜色 |
| `check_color` | `$theme` 颜色 |
| `icon_spacing` | 长度（`f32`） |


