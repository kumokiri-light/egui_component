# Divider

Create structure and breathing room between pieces of content.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.label("Sign in with your email.");
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    divider::render(
        ui,
        |ui| text::render(ui, "OR CONTINUE WITH", muted, Default::default()),
        divider::Style::new(),
    );
    ui.label("Sign in with a passkey.");
}
```
