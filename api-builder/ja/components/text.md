# Text

テーマ色、ウェイト、下線と取り消し線、クリックできるテキスト、フォント管理に対応した文字表示。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    let theme = egui_component::theme::current(ui);
    let heading = TextStyle::builder().variant(TextVariant::Heading).build(ui);
    ui.add(Text::new("The quick brown fox").style(heading));
    ui.add(Text::new("Jumps over the lazy dog. Text wraps to the width it is given."));
    let muted = TextStyle {
        size: theme.text_size.sm,
        color: theme.colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    ui.add(Text::new("Last updated two days ago").style(muted));
}
```

## サイズ

サイズはテーマの `xs` から `xl` を使います。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    let sizes = egui_component::theme::current(ui).text_size;
    for (size, font_weight) in [
        (sizes.xl, FontWeight::Bold),
        (sizes.lg, FontWeight::Medium),
        (sizes.md, FontWeight::Regular),
        (sizes.sm, FontWeight::Regular),
        (sizes.xs, FontWeight::Regular),
    ] {
        let style = TextStyle {
            size,
            font_weight,
            ..TextStyle::builder().build(ui)
        };
        ui.add(Text::new(format!("{size}pt text")).style(style));
    }
}
```

## API

### `Text`

```rust
impl Text {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: TextStyle) -> Self
    pub fn selectable(mut self, selectable: bool) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | 表示する文字。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `selectable` | 選択してコピーできるか。既定でできる。 |
| `sense` | 反応する入力。クリックを受けるとフォーカスできる。 |

最小の例：

```rust
pub fn text(ui: &mut Ui) {
    ui.add(Text::new("Hello"));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `TextStyle`

```rust
impl TextStyle {
    pub fn builder() -> TextStyleBuilder
}

impl TextStyleBuilder {
    pub fn variant(mut self, variant: TextVariant) -> Self
    pub fn font_family(mut self, font_family: impl Into<Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> TextStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | 前景色の本文か見出しの文字。 |
| `variant` | バリアント。 |
| `font_family` | 描くフォント。名前は `font::set_default` と同じ。設定しなければ既定のフォント。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `color` | `Color32` | 文字色。 |
| `size` | `f32` | 文字サイズ。 |
| `font_family` | `Option<Cow<'static, str>>` | `font::set_default` と同じフォント名。`None` は既定のフォント。 |
| `font_weight` | `FontWeight` | 文字の太さ。 |
| `underline` | `Stroke` | 文字の下線。 |
| `strikethrough` | `Stroke` | 文字の取り消し線。 |
| `truncate` | `bool` | 1 行に収め、省略記号で終える。 |

## アクセシビリティ

- **読み上げ：** テキストとしてそのまま読まれます。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** その文字自体。


