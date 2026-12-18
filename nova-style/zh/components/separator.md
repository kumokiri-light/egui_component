# Separator

随周围布局延伸的柔和视觉边界。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    let muted = text::Style::new(theme).color(theme.colors.gray.l6);
    text::render(ui, "egui_component", text::Style::new(theme), Default::default());
    text::render(ui, "Components for egui.", muted, Default::default());
    // Horizontal in a vertical layout, vertical in a horizontal one.
    separator::render(ui, 1.0);
    ui.horizontal(|ui| {
        ui.set_height(20.0);
        ui.label("Blog");
        separator::render(ui, 1.0);
        ui.label("Docs");
        separator::render(ui, 1.0);
        ui.label("Source");
    });
}
```

## API

```rust
pub fn render(ui: &mut egui::Ui, ratio: f32)
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut egui::Ui` | 绘制所在的 `Ui`。 |
| `ratio` | `f32` | 线条长度占可用空间的比例。 |

最小示例：

```rust
pub fn separator(ui: &mut Ui) {
    separator::render(ui, 1.0);
}
```

## 无障碍

- **读屏器读作：** 只是一条线，读屏器会跳过。
- **键盘：** 不获得焦点。
- **名称来源：** 无。


