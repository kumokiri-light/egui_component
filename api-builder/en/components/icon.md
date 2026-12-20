# Icon

Small, expressive symbols that bring clarity to your interface.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let red = egui_component::theme::current(ui).colors.red.l6;
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for image in [lucide::HOUSE, lucide::INBOX, lucide::CALENDAR, lucide::SEARCH, lucide::SETTINGS] {
            ui.add(Icon::new(image));
        }
        // A named icon is announced by screen readers; the others are decorative.
        let style = IconStyle {
            icon_size: 20.0,
            box_size: 20.0,
            color: red,
            ..IconStyle::builder().build(ui)
        };
        ui.add(Icon::new(lucide::HEART).style(style).aria_label("Favorite"));
    });
}
```

## API

### `Icon`

```rust
impl<'a> Icon<'a> {
    pub fn new(source: impl Into<ImageSource<'a>>) -> Self
    pub fn style(mut self, style: IconStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | An icon, such as `lucide::HEART`. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `aria_label` | Screen reader name; without it the icon is skipped as decoration. |
| `sense` | What input it reacts to; `Sense::click()` makes it a button that Tab reaches. |

A minimal example:

```rust
pub fn icon(ui: &mut Ui) {
    ui.add(Icon::new(lucide::HEART).aria_label("Favorite"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `IconStyle`

```rust
impl IconStyle {
    pub fn builder() -> IconStyleBuilder
}

impl IconStyleBuilder {
    pub fn build(self, ui: &Ui) -> IconStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's icon: body text size in the text color. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `box_size` | `f32` | Space it takes. |
| `icon_size` | `f32` | Size of the drawn image. |
| `color` | `egui::Color32` | Tint of the image. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** An image when it has `aria_label`, or a button when `sense` takes clicks. Without `aria_label` screen readers skip it.
- **Keyboard:** Takes focus only when `sense` is focusable.
- **Name:** `aria_label`. Debug builds warn about a clickable icon that has none.


