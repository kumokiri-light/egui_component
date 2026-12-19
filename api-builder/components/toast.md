# Toast

Timely, lightweight feedback without interrupting the workflow.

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

| Method | Description |
| --- | --- |
| `new` | A toast of a kind, info, success, warning or error, with this message. |
| `content` | Draws this in place of the message; the message still names it for screen readers. |
| `duration` | How long it stays; 3 seconds by default, and `None` keeps it until `dismiss`. |
| `show` | Shows it; returns its id, for `dismiss`. |

### Functions

```rust
pub fn set_position(ctx: &Context, position: ToastPosition)

pub fn dismiss(ctx: &Context, id: u64)

pub fn draw(ctx: &Context)
```

| Function | Description |
| --- | --- |
| `set_position` | Where toasts show. |
| `dismiss` | Closes a toast by its id. |
| `draw` | Draws the toasts; call it once per frame, after the rest of the UI. |

A minimal example:

```rust
pub fn toast(ui: &mut Ui) {
    if ui.add(Button::new("Save")).clicked() {
        Toast::new(ToastKind::Success, "Changes saved").show(ui.ctx());
    }
}
```

## Accessibility

- **Read as:** A live region. Info and success are a status, read when the screen reader is free; warning and error are an alert, read at once.
- **Keyboard:** Takes no focus itself; buttons inside are Tab stops. Its timer pauses while it holds focus or the pointer.
- **Name:** Its message.


