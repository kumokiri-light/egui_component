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

## 图标

`Choice::new(value, label).icon(icon)` 在文字前显示图标，`Choice::icon_only(value, icon, label)` 只显示图标，是一个正方形，读屏器按 `label` 朗读。两种都可以和纯文字选项放在同一组里，普通的 `(value, label)` 元组照样能用。

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    // An icon before the text, or an icon alone that screen readers name by its label.
    with_state(ui, 0, |ui, page: &mut i32| {
        let choices = [
            Choice::new(0, "Home").icon(lucide::HOUSE),
            Choice::new(1, "Profile").icon(lucide::USER),
            Choice::new(2, "Settings").icon(lucide::SETTINGS),
        ];
        segmented_control::render(ui, page, &choices, segmented_control::Style::new(theme), Default::default());
    });
    // The kinds mix in one group.
    with_state(ui, 0, |ui, view: &mut i32| {
        let choices = [
            Choice::icon_only(0, lucide::LAYOUT_GRID, "Grid"),
            Choice::icon_only(1, lucide::LIST, "List"),
            Choice::new(2, "Timeline"),
        ];
        segmented_control::render(ui, view, &choices, segmented_control::Style::new(theme), Default::default());
    });
}
```

## API

```rust
pub fn render<'a, T: Copy + PartialEq + 'a, C: Clone + Into<Choice<'a, T>>>(
    ui: &mut egui::Ui,
    value: &mut T,
    choices: &[C],
    style: Style,
    options: Options,
) -> egui::Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut egui::Ui` | 绘制所在的 `Ui`。 |
| `value` | `&mut T` | 选中的值，用户选择时写入。 |
| `choices` | `&[C]` | 选项，可以是 `(value, label)` 对或 `Choice`。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn segmented_control(ui: &mut Ui, theme: &Theme, view: &mut u8) {
    let choices = [(0, "List"), (1, "Board")];
    let style = segmented_control::Style::new(theme);
    segmented_control::render(ui, view, &choices, style, Default::default());
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。 多数预设还有带 `_color` 后缀的版本，例如 `new_color`，用主题里的色阶上色。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `selected` | `button::Style` | 选中项的样式；它的背景就是滑动的指示块。 |
| `unselected` | `button::Style` | 其他选项的样式。 |
| `track_fill` | `Color32` | 选项后面轨道的背景。 |
| `track_stroke` | `Stroke` | 轨道的边框。 |
| `track_corner_radius` | `CornerRadius` | 轨道的圆角。 |
| `track_padding` | `f32` | 轨道边缘和选项之间的间距。 |
| `gap` | `f32` | 两个选项之间的间距。 |
| `animation` | `Option<Spring>` | 指示块如何滑到新选项；`None` 立即移动。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |

## 无障碍

- **读屏器读作：** 单选组；每个选项是单选按钮，选中时为已选。
- **键盘：** 整组只占一个 Tab 停靠点，停在已选项上。方向键移动并选中，到两端会循环。
- **名称来源：** 每个选项的标签，只显示图标的选项也一样。整组没有自己的名称，放进 `field` 来命名。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
