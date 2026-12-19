# Card

関連するコンテンツと操作をまとめる落ち着いたサーフェス。

```rust
pub fn preview(ui: &mut egui::Ui) {
    Card::new().show(ui, |ui| {
        ui.set_width(320.0);
        let theme = egui_component::theme::current(ui);
        let body = TextStyle::from_theme(ui, TextVariant::Body);
        let title = TextStyle {
            size: theme.text_size.lg,
            font_weight: FontWeight::Medium,
            ..body.clone()
        };
        ui.add(Text::new("Create a project").style(title));
        let muted = TextStyle {
            color: theme.colors.gray.l6,
            ..body
        };
        ui.add(Text::new("Deploy a new project in one click.").style(muted));
        ui.add_space(12.0);
        let vertical = FieldStyle {
            direction: FieldDirection::Vertical,
            ..FieldStyle::from_theme(ui)
        };
        with_state(ui, String::new(), |ui, name: &mut String| {
            Field::new("Name").style(vertical).show(ui, |ui| {
                ui.add(TextEdit::singleline(name).placeholder("My project"))
            });
        });
        ui.add_space(12.0);
        ui.horizontal(|ui| {
            let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
            ui.add(Button::new("Cancel").style(outline));
            ui.add(Button::new("Deploy"));
        });
    });
}
```

## サイズ

`sm`、`md`、`lg` で余白と角丸が変わります。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    ui.horizontal_top(|ui| {
        for (label, size) in [
            ("Small", CardSize::Sm),
            ("Medium", CardSize::Md),
            ("Large", CardSize::Lg),
        ] {
            let style = CardStyle::from_theme(ui, size);
            Card::new().style(style).show(ui, |ui| ui.label(label));
        }
    });
}
```

## API

### `Card`

```rust
impl Card {
    pub fn new() -> Self
    pub fn style(mut self, style: CardStyle) -> Self
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | カード。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `show` | カードの枠の中に内容を描く。クロージャの値とカード全体のレスポンスを返す。 |

最小の例：

```rust
pub fn card(ui: &mut Ui) {
    Card::new()
        .style(CardStyle::from_theme(ui, CardSize::Md))
        .show(ui, |ui| ui.label("Inside a card"));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `CardStyle`

```rust
impl CardStyle {
    pub fn from_theme(ui: &Ui, size: CardSize) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマのサイズ別のカード。サイズとともに余白と角丸が大きくなる。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | カードの枠：余白、塗り、枠線、角丸。 |

## アクセシビリティ

- **読み上げ：** 独自のロールはなく、中身がそのまま読まれます。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** なし。必要なら中に見出しを置きます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
