# Dialog

为需要关注的决定提供专注空间。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
    let muted = TextStyle {
        color: egui_component::theme::current(ui).colors.gray.l6,
        ..TextStyle::from_theme(ui, TextVariant::Body)
    };
    with_state(ui, false, |ui, open: &mut bool| {
        if ui.add(Button::new("Edit profile").style(outline)).clicked() {
            *open = true;
        }
        Dialog::new(ui.scope_id().with("dialog"))
            .open(open)
            .title("Edit profile")
            .footer(|ui| {
                ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                    // `ui.close()` asks the dialog to close, like the close button.
                    if ui.add(Button::new("Save")).clicked() {
                        ui.close();
                    }
                    if ui.add(Button::new("Cancel").style(outline)).clicked() {
                        ui.close();
                    }
                });
            })
            .show(ui.ctx(), |ui| {
                let body = "Make changes to your profile here. Save when you're done.";
                ui.add(Text::new(body).style(muted));
            });
    });
}
```

## API

### `Dialog`

```rust
impl<'a> Dialog<'a> {
    pub fn new(id: egui::Id) -> Self
    pub fn style(mut self, style: DialogStyle) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn height(mut self, height: f32) -> Self
    pub fn open(mut self, open: &'a mut bool) -> Self
    pub fn title(mut self, title: impl Into<String>) -> Self
    pub fn close_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn header(mut self, header: impl FnOnce(&mut egui::Ui) + 'a) -> Self
    pub fn footer(mut self, footer: impl FnOnce(&mut egui::Ui) + 'a) -> Self
    pub fn close_on_escape(mut self, close_on_escape: bool) -> Self
    pub fn close_on_backdrop(mut self, close_on_backdrop: bool) -> Self
    pub fn show<R>(mut self, ctx: &Context, body: impl FnOnce(&mut Ui) -> R) -> Option<ModalResponse<R>>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这个 id 的对话框；id 必须唯一，并且每帧保持不变。 |
| `style` | 外观。`from_theme` 给出主题的外观；传入前可以改任意字段。 |
| `width` | 内容宽度；默认 400，`0.0` 按内容决定。 |
| `height` | 内容高度；默认 `0.0`，按内容决定，最高到屏幕高度。 |
| `open` | `bool` 为 `true` 时显示，被请求关闭时设为 `false`。不设置时总是显示，只报告关闭请求。 |
| `title` | 绘制标准头部：这个标题和关闭按钮；标题也是给屏幕阅读器的名称。 |
| `close_aria_label` | 头部关闭按钮给屏幕阅读器读的名称。 |
| `aria_label` | 给屏幕阅读器读的名称；没有 `title` 时需要。 |
| `header` | 自己的头部，`title` 不够用时使用。 |
| `footer` | 绘制在主体下方；主体在头部和底部之间滚动。 |
| `close_on_escape` | Escape 请求关闭；默认开启。 |
| `close_on_backdrop` | 点击背景请求关闭；默认开启。 |
| `show` | 以这些内容为主体绘制它；关闭时返回 `None`。 |

最小示例：

```rust
pub fn dialog(ui: &mut Ui, open: &mut bool) {
    Dialog::new(ui.scope_id().with("confirm"))
        .open(open)
        .title("Delete file?")
        .show(ui.ctx(), |ui| {
            ui.label("This cannot be undone.");
        });
}
```

### `ModalResponse`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `inner` | `R` | 内容闭包的返回值。 |
| `response` | `egui::Response` | 整个面板的 `Response`。 |
| `close_reason` | `Option<CloseReason>` | 这一帧被请求关闭的原因（如果有）：Escape、背景、关闭按钮或 `ui.close()`。 |

## 样式

样式是普通数据。`from_theme` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题构建它；所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`，再传给 `.style()`。

### `DialogStyle`

```rust
impl DialogStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `from_theme` | 用 `set_theme` 设置的主题，按 `Ui` 当前的浅色或深色模式给出的外观。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 填充、边框、边距和阴影。 |
| `backdrop_color` | `egui::Color32` | 盖在后面页面上的颜色。 |
| `header` | `ModalHeaderStyle` | 标准头部的样式。 |

### `ModalHeaderStyle`

```rust
impl ModalHeaderStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `from_theme` | 用 `set_theme` 设置的主题，按 `Ui` 当前的浅色或深色模式给出的外观。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `super::text::TextStyle` | 标题文字的样式。 |
| `close_button` | `super::icon_button::IconButtonStyle` | 关闭按钮的样式。 |
| `gap` | `f32` | 标题和关闭按钮之间的间距。 |

## 无障碍

- **读屏器读作：** 模态对话框。
- **键盘：** 打开时焦点移进去，Tab 和 Shift+Tab 留在里面，关闭时焦点回到打开它的控件。Escape 请求关闭，除非关掉了 `close_on_escape`。
- **名称来源：** 它的 `title`；否则是 `aria_label`。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
