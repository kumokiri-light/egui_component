# slider

拖动来在一个范围内选择数值。

```ecml
<layout item_spacing.y="12.0">
    <!-- min and max are f32, so write 0.0 rather than 0. step is the arrow-key increment. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <slider id="volume" e-model="volume" min="0.0" max="1.0" step="0.05" width="200.0" aria_label="Volume" />
        <text>Volume: {{ volume_percent }}%</text>
    </layout>
    <!-- The same model; the switch disables this one. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <slider e-model="volume" min="0.0" max="1.0" :disabled="!enabled" aria_label="Volume, second slider" />
        <switch size="sm" e-model="enabled" aria_label="Enabled" />
    </layout>
</layout>
```

## 用法

`slider` 通过 `e-model` 用 Rust `slider` 组件编辑 `f32` `model`。`min` 和 `max` 必填，组成它的范围，与 egui 的 `Slider::new` 一样；它们是 `f32`，所以要写 `0.0` 而不是 0。

`step` 是方向键每次的增量（拖动不会对齐到它），`width` 设置宽度，`disabled` 和 `aria_label` 与其他控件相同。`slider` 不触发事件：与 `switch` 一样只写入 `model`，要显示当前值就用文本插值。

常量的 `max` 不大于 `min` 时在加载时报错；binding 的范围出现这种情况时在绘制时报告，滑块不再响应。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `min` | `f32` | 必填 | 最小值。 |
| `max` | `f32` | 必填 | 最大值；大于 `min`。 |
| `step` | 大于 0 的 `f32` | 无 | 方向键每次移动的量；拖动不对齐步长。 |
| `width` | 长度（`f32`） | `160.0` | 宽度。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `aria_label` | 文字，可插值 | 无 | 屏幕阅读器读出的名称；不会画出来。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `f32` | 值，用户拖动时写入。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `height` | 长度（`f32`） |
| `track_height` | 长度（`f32`） |
| `thumb_radius` | 长度（`f32`） |
| `track_fill` | `$theme` 颜色 |
| `fill` | `$theme` 颜色 |
| `thumb_fill` | `$theme` 颜色 |
| `thumb_stroke.width` | 长度（`f32`） |
| `thumb_stroke.color` | `$theme` 颜色 |


