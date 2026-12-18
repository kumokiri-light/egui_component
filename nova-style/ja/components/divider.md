# Divider

コンテンツの間に構造と余白を作ります。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.label("Sign in with your email.");
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    divider::render(
        ui,
        |ui| text::render(ui, "OR CONTINUE WITH", muted, Default::default()),
        divider::Style::new(),
    );
    ui.label("Sign in with a passkey.");
}
```

## API

```rust
pub fn render(ui: &mut Ui, content: impl FnOnce(&mut Ui) -> egui::Response, style: Style)
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `content` | `impl FnOnce(&mut Ui) -> egui::Response` | 線の中央に置く内容を描く。ラベルなど。 |
| `style` | `Style` | 見た目。プリセットから始める。 |

最小の例：

```rust
pub fn divider(ui: &mut Ui) {
    divider::render(ui, |ui| ui.label("or"), divider::Style::new());
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `ratio` | `f32` | 幅に対する線の長さの割合。 |
| `content_padding` | `f32` | 内容の両側の余白。 |

## アクセシビリティ

- **読み上げ：** 固有の役割はなく、中の内容がそのまま読まれます。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** なし。


