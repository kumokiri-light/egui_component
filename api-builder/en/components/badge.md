# Badge

A small rounded label for a status, a count or a version. Three variants in one size, with icons, a loading spinner and theme colors.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        ui.add(Badge::new("Badge"));
        let surface = BadgeStyle::builder().build(ui);
        ui.add(Badge::new("Secondary").style(surface));
        let red = egui_component::theme::current(ui).colors.red;
        let destructive = BadgeStyle::builder().color(red).build(ui);
        ui.add(Badge::new("Destructive").style(destructive));
        let outline = BadgeStyle::builder().variant(BadgeVariant::Outline).build(ui);
        ui.add(Badge::new("Outline").style(outline));
    });
}
```

## With an icon

An icon can sit on either side of the text.

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let surface = BadgeStyle::builder().build(ui);
        ui.add(Badge::new("Verified").style(surface).icon_left(lucide::BADGE_CHECK));
        let outline = BadgeStyle::builder().variant(BadgeVariant::Outline).build(ui);
        ui.add(Badge::new("Bookmark").style(outline).icon_right(lucide::BOOKMARK));
    });
}
```

## Loading

A loading badge shows a spinner in place of the icon on its side, at the start by default, and screen readers read it as busy.

```rust
pub fn loading(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        // The spinner takes the place of the icon on its side.
        let red = egui_component::theme::current(ui).colors.red;
        let style = BadgeStyle::builder().color(red).build(ui);
        ui.add(Badge::new("Deleting").style(style).loading(true));
        let surface = BadgeStyle::builder().build(ui);
        let generating = Badge::new("Generating").style(surface).loading(true);
        ui.add(generating.spinner_side(Side::End));
    });
}
```

## Colors

`BadgeStyle::builder().color(colors.blue).build(ui)` takes a color scale from the theme.

```rust
pub fn colors(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let colors = egui_component::theme::current(ui).colors;
        for (name, color) in [("Blue", colors.blue), ("Green", colors.green), ("Red", colors.red)] {
            let style = BadgeStyle::builder().color(color).build(ui);
            ui.add(Badge::new(name).style(style));
        }
    });
}
```

> [!TIP]
> Badges come in one size. For another, change the fields of its `BadgeStyle`, such as
> `min_height` and `font.size`.

## API

### `Badge`

```rust
impl<'a> Badge<'a> {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: BadgeStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn loading(mut self, loading: bool) -> Self
    pub fn spinner_side(mut self, side: Side) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A badge with this text. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `icon_left` | Icon before the text. |
| `icon_right` | Icon after the text. |
| `loading` | Shows a spinner in place of an icon. |
| `spinner_side` | Which icon the loading spinner replaces; the one before the text by default. |
| `sense` | What input it reacts to; `Sense::click()` makes it a button that Tab reaches. |
| `aria_label` | Screen reader name in place of the text; needed when it shows only an icon. |

A minimal example:

```rust
pub fn badge(ui: &mut Ui) {
    let green = egui_component::theme::current(ui).colors.green;
    let style = BadgeStyle::builder()
        .variant(BadgeVariant::Solid)
        .color(green)
        .build(ui);
    ui.add(Badge::new("Active").style(style));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `BadgeStyle`

```rust
impl BadgeStyle {
    pub fn builder() -> BadgeStyleBuilder
}

impl BadgeStyleBuilder {
    pub fn variant(mut self, variant: BadgeVariant) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> BadgeStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's badge in a variant and color; without a color it takes the foreground and grays. |
| `variant` | Which variant. |
| `color` | A color scale from the theme, such as `colors.red`, or `None` for the default. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `palette` | `BadgePalette` | Background, text and border colors for each state. |
| `min_height` | `f32` | Height, or more when the content and `inner_margin` need it. |
| `inner_margin` | `egui::Margin` | Space between the edge and the content; top and bottom count only when they make it taller than `min_height`. |
| `font` | `Font` | The text's font: `family` (a font name as `font::set_default` takes, `None` for the default fonts), `size` and `weight`. |
| `icon_size` | `f32` | Size of the icons. |
| `icon_spacing` | `f32` | Space between the icon and the text. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** Text; a button when `sense` takes clicks. While loading it is marked busy.
- **Keyboard:** A clickable badge is a Tab stop and Space or Enter clicks it; otherwise it takes no focus.
- **Name:** Its text, or `aria_label` in its place.


