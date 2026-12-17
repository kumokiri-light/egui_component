# Badge

A small rounded label for a status, a count or a version. Three variants in one size, with icons, a loading spinner and theme colors.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        badge::render(ui, "Badge", badge::Style::new_solid(theme), Default::default());
        badge::render(ui, "Secondary", badge::Style::new_surface(theme), Default::default());
        let destructive = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Destructive", destructive, Default::default());
        badge::render(ui, "Outline", badge::Style::new_outline(theme), Default::default());
    });
}
```

## With an icon

An icon can sit on either side of the text.

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let style = badge::Style::new_surface(theme).icon_left(ButtonIcon::Some(lucide::BADGE_CHECK));
        badge::render(ui, "Verified", style, Default::default());
        let style = badge::Style::new_outline(theme).icon_right(ButtonIcon::Some(lucide::BOOKMARK));
        badge::render(ui, "Bookmark", style, Default::default());
    });
}
```

## Loading

A loading badge shows a spinner in place of the icon on its side, at the start by default, and screen readers read it as busy.

```rust
pub fn loading(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        // The spinner takes the place of the icon on its side.
        let style = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Deleting", style, Options::default().loading(true));
        let options = Options::default().loading(true).spinner_side(Side::End);
        badge::render(ui, "Generating", badge::Style::new_surface(theme), options);
    });
}
```

## Colors

The `_color` presets, such as `new_surface_color(theme, theme.colors.blue)`, take a color scale from the theme.

```rust
pub fn colors(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let blue = badge::Style::new_surface_color(theme, theme.colors.blue);
        badge::render(ui, "Blue", blue, Default::default());
        let green = badge::Style::new_surface_color(theme, theme.colors.green);
        badge::render(ui, "Green", green, Default::default());
        let red = badge::Style::new_surface_color(theme, theme.colors.red);
        badge::render(ui, "Red", red, Default::default());
    });
}
```

> [!TIP]
> Badges come in one size. For another, change the fields, as in
> `badge::Style::new_outline(theme).height(24.0).text_size(14.0)`.

## Options

| Field | Type | Description |
| --- | --- | --- |
| `loading` | `bool` | Shows a spinner |
| `spinner_side` | `Side` | `Start` (default) or `End`: the side whose icon the spinner replaces |
| `sense` | `Sense` | `Sense::hover()` by default; `Sense::click()` makes it a button |
| `aria_label` | `Option<&str>` | The name screen readers announce; the badge's text by default |
