# Tooltip

在需要时显示有帮助的上下文。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let response = ui.add(Button::new("Hover").style(outline));
    Tooltip::new(&response).show(|ui| ui.add(Text::new("Add to library")));
}
```

## API

### `Tooltip`

```rust
impl<'a> Tooltip<'a> {
    pub fn new(target: &'a Response) -> Self
    pub fn style(mut self, style: TooltipStyle) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn show<R>(self, content: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<R>>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 给这个响应的提示。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `close_behavior` | 弹出层何时关闭；默认点击时关闭。 |
| `show` | 显示时绘制内容；隐藏时返回 `None`。 |

最小示例：

```rust
pub fn tooltip(ui: &mut Ui) {
    let response = ui.add(Button::new("Hover"));
    Tooltip::new(&response).show(|ui| {
        ui.label("Add to library");
    });
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `TooltipStyle`

```rust
impl TooltipStyle {
    pub fn builder() -> TooltipStyleBuilder
}

impl TooltipStyleBuilder {
    pub fn build(self, ui: &Ui) -> TooltipStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的外观，没有可选项。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `align` | `egui::RectAlign` | 相对目标的打开位置。 |
| `gap` | `f32` | 目标和提示之间的间距。 |
| `frame` | `egui::Frame` | 提示的框。 |

## 无障碍

- **读屏器读作：** 没有自己角色的弹出层；不会作为描述关联到目标。
- **键盘：** 目标获得键盘焦点时显示，悬停时也显示。Escape 隐藏它，直到焦点或指针离开。
- **名称来源：** 没有。只显示图标的目标需要自己的名称。


