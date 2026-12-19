# Toast

及时而轻量的反馈，不打断工作流。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
    ui.horizontal_wrapped(|ui| {
        for (label, kind, message) in [
            ("Info", ToastKind::Info, "Event has been created"),
            ("Success", ToastKind::Success, "Changes saved"),
            ("Warning", ToastKind::Warning, "Storage is almost full"),
            ("Error", ToastKind::Error, "Something went wrong"),
        ] {
            if ui.add(Button::new(label).style(outline)).clicked() {
                Toast::new(kind, message).show(ui.ctx());
            }
        }
    });
}
```

## API

### `Toast`

```rust
impl Toast {
    pub fn new(kind: ToastKind, message: impl Into<String>) -> Self
    pub fn content(mut self, content: impl Fn(&mut Ui) + Send + Sync + 'static) -> Self
    pub fn duration(mut self, duration: Option<Duration>) -> Self
    pub fn show(self, ctx: &Context) -> u64
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 某种类型（信息、成功、警告或错误）的通知，带这条消息。 |
| `content` | 用这些内容代替消息绘制；消息仍是给屏幕阅读器的名称。 |
| `duration` | 停留多久；默认 3 秒，`None` 一直停留到 `dismiss`。 |
| `show` | 显示它；返回它的 id，用于 `dismiss`。 |

### 函数

```rust
pub fn set_position(ctx: &Context, position: ToastPosition)

pub fn dismiss(ctx: &Context, id: u64)

pub fn draw(ctx: &Context)
```

| 函数 | 说明 |
| --- | --- |
| `set_position` | 通知显示的位置。 |
| `dismiss` | 按 id 关闭一条通知。 |
| `draw` | 绘制通知；每帧在其余界面之后调用一次。 |

最小示例：

```rust
pub fn toast(ui: &mut Ui) {
    if ui.add(Button::new("Save")).clicked() {
        Toast::new(ToastKind::Success, "Changes saved").show(ui.ctx());
    }
}
```

## 无障碍

- **读屏器读作：** 实时区域。信息和成功是状态，屏幕阅读器空闲时读出；警告和错误是警报，立即读出。
- **键盘：** 本身不获得焦点；里面的按钮是 Tab 停靠点。持有焦点或指针悬停时计时暂停。
- **名称来源：** 它的消息。


