# Card

関連するコンテンツと操作をまとめる落ち着いたサーフェス。

```rust
pub fn preview(ui: &mut egui::Ui) {
    Card::new().show(ui, |ui| {
        ui.set_width(320.0);
        let theme = egui_component::theme::current(ui);
        let body = TextStyle::builder().build(ui);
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
            ..FieldStyle::builder().build(ui)
        };
        with_state(ui, String::new(), |ui, name: &mut String| {
            Field::new("Name").style(vertical).show(ui, |ui| {
                ui.add(TextEdit::singleline(name).hint_text("My project"))
            });
        });
        ui.add_space(12.0);
        ui.horizontal(|ui| {
            let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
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
            let style = CardStyle::builder().size(size).build(ui);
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
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `show` | カードの枠の中に内容を描く。クロージャの値とカード全体のレスポンスを返す。 |

最小の例：

```rust
pub fn card(ui: &mut Ui) {
    Card::new()
        .style(CardStyle::builder().build(ui))
        .show(ui, |ui| ui.label("Inside a card"));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `CardStyle`

```rust
impl CardStyle {
    pub fn builder() -> CardStyleBuilder
}

impl CardStyleBuilder {
    pub fn size(mut self, size: CardSize) -> Self
    pub fn build(self, ui: &Ui) -> CardStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのサイズ別のカード。サイズとともに余白と角丸が大きくなる。 |
| `size` | サイズ。設定しなければ `Md`。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | カードの枠：余白、塗り、枠線、角丸。 |

## アクセシビリティ

- **読み上げ：** 独自のロールはなく、中身がそのまま読まれます。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** なし。必要なら中に見出しを置きます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
