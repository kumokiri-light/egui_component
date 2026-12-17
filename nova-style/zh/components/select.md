# Select

让用户从紧凑的选项集中进行选择。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let fruits = ["Apple", "Banana", "Blueberry", "Grapes", "Pineapple"];
    with_state(ui, None, |ui, picked: &mut Option<usize>| {
        let style = select::Style::new(theme, None, SelectSize::Md).width(Some(200.0));
        let id = ui.scope_id().with("fruit");
        let text = picked.map_or("", |i| fruits[i]);
        let options = select::Options::default().placeholder("Select a fruit");
        select::render(ui, id, text, style.clone(), options, |ui| {
            for (index, fruit) in fruits.into_iter().enumerate() {
                if select::render_item(ui, fruit, *picked == Some(index), &style, theme).clicked() {
                    *picked = Some(index);
                    egui::Popup::close_id(ui.ctx(), id);
                }
            }
        });
    });
}
```

## 尺寸

四种尺寸，高度与按钮和输入框一致。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (size, label) in [
            (SelectSize::Xs, "Extra small"),
            (SelectSize::Sm, "Small"),
            (SelectSize::Md, "Medium"),
            (SelectSize::Lg, "Large"),
        ] {
            let style = select::Style::new(theme, None, size).width(Some(128.0));
            select::render(ui, ui.scope_id().with(label), label, style, Default::default(), |_| {});
        }
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
