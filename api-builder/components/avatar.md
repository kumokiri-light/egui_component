# Avatar

A compact visual identity for people, teams, and accounts.

```rust
pub fn preview(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 40.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 12.0;
        // With no image, or until it loads, the avatar shows the name's initial.
        let sm = AvatarStyle::builder().size(AvatarSize::Sm).build(ui);
        ui.add(Avatar::new("Ada Lovelace").style(sm));
        ui.add(Avatar::new("Grace Hopper"));
        let lg = AvatarStyle::builder().size(AvatarSize::Lg).build(ui);
        ui.add(Avatar::new("Katherine Johnson").style(lg.clone()));
        let primary = egui_component::theme::current(ui).colors.primary;
        let style = AvatarStyle {
            fill: primary.l1,
            text_color: primary.l7,
            ..lg
        };
        let clickable = Avatar::new("Margaret Hamilton").style(style).sense(egui::Sense::click());
        ui.add(clickable);
    });
}
```

## API

### `Avatar`

```rust
impl<'a> Avatar<'a> {
    pub fn new(name: impl Into<String>) -> Self
    pub fn image(mut self, image: impl Into<ImageSource<'a>>) -> Self
    pub fn style(mut self, style: AvatarStyle) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | An avatar for this person; the first letter of the name shows until the image loads. |
| `image` | The picture's URI; loading it needs the matching `egui_extras` image loader. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `sense` | What input it reacts to; `Sense::click()` makes it a button that Tab reaches. |

A minimal example:

```rust
pub fn avatar(ui: &mut Ui) {
    let url = "https://example.com/ada.png";
    ui.add(Avatar::new("Ada Lovelace").image(url));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `AvatarStyle`

```rust
impl AvatarStyle {
    pub fn builder() -> AvatarStyleBuilder
}

impl AvatarStyleBuilder {
    pub fn size(mut self, size: AvatarSize) -> Self
    pub fn build(self, ui: &Ui) -> AvatarStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's avatar at a size: a muted circle with the initial. |
| `size` | Which size; `Md` unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `size` | `f32` | Diameter. |
| `fill` | `Color32` | Background behind the letter. |
| `text_color` | `Color32` | Color of the letter. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** An image, like `<img alt>`; a button when `sense` takes clicks.
- **Keyboard:** Takes focus only when `sense` is focusable; then Space or Enter clicks it.
- **Name:** The name given to `new`, which also gives the initial.


