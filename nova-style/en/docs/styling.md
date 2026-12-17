# Styling components

Start from a preset, then change any field of a component's style, from its height to its palette.

## Presets

Every component has a `Style` with presets built from the theme. Buttons have one per variant and size, such as `new_solid_md` or `new_ghost_sm`, and one more per variant and size that takes a color scale, such as `new_solid_md_color(theme, theme.colors.red)`.

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        button::render(ui, "Extra small", button::Style::new_outline_xs(theme), Default::default());
        button::render(ui, "Small", button::Style::new_outline_sm(theme), Default::default());
        button::render(ui, "Medium", button::Style::new_outline_md(theme), Default::default());
        button::render(ui, "Large", button::Style::new_outline_lg(theme), Default::default());
    });
}
```

## Change one field

A style is a plain struct with builder methods. Start from the preset closest to what you want, then change the fields that differ:

```rust
pub fn custom(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        // A preset, then the fields this button changes.
        let pill = button::Style::new_solid_md(theme)
            .corner_radius(egui::CornerRadius::same(255))
            .padding_x(20.0);
        button::render(ui, "Rounded", pill, Default::default());
        // The same variant in another of the theme's color scales.
        let danger = button::Style::new_surface_md_color(theme, theme.colors.red);
        button::render(ui, "Delete", danger, Default::default());
        // A palette from a scale, set on any preset.
        let palette = theme.colors.green.to_button_palette(ButtonVariant::Outline);
        let done = button::Style::new_ghost_md(theme).palette(palette);
        button::render(ui, "Done", done, Default::default());
    });
}
```

The fields are also public, so you can set them directly:

```rust
let mut style = button::Style::new_outline_md(theme);
style.height = 40.0;
style.font_weight = FontWeight::SemiBold;
```

## Make it your own preset

If a style comes up in many places, give it a name in your app. It is an ordinary function:

```rust
fn toolbar_button(theme: &Theme) -> button::Style {
    button::Style::new_ghost_sm(theme)
        .font_weight(FontWeight::Regular)
        .content_align(egui::Align::Min)
}
```

## Style and options

A component's look is in its `Style`, and its behavior is in its `Options`: whether it is disabled or loading, its name for screen readers, where a link opens. Options have defaults, so most calls pass `Default::default()`.

```rust
let options = button::Options::default().state(button::ButtonState::Loading);
button::render(ui, "Saving", button::Style::new_solid_md(theme), options);
```

> [!TIP]
> To change how every component looks, change the [theme](theming.md) instead. A style is for one component, or one kind of component in your app.
