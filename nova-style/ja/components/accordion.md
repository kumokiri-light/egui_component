# Accordion

独立して開閉できるセクションで補足コンテンツを表示します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    let items = [
        ("Is it accessible?", "Yes. The header is a button and Enter or Space toggles it."),
        ("Is it styled?", "It comes with quiet defaults that match the other components."),
        ("Is it animated?", "Yes. It opens and closes smoothly."),
    ];
    // One item open at a time: the caller owns which one.
    with_state(ui, Some(0), |ui, open_item: &mut Option<usize>| {
        for (index, (title, body)) in items.into_iter().enumerate() {
            let mut open = *open_item == Some(index);
            accordion::render(
                ui,
                ui.scope_id().with(index),
                title,
                Some(&mut open),
                |ui| {
                    ui.label(body);
                    // The body has no padding of its own, so leave room above the line.
                    ui.add_space(8.0);
                },
                accordion::Style::new(theme),
                Default::default(),
            );
            if open {
                *open_item = Some(index);
            } else if *open_item == Some(index) {
                *open_item = None;
            }
            separator::render(ui, 1.0);
        }
    });
}
```

## 独立したセクション

各セクションは個別に開閉するので、同時に複数を開けます。

```rust
pub fn independent(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    // Without `open`, egui remembers each item's state by its ID.
    accordion::render(
        ui,
        ui.scope_id().with("shipping"),
        "Shipping",
        None,
        |ui| {
            ui.label("We ship to most countries within five working days.");
            ui.add_space(8.0);
        },
        accordion::Style::new(theme).show_body_guide(true),
        accordion::Options::default()
            .default_open(true)
            .description("Times and costs"),
    );
    separator::render(ui, 1.0);
    accordion::render(
        ui,
        ui.scope_id().with("returns"),
        "Returns",
        None,
        |ui| {
            ui.label("Not available for this order.");
            ui.add_space(8.0);
        },
        accordion::Style::new(theme),
        accordion::Options::default().disabled(true),
    );
}
```

## API

```rust
pub fn render<R>(
    ui: &mut Ui,
    id: Id,
    title: impl Into<WidgetText>,
    open: Option<&mut bool>,
    body: impl FnOnce(&mut Ui) -> R,
    style: Style,
    options: Options<'_>,
) -> egui::CollapsingResponse<R>
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id` | `Id` | 開いているかどうかをフレーム間で保持する。 |
| `title` | `impl Into<WidgetText>` | ヘッダーの文字。 |
| `open` | `Option<&mut bool>` | 呼び出し側が持つ開閉状態。`None` なら accordion 自身が保持する。 |
| `body` | `impl FnOnce(&mut Ui) -> R` | 開いている間、本文を描く。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn accordion(ui: &mut Ui, theme: &Theme, open: &mut bool) {
    accordion::render(
        ui,
        ui.scope_id().with("faq"),
        "Is it accessible?",
        Some(open),
        |ui| ui.label("Yes. Enter or Space toggles it."),
        accordion::Style::new(theme),
        accordion::Options::default(),
    );
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `background` | `Color32` | ヘッダーの背景。 |
| `hover_background` | `Color32` | ポインターが乗ったときのヘッダーの背景。 |
| `foreground` | `Color32` | タイトルと矢印の色。 |
| `stroke` | `Stroke` | 枠線。 |
| `corner_radius` | `egui::CornerRadius` | 角丸。 |
| `header_padding_y` | `i8` | タイトルの上下の余白。 |
| `body_indent` | `i8` | ガイド線を表示するときの本文の左インデント。 |
| `show_body_guide` | `bool` | 開いた本文の横に縦線を描く。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `description` | `Option<&'a str>` | `None` | タイトルの下の 2 行目の文字。 |
| `default_open` | `bool` | `false` | `open` を渡さない項目が最初に開いているか。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |

## アクセシビリティ

- **読み上げ：** 各見出しは開閉ボタンで、本文が開いているかを伝えます（`aria-expanded` と同様）。
- **キーボード：** Tab で各見出しに止まり、Space か Enter で開閉します。
- **名前の出どころ：** 見出しのタイトル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
