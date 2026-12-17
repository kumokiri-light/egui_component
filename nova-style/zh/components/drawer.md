# Drawer

带动画的侧边面板，正文可滚动，操作区固定在底部。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Open filters", button::Style::new_outline_md(theme), Default::default())
            .clicked()
        {
            *open = true;
        }
        let response = drawer::render(
            ui.ctx(),
            ui.scope_id().with("drawer"),
            *open,
            |slots| {
                slots.header(|ui| {
                    modal::render_header(ui, theme, "Filters", Default::default());
                });
                slots.body(|ui| {
                    for index in 1..=30 {
                        ui.label(format!("Filter {index}"));
                    }
                });
                slots.footer(|ui| {
                    ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                        if button::render(ui, "Apply", button::Style::new_solid_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                        if button::render(ui, "Reset", button::Style::new_outline_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                    });
                });
            },
            drawer::Style::new(theme),
            Default::default(),
        );
        if response.should_close() {
            *open = false;
        }
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
