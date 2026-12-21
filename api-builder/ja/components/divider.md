# Divider

コンテンツの間に構造と余白を作ります。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    ui.label("Sign in with your email.");
    let theme = egui_component::theme::current(ui);
    let muted = TextStyle {
        font: Font::new(theme.text_size.sm, FontWeight::Regular),
        color: theme.colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    Divider::new().show(ui, |ui| ui.add(Text::new("OR CONTINUE WITH").style(muted)));
    ui.label("Sign in with a passkey.");
}
```

## API

### `Divider`

```rust
impl Divider {
    pub fn new() -> Self
    pub fn ratio(mut self, ratio: f32) -> Self
    pub fn item_spacing(mut self, spacing: f32) -> Self
    pub fn show(self, ui: &mut Ui, content: impl FnOnce(&mut Ui) -> Response) -> Response
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | 区切り線。 |
| `ratio` | 線の長さ。幅に対する割合。 |
| `item_spacing` | 内容の両側の間隔。 |
| `show` | 内容を描き、両側に線を引く。内容のレスポンスを返す。 |

最小の例：

```rust
pub fn divider(ui: &mut Ui) {
    Divider::new().show(ui, |ui| ui.label("or"));
}
```

## アクセシビリティ

- **読み上げ：** 独自のロールはなく、中の内容がそのまま読まれます。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** なし。


