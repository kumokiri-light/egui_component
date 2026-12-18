# Icon

小さく表情豊かな記号で、画面をわかりやすく。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for image in [lucide::HOUSE, lucide::INBOX, lucide::CALENDAR, lucide::SEARCH, lucide::SETTINGS] {
            icon::render(ui, image, icon::Style::new(theme), Default::default());
        }
        // A named icon is announced by screen readers; the others are decorative.
        let style = icon::Style::new(theme).icon_size(20.0).box_size(20.0).color(theme.colors.red.l6);
        icon::render(ui, lucide::HEART, style, icon::Options::default().aria_label("Favorite"));
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    icon: egui::ImageSource,
    style: Style,
    options: Options<'_>,
) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `icon` | `egui::ImageSource` | 画像。`lucide::HEART` など。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn icon(ui: &mut Ui, theme: &Theme) {
    let options = icon::Options::default().aria_label("Favorite");
    icon::render(ui, lucide::HEART, icon::Style::new(theme), options);
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `box_size` | `f32` | 占める大きさ。 |
| `icon_size` | `f32` | 描く画像のサイズ。 |
| `color` | `egui::Color32` | 画像の色。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | スクリーンリーダー用の名前。なければ装飾として読み飛ばされる。 |
| `sense` | `egui::Sense` | `Sense::hover()` | クリックなど、どの入力に反応するか。 |

## アクセシビリティ

- **読み上げ：** `aria_label` があれば画像、`sense` がクリックを受けるときはボタンです。`aria_label` がなければスクリーンリーダーは読み飛ばします。
- **キーボード：** `sense` がフォーカス可能なときだけフォーカスを受けます。
- **名前の出どころ：** `aria_label`。クリックできるアイコンにないと、デバッグビルドで警告します。


