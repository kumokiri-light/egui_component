# Switch

A direct control for a setting that is either on or off.

```rust
pub fn preview(ui: &mut egui::Ui) {
    with_state(ui, true, |ui, on: &mut bool| {
        Field::new("Airplane mode").show(ui, |ui| ui.add(Switch::new(on)));
    });
}
```

## Sizes and colors

Three sizes, any color scale, and a disabled state.

```rust
pub fn sizes(ui: &mut egui::Ui) {
    let green = egui_component::theme::current(ui).colors.green;
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 22.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for (size, color) in [
            (SwitchSize::Sm, None),
            (SwitchSize::Md, None),
            (SwitchSize::Lg, None),
            (SwitchSize::Md, Some(green)),
        ] {
            let style = SwitchStyle::builder().size(size).color(color).build(ui);
            with_state(ui, true, |ui, on: &mut bool| {
                ui.add(Switch::new(on).style(style).aria_label("Wi-Fi"));
            });
        }
        let mut off = false;
        ui.add_enabled(false, Switch::new(&mut off).aria_label("Disabled"));
    });
}
```

## API

### `Switch`

```rust
impl<'a> Switch<'a> {
    pub fn new(on: &'a mut bool) -> Self
    pub fn style(mut self, style: SwitchStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A switch; a click flips the `bool`. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |

A minimal example:

```rust
pub fn switch(ui: &mut Ui, dark_mode: &mut bool) {
    ui.add(Switch::new(dark_mode).aria_label("Dark mode"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `SwitchStyle`

```rust
impl SwitchStyle {
    pub fn builder() -> SwitchStyleBuilder
}

impl SwitchStyleBuilder {
    pub fn size(mut self, size: SwitchSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn build(self, ui: &Ui) -> SwitchStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's switch at a size, filled with a color while on; the primary color by default. |
| `size` | Which size; `Md` unless set. |
| `color` | A color scale from the theme, such as `colors.red`, or `None` for the default. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `width` | `f32` | Width of the track. |
| `height` | `f32` | Height of the track. |
| `on_fill` | `Color32` | Track color while on. |
| `off_fill` | `Color32` | Track color while off. |
| `knob_color` | `Color32` | Color of the knob. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** A switch, on or off.
- **Keyboard:** A Tab stop; Space toggles it. Enter does not, so it stays free for submitting a form.
- **Name:** `aria_label`, or the label of a `Field` around it.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
