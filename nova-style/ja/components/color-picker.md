# Color Picker

カラーパネルと HEX / RGB(A) 入力で色を編集します。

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

## アルファ付き

`alpha` を有効にすると透明度も編集できます。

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

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
