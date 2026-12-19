# Icon

小さく表情豊かな記号で、画面をわかりやすく。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let red = egui_component::theme::current(ui).colors.red.l6;
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for image in [lucide::HOUSE, lucide::INBOX, lucide::CALENDAR, lucide::SEARCH, lucide::SETTINGS] {
            ui.add(Icon::new(image));
        }
        // A named icon is announced by screen readers; the others are decorative.
        let style = IconStyle {
            icon_size: 20.0,
            box_size: 20.0,
            color: red,
            ..IconStyle::from_theme(ui)
        };
        ui.add(Icon::new(lucide::HEART).style(style).aria_label("Favorite"));
    });
}
```

## API

### `Icon`

```rust
impl<'a> Icon<'a> {
    pub fn new(source: impl Into<ImageSource<'a>>) -> Self
    pub fn style(mut self, style: IconStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | `lucide::HEART` などのアイコン。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `aria_label` | スクリーンリーダーが読む名前。なければ装飾として読み飛ばされる。 |
| `sense` | 反応する入力。`Sense::click()` で Tab が届くボタンになる。 |

最小の例：

```rust
pub fn icon(ui: &mut Ui) {
    ui.add(Icon::new(lucide::HEART).aria_label("Favorite"));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `IconStyle`

```rust
impl IconStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマのアイコン：本文の文字サイズ、文字色。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `box_size` | `f32` | 占める大きさ。 |
| `icon_size` | `f32` | 描く画像のサイズ。 |
| `color` | `egui::Color32` | 画像の色合い。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** `aria_label` があれば画像、`sense` がクリックを受けるとボタン。`aria_label` がなければスクリーンリーダーは読み飛ばします。
- **キーボード：** `sense` がフォーカスを受けるときだけフォーカスを受けます。
- **名前の出どころ：** `aria_label`。クリックできるアイコンにない場合、デバッグビルドで警告が出ます。


