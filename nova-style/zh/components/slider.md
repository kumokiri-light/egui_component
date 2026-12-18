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

## API

```rust
pub fn render(
    ui: &mut Ui,
    value: &mut f32,
    range: RangeInclusive<f32>,
    style: Style,
    options: Options<'_>,
) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `value` | `&mut f32` | 值，用户拖动时写入。 |
| `range` | `RangeInclusive<f32>` | 最小值和最大值。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn slider(ui: &mut Ui, theme: &Theme, volume: &mut f32) {
    let options = slider::Options::default().aria_label("Volume");
    slider::render(ui, volume, 0.0..=100.0, slider::Style::new(theme), options);
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `width` | `f32` | 宽度。 |
| `height` | `f32` | 响应指针的区域高度。 |
| `track_height` | `f32` | 轨道粗细。 |
| `thumb_radius` | `f32` | 滑块半径。 |
| `track_color` | `Color32` | 空轨道的颜色。 |
| `fill_color` | `Color32` | 已填充部分的颜色。 |
| `thumb_color` | `Color32` | 滑块的颜色。 |
| `thumb_stroke` | `egui::Stroke` | 滑块的边框。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `step` | `Option<f32>` | `None` | 方向键每次移动的量；拖动不对齐步长。 |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |

## 无障碍

- **读屏器读作：** 滑块，读出当前值、范围和步长。
- **键盘：** Tab 停靠点。方向键移动一步，Home 和 End 到两端。
- **名称来源：** `aria_label`，或外层 `field` 的标签。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
