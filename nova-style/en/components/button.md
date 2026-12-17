# Button

Starts an action. Four variants and three sizes, with disabled and loading states and an icon on either side.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        button::render(ui, "Solid", button::Style::new_solid_md(theme), Default::default());
        button::render(ui, "Surface", button::Style::new_surface_md(theme), Default::default());
        button::render(ui, "Outline", button::Style::new_outline_md(theme), Default::default());
        button::render(ui, "Ghost", button::Style::new_ghost_md(theme), Default::default());
    });
}
```

## Sizes

Four sizes from `xs` to `lg`, with the same height as inputs and selects of that size.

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

## With an icon

An icon can sit on either side of the text.

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let style = button::Style::new_outline_md(theme).icon_left(ButtonIcon::Some(lucide::GIT_BRANCH));
        button::render(ui, "New branch", style, Default::default());
        let style = button::Style::new_solid_md(theme).icon_right(ButtonIcon::Some(lucide::ARROW_RIGHT));
        button::render(ui, "Continue", style, Default::default());
    });
}
```

## States

Disabled and loading come from `Options`, so one `Style` serves every state.

```rust
pub fn states(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        let disabled = button::Options::default().state(ButtonState::Disable);
        button::render(ui, "Disabled", button::Style::new_outline_md(theme), disabled);
        let loading = button::Options::default().state(ButtonState::Loading);
        button::render(ui, "Saving", button::Style::new_solid_md(theme), loading);
        // The spinner can go at the end instead, in place of the icon there.
        let style = button::Style::new_outline_md(theme).icon_right(ButtonIcon::Some(lucide::ARROW_RIGHT));
        button::render(ui, "Sending", style, loading.spinner_side(Side::End));
    });
}
```

## Variants

Each variant has `xs`, `sm`, `md` and `lg` presets. They are neutral grays by default, and the `_color` presets, such as `new_solid_md_color(theme, theme.colors.primary)`, take a color scale from the theme.

```rust
let solid = button::Style::new_solid_md(theme);
let outline = button::Style::new_outline_md(theme);
let quiet = button::Style::new_ghost_sm(theme);
```

> [!TIP]
> `Style` is only the look. The state and the screen reader name go in `Options`, so one
> `Style` serves a button while it loads, when it is disabled, and when it is ready.

## Options

| Field | Type | Description |
| --- | --- | --- |
| `state` | `ButtonState` | `None`, `Disable` or `Loading` |
| `spinner_side` | `Side` | `Start` (default) or `End`: the side whose icon the loading spinner replaces |
| `aria_label` | `Option<&str>` | The name screen readers announce; the button's text by default |
