# Dialog

为需要关注的决定提供专注空间。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Edit profile", button::Style::new_outline_md(theme), Default::default())
            .clicked()
        {
            *open = true;
        }
        let response = dialog::render(
            ui.ctx(),
            ui.scope_id().with("dialog"),
            *open,
            |slots| {
                slots.header(|ui| {
                    modal::render_header(ui, theme, "Edit profile", Default::default());
                });
                slots.body(|ui| {
                    let muted = text::Style::new(theme).color(theme.colors.gray.l6);
                    let body = "Make changes to your profile here. Save when you're done.";
                    text::render(ui, body, muted, Default::default());
                });
                slots.footer(|ui| {
                    ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                        // `ui.close()` asks the dialog to close, like the close button.
                        if button::render(ui, "Save", button::Style::new_solid_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                        if button::render(ui, "Cancel", button::Style::new_outline_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                    });
                });
            },
            dialog::Style::new(theme),
            Default::default(),
        );
        if response.should_close() {
            *open = false;
        }
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
