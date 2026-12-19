# Separator

A subtle visual boundary that follows the surrounding layout.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    let muted = TextStyle {
        color: egui_component::theme::current(ui).colors.gray.l6,
        ..TextStyle::from_theme(ui, TextVariant::Body)
    };
    ui.add(Text::new("egui_component"));
    ui.add(Text::new("Components for egui.").style(muted));
    // Horizontal in a vertical layout, vertical in a horizontal one.
    ui.add(Separator::new());
    ui.horizontal(|ui| {
        ui.set_height(20.0);
        ui.label("Blog");
        ui.add(Separator::new());
        ui.label("Docs");
        ui.add(Separator::new());
        ui.label("Source");
    });
}
```

## API

### `Separator`

```rust
impl Separator {
    pub fn new() -> Self
    pub fn ratio(mut self, ratio: f32) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A line across the space available. |
| `ratio` | Length of the line, as a share of the space available. |

A minimal example:

```rust
pub fn separator(ui: &mut Ui) {
    ui.add(Separator::new());
}
```

## Accessibility

- **Read as:** A drawn line only; screen readers skip it.
- **Keyboard:** Takes no focus.
- **Name:** None.


