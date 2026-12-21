# Toast

Short notices that float over the app and leave on their own, queued from anywhere with the context.

A toast tells the user something happened without stopping them: a save went through, a file failed to upload. Toasts live in the `egui::Context`, so any code with a context can queue one, including a background task holding a clone of it.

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

## Draw the toasts

Call `toast::draw` once per frame, after your panels, so the toasts float above them:

```rust
use egui_component::toast;

fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
    // ...panels and components
    toast::draw(ui.ctx());
}
```

## Show a toast

`Toast::new` takes a kind (`Info`, `Success`, `Warning` or `Error`), which picks the icon, and the message. `show` queues it and returns its id:

```rust
use egui_component::toast::{Toast, ToastKind};

Toast::new(ToastKind::Success, "Changes saved").show(ui.ctx());
```

## How long it stays

A toast stays 3 seconds by default, and the timer pauses while the pointer is over it or it holds focus. `.duration(None)` keeps it until you remove it with `toast::dismiss`:

```rust
use std::time::Duration;

let id = Toast::new(ToastKind::Info, "Uploading…").duration(None).show(ui.ctx());
// Later, when the upload ends:
toast::dismiss(ui.ctx(), id);
```

## Your own content

`.content` draws any UI in place of the message, such as a progress bar. The message is still what screen readers announce, so give one that names the toast:

```rust
Toast::new(ToastKind::Info, "Upload progress")
    .content(move |ui| {
        ui.add(Progress::new(Some(0.4)));
    })
    .show(ui.ctx());
```

## Position

Toasts stack in the bottom right corner by default. `toast::set_position` moves them for the whole context:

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


