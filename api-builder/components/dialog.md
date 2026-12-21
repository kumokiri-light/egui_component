# Dialog

Focused surfaces for decisions that need a little more attention.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let muted = TextStyle {
        color: egui_component::theme::current(ui).colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    with_state(ui, false, |ui, open: &mut bool| {
        if ui.add(Button::new("Edit profile").style(outline.clone())).clicked() {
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
                    if ui.add(Button::new("Cancel").style(outline.clone())).clicked() {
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

| Method | Description |
| --- | --- |
| `new` | A dialog with this id, which must be unique and stay the same between frames. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `width` | Width of the content; 400 by default, and `0.0` fits the content. |
| `height` | Height of the content; `0.0`, the default, fits the content up to the screen. |
| `open` | Shows it while the `bool` is `true`, and sets it to `false` when asked to close. Without it, it always shows and only reports close requests. |
| `title` | Draws the standard header, this title and a close button; the title also names it for screen readers. |
| `close_aria_label` | Screen reader name of the header's close button. |
| `aria_label` | Screen reader name; needed without `title`. |
| `header` | Your own header, for when `title` is not enough. |
| `footer` | Drawn below the body, which scrolls between header and footer. |
| `close_on_escape` | Escape asks it to close; on by default. |
| `close_on_backdrop` | A click on the backdrop asks it to close; on by default. |
| `show` | Draws it with the content as its body; `None` while closed. |

A minimal example:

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

| Field | Type | Description |
| --- | --- | --- |
| `inner` | `R` | What the content closure returned. |
| `response` | `egui::Response` | The `Response` of the whole panel. |
| `close_reason` | `Option<CloseReason>` | Why it was asked to close this frame, if it was: Escape, the backdrop, the close button or `ui.close()`. |

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `DialogStyle`

```rust
impl DialogStyle {
    pub fn builder() -> DialogStyleBuilder
}

impl DialogStyleBuilder {
    pub fn build(self, ui: &Ui) -> DialogStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's look, with no choices to make. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `frame` | `egui::Frame` | Fill, border, margins and shadow. |
| `backdrop_color` | `egui::Color32` | Color laid over the page behind it. |
| `header` | `ModalHeaderStyle` | Style of the standard header. |

### `ModalHeaderStyle`

```rust
impl ModalHeaderStyle {
    pub fn builder() -> ModalHeaderStyleBuilder
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's look, with no choices to make. |

| Field | Type | Description |
| --- | --- | --- |
| `title` | `super::text::TextStyle` | Style of the title text. |
| `close_button` | `super::icon_button::IconButtonStyle` | Style of the close button. |
| `item_spacing` | `f32` | Space between the title and the close button. |

## Accessibility

- **Read as:** A modal dialog.
- **Keyboard:** Focus moves inside when it opens, Tab and Shift+Tab stay inside, and focus goes back to the control that opened it when it closes. Escape asks it to close unless `close_on_escape` is off.
- **Name:** Its `title`; otherwise `aria_label`.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
