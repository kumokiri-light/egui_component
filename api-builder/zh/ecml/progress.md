# progress

显示任务完成了多少的进度条。

```ecml
<layout item_spacing.y="12.0">
    <!-- value is an f32 from 0.0 to 1.0; Rust computes the ratio. -->
    <text size="sm">{{ done }} of {{ total }} todos done</text>
    <progress :value="done_ratio" aria_label="Completed todos" />
    <progress value="0.35" width="200.0" height="4.0" aria_label="Upload" />
    <!-- Without value the bar is indeterminate. -->
    <progress width="200.0" aria_label="Loading" />
</layout>
```

## 用法

`progress` 使用 Rust `progress` 组件绘制进度条。`value` 是 `0.0` 到 `1.0` 之间的 `f32`，可以是字面量或 binding；比例由 Rust 计算。不写 `value` 时是不确定进度，会播放动画。

它与 egui 的 `ProgressBar` 一样铺满可用宽度；`width` 限制宽度，`height` 设置粗细。`aria_label` 为读屏器命名，读屏器会把名称和百分比一起读出。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `value` | `0.0` 到 `1.0` | 无 | 填充的比例；不设置时以动画表示未知进度。 |
| `width` | 长度（`f32`） | 可用宽度 | 宽度。 |
| `height` | 长度（`f32`） | `4.0` | 粗细。 |
| `aria_label` | 文字，可插值 | 无 | 屏幕阅读器读出的名称，和百分比一起读出。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `track_fill` | `$theme` 颜色 |
| `fill` | `$theme` 颜色 |


