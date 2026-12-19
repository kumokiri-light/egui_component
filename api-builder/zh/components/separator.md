# Separator

随周围布局延伸的柔和视觉边界。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    let muted = TextStyle {
        color: egui_component::theme::current(ui).colors.gray.l6,
        ..TextStyle::from_theme(ui, TextVariant::Body)
    };
    ui.add(Text::new("egui_component"));
    ui.add(Text::new("Components for egui.").style(muted));
    // Horizontal in a vertical layout, vertical in a horizontal one.
    ui.add(Separator::new());
    ui.horizontal(|ui| {
        ui.set_height(20.0);
        ui.label("Blog");
        ui.add(Separator::new());
        ui.label("Docs");
        ui.add(Separator::new());
        ui.label("Source");
    });
}
```

## API

### `Separator`

```rust
impl Separator {
    pub fn new() -> Self
    pub fn ratio(mut self, ratio: f32) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 横跨可用空间的一条线。 |
| `ratio` | 线的长度，占可用空间的比例。 |

最小示例：

```rust
pub fn separator(ui: &mut Ui) {
    ui.add(Separator::new());
}
```

## 无障碍

- **读屏器读作：** 只是画出的线；屏幕阅读器会跳过。
- **键盘：** 不获得焦点。
- **名称来源：** 没有。


