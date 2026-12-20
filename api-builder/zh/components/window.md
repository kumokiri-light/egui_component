# Window

可拖动的浮动面板，带标题栏和关闭按钮。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    with_state(ui, false, |ui, open: &mut bool| {
        if ui.add(Button::new("Open window").style(outline)).clicked() {
            *open = true;
        }
        let pos = ui.min_rect().left_top() + egui::vec2(0.0, 48.0);
        Window::new("Inspector")
            .id(ui.scope_id().with("window"))
            .open(open)
            .default_pos(pos)
            .show(ui.ctx(), |ui| {
                // The body has no padding of its own, so give it some.
                egui::Frame::NONE
                    .inner_margin(egui::Margin {
                        left: 12,
                        right: 12,
                        top: 4,
                        bottom: 12,
                    })
                    .show(ui, |ui| {
                        ui.label("Drag the header to move the window.");
                    });
            });
    });
}
```

## API

### `Window`

```rust
impl<'a> Window<'a> {
    pub fn new(title: impl Into<String>) -> Self
    pub fn id(mut self, id: egui::Id) -> Self
    pub fn open(mut self, open: &'a mut bool) -> Self
    pub fn style(mut self, style: WindowStyle) -> Self
    pub fn default_pos(mut self, pos: impl Into<egui::Pos2>) -> Self
    pub fn collapsible(mut self, collapsible: bool) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn height(mut self, height: f32) -> Self
    pub fn min_width(mut self, min_width: f32) -> Self
    pub fn min_height(mut self, min_height: f32) -> Self
    pub fn close_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn collapse_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn show<R>(self, ctx: &Context, content: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<Option<R>>>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这个标题的窗口；没设 `id` 时标题也用来生成 id。 |
| `id` | 它的 id，用于标题相同的窗口。 |
| `open` | `bool` 为 `true` 时显示；关闭按钮把它设为 `false`。不设置时没有关闭按钮。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `default_pos` | 第一次出现的位置。 |
| `collapsible` | 能否折叠。 |
| `width` | 固定宽度；这时只能上下调整大小。 |
| `height` | 固定高度；这时只能左右调整大小。 |
| `min_width` | 能调整到的最小宽度；默认是头部宽度。 |
| `min_height` | 能调整到的最小高度；默认是头部和内容的高度。 |
| `close_aria_label` | 关闭按钮给屏幕阅读器读的名称。 |
| `collapse_aria_label` | 折叠按钮给屏幕阅读器读的名称。 |
| `show` | 绘制主体；关闭时返回 `None`，折叠时 `inner` 为 `None`。 |

最小示例：

```rust
pub fn window(ctx: &egui::Context, open: &mut bool) {
    Window::new("Inspector").open(open).show(ctx, |ui| {
        ui.label("Window content");
    });
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `WindowStyle`

```rust
impl WindowStyle {
    pub fn builder() -> WindowStyleBuilder
}

impl WindowStyleBuilder {
    pub fn build(self, ui: &Ui) -> WindowStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的外观，没有可选项。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 填充、边框、边距和阴影。 |
| `header_frame` | `egui::Frame` | 头部的框。 |
| `header_height` | `f32` | 头部高度。 |
| `title` | `text::TextStyle` | 标题文字的样式。 |
| `close_button` | `icon_button::IconButtonStyle` | 关闭按钮的样式。 |

## 无障碍

- **读屏器读作：** 头部有一个折叠切换（会标记是否展开的展开按钮）和一个关闭按钮。
- **键盘：** 头部每个按钮是 Tab 停靠点；Space 或 Enter 按下它。
- **名称来源：** 切换取 `collapse_aria_label`，关闭按钮取 `close_aria_label`；标题是绘制出来的文字。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
