# Color Picker

Edit colors with a color plane and HEX / RGB(A) inputs.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let primary = egui_component::theme::current(ui).colors.primary.l6;
    with_state(ui, primary, |ui, color: &mut Color32| {
        ui.horizontal(|ui| {
            ui.add(ColorPicker::new(color));
            ui.add(Text::new(color.to_hex()));
        });
    });
}
```

## With alpha

Set `alpha` to edit transparency as well.

```rust
pub fn alpha(ui: &mut egui::Ui) {
    let initial = Color32::from_rgba_unmultiplied(107, 101, 245, 150);
    with_state(ui, initial, |ui, color: &mut Color32| {
        ui.add(ColorPicker::new(color).alpha(true));
    });
}
```

## API

### `ColorPicker`

```rust
impl<'a> ColorPicker<'a> {
    pub fn new(color: &'a mut Color32) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: ColorPickerStyle) -> Self
    pub fn alpha(mut self, alpha: bool) -> Self
    pub fn error_message(mut self, error_message: &'a dyn Fn(&ColorInputError) -> String) -> Self
    pub fn aria_labels(mut self, aria_labels: AriaLabels) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
}
```

| Method | Description |
| --- | --- |
| `new` | A swatch that opens the picker and writes the color as the user picks. |
| `id_salt` | Tells color pickers in the same `Ui` apart. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `alpha` | Edits and shows the alpha channel. |
| `error_message` | Message for an invalid input; without it only a red outline shows. |
| `aria_labels` | Screen reader names of the popup's sliders; English by default. |
| `popup_id` | The id of its popup, for `egui::Popup::open_id`, `close_id` and the like. |

### Functions

```rust
pub fn hex_to_rgba(hex: &str) -> Result<[u8; 4], ColorInputError>

pub fn rgba_to_hex([r, g, b, a]: [u8; 4]) -> String
```

| Function | Description |
| --- | --- |
| `hex_to_rgba` | Reads `#rgb`, `#rgba`, `#rrggbb` or `#rrggbbaa`. |
| `rgba_to_hex` | Writes `#rrggbbaa`. |

A minimal example:

```rust
pub fn color_picker(ui: &mut Ui, color: &mut Color32) {
    ui.add(ColorPicker::new(color).id_salt("brand"));
}
```

### `AriaLabels`

| Field | Type | Description |
| --- | --- | --- |
| `plane` | `String` | Name of the saturation and brightness plane. |
| `saturation` | `String` | Word before the saturation value the plane reads out. |
| `brightness` | `String` | Word before the brightness value the plane reads out. |
| `hue` | `String` | Name of the hue slider. |
| `alpha` | `String` | Name of the alpha slider. |

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `ColorPickerStyle`

```rust
impl ColorPickerStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The theme's color picker: a swatch the size of a medium button. |

| Field | Type | Description |
| --- | --- | --- |
| `width` | `f32` | Width. |
| `height` | `f32` | Height. |
| `border_stroke` | `Stroke` | Border of the swatch. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `popup_frame` | `egui::Frame` | Frame of the popup. |

## Accessibility

- **Read as:** The swatch is a color well whose value is its hex color. Its popup holds a color plane and hue and alpha sliders, each a slider, and text inputs.
- **Keyboard:** Space or Enter on the swatch opens the popup. On the plane and the sliders, the arrow keys move 1%, or 10% with Shift. A text input applies its value on Enter or when it loses focus.
- **Name:** The swatch is read as its hex color; the sliders take their names from `aria_labels`.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
