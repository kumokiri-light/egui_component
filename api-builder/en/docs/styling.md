# Styling components

Start from the theme's style for a component, then change any field, from its height to its palette.

## From the theme

Every component has a style struct, such as `ButtonStyle`, made from the theme with `from_theme`. Without one, a component uses its default: a solid, medium button, for example. `from_theme` takes what picks the look, such as a variant, a size and an optional color scale, and reads the theme and the color mode from `ui`:

```rust
use egui_component::components::button::{Button, ButtonStyle};
use egui_component::theme::{ButtonSize, ButtonVariant};

let ghost = ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Sm);
ui.add(Button::new("Cancel").style(ghost));
```

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (text, size) in [
            ("Extra small", ButtonSize::Xs),
            ("Small", ButtonSize::Sm),
            ("Medium", ButtonSize::Md),
            ("Large", ButtonSize::Lg),
        ] {
            let style = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, size);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## Change one field

A style is plain data with public fields. Start from the style closest to what you want, then change the fields that differ:

```rust
pub fn custom(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        // A style from the theme, then the fields this button changes.
        let mut pill = ButtonStyle::from_theme(ui, ButtonVariant::Solid, None, ButtonSize::Md);
        pill.metrics.corner_radius = egui::CornerRadius::same(255);
        pill.metrics.padding_x = 20.0;
        ui.add(Button::new("Rounded").style(pill));
        // The same variant in another of the theme's color scales.
        let colors = egui_component::theme::current(ui).colors;
        let danger =
            ButtonStyle::from_theme(ui, ButtonVariant::Surface, Some(colors.red), ButtonSize::Md);
        ui.add(Button::new("Delete").style(danger));
        // A palette from a scale, set on any style.
        let done = ButtonStyle {
            palette: colors.green.to_button_palette(ButtonVariant::Outline),
            ..ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Md)
        };
        ui.add(Button::new("Done").style(done));
    });
}
```

A button's colors are in `palette` and its sizes in `metrics`, so you can also replace either whole:

```rust
let mut style = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
style.metrics.height = 40.0;
style.font_weight = FontWeight::SemiBold;
```

## Make it your own

If a style comes up in many places, give it a name in your app. It is an ordinary function:

```rust
fn toolbar_button(ui: &egui::Ui) -> ButtonStyle {
    ButtonStyle {
        font_weight: FontWeight::Regular,
        ..ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Sm)
    }
}
```

## Style and behavior

A style is only the look. What a component does is set on the builder: its text and icons, whether it is loading, its name for screen readers. A disabled component is added with egui's `ui.add_enabled`, so one style serves every state:

```rust
ui.add_enabled(false, Button::new("Save").style(style));
ui.add(Button::new("Saving").style(style).loading(true));
```

> [!TIP]
> To change how every component looks, change the [theme](theming.md) instead. A style is for one component, or one kind of component in your app.
