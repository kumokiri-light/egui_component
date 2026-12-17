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

## 样式字段

组件 Rust `Style` 的每个字段都是一个属性，属性名就是字段路径，在 `size`、`variant` 和 `color` 构造的预设之上生效。`Stroke` 写成 `.width` 和 `.color`；`corner_radius` 和边距可以写整体，也可以写单个部分（如 `.nw`、`.left`），单个部分优先于整体。

颜色是 `$theme` 颜色，长度为 `f32`，圆角为 `u8`，边距为 `i8`。每个字段也都可以加冒号写表达式。`focus_ring` 交给主题设置。这个标签接受：

```text
track_color
fill_color
```
