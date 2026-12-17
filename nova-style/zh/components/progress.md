# Progress

显示确定进度或未知总量的任务进度。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.spacing_mut().item_spacing.y = 16.0;
    for value in [0.25, 0.6, 1.0] {
        progress::render(ui, Some(value), progress::Style::new(theme), Default::default());
    }
}
```

## 不确定进度

总量未知时传入 `None`。

```rust
pub fn indeterminate(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    // `None` when the total is unknown.
    let options = progress::Options::default().aria_label("Loading");
    progress::render(ui, None, progress::Style::new(theme), options);
}
```
