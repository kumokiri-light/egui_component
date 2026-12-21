# Divider

Create structure and breathing room between pieces of content.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    ui.label("Sign in with your email.");
    let theme = egui_component::theme::current(ui);
    let muted = TextStyle {
        font: Font::new(theme.text_size.sm, FontWeight::Regular),
        color: theme.colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    Divider::new().show(ui, |ui| ui.add(Text::new("OR CONTINUE WITH").style(muted)));
    ui.label("Sign in with a passkey.");
}
```

## API

### `Divider`

```rust
impl Divider {
    pub fn new() -> Self
    pub fn ratio(mut self, ratio: f32) -> Self
    pub fn item_spacing(mut self, spacing: f32) -> Self
    pub fn show(self, ui: &mut Ui, content: impl FnOnce(&mut Ui) -> Response) -> Response
}
```

| Method | Description |
| --- | --- |
| `new` | A divider. |
| `ratio` | Length of the line, as a share of the width. |
| `item_spacing` | Space either side of the content. |
| `show` | Draws the content with the line on both sides; returns the content's response. |

A minimal example:

```rust
pub fn divider(ui: &mut Ui) {
    Divider::new().show(ui, |ui| ui.label("or"));
}
```

## Accessibility

- **Read as:** No role of its own; the content inside is read as it is.
- **Keyboard:** Takes no focus.
- **Name:** None.


