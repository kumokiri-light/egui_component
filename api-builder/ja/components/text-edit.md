# Text Edit

柔軟なスタイルとパスワード入力に対応したテキスト入力。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        ui.add(TextEdit::singleline(email).hint_text("Email"));
    });
}
```

## 状態

パスワード入力、無効な値、無効化された入力。

```rust
pub fn states(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    ui.spacing_mut().item_spacing.y = 12.0;
    let vertical = FieldStyle {
        direction: FieldDirection::Vertical,
        ..FieldStyle::builder().build(ui)
    };
    with_state(ui, String::from("hunter2"), |ui, password: &mut String| {
        Field::new("Password")
            .style(vertical)
            .show(ui, |ui| ui.add(TextEdit::singleline(password).password(true)));
    });
    with_state(ui, String::from("not-an-email"), |ui, email: &mut String| {
        ui.add(TextEdit::singleline(email).invalid(true));
    });
    let mut locked = String::from("Disabled");
    ui.add_enabled(false, TextEdit::singleline(&mut locked));
}
```

## API

### `TextEdit`

```rust
impl<'t> TextEdit<'t> {
    pub fn singleline(text: &'t mut String) -> Self
    pub fn multiline(text: &'t mut String) -> Self
    pub fn style(mut self, style: TextEditStyle) -> Self
    pub fn hint_text(mut self, hint_text: impl Into<String>) -> Self
    pub fn desired_rows(mut self, desired_rows: usize) -> Self
    pub fn password(mut self, password: bool) -> Self
    pub fn read_only(mut self, read_only: bool) -> Self
    pub fn invalid(mut self, invalid: bool) -> Self
    pub fn password_toggle_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `singleline` | `String` をその場で編集する 1 行の入力。 |
| `multiline` | `String` をその場で編集する複数行の入力。最低 4 行を表示する。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `hint_text` | 何もないときに表示する。 |
| `desired_rows` | 複数行のみ：最低限表示する行数。`max_rows` まで伸び、その後はスクロールする。 |
| `password` | 1 行のみ：文字を隠し、表示ボタンを付ける。 |
| `read_only` | フォーカス、選択、コピーはできるが編集はできない。 |
| `invalid` | 無効の枠線を描き、値が無効だとスクリーンリーダーに伝える。 |
| `password_toggle_aria_label` | パスワード表示ボタンをスクリーンリーダーが読む名前。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |

最小の例：

```rust
pub fn text_edit(ui: &mut Ui, email: &mut String) {
    ui.add(TextEdit::singleline(email).hint_text("you@example.com"));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `TextEditStyle`

```rust
impl TextEditStyle {
    pub fn builder() -> TextEditStyleBuilder
}

impl TextEditStyleBuilder {
    pub fn variant(mut self, variant: TextEditVariant) -> Self
    pub fn size(mut self, size: TextEditSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> TextEditStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのバリアント、色、サイズの入力。色はフォーカス時の枠線に使う。 |
| `variant` | バリアント。 |
| `size` | サイズ。設定しなければ `Md`。 |
| `color` | テーマの色スケール（`colors.red` など）。`None` で既定の色。 |
| `font_family` | 描くフォント。名前は `font::set_default` と同じ。設定しなければ既定のフォント。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `min_height` | `f32` | 高さ。中身と `inner_margin` がそれ以上を必要とするときは高くなる。 |
| `inner_margin` | `egui::Margin` | 端と中身の間の余白。上下は `min_height` より高くなるときだけ効く。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `font` | `egui_component::font::Font` | 文字のフォント：`family`（`font::set_default` と同じフォント名。`None` は既定のフォント）、`size`、`weight`。 |
| `palette` | `InputPalette` | 状態ごとの背景、文字、枠線の色。 |
| `width` | `Option<f32>` | 固定幅。`None` なら使える幅いっぱい。 |
| `variant` | `TextEditVariant` | 控えめ、枠線、下線。 |
| `password_toggle_style` | `icon_button::IconButtonStyle` | パスワード表示ボタンのスタイル。 |
| `max_rows` | `Option<usize>` | 複数行の入力がスクロールし始めるまでに伸びる行数。 |

## アクセシビリティ

- **読み上げ：** テキスト入力。`TextEdit::multiline` なら複数行の入力、またはパスワード入力です。`invalid` で無効と示されます。パスワードの切り替えはボタンで、パスワードが見えている間は押された状態です。
- **キーボード：** Tab で止まり、パスワードの切り替えは次の停止位置です。Escape でフォーカスを外します。
- **名前の出どころ：** `aria_label`、または外側の `Field` のラベル。切り替えボタンは `password_toggle_aria_label` を使います。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
