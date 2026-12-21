# Avatar

人、チーム、アカウントを表すコンパクトなビジュアル。

```rust
pub fn preview(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 40.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 12.0;
        // With no image, or until it loads, the avatar shows the name's initial.
        let sm = AvatarStyle::builder().size(AvatarSize::Sm).build(ui);
        ui.add(Avatar::new("Ada Lovelace").style(sm));
        ui.add(Avatar::new("Grace Hopper"));
        let lg = AvatarStyle::builder().size(AvatarSize::Lg).build(ui);
        ui.add(Avatar::new("Katherine Johnson").style(lg.clone()));
        let primary = egui_component::theme::current(ui).colors.primary;
        let style = AvatarStyle {
            fill: primary.l1,
            text_color: primary.l7,
            ..lg
        };
        let clickable = Avatar::new("Margaret Hamilton").style(style).sense(egui::Sense::click());
        ui.add(clickable);
    });
}
```

## API

### `Avatar`

```rust
impl<'a> Avatar<'a> {
    pub fn new(name: impl Into<String>) -> Self
    pub fn image(mut self, image: impl Into<ImageSource<'a>>) -> Self
    pub fn style(mut self, style: AvatarStyle) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この人のアバター。画像が読み込まれるまで名前の頭文字を表示する。 |
| `image` | 画像の URI。読み込むには対応する `egui_extras` の画像ローダーが必要。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `sense` | 反応する入力。`Sense::click()` で Tab が届くボタンになる。 |

最小の例：

```rust
pub fn avatar(ui: &mut Ui) {
    let url = "https://example.com/ada.png";
    ui.add(Avatar::new("Ada Lovelace").image(url));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `AvatarStyle`

```rust
impl AvatarStyle {
    pub fn builder() -> AvatarStyleBuilder
}

impl AvatarStyleBuilder {
    pub fn size(mut self, size: AvatarSize) -> Self
    pub fn build(self, ui: &Ui) -> AvatarStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのサイズ別のアバター：頭文字の入った淡い円。 |
| `size` | サイズ。設定しなければ `Md`。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `size` | `f32` | 直径。 |
| `fill` | `Color32` | 文字の後ろの背景。 |
| `text_color` | `Color32` | 文字の色。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** 画像。`<img alt>` と同じです。`sense` がクリックを受けるとボタンになります。
- **キーボード：** `sense` がフォーカスを受けるときだけフォーカスを受け、Space か Enter でクリックします。
- **名前の出どころ：** `new` に渡した名前。頭文字もここから取ります。


