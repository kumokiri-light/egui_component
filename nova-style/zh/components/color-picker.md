# Color Picker

通过色板和 HEX / RGB(A) 输入编辑颜色。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, theme.colors.primary.l6, |ui, color: &mut Color32| {
        ui.horizontal(|ui| {
            let id = ui.scope_id().with("color");
            color_picker::render(ui, id, color, color_picker::Style::new(theme), Default::default());
            text::render(ui, &color.to_hex(), text::Style::new(theme), Default::default());
        });
    });
}
```

## 透明度

开启 `alpha` 后可以同时编辑透明度。

```rust
pub fn alpha(ui: &mut egui::Ui, theme: &Theme) {
    let initial = Color32::from_rgba_unmultiplied(107, 101, 245, 150);
    with_state(ui, initial, |ui, color: &mut Color32| {
        let options = color_picker::Options {
            alpha: true,
            ..Default::default()
        };
        let id = ui.scope_id().with("alpha");
        color_picker::render(ui, id, color, color_picker::Style::new(theme), options);
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
