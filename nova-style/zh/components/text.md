# Text

支持主题颜色、字重、下划线与删除线、可点击文字和字体管理的排版。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    text::render(ui, "The quick brown fox", text::Style::new_heading(theme), Default::default());
    text::render(
        ui,
        "Jumps over the lazy dog. Text wraps to the width it is given.",
        text::Style::new(theme),
        Default::default(),
    );
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    text::render(ui, "Last updated two days ago", muted, Default::default());
}
```

## 字号

字号来自主题，从 `xs` 到 `xl`。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    for (size, weight) in [
        (theme.text_size.xl, FontWeight::Bold),
        (theme.text_size.lg, FontWeight::Medium),
        (theme.text_size.md, FontWeight::Regular),
        (theme.text_size.sm, FontWeight::Regular),
        (theme.text_size.xs, FontWeight::Regular),
    ] {
        let style = text::Style::new(theme).size(size).font_weight(weight);
        text::render(ui, &format!("{size}pt text"), style, Default::default());
    }
}
```
