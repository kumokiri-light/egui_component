# Checkbox

1 つ以上の選択肢を選び、部分選択には中間状態を表示します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, true, |ui, accepted: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Accept terms and conditions");
        checkbox::render(ui, accepted, style, options);
    });
    with_state(ui, false, |ui, notify: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Email me about updates");
        checkbox::render(ui, notify, style, options);
    });
    let mut off = false;
    let disabled = checkbox::Options::default().label("Disabled").disabled(true);
    checkbox::render(ui, &mut off, checkbox::Style::new_md(theme), disabled);
}
```

## すべて選択

子の一部だけが選ばれているとき、親は中間状態になります。

```rust
pub fn select_all(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, [true, false, true], |ui, items: &mut [bool; 3]| {
        let checked = items.iter().filter(|c| **c).count();
        let mut all = checked == items.len();
        // A dash while only some are checked.
        let options = checkbox::Options::default()
            .label("All files")
            .indeterminate(checked > 0 && !all);
        if checkbox::render(ui, &mut all, checkbox::Style::new_md(theme), options).changed()
        {
            *items = [all; 3];
        }
        ui.indent("files", |ui| {
            for (item, name) in items.iter_mut().zip(["notes.md", "draft.pdf", "photo.png"]) {
                let options = checkbox::Options::default().label(name);
                checkbox::render(ui, item, checkbox::Style::new_md(theme), options);
            }
        });
    });
}
```

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
