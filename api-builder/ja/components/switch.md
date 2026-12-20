# Switch

オン・オフを直接切り替える設定用の操作。

```rust
pub fn preview(ui: &mut egui::Ui) {
    with_state(ui, true, |ui, on: &mut bool| {
        Field::new("Airplane mode").show(ui, |ui| ui.add(Switch::new(on)));
    });
}
```

## サイズとカラー

3 つのサイズ、任意のカラースケール、無効状態。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    let green = egui_component::theme::current(ui).colors.green;
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 22.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for (size, color) in [
            (SwitchSize::Sm, None),
            (SwitchSize::Md, None),
            (SwitchSize::Lg, None),
            (SwitchSize::Md, Some(green)),
        ] {
            let style = SwitchStyle::builder().size(size).color(color).build(ui);
            with_state(ui, true, |ui, on: &mut bool| {
                ui.add(Switch::new(on).style(style).aria_label("Wi-Fi"));
            });
        }
        let mut off = false;
        ui.add_enabled(false, Switch::new(&mut off).aria_label("Disabled"));
    });
}
```

## API

### `Switch`

```rust
impl<'a> Switch<'a> {
    pub fn new(on: &'a mut bool) -> Self
    pub fn style(mut self, style: SwitchStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | スイッチ。クリックで `bool` を反転する。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |

最小の例：

```rust
pub fn switch(ui: &mut Ui, dark_mode: &mut bool) {
    ui.add(Switch::new(dark_mode).aria_label("Dark mode"));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `SwitchStyle`

```rust
impl SwitchStyle {
    pub fn builder() -> SwitchStyleBuilder
}

impl SwitchStyleBuilder {
    pub fn size(mut self, size: SwitchSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn build(self, ui: &Ui) -> SwitchStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのサイズ別のスイッチ。オンのときは色で塗る。既定はプライマリ色。 |
| `size` | サイズ。設定しなければ `Md`。 |
| `color` | テーマの色スケール（`colors.red` など）。`None` で既定の色。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `width` | `f32` | トラックの幅。 |
| `height` | `f32` | トラックの高さ。 |
| `on_fill` | `Color32` | オンのときのトラックの色。 |
| `off_fill` | `Color32` | オフのときのトラックの色。 |
| `knob_color` | `Color32` | つまみの色。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** スイッチ。オンかオフかを伝えます。
- **キーボード：** Tab で止まり、Space で切り替えます。Enter はフォーム送信のために空けてあり、切り替えません。
- **名前の出どころ：** `aria_label`、または外側の `Field` のラベル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
