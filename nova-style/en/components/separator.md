# Separator

A subtle visual boundary that follows the surrounding layout.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    let muted = text::Style::new(theme).color(theme.colors.gray.l6);
    text::render(ui, "egui_component", text::Style::new(theme), Default::default());
    text::render(ui, "Components for egui.", muted, Default::default());
    // Horizontal in a vertical layout, vertical in a horizontal one.
    separator::render(ui, 1.0);
    ui.horizontal(|ui| {
        ui.set_height(20.0);
        ui.label("Blog");
        separator::render(ui, 1.0);
        ui.label("Docs");
        separator::render(ui, 1.0);
        ui.label("Source");
    });
}
```

## API

```rust
pub fn render(ui: &mut egui::Ui, ratio: f32)
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut egui::Ui` | The `Ui` to draw in. |
| `ratio` | `f32` | Length of the line, as a share of the space available. |

A minimal example:

```rust
pub fn separator(ui: &mut Ui) {
    separator::render(ui, 1.0);
}
```

## Accessibility

- **Read as:** A drawn line only; screen readers skip it.
- **Keyboard:** Takes no focus.
- **Name:** None.


