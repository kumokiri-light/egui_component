# Field

ラベル、操作、検証を一貫したレイアウトに。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        field::render(
            ui,
            "Email",
            |ui| {
                let style = text_edit::Style::new_outline_md(theme).width(Some(ui.available_width()));
                let options = text_edit::Options::default().placeholder("you@example.com");
                text_edit::render(ui, email, style, options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
}
```

## 横並び

ラベルを操作の横に置きます。設定一覧に向いています。

```rust
pub fn horizontal(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    // Clicking a label focuses its control, and toggles a switch.
    with_state(ui, true, |ui, on: &mut bool| {
        field::render(
            ui,
            "Notifications",
            |ui| switch::render(ui, on, switch::Style::new(theme), Default::default()),
            field::Style::new(theme),
        );
    });
    with_state(ui, String::from("Ada"), |ui, name: &mut String| {
        field::render(
            ui,
            "Display name",
            |ui| text_edit::render(ui, name, text_edit::Style::new_outline_md(theme), Default::default()),
            field::Style::new(theme),
        );
    });
}
```

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
