# switch

立即开启或关闭一个设置。

```ecml
<layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
    <switch size="sm" e-model="enabled" />
    <switch e-model="enabled" />
    <switch size="lg" e-model="enabled" />
    <switch color="$theme.colors.green" e-model="enabled" />
    <switch disabled="true" e-model="enabled" />
    <text>enabled = {{ enabled }}</text>
</layout>
```

## 用法

`switch` 通过 `e-model` 编辑 `bool` `model`，支持 `size`（`sm`、`md`、`lg`）、`color`（色阶，例如 `$theme.colors.green`，默认 `primary`）、`disabled`，也都可以加冒号写成表达式。

`switch` 不绘制文字，请用 `aria_label` 为读屏器命名，它支持插值。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `size` | `sm`、`md`、`lg` | `md` | 尺寸预设。 |
| `color` | 色阶，例如 `$theme.colors.green` | `primary` | 打开时轨道的颜色。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `aria_label` | 文字，可插值 | 无 | 屏幕阅读器读出的名称；switch 不画文字，请设置它。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `bool` | 是否打开。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `height` | 长度（`f32`） |
| `width` | 长度（`f32`） |
| `on_fill` | `$theme` 颜色 |
| `off_fill` | `$theme` 颜色 |
| `knob_color` | `$theme` 颜色 |


