# Navigation

サイドバーや目次に適した、キーボード対応のナビゲーション。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        navigation::group(ui, "Settings", |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                let style = navigation::Style::new(theme);
                if navigation::render(ui, label, *current == index, style, Default::default()).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
