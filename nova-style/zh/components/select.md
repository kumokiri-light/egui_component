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

## API

```rust
pub fn render(
    ui: &mut Ui,
    id: egui::Id,
    selected_text: &str,
    style: Style,
    options: Options<'_>,
    menu_render: impl FnOnce(&mut Ui),
) -> Response

pub fn render_item(
    ui: &mut Ui,
    text: &str,
    selected: bool,
    style: &Style,
    theme: &Theme,
) -> Response
```

| 函数 | 说明 |
| --- | --- |
| `render` | 绘制触发器和弹出层。 |
| `render_item` | 在弹出层里绘制一项；在 `menu_render` 里调用。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id` | `egui::Id` | 保存弹出层是否打开。 |
| `selected_text` | `&str` | 触发器的文字；为空时显示占位文字。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |
| `menu_render` | `impl FnOnce(&mut Ui)` | 绘制弹出层里的选项。 |

最小示例：

```rust
pub fn select(ui: &mut Ui, theme: &Theme, picked: &mut usize) {
    let fruits = ["Apple", "Banana"];
    let id = ui.scope_id().with("fruit");
    let style = select::Style::new(theme, None, select::SelectSize::Md);
    select::render(
        ui,
        id,
        fruits[*picked],
        style.clone(),
        Default::default(),
        |ui| {
            for (index, fruit) in fruits.into_iter().enumerate() {
                if select::render_item(ui, fruit, *picked == index, &style, theme).clicked() {
                    *picked = index;
                    egui::Popup::close_id(ui.ctx(), id);
                }
            }
        },
    );
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `height` | `f32` | 高度。 |
| `padding_x` | `f32` | 内容左右的留白。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `text_size` | `f32` | 文字大小。 |
| `icon_size` | `f32` | 图标大小。 |
| `gap` | `f32` | 文字和箭头之间的间距。 |
| `width` | `Option<f32>` | 固定宽度；`None` 按内容决定。 |
| `palette` | `InputPalette` | 各状态下的背景、文字和边框颜色。 |
| `arrow_icon_size` | `f32` | 箭头大小。 |
| `arrow_icon_color` | `Color32` | 箭头颜色。 |
| `popup_align` | `egui::RectAlign` | 弹出层相对触发器的打开位置。 |
| `popup_gap` | `f32` | 触发器和弹出层之间的间距。 |
| `popup_frame` | `egui::Frame` | 弹出层的框。 |
| `popup_max_height` | `f32` | 超过这个高度时弹出层滚动。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `placeholder` | `&'a str` | `"Select..."` | 没有内容时显示的文字。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `is_invalid` | `bool` | `false` | 画出无效边框，并告诉屏幕阅读器值无效。 |
| `popup_close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | 弹出层何时关闭。 |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |

## 无障碍

- **读屏器读作：** 组合框，值是已选文字。会标记是否展开，`is_invalid` 时标记为无效。选项是列表项，已选的标记为已选。
- **键盘：** Space、Enter 或方向键打开，并聚焦已选项。里面上下方向键移动并循环，Home 和 End 跳到两端，Space 或 Enter 选中，Tab 关闭并回到触发器。
- **名称来源：** `aria_label`，或外层 `field` 的标签。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
