# Segmented Control

从紧凑的选项组中选择一项。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let choices = [
        (Range::Day, "Day"),
        (Range::Week, "Week"),
        (Range::Month, "Month"),
        (Range::Year, "Year"),
    ];
    // The selected block slides to the new choice.
    with_state(ui, Range::Week, |ui, range| {
        ui.add(SegmentedControl::new(range, choices));
    });
    let mut range = Range::Month;
    ui.add_enabled(false, SegmentedControl::new(&mut range, choices));
}
```

## 颜色

`SegmentedControlStyle::builder().color(colors.green).build(ui)` 可以使用主题中的任意色阶。它的 `selected` 和 `unselected` 字段是完整的 `ButtonStyle`，也就是选项在两种状态下的外观。

```rust
pub fn colors(ui: &mut egui::Ui) {
    let colors = egui_component::theme::current(ui).colors;
    let choices = [(0, "List"), (1, "Board"), (2, "Calendar")];
    with_state(ui, 1, |ui, view: &mut i32| {
        let style = SegmentedControlStyle::builder().color(colors.gray).build(ui);
        ui.add(SegmentedControl::new(view, choices).style(style));
    });
    with_state(ui, 0, |ui, view: &mut i32| {
        let style = SegmentedControlStyle::builder().color(colors.green).build(ui);
        ui.add(SegmentedControl::new(view, choices).style(style));
    });
}
```

## 图标

`Choice::new(value, label).icon(icon)` 在文字前显示图标，`Choice::icon_only(value, icon, label)` 只显示图标，是一个正方形，读屏器按 `label` 朗读。两种都可以和纯文字选项放在同一组里，普通的 `(value, label)` 元组照样能用。

```rust
pub fn icons(ui: &mut egui::Ui) {
    // An icon before the text, or an icon alone that screen readers name by its label.
    with_state(ui, 0, |ui, page: &mut i32| {
        let choices = [
            Choice::new(0, "Home").icon(lucide::HOUSE),
            Choice::new(1, "Profile").icon(lucide::USER),
            Choice::new(2, "Settings").icon(lucide::SETTINGS),
        ];
        ui.add(SegmentedControl::new(page, choices));
    });
    // The kinds mix in one group.
    with_state(ui, 0, |ui, view: &mut i32| {
        let choices = [
            Choice::icon_only(0, lucide::LAYOUT_GRID, "Grid"),
            Choice::icon_only(1, lucide::LIST, "List"),
            Choice::new(2, "Timeline"),
        ];
        ui.add(SegmentedControl::new(view, choices));
    });
}
```

## API

### `Choice`

```rust
impl<'a, T> Choice<'a, T> {
    pub fn new(value: T, label: impl Into<String>) -> Self
    pub fn icon_only(value: T, icon: impl Into<egui::ImageSource<'a>>, label: impl Into<String>) -> Self
    pub fn icon(mut self, icon: impl Into<egui::ImageSource<'a>>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 显示这个标签的选项。 |
| `icon_only` | 只显示图标的方形选项；标签是给屏幕阅读器的名称。 |
| `icon` | 在标签前显示图标，或替换 `icon_only` 选项的图标。 |

### `SegmentedControl`

```rust
impl<'a, T: Copy + PartialEq> SegmentedControl<'a, T> {
    pub fn new<C: Into<Choice<'a, T>>>(value: &'a mut T, choices: impl IntoIterator<Item = C>) -> Self
    pub fn style(mut self, style: SegmentedControlStyle) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 用户选择时写入选中的值；选项是 `(值, 标签)` 对或 `Choice`。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |

最小示例：

```rust
pub fn segmented_control(ui: &mut Ui, view: &mut u8) {
    ui.add(SegmentedControl::new(view, [(0, "List"), (1, "Board")]));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `SegmentedControlStyle`

```rust
impl SegmentedControlStyle {
    pub fn builder() -> SegmentedControlStyleBuilder
}

impl SegmentedControlStyleBuilder {
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> SegmentedControlStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 淡色轨道上的选项，选中项在某个颜色的胶囊上；默认主色。 |
| `color` | 主题里的一个色阶，比如 `colors.red`，或 `None` 用默认颜色。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `selected` | `ButtonStyle` | 选中项的样式；它的背景就是滑动的指示块。 |
| `unselected` | `ButtonStyle` | 其他选项的样式。 |
| `track_fill` | `Color32` | 选项后面轨道的背景。 |
| `track_stroke` | `Stroke` | 轨道的边框。 |
| `track_corner_radius` | `CornerRadius` | 轨道的圆角。 |
| `track_inner_margin` | `Margin` | 轨道边缘和选项之间的留白。 |
| `item_spacing` | `f32` | 两个选项之间的间距。 |
| `animation` | `Option<Spring>` | 指示块滑到新选项的方式；`None` 立即移动。 |

## 无障碍

- **读屏器读作：** 单选组；每个选项是单选按钮，选中时为已勾选。
- **键盘：** 整组是一个 Tab 停靠点，落在选中项上。方向键移动并选中，到两端时循环。
- **名称来源：** 每个选项的标签，只显示图标的选项也是。整组本身没有名称；放进 `Field` 给它命名。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
