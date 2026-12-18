# Code

可读、可选择的代码，支持按语言进行语法高亮。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    // A `&str` draws read-only code; a `&mut String` would make it editable.
    let mut source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            code::render(ui, &mut source, "rs", code::Style::new(theme), Default::default());
        });
}
```
