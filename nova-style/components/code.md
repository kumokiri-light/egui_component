# Code

Readable, selectable code with language-aware syntax highlighting.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            code::render(ui, source, "rs", code::Style::new(theme), Default::default());
        });
}
```
