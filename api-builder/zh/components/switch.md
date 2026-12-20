# Switch

直接控制开启或关闭的设置。

```rust
pub fn preview(ui: &mut egui::Ui) {
    with_state(ui, true, |ui, on: &mut bool| {
        Field::new("Airplane mode").show(ui, |ui| ui.add(Switch::new(on)));
    });
}
```

## 尺寸与颜色

三种尺寸，可用任意色阶，并支持禁用状态。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    let green = egui_component::theme::current(ui).colors.green;
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 22.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for (size, color) in [
            (SwitchSize::Sm, None),
            (SwitchSize::Md, None),
            (SwitchSize::Lg, None),
            (SwitchSize::Md, Some(green)),
        ] {
            let style = SwitchStyle::builder().size(size).color(color).build(ui);
            with_state(ui, true, |ui, on: &mut bool| {
                ui.add(Switch::new(on).style(style).aria_label("Wi-Fi"));
            });
        }
        let mut off = false;
        ui.add_enabled(false, Switch::new(&mut off).aria_label("Disabled"));
    });
}
```

## API

### `Switch`

```rust
impl<'a> Switch<'a> {
    pub fn new(on: &'a mut bool) -> Self
    pub fn style(mut self, style: SwitchStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 开关；点击翻转 `bool`。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `aria_label` | 给屏幕阅读器读的名称，类似 `aria-label`；不会绘制出来。 |

最小示例：

```rust
pub fn switch(ui: &mut Ui, dark_mode: &mut bool) {
    ui.add(Switch::new(dark_mode).aria_label("Dark mode"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `SwitchStyle`

```rust
impl SwitchStyle {
    pub fn builder() -> SwitchStyleBuilder
}

impl SwitchStyleBuilder {
    pub fn size(mut self, size: SwitchSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn build(self, ui: &Ui) -> SwitchStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个尺寸下的开关，打开时填充某个颜色；默认主色。 |
| `size` | 尺寸；不设置时为 `Md`。 |
| `color` | 主题里的一个色阶，比如 `colors.red`，或 `None` 用默认颜色。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `width` | `f32` | 轨道宽度。 |
| `height` | `f32` | 轨道高度。 |
| `on_fill` | `Color32` | 打开时轨道的颜色。 |
| `off_fill` | `Color32` | 关闭时轨道的颜色。 |
| `knob_color` | `Color32` | 圆钮颜色。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 开关，打开或关闭。
- **键盘：** Tab 停靠点；Space 切换。Enter 不切换，留给提交表单。
- **名称来源：** `aria_label`，或外层 `Field` 的标签。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
