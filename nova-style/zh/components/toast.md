# Toast

及时而轻量的反馈，不打断工作流。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal_wrapped(|ui| {
        for (label, kind, message) in [
            ("Info", toast::ToastKind::Info, "Event has been created"),
            ("Success", toast::ToastKind::Success, "Changes saved"),
            ("Warning", toast::ToastKind::Warning, "Storage is almost full"),
            ("Error", toast::ToastKind::Error, "Something went wrong"),
        ] {
            if button::render(ui, label, button::Style::new_outline_md(theme), Default::default()).clicked() {
                toast::create(ui.ctx(), message, kind);
            }
        }
    });
}
```

## API

```rust
pub fn set_position(ctx: &Context, position: ToastPosition)

pub fn create(ctx: &Context, message: impl Into<String>, kind: ToastKind)

pub fn custom(
    ctx: &Context,
    kind: ToastKind,
    duration: Option<Duration>,
    announcement: Option<&str>,
    content: impl Fn(&mut Ui, &Theme) + Send + Sync + 'static,
) -> u64

pub fn dismiss(ctx: &Context, id: u64)

pub fn info(ctx: &Context, message: impl Into<String>)

pub fn success(ctx: &Context, message: impl Into<String>)

pub fn warning(ctx: &Context, message: impl Into<String>)

pub fn error(ctx: &Context, message: impl Into<String>)

pub fn renderer(ui: &mut Ui, theme: &Theme)
```

| 函数 | 说明 |
| --- | --- |
| `set_position` | toast 显示的位置。 |
| `create` | 显示某种类型的消息。 |
| `custom` | 显示任意内容；返回它的 id。 |
| `dismiss` | 按 id 关闭一个 toast。 |
| `info` | 显示一条提示消息。 |
| `success` | 显示一条成功消息。 |
| `warning` | 显示一条警告。 |
| `error` | 显示一条错误。 |
| `renderer` | 绘制 toast；每帧在其余界面之后调用一次。 |

最小示例：

```rust
pub fn toast(ui: &mut Ui) {
    if ui.button("Save").clicked() {
        toast::success(ui.ctx(), "Changes saved");
    }
}
```

### `Toast`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `u64` | 它的 id，用于 `dismiss`。 |
| `kind` | `ToastKind` | info、success、warning 或 error。 |
| `message` | `String` | 消息。 |
| `created_at` | `Instant` | 显示的时间。 |
| `duration` | `Duration` | 持续多久。 |

## 无障碍

- **读屏器读作：** 实时区域。info 和 success 是状态消息，等读屏器空闲时读；warning 和 error 是警报，立即读出。
- **键盘：** 自己不获得焦点，里面的按钮是 Tab 停靠点。获得焦点或指针悬停时计时暂停。
- **名称来源：** 它的消息。


