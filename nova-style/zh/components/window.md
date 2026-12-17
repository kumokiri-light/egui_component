# Window

可拖动的浮动面板，带标题栏和关闭按钮。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Open window", button::Style::new_outline_md(theme), Default::default()).clicked() {
            *open = true;
        }
        if *open {
            let id = ui.scope_id().with("window");
            window::render(
                ui.ctx(),
                id,
                Some(open),
                |ui, _| {
                    ui.label("Inspector");
                },
                |ui, _| {
                    // The body has no padding of its own, so give it some.
                    egui::Frame::NONE
                        .inner_margin(egui::Margin {
                            left: 12,
                            right: 12,
                            top: 4,
                            bottom: 12,
                        })
                        .show(ui, |ui| {
                            ui.label("Drag the header to move the window.");
                        });
                },
                window::Style::new(theme),
                window::Options {
                    init_pos: ui.min_rect().left_top() + egui::vec2(0.0, 48.0),
                    ..Default::default()
                },
            );
        }
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
