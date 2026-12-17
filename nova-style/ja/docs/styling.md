# コンポーネントのスタイル

プリセットから始めて、高さから配色まで、コンポーネントのスタイルのどのフィールドも変えられます。

## プリセット

どのコンポーネントにも `Style` と、テーマから作られるプリセットがあります。ボタンには `new_solid_md` や `new_ghost_sm` のようにバリアントとサイズごとのプリセットがあり、さらに `new_solid_md_color(theme, theme.colors.red)` のようにカラースケールを受け取るものもあります。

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

## 1 つのフィールドだけ変える

スタイルはビルダーメソッドを持つただの構造体です。いちばん近いプリセットから始めて、違うフィールドだけ変えます：

```rust
pub fn custom(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        // A preset, then the fields this button changes.
        let pill = button::Style::new_solid_md(theme)
            .corner_radius(egui::CornerRadius::same(255))
            .padding_x(20.0);
        button::render(ui, "Rounded", pill, Default::default());
        // The same variant in another of the theme's color scales.
        let danger = button::Style::new_surface_md_color(theme, theme.colors.red);
        button::render(ui, "Delete", danger, Default::default());
        // A palette from a scale, set on any preset.
        let palette = theme.colors.green.to_button_palette(ButtonVariant::Outline);
        let done = button::Style::new_ghost_md(theme).palette(palette);
        button::render(ui, "Done", done, Default::default());
    });
}
```

フィールドは公開されているので、直接代入もできます：

```rust
let mut style = button::Style::new_outline_md(theme);
style.height = 40.0;
style.font_weight = FontWeight::SemiBold;
```

## 自分のプリセットにする

同じスタイルをあちこちで使うなら、アプリの中で名前を付けます。ただの関数です：

```rust
fn toolbar_button(theme: &Theme) -> button::Style {
    button::Style::new_ghost_sm(theme)
        .font_weight(FontWeight::Regular)
        .content_align(egui::Align::Min)
}
```

## スタイルとオプション

見た目は `Style` に、振る舞いは `Options` にあります。無効や読み込み中の状態、スクリーンリーダーでの名前、リンクの開き方などです。オプションには既定値があるので、たいていは `Default::default()` を渡します。

```rust
let options = button::Options::default().state(button::ButtonState::Loading);
button::render(ui, "Saving", button::Style::new_solid_md(theme), options);
```

> [!TIP]
> すべてのコンポーネントの見た目を変えたいときは[テーマ](theming.md)を変えます。スタイルは 1 つのコンポーネント、またはアプリの中の 1 種類のコンポーネントのためのものです。
