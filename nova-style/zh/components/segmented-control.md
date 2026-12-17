# Segmented Control

从紧凑的选项组中选择一项。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let choices = [
        (Range::Day, "Day"),
        (Range::Week, "Week"),
        (Range::Month, "Month"),
        (Range::Year, "Year"),
    ];
    // The selected block slides to the new choice.
    with_state(ui, Range::Week, |ui, range| {
        segmented_control::render(ui, range, &choices, segmented_control::Style::new(theme), Default::default());
    });
    let mut range = Range::Month;
    let disabled = segmented_control::Options::default().disabled(true);
    segmented_control::render(ui, &mut range, &choices, segmented_control::Style::new(theme), disabled);
}
```

## 颜色

`Style::new_color` 可以使用主题中的任意色阶。

```rust
pub fn colors(ui: &mut egui::Ui, theme: &Theme) {
    let choices = [(0, "List"), (1, "Board"), (2, "Calendar")];
    with_state(ui, 1, |ui, view: &mut i32| {
        let style = segmented_control::Style::new_color(theme, theme.colors.gray);
        segmented_control::render(ui, view, &choices, style, Default::default());
    });
    with_state(ui, 0, |ui, view: &mut i32| {
        let style = segmented_control::Style::new_color(theme, theme.colors.green);
        segmented_control::render(ui, view, &choices, style, Default::default());
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
