# Styling components

Start from the theme's style for a component, then change any field, from its height to its palette.

## From the theme

Every component has a style struct, such as `ButtonStyle`, made from the theme with its builder. Without one, a component uses its default: a solid, medium button, for example. `ButtonStyle::builder()` takes what picks the look, such as `.variant(..)`, `.size(..)` and `.color(..)`, each with a default, and `.build(ui)` reads the theme and the color mode from `ui`:

```rust
use egui_component::components::button::{Button, ButtonStyle};
use egui_component::theme::{ButtonSize, ButtonVariant};

let ghost = ButtonStyle::builder().variant(ButtonVariant::Ghost).size(ButtonSize::Sm).build(ui);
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
            let style = ButtonStyle::builder().variant(ButtonVariant::Outline).size(size).build(ui);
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
        let mut pill = ButtonStyle::builder().build(ui);
        pill.metrics.corner_radius = egui::CornerRadius::same(255);
        pill.metrics.inner_margin = egui::Margin::symmetric(20, 0);
        ui.add(Button::new("Rounded").style(pill));
        // The same variant in another of the theme's color scales.
        let colors = egui_component::theme::current(ui).colors;
        let danger =
            ButtonStyle::builder().variant(ButtonVariant::Surface).color(colors.red).build(ui);
        ui.add(Button::new("Delete").style(danger));
        // A palette from a scale, set on any style.
        let done = ButtonStyle {
            palette: colors.green.to_button_palette(ButtonVariant::Outline),
            ..ButtonStyle::builder().variant(ButtonVariant::Ghost).build(ui)
        };
        ui.add(Button::new("Done").style(done));
    });
}
```

A button's colors are in `palette`, its sizes in `metrics` and its text's font in `font`, so you can also replace any of them whole:

```rust
let mut style = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
style.metrics.min_height = 40.0;
style.font.weight = FontWeight::SemiBold;
```

## Make it your own

If a style comes up in many places, give it a name in your app. It is an ordinary function:

```rust
fn toolbar_button(ui: &egui::Ui) -> ButtonStyle {
    let mut style = ButtonStyle::builder().variant(ButtonVariant::Ghost).size(ButtonSize::Sm).build(ui);
    style.font.weight = FontWeight::Regular;
    style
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
