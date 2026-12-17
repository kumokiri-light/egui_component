# Navigation

适用于侧边栏和目录的导航项，支持键盘操作。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        navigation::group(ui, "Settings", |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                let style = navigation::Style::new(theme);
                if navigation::render(ui, label, *current == index, style, Default::default()).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
