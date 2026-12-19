# Code

言語に応じた構文ハイライトで、読みやすく選択可能なコード。

```rust
pub fn preview(ui: &mut egui::Ui) {
    // A `&str` draws read-only code; a `&mut String` would make it editable.
    let mut source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    let theme = egui_component::theme::current(ui);
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            ui.add(Code::new(&mut source, "rs"));
        });
}
```

## API

### `Code`

```rust
impl<'t> Code<'t> {
    pub fn new(code: &'t mut dyn TextBuffer, language: impl Into<String>) -> Self
    pub fn style(mut self, style: CodeStyle) -> Self
    pub fn selectable(mut self, selectable: bool) -> Self
    pub fn rows(mut self, rows: usize) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | `"rust"` や `"rs"` などの言語のコードを表示する。`String` は編集でき、`&str` は表示だけ。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `selectable` | 表示だけのコードを選択してコピーできるか。既定でできる。 |
| `rows` | エディターが最低限表示する行数。 |
| `aria_label` | エディターをスクリーンリーダーが読む名前。 |

最小の例：

```rust
pub fn code(ui: &mut Ui, source: &mut String) {
    // A `String` is edited; pass `&mut "..."` for code that only shows.
    ui.add(Code::new(source, "rust").rows(6));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `CodeStyle`

```rust
impl CodeStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマのコード：本文の文字サイズ。ハイライトはライトとダークに合わせる。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `size` | `f32` | 文字サイズ。 |
| `syntax_theme` | `Option<CodeTheme>` | ハイライトの色。`None` ならテーマのライトとダークに合わせる。 |

## アクセシビリティ

- **読み上げ：** 複数行のテキスト入力。編集できないコードでは読み取り専用です。
- **キーボード：** Tab で止まります。編集中の Tab はフォーカス移動ではなくインデントで、Escape でフォーカスを外します。
- **名前の出どころ：** `aria_label`。既定ではありません。


