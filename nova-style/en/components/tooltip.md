# Tooltip

Helpful context, revealed when it is needed.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let response = button::render(ui, "Hover", button::Style::new_outline_md(theme), Default::default());
    tooltip::render(
        &response,
        |ui| {
            text::render(ui, "Add to library", text::Style::new(theme), Default::default());
        },
        &tooltip::Style::new(theme),
        Default::default(),
    );
}
```
