# Field

ラベル、操作、検証を一貫したレイアウトに。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        field::render(
            ui,
            "Email",
            |ui| {
                let style = text_edit::Style::new_outline_md(theme).width(Some(ui.available_width()));
                let options = text_edit::Options::default().placeholder("you@example.com");
                text_edit::render(ui, email, style, options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
}
```

## 横並び

ラベルを操作の横に置きます。設定一覧に向いています。

```rust
pub fn horizontal(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    // Clicking a label focuses its control, and toggles a switch.
    with_state(ui, true, |ui, on: &mut bool| {
        field::render(
            ui,
            "Notifications",
            |ui| switch::render(ui, on, switch::Style::new(theme), Default::default()),
            field::Style::new(theme),
        );
    });
    with_state(ui, String::from("Ada"), |ui, name: &mut String| {
        field::render(
            ui,
            "Display name",
            |ui| text_edit::render(ui, name, text_edit::Style::new_outline_md(theme), Default::default()),
            field::Style::new(theme),
        );
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    label: &str,
    input_content: impl FnOnce(&mut Ui) -> Response,
    style: Style,
) -> InnerResponse<Response>
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `label` | `&str` | ラベル。コントロールのスクリーンリーダー用の名前にもなる。 |
| `input_content` | `impl FnOnce(&mut Ui) -> Response` | コントロールを描き、その `Response` を返す。 |
| `style` | `Style` | 見た目。プリセットから始める。 |

最小の例：

```rust
pub fn field(ui: &mut Ui, theme: &Theme, name: &mut String) {
    field::render(
        ui,
        "Name",
        |ui| {
            text_edit::render(
                ui,
                name,
                text_edit::Style::new_outline_md(theme),
                Default::default(),
            )
        },
        field::Style::new(theme),
    );
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `direction` | `FieldDirection` | ラベルを左に置くか上に置くか。 |
| `label_width` | `f32` | 左に置くラベルの幅。 |
| `label_style` | `text::Style` | ラベルの文字のスタイル。 |
| `frame` | `Frame` | 塗り、枠線、余白、影。 |

## アクセシビリティ

- **読み上げ：** 固有の役割はありません。ラベルとコントロールを結びます（`<label for>` と同様）。
- **キーボード：** ラベルは Tab で止まりません。クリックするとコントロールにフォーカスし、チェックボックスやスイッチなら切り替えます。
- **名前の出どころ：** ラベルの文字が中のコントロールの名前になります。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
