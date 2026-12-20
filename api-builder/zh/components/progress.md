# Progress

显示确定进度或未知总量的任务进度。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    ui.spacing_mut().item_spacing.y = 16.0;
    for value in [0.25, 0.6, 1.0] {
        ui.add(Progress::new(Some(value)));
    }
}
```

## 不确定进度

总量未知时传入 `None`。

```rust
pub fn indeterminate(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    // `None` when the total is unknown.
    ui.add(Progress::new(None).aria_label("Loading"));
}
```

## API

### `Progress`

```rust
impl Progress {
    pub fn new(value: Option<f32>) -> Self
    pub fn style(mut self, style: ProgressStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 从 `0.0` 到 `1.0`；`None` 是进度未知的动画。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `aria_label` | 给屏幕阅读器读的名称，类似 `aria-label`；不会绘制出来。 |

最小示例：

```rust
pub fn progress(ui: &mut Ui) {
    ui.add(Progress::new(Some(0.4)).aria_label("Upload"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `ProgressStyle`

```rust
impl ProgressStyle {
    pub fn builder() -> ProgressStyleBuilder
}

impl ProgressStyleBuilder {
    pub fn build(self, ui: &Ui) -> ProgressStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的进度条，和滑块的轨道一样细。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `width` | `f32` | 宽度；不超过可用空间。 |
| `height` | `f32` | 粗细。 |
| `track_fill` | `Color32` | 空轨道的颜色。 |
| `fill` | `Color32` | 已完成部分的颜色。 |

## 无障碍

- **读屏器读作：** 进度指示器，值是完成的百分比；进度未知时没有值。
- **键盘：** 不获得焦点。
- **名称来源：** `aria_label`。


