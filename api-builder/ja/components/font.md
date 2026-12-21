# Font

すべての太さを持つフォントファミリーを読み込み、ほかの文字のフォールバックを設定します。

`font::add` はフォントファミリーと太さを egui のフォント表に入れます。コンポーネントは 1 つのファミリーから Regular、Medium、SemiBold、Bold の文字を描けます。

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

[詳しく見る](../docs/fonts.md)
