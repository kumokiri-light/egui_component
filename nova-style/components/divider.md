# Divider

Create structure and breathing room between pieces of content.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.label("Sign in with your email.");
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    divider::render(
        ui,
        |ui| text::render(ui, "OR CONTINUE WITH", muted, Default::default()),
        divider::Style::new(),
    );
    ui.label("Sign in with a passkey.");
}
```

## API

```rust
pub fn render(ui: &mut Ui, content: impl FnOnce(&mut Ui) -> egui::Response, style: Style)
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `content` | `impl FnOnce(&mut Ui) -> egui::Response` | Draws what sits in the middle of the line, such as a label. |
| `style` | `Style` | How it looks; start from a preset. |

A minimal example:

```rust
pub fn divider(ui: &mut Ui) {
    divider::render(ui, |ui| ui.label("or"), divider::Style::new());
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `ratio` | `f32` | Length of the line, as a share of the width. |
| `content_padding` | `f32` | Space either side of the content. |

## Accessibility

- **Read as:** No role of its own; the content inside is read as it is.
- **Keyboard:** Takes no focus.
- **Name:** None.


