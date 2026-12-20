# Animation

可用于任何值的弹簧动画，在任何帧率下表现都一样。

弹簧把任何值推向目标，目标变化时保持速度。组件在用它，你也可以用。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    with_state(ui, false, |ui, right: &mut bool| {
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
        if ui.add(Button::new("Move").style(outline)).clicked() {
            *right = !*right;
        }
        let primary = theme::current(ui).colors.primary.l6;
        let (track, _) = ui.allocate_exact_size(egui::vec2(ui.available_width(), 40.0), egui::Sense::hover());
        for (row, spring) in [Spring::SMOOTH, Spring::SNAPPY, Spring::BOUNCY].into_iter().enumerate() {
            let target = if *right { track.width() - 12.0 } else { 0.0 };
            let id = ui.scope_id().with(("ball", row));
            let x = animate(ui.ctx(), id, target, spring);
            let center = egui::pos2(track.left() + 6.0 + x, track.top() + 6.0 + row as f32 * 14.0);
            ui.painter().circle_filled(center, 5.0, primary);
        }
    });
}
```

[查看详情](../docs/animation.md)

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
