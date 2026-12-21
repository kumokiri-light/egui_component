# Button

操作を実行するボタン。4 つのバリアントと 4 つのサイズがあり、無効状態と読み込み中の状態、左右どちらかのアイコンに対応します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        for (text, variant) in [
            ("Solid", ButtonVariant::Solid),
            ("Surface", ButtonVariant::Surface),
            ("Outline", ButtonVariant::Outline),
            ("Ghost", ButtonVariant::Ghost),
        ] {
            let style = ButtonStyle::builder().variant(variant).build(ui);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## サイズ

`xs` から `lg` までの 4 サイズ。同じサイズの入力やセレクトと高さがそろいます。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (text, size) in [
            ("Extra small", ButtonSize::Xs),
            ("Small", ButtonSize::Sm),
            ("Medium", ButtonSize::Md),
            ("Large", ButtonSize::Lg),
        ] {
            let style = ButtonStyle::builder().variant(ButtonVariant::Outline).size(size).build(ui);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## アイコン付き

アイコンはテキストのどちら側にも置けます。

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
        ui.add(Button::new("New branch").style(outline).icon_left(lucide::GIT_BRANCH));
        ui.add(Button::new("Continue").icon_right(lucide::ARROW_RIGHT));
    });
}
```

## 状態

無効なボタンは `ui.add_enabled(false, ..)` で追加し、`.loading(true)` でスピナーを出します。どちらもスタイルの一部ではないので、1 つの `ButtonStyle` をどの状態でも使えます。

```rust
pub fn states(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
        ui.add_enabled(false, Button::new("Disabled").style(outline.clone()));
        ui.add(Button::new("Saving").loading(true));
        // The spinner can go at the end instead, in place of the icon there.
        let sending = Button::new("Sending")
            .style(outline)
            .icon_right(lucide::ARROW_RIGHT)
            .loading(true)
            .spinner_side(Side::End);
        ui.add(sending);
    });
}
```

## バリアント

`ButtonStyle::builder()` はバリアント、サイズ、省略できるカラースケールを取ります。既定はニュートラルなグレーで、`colors.red` のようなテーマのスケールを渡すとその色になります：

```rust
let solid = ButtonStyle::builder().build(ui);
let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
let red = theme::current(ui).colors.red;
let danger = ButtonStyle::builder().color(red).build(ui);
```

> [!TIP]
> `ButtonStyle` が決めるのは見た目だけです。`palette` が色、`metrics` がサイズです。文字、アイコン、読み込み中の状態、スクリーンリーダーが読み上げる名前は `Button` で設定します。

## API

### `Button`

```rust
impl<'a> Button<'a> {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: ButtonStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn content_align(mut self, align: Align) -> Self
    pub fn loading(mut self, loading: bool) -> Self
    pub fn spinner_side(mut self, side: Side) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この文字のボタン。文字が空ならアイコンだけのボタンになる。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `icon_left` | 文字の前のアイコン。 |
| `icon_right` | 文字の後のアイコン。 |
| `width` | 固定幅。収まらない文字は省略記号で終わる。なければ内容に合わせる。 |
| `content_align` | ボタンが内容より広いときのアイコンと文字の位置。 |
| `loading` | アイコンの代わりにスピナーを表示する。フォーカスは保つがクリックは無視する。 |
| `spinner_side` | 読み込み中のスピナーが置き換えるアイコン。既定では文字の前のもの。 |
| `aria_label` | 文字の代わりにスクリーンリーダーが読む名前。アイコンだけのときは必須。 |

最小の例：

```rust
pub fn button(ui: &mut Ui) {
    if ui.add(Button::new("Save")).clicked() {
        // Save.
    }
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `ButtonStyle`

```rust
impl ButtonStyle {
    pub fn builder() -> ButtonStyleBuilder
}

impl ButtonStyleBuilder {
    pub fn variant(mut self, variant: ButtonVariant) -> Self
    pub fn size(mut self, size: ButtonSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> ButtonStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのバリアント、色、サイズのボタン。色がなければ前景色。 |
| `variant` | バリアント。 |
| `size` | サイズ。設定しなければ `Md`。 |
| `color` | テーマの色スケール（`colors.red` など）。`None` で既定の色。 |
| `font_family` | 描くフォント。名前は `font::set_default` と同じ。設定しなければ既定のフォント。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `palette` | `ButtonPalette` | 状態ごとの背景、文字、枠線の色。 |
| `metrics` | `ButtonMetrics` | 最小の高さ、内側の余白、文字とアイコンのサイズ、角丸、アイコンとの間隔。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |
| `font` | `Font` | 文字のフォント：`family`（`font::set_default` と同じフォント名。`None` は既定のフォント）、`size`、`weight`。 |

## アクセシビリティ

- **読み上げ：** ボタン。
- **キーボード：** Tab で止まり、Space か Enter でクリックします。`ui.add_enabled(false, ..)` で追加した無効なボタンはどちらにも反応しません。
- **名前の出どころ：** テキスト、または代わりに `aria_label`。アイコンだけのボタンには `aria_label` が必要です。


