# Window

A floating panel that people can move, with a header and a close button.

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

| Method | Description |
| --- | --- |
| `new` | A window with this title, which also makes its id unless `id` is set. |
| `id` | Its id, for windows that share a title. |
| `open` | Shows it while the `bool` is `true`; the close button sets it to `false`. Without it there is no close button. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `default_pos` | Where it first shows. |
| `collapsible` | Whether it can be collapsed. |
| `width` | Fixed width; it can then only be resized up and down. |
| `height` | Fixed height; it can then only be resized left and right. |
| `min_width` | Smallest width it can be resized to; the header's width by default. |
| `min_height` | Smallest height it can be resized to; the header's and content's by default. |
| `close_aria_label` | Screen reader name of the close button. |
| `collapse_aria_label` | Screen reader name of the collapse button. |
| `show` | Draws the body; `None` while closed, and `inner` is `None` while collapsed. |

A minimal example:

```rust
pub fn window(ctx: &egui::Context, open: &mut bool) {
    Window::new("Inspector").open(open).show(ctx, |ui| {
        ui.label("Window content");
    });
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `WindowStyle`

```rust
impl WindowStyle {
    pub fn builder() -> WindowStyleBuilder
}

impl WindowStyleBuilder {
    pub fn build(self, ui: &Ui) -> WindowStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's look, with no choices to make. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `frame` | `egui::Frame` | Fill, border, margins and shadow. |
| `header_frame` | `egui::Frame` | The header's frame. |
| `header_height` | `f32` | Height of the header. |
| `title` | `text::TextStyle` | Style of the title text. |
| `close_button` | `icon_button::IconButtonStyle` | Style of the close button. |

## Accessibility

- **Read as:** Its header holds a collapse toggle, a disclosure button marked open or closed, and a close button.
- **Keyboard:** Each header button is a Tab stop; Space or Enter presses it.
- **Name:** The toggle takes `collapse_aria_label` and the close button `close_aria_label`; the title is drawn text.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
