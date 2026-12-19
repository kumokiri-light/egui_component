# Slider

通过指针或键盘调整范围内的数值。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    with_state(ui, 50.0, |ui, volume: &mut f32| {
        ui.add(Slider::new(volume, 0.0..=100.0).aria_label("Volume"));
    });
    let mut value = 30.0;
    ui.add_enabled(false, Slider::new(&mut value, 0.0..=100.0));
}
```

## 步长

设置 `step` 后数值按步长吸附。

```rust
pub fn step(ui: &mut egui::Ui) {
    with_state(ui, 2.0, |ui, rating: &mut f32| {
        ui.horizontal(|ui| {
            let style = SliderStyle {
                width: 200.0,
                ..SliderStyle::from_theme(ui)
            };
            let slider = Slider::new(rating, 0.0..=5.0).style(style).step(1.0).aria_label("Rating");
            ui.add(slider);
            ui.label(format!("{rating:.0} / 5"));
        });
    });
}
```

## API

### `Slider`

```rust
impl<'a> Slider<'a> {
    pub fn new(value: &'a mut f32, range: RangeInclusive<f32>) -> Self
    pub fn style(mut self, style: SliderStyle) -> Self
    pub fn step(mut self, step: f32) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 用户拖动时写入值，范围是区间的最小值到最大值。 |
| `style` | 外观。`from_theme` 给出主题的外观；传入前可以改任意字段。 |
| `step` | 方向键每次移动的量；拖动不吸附。 |
| `aria_label` | 给屏幕阅读器读的名称，类似 `aria-label`；不会绘制出来。 |

最小示例：

```rust
pub fn slider(ui: &mut Ui, volume: &mut f32) {
    ui.add(Slider::new(volume, 0.0..=100.0).aria_label("Volume"));
}
```

## 样式

样式是普通数据。`from_theme` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题构建它；所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`，再传给 `.style()`。

### `SliderStyle`

```rust
impl SliderStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `from_theme` | 主题的滑块：浅色滑钮，外圈是主色。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `width` | `f32` | 宽度。 |
| `height` | `f32` | 响应指针的区域高度。 |
| `track_height` | `f32` | 轨道粗细。 |
| `thumb_radius` | `f32` | 滑钮半径。 |
| `track_fill` | `Color32` | 空轨道的颜色。 |
| `fill` | `Color32` | 已填充部分的颜色。 |
| `thumb_fill` | `Color32` | 滑钮颜色。 |
| `thumb_stroke` | `egui::Stroke` | 滑钮边框。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 滑块，带有值、范围和步长。
- **键盘：** Tab 停靠点。方向键移动一步，Home 和 End 跳到两端。
- **名称来源：** `aria_label`，或外层 `Field` 的标签。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
