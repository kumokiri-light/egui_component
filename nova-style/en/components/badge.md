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

## API

```rust
pub fn match_badge_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: BadgeVariant,
) -> BadgePalette

pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options<'_>) -> egui::Response
```

| Function | Description |
| --- | --- |
| `match_badge_palette` | The colors a variant and color scale give. |
| `render` | Draws a badge. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `text` | `&str` | The badge's text. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn badge(ui: &mut Ui, theme: &Theme) {
    let style = badge::Style::new_solid_color(theme, theme.colors.green);
    badge::render(ui, "Active", style, badge::Options::default());
}
```

## Style

Presets: `new` `new_solid` `new_surface` `new_outline`. Every field is public, so a preset can be changed before it is passed in. Most also come with a `_color` suffix, such as `new_solid_color`, to take a color scale from the theme.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `height` | `f32` | Height. |
| `padding_x` | `f32` | Space left and right of the content. |
| `text_size` | `f32` | Text size. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `icon_size` | `f32` | Size of the icons. |
| `gap` | `f32` | Space between the icon and the text. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `palette` | `BadgePalette` | Background, text and border colors for each state. |
| `icon_left` | `ButtonIcon` | Icon before the text. |
| `icon_right` | `ButtonIcon` | Icon after the text. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `loading` | `bool` | `false` | Shows a spinner in place of an icon. |
| `spinner_side` | `Side` | `Side::Start` | Which icon the loading spinner replaces. |
| `sense` | `Sense` | `Sense::hover()` | `Sense::click()` makes it a button that Tab reaches. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name in place of the text; needed when it shows only an icon. |

## Accessibility

- **Read as:** Text; a button when `sense` takes clicks. While loading it is marked busy.
- **Keyboard:** A clickable badge is a Tab stop and Space or Enter clicks it; otherwise it takes no focus.
- **Name:** Its text, or `aria_label` in its place.


