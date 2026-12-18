# Color Picker

Edit colors with a color plane and HEX / RGB(A) inputs.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, theme.colors.primary.l6, |ui, color: &mut Color32| {
        ui.horizontal(|ui| {
            let id = ui.scope_id().with("color");
            color_picker::render(ui, id, color, color_picker::Style::new(theme), Default::default());
            text::render(ui, &color.to_hex(), text::Style::new(theme), Default::default());
        });
    });
}
```

## With alpha

Set `alpha` to edit transparency as well.

```rust
pub fn alpha(ui: &mut egui::Ui, theme: &Theme) {
    let initial = Color32::from_rgba_unmultiplied(107, 101, 245, 150);
    with_state(ui, initial, |ui, color: &mut Color32| {
        let options = color_picker::Options {
            alpha: true,
            ..Default::default()
        };
        let id = ui.scope_id().with("alpha");
        color_picker::render(ui, id, color, color_picker::Style::new(theme), options);
    });
}
```

## API

```rust
pub fn hex_to_rgba(hex: &str) -> Result<[u8; 4], ColorInputError>

pub fn rgba_to_hex([r, g, b, a]: [u8; 4]) -> String

pub fn render(
    ui: &mut Ui,
    id: Id,
    color: &mut Color32,
    style: Style,
    options: Options<'_>,
) -> Response
```

| Function | Description |
| --- | --- |
| `hex_to_rgba` | Reads `#rgb`, `#rgba`, `#rrggbb` or `#rrggbbaa`. |
| `rgba_to_hex` | Writes `#rrggbbaa`. |
| `render` | Draws the swatch that opens the picker. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id` | `Id` | Keeps its state between frames; unique among its siblings. |
| `color` | `&mut Color32` | The color, written as the user picks. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn color_picker(ui: &mut Ui, theme: &Theme, color: &mut Color32) {
    let id = ui.scope_id().with("brand");
    let style = color_picker::Style::new(theme);
    color_picker::render(ui, id, color, style, color_picker::Options::default());
}
```

### `AriaLabels`

| Field | Type | Description |
| --- | --- | --- |
| `plane` | `&'a str` | Name of the saturation and brightness plane. |
| `saturation` | `&'a str` | Word before the saturation value the plane reads out. |
| `brightness` | `&'a str` | Word before the brightness value the plane reads out. |
| `hue` | `&'a str` | Name of the hue slider. |
| `alpha` | `&'a str` | Name of the alpha slider. |

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `width` | `f32` | Width. |
| `height` | `f32` | Height. |
| `border_stroke` | `Stroke` | Border of the swatch. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `theme` | `Theme` | The theme the popup's parts use. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `alpha` | `bool` | `false` | Edits and shows the alpha channel. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `error_message` | `Option<&'a dyn Fn(&ColorInputError) -> String>` | `None` | Message for an invalid input; without it only a red outline shows. |
| `aria_labels` | `AriaLabels<'a>` | `AriaLabels::default()` | Screen reader names of the popup's sliders. |

## Accessibility

- **Read as:** The swatch is a color well whose value is its hex color. Its popup holds a color plane and hue and alpha sliders, each a slider, and text inputs.
- **Keyboard:** Space or Enter on the swatch opens the popup. On the plane and the sliders, the arrow keys move 1%, or 10% with Shift. A text input applies its value on Enter or when it loses focus.
- **Name:** The swatch is read as its hex color; the sliders take their names from `aria_labels`.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
