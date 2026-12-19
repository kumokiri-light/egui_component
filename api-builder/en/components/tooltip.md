# Tooltip

Helpful context, revealed when it is needed.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
    let response = ui.add(Button::new("Hover").style(outline));
    Tooltip::new(&response).show(|ui| ui.add(Text::new("Add to library")));
}
```

## API

### `Tooltip`

```rust
impl<'a> Tooltip<'a> {
    pub fn new(target: &'a Response) -> Self
    pub fn style(mut self, style: TooltipStyle) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn show<R>(self, content: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<R>>
}
```

| Method | Description |
| --- | --- |
| `new` | A tooltip for this response. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `close_behavior` | When the popup closes; on a click by default. |
| `show` | Draws the content while it shows; `None` while hidden. |

A minimal example:

```rust
pub fn tooltip(ui: &mut Ui) {
    let response = ui.add(Button::new("Hover"));
    Tooltip::new(&response).show(|ui| {
        ui.label("Add to library");
    });
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `TooltipStyle`

```rust
impl TooltipStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The look the theme set with `set_theme` gives, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `align` | `egui::RectAlign` | Where it opens relative to its target. |
| `gap` | `f32` | Space between the target and the tooltip. |
| `frame` | `egui::Frame` | The tooltip's frame. |

## Accessibility

- **Read as:** A popup with no role of its own; it is not tied to its target as a description.
- **Keyboard:** It shows while its target has keyboard focus as well as on hover. Escape hides it until focus or the pointer leaves.
- **Name:** None. Give a target that shows only an icon its own name.


