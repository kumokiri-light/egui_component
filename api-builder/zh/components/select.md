# Select

让用户从紧凑的选项集中进行选择。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let fruits = ["Apple", "Banana", "Blueberry", "Grapes", "Pineapple"];
    with_state(ui, None, |ui, picked: &mut Option<usize>| {
        let style = SelectStyle {
            width: Some(200.0),
            ..SelectStyle::builder().build(ui)
        };
        let text = picked.map_or("", |i| fruits[i]);
        // Clicking an item closes the popup.
        Select::new("fruit", text)
            .style(style)
            .hint_text("Select a fruit")
            .show(ui, |ui| {
                for (index, fruit) in fruits.into_iter().enumerate() {
                    if ui.add(SelectItem::new(fruit, *picked == Some(index))).clicked() {
                        *picked = Some(index);
                    }
                }
            });
    });
}
```

## 尺寸

四种尺寸，高度与按钮和输入框一致。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (size, label) in [
            (SelectSize::Xs, "Extra small"),
            (SelectSize::Sm, "Small"),
            (SelectSize::Md, "Medium"),
            (SelectSize::Lg, "Large"),
        ] {
            let style = SelectStyle {
                width: Some(128.0),
                ..SelectStyle::builder().size(size).build(ui)
            };
            Select::new(label, label).style(style).show(ui, |_| {});
        }
    });
}
```

## API

### `Select`

```rust
impl Select {
    pub fn new(id_salt: impl egui::AsIdSalt, selected_text: impl Into<String>) -> Self
    pub fn style(mut self, style: SelectStyle) -> Self
    pub fn hint_text(mut self, hint_text: impl Into<String>) -> Self
    pub fn invalid(mut self, invalid: bool) -> Self
    pub fn close_behavior(mut self, behavior: PopupCloseBehavior) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<Option<R>>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 显示这段文字的下拉选择；文字为空时显示占位文字。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `hint_text` | 没有内容时显示。 |
| `invalid` | 绘制无效边框，并告诉屏幕阅读器值无效。 |
| `close_behavior` | 弹出层何时关闭；默认点击时关闭。 |
| `aria_label` | 给屏幕阅读器读的名称，类似 `aria-label`；不会绘制出来。 |
| `popup_id` | 弹出层的 id，用于 `egui::Popup::open_id`、`close_id` 等。 |
| `show` | 绘制触发器，打开时绘制带选项的弹出层；打开时闭包的值为 `Some`。 |

### `SelectItem`

```rust
impl SelectItem {
    pub fn new(text: impl Into<String>, selected: bool) -> Self
    pub fn style(mut self, style: SelectStyle) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这段文字的选项，是已选项时会标记；点击后关闭弹出层。 |
| `style` | 外观；默认取外层 `Select` 的样式。 |

最小示例：

```rust
pub fn select(ui: &mut Ui, picked: &mut usize) {
    let fruits = ["Apple", "Banana"];
    Select::new("fruit", fruits[*picked]).show(ui, |ui| {
        for (index, fruit) in fruits.into_iter().enumerate() {
            if ui.add(SelectItem::new(fruit, *picked == index)).clicked() {
                *picked = index;
            }
        }
    });
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `SelectStyle`

```rust
impl SelectStyle {
    pub fn builder() -> SelectStyleBuilder
}

impl SelectStyleBuilder {
    pub fn size(mut self, size: SelectSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> SelectStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个颜色和尺寸下的下拉选择，和同尺寸的按钮一样高；颜色用于打开时的边框。 |
| `size` | 尺寸；不设置时为 `Md`。 |
| `color` | 主题里的一个色阶，比如 `colors.red`，或 `None` 用默认颜色。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |
| `min_height` | `f32` | 高度；内容加上 `inner_margin` 更高时会变高。 |
| `inner_margin` | `egui::Margin` | 边缘和内容之间的空白；上下两边只在让它高于 `min_height` 时才起作用。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `font` | `egui_component::font::Font` | 文字的字体：`family`（字体名，同 `font::set_default`；`None` 为默认字体）、`size` 和 `weight`。 |
| `icon_size` | `f32` | 图标大小。 |
| `icon_spacing` | `f32` | 文字和箭头之间的间距。 |
| `width` | `Option<f32>` | 固定宽度；`None` 按内容决定。 |
| `palette` | `InputPalette` | 各状态下的背景、文字和边框颜色。 |
| `arrow_icon_size` | `f32` | 箭头大小。 |
| `arrow_icon_color` | `Color32` | 箭头颜色。 |
| `popup_align` | `egui::RectAlign` | 弹出层相对触发器的打开位置。 |
| `popup_gap` | `f32` | 触发器和弹出层之间的间距。 |
| `popup_frame` | `egui::Frame` | 弹出层的框。 |
| `popup_max_height` | `f32` | 超过这个高度时弹出层滚动。 |
| `item_hover_fill` | `Color32` | 指针悬停时选项的背景。 |
| `item_corner_radius` | `CornerRadius` | 选项的圆角。 |

## 无障碍

- **读屏器读作：** 组合框，值是已选文字。会标记是否展开，`invalid` 时标记为无效。选项是列表项，已选的标记为已选。
- **键盘：** Space、Enter 或方向键打开，并聚焦已选项。里面上下方向键移动并循环，Home 和 End 跳到两端，Space 或 Enter 选中，Tab 关闭并回到触发器。
- **名称来源：** `aria_label`，或外层 `Field` 的标签。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
