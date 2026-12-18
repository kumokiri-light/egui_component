# Text

テーマ色、ウェイト、下線と取り消し線、クリックできるテキスト、フォント管理に対応した文字表示。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    text::render(ui, "The quick brown fox", text::Style::new_heading(theme), Default::default());
    text::render(
        ui,
        "Jumps over the lazy dog. Text wraps to the width it is given.",
        text::Style::new(theme),
        Default::default(),
    );
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    text::render(ui, "Last updated two days ago", muted, Default::default());
}
```

## サイズ

サイズはテーマの `xs` から `xl` を使います。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    for (size, weight) in [
        (theme.text_size.xl, FontWeight::Bold),
        (theme.text_size.lg, FontWeight::Medium),
        (theme.text_size.md, FontWeight::Regular),
        (theme.text_size.sm, FontWeight::Regular),
        (theme.text_size.xs, FontWeight::Regular),
    ] {
        let style = text::Style::new(theme).size(size).font_weight(weight);
        text::render(ui, &format!("{size}pt text"), style, Default::default());
    }
}
```

## API

```rust
pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `text` | `&str` | 文字。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn text(ui: &mut Ui, theme: &Theme) {
    text::render(
        ui,
        "Hello",
        text::Style::new(theme),
        text::Options::default(),
    );
}
```

## Style

プリセット：`new` `new_heading`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `truncate` | `bool` | 1 行に収め、末尾を省略記号にする。 |
| `color` | `Color32` | 文字色。 |
| `size` | `f32` | 文字サイズ。 |
| `font_family` | `String` | `FontManager` に登録したフォントファミリー。 |
| `font_weight` | `FontWeight` | 文字の太さ。 |
| `underline` | `Stroke` | 文字の下線。 |
| `strikethrough` | `Stroke` | 文字の取り消し線。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `selectable` | `bool` | `true` | 選択してコピーできる。 |
| `sense` | `Sense` | `Sense::hover()` | 反応する入力。クリックに反応するとフォーカスできる。 |

## アクセシビリティ

- **読み上げ：** テキスト。そのまま読まれます。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** そのテキスト自身。


