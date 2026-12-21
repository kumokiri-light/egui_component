# Font

Load font families with every weight, with fallbacks for other scripts.

`font::add` puts your families and their weights into egui's font table, so components can draw Regular, Medium, SemiBold or Bold text from one family.

```rust
pub fn preview(ui: &mut egui::Ui) {
    for weight in [
        FontWeight::Regular,
        FontWeight::Medium,
        FontWeight::SemiBold,
        FontWeight::Bold,
    ] {
        let style = TextStyle {
            font_weight: weight,
            size: 18.0,
            ..TextStyle::builder().build(ui)
        };
        ui.add(Text::new(format!("{weight:?}: The quick brown fox")).style(style));
    }
}
```

[View details](../docs/fonts.md)
