# Separator

周囲のレイアウトに馴染む控えめな境界線。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    let muted = TextStyle {
        color: egui_component::theme::current(ui).colors.gray.l6,
        ..TextStyle::from_theme(ui, TextVariant::Body)
    };
    ui.add(Text::new("egui_component"));
    ui.add(Text::new("Components for egui.").style(muted));
    // Horizontal in a vertical layout, vertical in a horizontal one.
    ui.add(Separator::new());
    ui.horizontal(|ui| {
        ui.set_height(20.0);
        ui.label("Blog");
        ui.add(Separator::new());
        ui.label("Docs");
        ui.add(Separator::new());
        ui.label("Source");
    });
}
```

## API

### `Separator`

```rust
impl Separator {
    pub fn new() -> Self
    pub fn ratio(mut self, ratio: f32) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | 使える空間を横切る線。 |
| `ratio` | 線の長さ。使える空間に対する割合。 |

最小の例：

```rust
pub fn separator(ui: &mut Ui) {
    ui.add(Separator::new());
}
```

## アクセシビリティ

- **読み上げ：** 描いた線だけで、スクリーンリーダーは読み飛ばします。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** なし。


