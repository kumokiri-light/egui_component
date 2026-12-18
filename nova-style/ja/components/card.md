# Card

関連するコンテンツと操作をまとめる落ち着いたサーフェス。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    card::render(
        ui,
        |ui| {
            ui.set_width(320.0);
            let title = text::Style::new(theme)
                .size(theme.text_size.lg)
                .font_weight(FontWeight::Medium);
            text::render(ui, "Create a project", title, Default::default());
            let muted = text::Style::new(theme).color(theme.colors.gray.l6);
            text::render(ui, "Deploy a new project in one click.", muted, Default::default());
            ui.add_space(12.0);
            let vertical = field::Style::new(theme).direction(field::FieldDirection::Vertical);
            with_state(ui, String::new(), |ui, name: &mut String| {
                field::render(
                    ui,
                    "Name",
                    |ui| {
                        let style = text_edit::Style::new_outline_md(theme).width(Some(ui.available_width()));
                        let options = text_edit::Options::default().placeholder("My project");
                        text_edit::render(ui, name, style, options)
                    },
                    vertical,
                );
            });
            ui.add_space(12.0);
            ui.horizontal(|ui| {
                button::render(ui, "Cancel", button::Style::new_outline_md(theme), Default::default());
                button::render(ui, "Deploy", button::Style::new_solid_md(theme), Default::default());
            });
        },
        card::Style::new_md(theme),
    );
}
```

## サイズ

`sm`、`md`、`lg` で余白と角丸が変わります。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal_top(|ui| {
        for (label, style) in [
            ("Small", card::Style::new_sm(theme)),
            ("Medium", card::Style::new_md(theme)),
            ("Large", card::Style::new_lg(theme)),
        ] {
            card::render(ui, |ui| ui.label(label), style);
        }
    });
}
```

## API

```rust
pub fn render<R>(
    ui: &mut Ui,
    renderer: impl FnOnce(&mut Ui) -> R,
    style: Style,
) -> egui::InnerResponse<R>
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `renderer` | `impl FnOnce(&mut Ui) -> R` | カードの内容を描く。 |
| `style` | `Style` | 見た目。プリセットから始める。 |

最小の例：

```rust
pub fn card(ui: &mut Ui, theme: &Theme) {
    card::render(
        ui,
        |ui| ui.label("Inside a card"),
        card::Style::new(theme, CardSize::Md),
    );
}
```

## Style

プリセット：`new` `new_sm` `new_md` `new_lg`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | カードの枠：余白、塗り、枠線、角丸。 |

## アクセシビリティ

- **読み上げ：** 固有の役割はなく、中身がそのまま読まれます。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** なし。名前が要るときは中に見出しを置きます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
