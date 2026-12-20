# Animation

どんな値にも使えるスプリングアニメーション。どのフレームレートでも同じ動きです。

スプリングはどんな値でも目標へ動かし、目標が変わっても速度を保ちます。コンポーネントが使っており、あなたも使えます。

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

[詳しく見る](../docs/animation.md)

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
