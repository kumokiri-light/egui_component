# Avatar

人、チーム、アカウントを表すコンパクトなビジュアル。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 40.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 12.0;
        // With no image, or until it loads, the avatar shows the name's initial.
        avatar::render(ui, "", "Ada Lovelace", avatar::Style::new_sm(theme), Default::default());
        avatar::render(ui, "", "Grace Hopper", avatar::Style::new_md(theme), Default::default());
        avatar::render(ui, "", "Katherine Johnson", avatar::Style::new_lg(theme), Default::default());
        let clickable = avatar::Options::default().sense(egui::Sense::click());
        let style = avatar::Style::new_lg(theme)
            .bg_color(theme.colors.primary.l1)
            .text_color(theme.colors.primary.l7);
        avatar::render(ui, "", "Margaret Hamilton", style, clickable);
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    url: impl Into<String>,
    name: impl Into<String>,
    style: Style,
    options: Options,
) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `url` | `impl Into<String>` | 画像の URI。読み込みには対応する `egui_extras` のローダーが必要。 |
| `name` | `impl Into<String>` | スクリーンリーダーが読む名前。画像が読み込まれるまで頭文字を描く。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn avatar(ui: &mut Ui, theme: &Theme) {
    let url = "https://example.com/ada.png";
    avatar::render(
        ui,
        url,
        "Ada Lovelace",
        avatar::Style::new_md(theme),
        avatar::Options::default(),
    );
}
```

## Style

プリセット：`new` `new_sm` `new_md` `new_lg`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `size` | `f32` | 直径。 |
| `bg_color` | `Color32` | 頭文字の背景。 |
| `text_color` | `Color32` | 頭文字の色。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `sense` | `Sense` | `Sense::hover()` | `Sense::click()` で Tab で移動できるボタンになる。 |

## アクセシビリティ

- **読み上げ：** 画像（`<img alt>` と同様）。`sense` がクリックを受けるときはボタンです。
- **キーボード：** `sense` がフォーカス可能なときだけフォーカスを受け、Space か Enter でクリックします。
- **名前の出どころ：** 引数 `name`。イニシャルもここから取ります。


