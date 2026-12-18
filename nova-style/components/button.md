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

## API

```rust
pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options<'_>) -> egui::Response

pub fn match_button_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: ButtonVariant,
) -> ButtonPalette
```

| Function | Description |
| --- | --- |
| `render` | Draws a button. |
| `match_button_palette` | The colors a variant and color scale give. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `text` | `&str` | The button's text; empty for an icon-only button. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn button(ui: &mut Ui, theme: &Theme) {
    let style = button::Style::new_solid_md(theme);
    if button::render(ui, "Save", style, button::Options::default()).clicked() {
        // Save.
    }
}
```

## Style

Presets: `new` `new_solid_xs` `new_solid_sm` `new_solid_md` `new_solid_lg` `new_surface_xs` `new_surface_sm` `new_surface_md` `new_surface_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_ghost_xs` `new_ghost_sm` `new_ghost_md` `new_ghost_lg`. Every field is public, so a preset can be changed before it is passed in. Most also come with a `_color` suffix, such as `new_solid_xs_color`, to take a color scale from the theme.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `padding_x` | `f32` | Space left and right of the content. |
| `height` | `f32` | Height. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `text_size` | `f32` | Text size. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `icon_size` | `f32` | Size of the icons. |
| `palette` | `ButtonPalette` | Background, text and border colors for each state. |
| `icon_left` | `ButtonIcon` | Icon before the text. |
| `icon_right` | `ButtonIcon` | Icon after the text. |
| `gap` | `f32` | Space between the icon and the text. |
| `width` | `Option<f32>` | Fixed width; `None` fits the content. |
| `content_align` | `egui::Align` | Where the icon and text sit when the button is wider than them. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `ButtonState` | `ButtonState::None` | `Disable` or `Loading`; `None` is clickable. |
| `spinner_side` | `Side` | `Side::Start` | Which icon the loading spinner replaces. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name in place of the text; needed when it shows only an icon. |

## Accessibility

- **Read as:** A button.
- **Keyboard:** A Tab stop; Space or Enter clicks it. A disabled button ignores both.
- **Name:** Its text, or `aria_label` in its place. A button that shows only an icon needs `aria_label`.


