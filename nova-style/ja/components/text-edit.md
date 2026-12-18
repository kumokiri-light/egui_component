# Text Edit

柔軟なスタイルとパスワード入力に対応したテキスト入力。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        let options = text_edit::Options::default().placeholder("Email");
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
}
```

## 状態

パスワード入力、無効な値、無効化された入力。

```rust
pub fn states(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    ui.spacing_mut().item_spacing.y = 12.0;
    with_state(ui, String::from("hunter2"), |ui, password: &mut String| {
        field::render(
            ui,
            "Password",
            |ui| {
                let options = text_edit::Options::default().input_type(text_edit::InputType::Password);
                text_edit::render(ui, password, text_edit::Style::new_outline_md(theme), options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
    with_state(ui, String::from("not-an-email"), |ui, email: &mut String| {
        let options = text_edit::Options::default().is_invalid(true);
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
    let mut locked = String::from("Disabled");
    let options = text_edit::Options::default().disabled(true);
    text_edit::render(ui, &mut locked, text_edit::Style::new_outline_md(theme), options);
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    text: &mut String,
    style: Style,
    options: Options<'_>,
) -> egui::Response

pub fn match_text_edit_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: &TextEditVariant,
) -> InputPalette
```

| 関数 | 説明 |
| --- | --- |
| `render` | 入力欄を描く。 |
| `match_text_edit_palette` | バリアントとカラースケールに対応する色。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `text` | `&mut String` | 文字。その場で編集される。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn text_edit(ui: &mut Ui, theme: &Theme, email: &mut String) {
    let options = text_edit::Options::default().placeholder("you@example.com");
    text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
}
```

## Style

プリセット：`new` `new_subtle_xs` `new_subtle_sm` `new_subtle_md` `new_subtle_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_flushed_xs` `new_flushed_sm` `new_flushed_md` `new_flushed_lg`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。 多くは `new_subtle_xs_color` のような `_color` 付きの版もあり、テーマのカラースケールで色を付ける。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `padding_x` | `f32` | 内容の左右の余白。 |
| `height` | `f32` | 高さ。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `text_size` | `f32` | 文字サイズ。 |
| `palette` | `InputPalette` | 状態ごとの背景、文字、枠線の色。 |
| `width` | `Option<f32>` | 固定幅。`None` なら使える幅いっぱい。 |
| `variant` | `TextEditVariant` | subtle、outline、flushed。 |
| `password_toggle_style` | `icon_button::Style` | パスワード表示ボタンのスタイル。 |
| `max_rows` | `Option<usize>` | 複数行の入力欄がスクロールし始めるまでに伸びる行数。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `placeholder` | `&'a str` | `""` | 何も入っていないときに表示する文字。 |
| `input_type` | `InputType` | `InputType::Text` | `Password` は文字を隠し、表示ボタンを付ける。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `read_only` | `bool` | `false` | フォーカス、選択、コピーはできるが編集はできない。 |
| `is_invalid` | `bool` | `false` | 無効な値の枠線を描き、スクリーンリーダーに値が無効だと伝える。 |
| `password_toggle_aria_label` | `&'a str` | `"Show password"` | パスワード表示ボタンのスクリーンリーダー用の名前。 |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |
| `multiline` | `Option<usize>` | `None` | 最低限表示する行数。`None` なら 1 行の入力欄。 |

## アクセシビリティ

- **読み上げ：** テキスト入力。`multiline` なら複数行、パスワード入力にもなります。`is_invalid` のときは無効と伝えます。パスワードの表示切り替えはボタンで、表示中は押された状態です。
- **キーボード：** Tab で止まり、パスワードの表示切り替えが次の止まり先です。Escape でフォーカスを外します。
- **名前の出どころ：** `aria_label`、または外側の `field` のラベル。切り替えボタンは `password_toggle_aria_label`。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
