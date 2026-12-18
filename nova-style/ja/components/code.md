# Code

言語に応じた構文ハイライトで、読みやすく選択可能なコード。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    // A `&str` draws read-only code; a `&mut String` would make it editable.
    let mut source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            code::render(ui, &mut source, "rs", code::Style::new(theme), Default::default());
        });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    code: &mut dyn TextBuffer,
    language: &str,
    style: Style,
    options: Options<'_>,
) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `code` | `&mut dyn TextBuffer` | コード。`String` なら編集でき、`&str` なら表示だけ。 |
| `language` | `&str` | ハイライトする言語。`"rust"` など。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn code(ui: &mut Ui, theme: &Theme, source: &mut String) {
    // A `String` is edited; pass `&mut "..."` for code that only shows.
    let options = code::Options::default().rows(6);
    code::render(ui, source, "rust", code::Style::new(theme), options);
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `size` | `f32` | 文字サイズ。 |
| `syntax_theme` | `Option<CodeTheme>` | ハイライトの配色。`None` ならテーマのライトとダークに従う。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `selectable` | `bool` | `true` | 表示だけのコードを選択してコピーできる。 |
| `rows` | `usize` | `1` | エディターが最低限表示する行数。 |
| `aria_label` | `Option<&'a str>` | `None` | エディターのスクリーンリーダー用の名前。 |

## アクセシビリティ

- **読み上げ：** 複数行のテキスト入力。コードが編集できないときは読み取り専用です。
- **キーボード：** Tab で止まります。編集中の Tab は次へ移らずインデントを入れ、Escape でフォーカスを外します。
- **名前の出どころ：** `aria_label`。既定では名前がありません。


