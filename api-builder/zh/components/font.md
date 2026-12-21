# Font

加载带所有字重的字体家族，并为其他文字设置后备字体。

`font::add` 把你的字体族和字重放进 egui 的字体表，让组件可以用同一个字体族画出 Regular、Medium、SemiBold 或 Bold 的文字。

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

[查看详情](../docs/fonts.md)
