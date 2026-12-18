# Button

操作を実行するボタン。4 つのバリアントと 3 つのサイズがあり、無効状態と読み込み中の状態、左右どちらかのアイコンに対応します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        button::render(ui, "Solid", button::Style::new_solid_md(theme), Default::default());
        button::render(ui, "Surface", button::Style::new_surface_md(theme), Default::default());
        button::render(ui, "Outline", button::Style::new_outline_md(theme), Default::default());
        button::render(ui, "Ghost", button::Style::new_ghost_md(theme), Default::default());
    });
}
```

## サイズ

`xs` から `lg` までの 4 サイズ。同じサイズの入力やセレクトと高さがそろいます。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        button::render(ui, "Extra small", button::Style::new_outline_xs(theme), Default::default());
        button::render(ui, "Small", button::Style::new_outline_sm(theme), Default::default());
        button::render(ui, "Medium", button::Style::new_outline_md(theme), Default::default());
        button::render(ui, "Large", button::Style::new_outline_lg(theme), Default::default());
    });
}
```

## アイコン付き

アイコンはテキストのどちら側にも置けます。

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let style = button::Style::new_outline_md(theme).icon_left(ButtonIcon::Some(lucide::GIT_BRANCH));
        button::render(ui, "New branch", style, Default::default());
        let style = button::Style::new_solid_md(theme).icon_right(ButtonIcon::Some(lucide::ARROW_RIGHT));
        button::render(ui, "Continue", style, Default::default());
    });
}
```

## 状態

無効と読み込み中は `Options` で指定するので、一つの `Style` をどの状態でも使えます。

```rust
pub fn states(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let disabled = button::Options::default().state(ButtonState::Disable);
        button::render(ui, "Disabled", button::Style::new_outline_md(theme), disabled);
        let loading = button::Options::default().state(ButtonState::Loading);
        button::render(ui, "Saving", button::Style::new_solid_md(theme), loading);
        // The spinner can go at the end instead, in place of the icon there.
        let style = button::Style::new_outline_md(theme).icon_right(ButtonIcon::Some(lucide::ARROW_RIGHT));
        button::render(ui, "Sending", style, loading.spinner_side(Side::End));
    });
}
```

## バリアント

どのバリアントにも `xs`、`sm`、`md`、`lg` のプリセットがあります。既定はニュートラルなグレーで、`new_solid_md_color(theme, theme.colors.primary)` のような `_color` 付きのプリセットはテーマのカラースケールを使います。

```rust
let solid = button::Style::new_solid_md(theme);
let outline = button::Style::new_outline_md(theme);
let quiet = button::Style::new_ghost_sm(theme);
```

> [!TIP]
> `Style` が決めるのは見た目だけです。状態とスクリーンリーダーが読み上げる名前は `Options` に入れるので、読み込み中・無効・通常のどれでも同じ `Style` を使えます。

## API

```rust
pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options<'_>) -> egui::Response

pub fn match_button_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: ButtonVariant,
) -> ButtonPalette
```

| 関数 | 説明 |
| --- | --- |
| `render` | ボタンを描く。 |
| `match_button_palette` | バリアントとカラースケールに対応する色。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `text` | `&str` | ボタンの文字。アイコンだけのボタンでは空にする。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn button(ui: &mut Ui, theme: &Theme) {
    let style = button::Style::new_solid_md(theme);
    if button::render(ui, "Save", style, button::Options::default()).clicked() {
        // Save.
    }
}
```

## Style

プリセット：`new` `new_solid_xs` `new_solid_sm` `new_solid_md` `new_solid_lg` `new_surface_xs` `new_surface_sm` `new_surface_md` `new_surface_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_ghost_xs` `new_ghost_sm` `new_ghost_md` `new_ghost_lg`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。 多くは `new_solid_xs_color` のような `_color` 付きの版もあり、テーマのカラースケールで色を付ける。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `padding_x` | `f32` | 内容の左右の余白。 |
| `height` | `f32` | 高さ。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `text_size` | `f32` | 文字サイズ。 |
| `font_weight` | `FontWeight` | 文字の太さ。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `palette` | `ButtonPalette` | 状態ごとの背景、文字、枠線の色。 |
| `icon_left` | `ButtonIcon` | 文字の前のアイコン。 |
| `icon_right` | `ButtonIcon` | 文字の後のアイコン。 |
| `gap` | `f32` | アイコンと文字の間隔。 |
| `width` | `Option<f32>` | 固定幅。`None` なら内容に合わせる。 |
| `content_align` | `egui::Align` | ボタンが内容より広いときのアイコンと文字の位置。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `state` | `ButtonState` | `ButtonState::None` | `Disable` または `Loading`。`None` ならクリックできる。 |
| `spinner_side` | `Side` | `Side::Start` | 読み込みスピナーが置き換えるアイコンの側。 |
| `aria_label` | `Option<&'a str>` | `None` | 文字の代わりにスクリーンリーダーが読む名前。アイコンだけのときは必須。 |

## アクセシビリティ

- **読み上げ：** ボタン。
- **キーボード：** Tab で止まり、Space か Enter でクリックします。無効なボタンはどちらにも反応しません。
- **名前の出どころ：** テキスト、または代わりに `aria_label`。アイコンだけのボタンには `aria_label` が必要です。


