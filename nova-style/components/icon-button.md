# Icon Button

A compact action with an icon and customizable interaction states.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        icon_button::render(ui, lucide::PLUS, "Add", icon_button::Style::new_solid_md(theme));
        icon_button::render(ui, lucide::PENCIL, "Edit", icon_button::Style::new_surface_md(theme));
        icon_button::render(ui, lucide::SHARE, "Share", icon_button::Style::new_outline_md(theme));
        let response = icon_button::render(ui, lucide::TRASH, "Delete", icon_button::Style::new_ghost_md(theme));
        // The aria label is not drawn, so a tooltip names the action for sighted users.
        tooltip::render(
            &response,
            |ui| {
                text::render(ui, "Delete", text::Style::new(theme), Default::default());
            },
            &tooltip::Style::new(theme),
            Default::default(),
        );
    });
}
```

## Sizes

Square buttons that match the button sizes.

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for style in [
            icon_button::Style::new_outline_xs(theme),
            icon_button::Style::new_outline_sm(theme),
            icon_button::Style::new_outline_md(theme),
            icon_button::Style::new_outline_lg(theme),
        ] {
            icon_button::render(ui, lucide::SETTINGS, "Settings", style);
        }
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    icon: egui::ImageSource,
    aria_label: &str,
    style: Style,
) -> egui::Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `icon` | `egui::ImageSource` | The icon, such as `lucide::TRASH`. |
| `aria_label` | `&str` | Screen reader name; required, as the button has no text. |
| `style` | `Style` | How it looks; start from a preset. |

A minimal example:

```rust
pub fn icon_button(ui: &mut Ui, theme: &Theme) {
    let style = icon_button::Style::new_ghost_md(theme);
    if icon_button::render(ui, lucide::TRASH, "Delete", style).clicked() {
        // Delete.
    }
}
```

## Style

Presets: `new` `new_solid_xs` `new_solid_sm` `new_solid_md` `new_solid_lg` `new_surface_xs` `new_surface_sm` `new_surface_md` `new_surface_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_ghost_xs` `new_ghost_sm` `new_ghost_md` `new_ghost_lg`. Every field is public, so a preset can be changed before it is passed in. Most also come with a `_color` suffix, such as `new_solid_xs_color`, to take a color scale from the theme.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `width` | `f32` | Width. |
| `height` | `f32` | Height. |
| `icon_size` | `f32` | Size of the icon. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `palette` | `ButtonPalette` | Background, text and border colors for each state. |

## Accessibility

- **Read as:** A button.
- **Keyboard:** A Tab stop; Space or Enter clicks it.
- **Name:** The `aria_label` argument, which it needs because it shows only an icon.


