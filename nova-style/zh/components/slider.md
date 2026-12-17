# Slider

通过指针或键盘调整范围内的数值。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    with_state(ui, 50.0, |ui, volume: &mut f32| {
        let options = slider::Options::default().aria_label("Volume");
        slider::render(ui, volume, 0.0..=100.0, slider::Style::new(theme), options);
    });
    let mut value = 30.0;
    let disabled = slider::Options::default().disabled(true);
    slider::render(ui, &mut value, 0.0..=100.0, slider::Style::new(theme), disabled);
}
```

## 步长

设置 `step` 后数值按步长吸附。

```rust
pub fn step(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, 2.0, |ui, rating: &mut f32| {
        ui.horizontal(|ui| {
            let options = slider::Options::default().step(1.0).aria_label("Rating");
            slider::render(ui, rating, 0.0..=5.0, slider::Style::new(theme).width(200.0), options);
            ui.label(format!("{rating:.0} / 5"));
        });
    });
}
```

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
