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

## Options

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `state` | `ButtonState` | `None`、`Disable`、`Loading` のいずれか |
| `spinner_side` | `Side` | `Start`（既定）または `End`：読み込みスピナーが置き換えるアイコンの側 |
| `aria_label` | `Option<&str>` | スクリーンリーダーが読み上げる名前。既定はボタンの文字 |
