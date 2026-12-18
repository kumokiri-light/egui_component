# Icon Button

操作状態を調整できるコンパクトなアイコンアクション。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        icon_button::render(ui, lucide::PLUS, "Add", icon_button::Style::new_solid_md(theme));
        icon_button::render(ui, lucide::PENCIL, "Edit", icon_button::Style::new_surface_md(theme));
        icon_button::render(ui, lucide::SHARE, "Share", icon_button::Style::new_outline_md(theme));
        let response = icon_button::render(ui, lucide::TRASH, "Delete", icon_button::Style::new_ghost_md(theme));
        // The aria label is not drawn, so a tooltip names the action for sighted users.
        tooltip::render(
            &response,
            |ui| {
                text::render(ui, "Delete", text::Style::new(theme), Default::default());
            },
            &tooltip::Style::new(theme),
            Default::default(),
        );
    });
}
```

## サイズ

ボタンのサイズに合わせた正方形のボタン。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for style in [
            icon_button::Style::new_outline_xs(theme),
            icon_button::Style::new_outline_sm(theme),
            icon_button::Style::new_outline_md(theme),
            icon_button::Style::new_outline_lg(theme),
        ] {
            icon_button::render(ui, lucide::SETTINGS, "Settings", style);
        }
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    icon: egui::ImageSource,
    aria_label: &str,
    style: Style,
) -> egui::Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `icon` | `egui::ImageSource` | アイコン。`lucide::TRASH` など。 |
| `aria_label` | `&str` | スクリーンリーダー用の名前。ボタンに文字がないので必須。 |
| `style` | `Style` | 見た目。プリセットから始める。 |

最小の例：

```rust
pub fn icon_button(ui: &mut Ui, theme: &Theme) {
    let style = icon_button::Style::new_ghost_md(theme);
    if icon_button::render(ui, lucide::TRASH, "Delete", style).clicked() {
        // Delete.
    }
}
```

## Style

プリセット：`new` `new_solid_xs` `new_solid_sm` `new_solid_md` `new_solid_lg` `new_surface_xs` `new_surface_sm` `new_surface_md` `new_surface_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_ghost_xs` `new_ghost_sm` `new_ghost_md` `new_ghost_lg`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。 多くは `new_solid_xs_color` のような `_color` 付きの版もあり、テーマのカラースケールで色を付ける。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `width` | `f32` | 幅。 |
| `height` | `f32` | 高さ。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `palette` | `ButtonPalette` | 状態ごとの背景、文字、枠線の色。 |

## アクセシビリティ

- **読み上げ：** ボタン。
- **キーボード：** Tab で止まり、Space か Enter でクリックします。
- **名前の出どころ：** 引数 `aria_label`。アイコンしか見えないので必須です。


