# Drawer

本文のスクロールと固定アクションに対応したアニメーション付きサイドパネル。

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

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
