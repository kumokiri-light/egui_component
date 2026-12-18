# Link

URL を開くテキストまたはボタン。スクリーンリーダーにはリンクとして読まれます。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let new_tab = link::Options::default().open(Some(link::Target::NewTab));
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 4.0;
        text::render(ui, "Built with", text::Style::new(theme), Default::default());
        link::render(ui, "egui", "https://github.com/emilk/egui", link::Style::new(theme), new_tab);
    });
    let style = link::Style::new_subtle(theme).icon_right(lucide::ARROW_RIGHT);
    link::render(ui, "Read the docs", "https://docs.rs/egui", style, new_tab);
}
```

## ボタン風

ボタンの見た目でも、リンクとして読み上げられます。

```rust
pub fn buttons(ui: &mut egui::Ui, theme: &Theme) {
    // A link that looks like a button is still announced as a link.
    let new_tab = link::Options::default().open(Some(link::Target::NewTab));
    ui.horizontal(|ui| {
        let style = link::Style::button(button::Style::new_solid_md(theme));
        link::render(ui, "Get started", "https://docs.rs/egui_component", style, new_tab);
        let style = link::Style::button(button::Style::new_outline_md(theme));
        link::render(ui, "GitHub", "https://github.com/March-mitsuki/egui_component", style, new_tab);
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, text: &str, href: &str, style: Style, options: Options<'_>) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `text` | `&str` | リンクの文字。 |
| `href` | `&str` | 開く URL。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn link(ui: &mut Ui, theme: &Theme) {
    let href = "https://github.com/emilk/egui";
    link::render(
        ui,
        "egui on GitHub",
        href,
        link::Style::new(theme),
        link::Options::default(),
    );
}
```

## Style

プリセット：`new` `new_subtle`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `color` | `Color32` | 文字色。 |
| `hover_color` | `Color32` | ポインターが乗ったときの文字色。 |
| `size` | `f32` | 文字サイズ。 |
| `font_family` | `String` | `FontManager` に登録したフォントファミリー。 |
| `font_weight` | `FontWeight` | 文字の太さ。 |
| `underline` | `Underline` | 文字に下線を引くタイミング。 |
| `icon_right` | `Option<ImageSource<'static>>` | 文字の後のアイコン。 |
| `gap` | `f32` | 文字とアイコンの間隔。 |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `button` | `Option<button::Style>` | このスタイルでリンクをボタンとして描く。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `open` | `Option<Target>` | `Some(Target::SameTab)` | URL を開く場所。`None` なら開かず、アプリ内で処理するリンクに使う。 |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |

## アクセシビリティ

- **読み上げ：** リンク。
- **キーボード：** Tab で止まり、Enter で開きます。
- **名前の出どころ：** テキスト、または代わりに `aria_label`。


