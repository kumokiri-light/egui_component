# Menu Button

将相关操作整合到上下文菜单中。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let item = ButtonStyle {
        font_weight: FontWeight::Regular,
        ..ButtonStyle::builder().variant(ButtonVariant::Ghost).size(ButtonSize::Sm).build(ui)
    };
    let actions = ui.add(Button::new("Actions").style(outline).icon_right(lucide::CHEVRON_DOWN));
    MenuButton::new(&actions).show(|ui| {
        ui.set_width(180.0);
        ui.spacing_mut().item_spacing.y = 0.0;
        for action in ["New file", "Duplicate", "Archive"] {
            let button = Button::new(action)
                .style(item)
                .width(ui.available_width())
                .content_align(egui::Align::Min);
            if ui.add(button).clicked() {
                Toast::new(ToastKind::Info, action).show(ui.ctx());
            }
        }
    });
}
```

## 带图标

菜单项可以带图标。

```rust
pub fn icon(ui: &mut egui::Ui) {
    let outline = IconButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let item = ButtonStyle::builder().variant(ButtonVariant::Ghost).size(ButtonSize::Sm).build(ui);
    let more = ui.add(IconButton::new(lucide::ELLIPSIS, "More options").style(outline));
    MenuButton::new(&more).show(|ui| {
        ui.set_width(160.0);
        ui.spacing_mut().item_spacing.y = 0.0;
        for (label, image) in [("Edit", lucide::PENCIL), ("Share", lucide::SHARE), ("Delete", lucide::TRASH)] {
            let button = Button::new(label)
                .style(item)
                .width(ui.available_width())
                .content_align(egui::Align::Min)
                .icon_left(image);
            ui.add(button);
        }
    });
}
```

## API

### `MenuButton`

```rust
impl<'a> MenuButton<'a> {
    pub fn new(button: &'a Response) -> Self
    pub fn id(mut self, id: egui::Id) -> Self
    pub fn style(mut self, style: MenuStyle) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn show<R>(self, menu: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<R>>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 从一个按钮的响应打开的菜单。 |
| `id` | 弹出层的 id，用 `egui::Popup::open_id` 等打开或关闭它。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `close_behavior` | 弹出层何时关闭；默认点击时关闭。 |
| `show` | 菜单打开时绘制它；关闭时返回 `None`。 |

最小示例：

```rust
pub fn menu_button(ui: &mut Ui) {
    let style = ButtonStyle::builder()
        .variant(ButtonVariant::Outline)
        .build(ui);
    let response = ui.add(Button::new("Actions").style(style));
    MenuButton::new(&response).show(|ui| {
        ui.label("Menu items");
    });
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `MenuStyle`

```rust
impl MenuStyle {
    pub fn builder() -> MenuStyleBuilder
}

impl MenuStyleBuilder {
    pub fn build(self, ui: &Ui) -> MenuStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的外观，没有可选项。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `align` | `egui::RectAlign` | 菜单相对按钮的打开位置。 |
| `gap` | `f32` | 按钮和菜单之间的间距。 |
| `frame` | `egui::Frame` | 菜单的框。 |

## 无障碍

- **读屏器读作：** 触发器是你自己的按钮，会标记是否展开，类似 `aria-expanded`。菜单项是按钮。
- **键盘：** 在触发器上按 Space、Enter 或方向键打开菜单。菜单里上下方向键移动并循环，Home 和 End 跳到两端，Tab 关闭菜单，焦点回到触发器。
- **名称来源：** 触发器自己的名称；每一项的文字。


