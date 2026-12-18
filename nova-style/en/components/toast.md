# Toast

Timely, lightweight feedback without interrupting the workflow.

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

| Function | Description |
| --- | --- |
| `set_position` | Where toasts show. |
| `create` | Shows a message of a kind. |
| `custom` | Shows any content; returns its id. |
| `dismiss` | Closes a toast by its id. |
| `info` | Shows an info message. |
| `success` | Shows a success message. |
| `warning` | Shows a warning. |
| `error` | Shows an error. |
| `renderer` | Draws the toasts; call it once per frame, after the rest of the UI. |

A minimal example:

```rust
pub fn toast(ui: &mut Ui) {
    if ui.button("Save").clicked() {
        toast::success(ui.ctx(), "Changes saved");
    }
}
```

### `Toast`

| Field | Type | Description |
| --- | --- | --- |
| `id` | `u64` | Its id, for `dismiss`. |
| `kind` | `ToastKind` | Info, success, warning or error. |
| `message` | `String` | The message. |
| `created_at` | `Instant` | When it was shown. |
| `duration` | `Duration` | How long it stays. |

## Accessibility

- **Read as:** A live region. Info and success are a status, read when the screen reader is free; warning and error are an alert, read at once.
- **Keyboard:** Takes no focus itself; buttons inside are Tab stops. Its timer pauses while it holds focus or the pointer.
- **Name:** Its message.


