# Toast

浮在应用上方、自动消失的简短通知，任何拿到 context 的代码都能发出。

Toast 用来告诉用户发生了什么，而不打断他们：保存成功了、文件上传失败了。Toast 存在 `egui::Context` 里，所以任何拿到 context 的代码都能发出一条，包括持有 context 克隆的后台任务。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    ui.horizontal_wrapped(|ui| {
        for (label, kind, message) in [
            ("Info", ToastKind::Info, "Event has been created"),
            ("Success", ToastKind::Success, "Changes saved"),
            ("Warning", ToastKind::Warning, "Storage is almost full"),
            ("Error", ToastKind::Error, "Something went wrong"),
        ] {
            if ui.add(Button::new(label).style(outline.clone())).clicked() {
                Toast::new(kind, message).show(ui.ctx());
            }
        }
    });
}
```

## 绘制 toast

每帧在面板之后调用一次 `toast::draw`，让 toast 浮在它们上面：

```rust
use egui_component::toast;

fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
    // ...面板和组件
    toast::draw(ui.ctx());
}
```

## 发出一条 toast

`Toast::new` 接收类型（`Info`、`Success`、`Warning` 或 `Error`，决定图标）和消息。`show` 把它排进队列并返回它的 id：

```rust
use egui_component::toast::{Toast, ToastKind};

Toast::new(ToastKind::Success, "Changes saved").show(ui.ctx());
```

## 停留多久

Toast 默认停留 3 秒；指针停在上面或它持有焦点时计时暂停。`.duration(None)` 让它一直留着，直到你用 `toast::dismiss` 移除：

```rust
use std::time::Duration;

let id = Toast::new(ToastKind::Info, "Uploading…").duration(None).show(ui.ctx());
// 之后上传结束时：
toast::dismiss(ui.ctx(), id);
```

## 自定义内容

`.content` 用任意 UI 代替消息，比如一个进度条。读屏器读出的仍然是消息，所以请给一条能说明这条 toast 的消息：

```rust
Toast::new(ToastKind::Info, "Upload progress")
    .content(move |ui| {
        ui.add(Progress::new(Some(0.4)));
    })
    .show(ui.ctx());
```

## 位置

Toast 默认在右下角堆叠。`toast::set_position` 为整个 context 改变位置：

```rust
toast::set_position(ui.ctx(), ToastPosition::TopCenter);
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


