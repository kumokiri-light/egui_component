# Icon

Small, expressive symbols that bring clarity to your interface.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for image in [lucide::HOUSE, lucide::INBOX, lucide::CALENDAR, lucide::SEARCH, lucide::SETTINGS] {
            icon::render(ui, image, icon::Style::new(theme), Default::default());
        }
        // A named icon is announced by screen readers; the others are decorative.
        let style = icon::Style::new(theme).icon_size(20.0).box_size(20.0).color(theme.colors.red.l6);
        icon::render(ui, lucide::HEART, style, icon::Options::default().aria_label("Favorite"));
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    icon: egui::ImageSource,
    style: Style,
    options: Options<'_>,
) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `icon` | `egui::ImageSource` | The image, such as `lucide::HEART`. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn icon(ui: &mut Ui, theme: &Theme) {
    let options = icon::Options::default().aria_label("Favorite");
    icon::render(ui, lucide::HEART, icon::Style::new(theme), options);
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `box_size` | `f32` | Space it takes. |
| `icon_size` | `f32` | Size of the drawn image. |
| `color` | `egui::Color32` | Tint of the image. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name; without it the icon is skipped as decoration. |
| `sense` | `egui::Sense` | `Sense::hover()` | What input it reacts to, such as clicks. |

## Accessibility

- **Read as:** An image when it has `aria_label`, or a button when `sense` takes clicks. Without `aria_label` screen readers skip it.
- **Keyboard:** Takes focus only when `sense` is focusable.
- **Name:** `aria_label`. Debug builds warn about a clickable icon that has none.


