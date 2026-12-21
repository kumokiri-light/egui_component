# Accordion

独立して開閉できるセクションで補足コンテンツを表示します。

```rust
pub fn preview(ui: &mut egui::Ui) {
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
            Accordion::new(title).open(&mut open).show(ui, |ui| {
                ui.label(body);
                // The body has no padding of its own, so leave room above the line.
                ui.add_space(8.0);
            });
            if open {
                *open_item = Some(index);
            } else if *open_item == Some(index) {
                *open_item = None;
            }
            ui.add(Separator::new());
        }
    });
}
```

## 独立したセクション

各セクションは個別に開閉するので、同時に複数を開けます。

```rust
pub fn independent(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    // Without `open`, egui remembers each item's state by its ID.
    let style = AccordionStyle {
        show_body_guide: true,
        ..AccordionStyle::builder().build(ui)
    };
    Accordion::new("Shipping")
        .description("Times and costs")
        .default_open(true)
        .style(style)
        .show(ui, |ui| {
            ui.label("We ship to most countries within five working days.");
            ui.add_space(8.0);
        });
    ui.add(Separator::new());
    ui.add_enabled_ui(false, |ui| {
        Accordion::new("Returns").show(ui, |ui| {
            ui.label("Not available for this order.");
            ui.add_space(8.0);
        });
    });
}
```

## API

### `Accordion`

```rust
impl<'a> Accordion<'a> {
    pub fn new(title: impl Into<WidgetText>) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: AccordionStyle) -> Self
    pub fn description(mut self, description: impl Into<String>) -> Self
    pub fn default_open(mut self, default_open: bool) -> Self
    pub fn open(mut self, open: &'a mut bool) -> Self
    pub fn show<R>(self, ui: &mut Ui, body: impl FnOnce(&mut Ui) -> R) -> CollapsingResponse<R>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | このタイトルのアコーディオン。`id_salt` がなければタイトルでも区別する。 |
| `id_salt` | 同じタイトルのアコーディオンを区別する。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `description` | タイトルの下の 2 行目の文字。 |
| `default_open` | `open` がないものを最初に開いておくか。 |
| `open` | 開閉状態をあなたの `bool` に持たせ、グループで一つだけ開いておける。なければ egui がそれぞれの状態を持つ。 |
| `show` | ヘッダーを描き、開いている間は本文も描く。 |

最小の例：

```rust
pub fn accordion(ui: &mut Ui, open: &mut bool) {
    Accordion::new("Is it accessible?")
        .open(open)
        .show(ui, |ui| ui.label("Yes. Enter or Space toggles it."));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `AccordionStyle`

```rust
impl AccordionStyle {
    pub fn builder() -> AccordionStyleBuilder
}

impl AccordionStyleBuilder {
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> AccordionStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `font_family` | 描くフォント。名前は `font::set_default` と同じ。設定しなければ既定のフォント。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |
| `fill` | `Color32` | ヘッダーの背景。 |
| `hover_fill` | `Color32` | ポインターが乗ったときのヘッダーの背景。 |
| `text_color` | `Color32` | タイトルとシェブロンの色。 |
| `font` | `egui_component::font::Font` | 文字のフォント：`family`（`font::set_default` と同じフォント名。`None` は既定のフォント）、`size`、`weight`。 |
| `stroke` | `Stroke` | 枠線。 |
| `corner_radius` | `egui::CornerRadius` | 角丸。 |
| `header_padding_y` | `i8` | タイトルの上下の余白。 |
| `body_indent` | `i8` | ガイドを表示するときの本文の左インデント。 |
| `show_body_guide` | `bool` | 開いた本文の横に縦線を描く。 |

## アクセシビリティ

- **読み上げ：** 各ヘッダーは本文が開いているかを伝える開閉ボタン。`aria-expanded` と同じです。
- **キーボード：** Tab で各ヘッダーに止まり、Space か Enter で開閉します。
- **名前の出どころ：** ヘッダーのタイトル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
