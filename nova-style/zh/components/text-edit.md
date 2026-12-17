# Text Edit

灵活的文本输入样式，支持密码输入。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        let options = text_edit::Options::default().placeholder("Email");
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
}
```

## 状态

密码输入、无效值和禁用状态。

```rust
pub fn states(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    ui.spacing_mut().item_spacing.y = 12.0;
    with_state(ui, String::from("hunter2"), |ui, password: &mut String| {
        field::render(
            ui,
            "Password",
            |ui| {
                let options = text_edit::Options::default().input_type(text_edit::InputType::Password);
                text_edit::render(ui, password, text_edit::Style::new_outline_md(theme), options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
    with_state(ui, String::from("not-an-email"), |ui, email: &mut String| {
        let options = text_edit::Options::default().is_invalid(true);
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
    let mut locked = String::from("Disabled");
    let options = text_edit::Options::default().disabled(true);
    text_edit::render(ui, &mut locked, text_edit::Style::new_outline_md(theme), options);
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
