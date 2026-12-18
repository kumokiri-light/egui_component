# Separator

周囲のレイアウトに馴染む控えめな境界線。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    let muted = text::Style::new(theme).color(theme.colors.gray.l6);
    text::render(ui, "egui_component", text::Style::new(theme), Default::default());
    text::render(ui, "Components for egui.", muted, Default::default());
    // Horizontal in a vertical layout, vertical in a horizontal one.
    separator::render(ui, 1.0);
    ui.horizontal(|ui| {
        ui.set_height(20.0);
        ui.label("Blog");
        separator::render(ui, 1.0);
        ui.label("Docs");
        separator::render(ui, 1.0);
        ui.label("Source");
    });
}
```

## API

```rust
pub fn render(ui: &mut egui::Ui, ratio: f32)
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut egui::Ui` | 描画先の `Ui`。 |
| `ratio` | `f32` | 使える空間に対する線の長さの割合。 |

最小の例：

```rust
pub fn separator(ui: &mut Ui) {
    separator::render(ui, 1.0);
}
```

## アクセシビリティ

- **読み上げ：** 線を描くだけで、スクリーンリーダーは読み飛ばします。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** なし。


