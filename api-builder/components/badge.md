# Badge

A small rounded label for a status, a count or a version. Three variants in one size, with icons, a loading spinner and theme colors.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        ui.add(Badge::new("Badge"));
        let surface = BadgeStyle::from_theme(ui, BadgeVariant::Surface, None);
        ui.add(Badge::new("Secondary").style(surface));
        let red = egui_component::theme::current(ui).colors.red;
        let destructive = BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(red));
        ui.add(Badge::new("Destructive").style(destructive));
        let outline = BadgeStyle::from_theme(ui, BadgeVariant::Outline, None);
        ui.add(Badge::new("Outline").style(outline));
    });
}
```

## With an icon

An icon can sit on either side of the text.

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let surface = BadgeStyle::from_theme(ui, BadgeVariant::Surface, None);
        ui.add(Badge::new("Verified").style(surface).icon_left(lucide::BADGE_CHECK));
        let outline = BadgeStyle::from_theme(ui, BadgeVariant::Outline, None);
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
        let style = BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(red));
        ui.add(Badge::new("Deleting").style(style).loading(true));
        let surface = BadgeStyle::from_theme(ui, BadgeVariant::Surface, None);
        let generating = Badge::new("Generating").style(surface).loading(true);
        ui.add(generating.spinner_side(Side::End));
    });
}
```

## Colors

`BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(colors.blue))` takes a color scale from the theme.

```rust
pub fn colors(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let colors = egui_component::theme::current(ui).colors;
        for (name, color) in [("Blue", colors.blue), ("Green", colors.green), ("Red", colors.red)] {
            let style = BadgeStyle::from_theme(ui, BadgeVariant::Surface, Some(color));
            ui.add(Badge::new(name).style(style));
        }
    });
}
```

> [!TIP]
> Badges come in one size. For another, change the fields of its `BadgeStyle`, such as
> `height` and `text_size`.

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
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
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
    let style = BadgeStyle::from_theme(ui, BadgeVariant::Solid, Some(green));
    ui.add(Badge::new("Active").style(style));
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `BadgeStyle`

```rust
impl BadgeStyle {
    pub fn from_theme(ui: &Ui, variant: BadgeVariant, color: Option<Color>) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The theme's badge in a variant and color; without a color it takes the foreground and grays. |

| Field | Type | Description |
| --- | --- | --- |
| `palette` | `BadgePalette` | Background, text and border colors for each state. |
| `height` | `f32` | Height. |
| `padding_x` | `f32` | Space left and right of the content. |
| `text_size` | `f32` | Text size. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `icon_size` | `f32` | Size of the icons. |
| `gap` | `f32` | Space between the icon and the text. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** Text; a button when `sense` takes clicks. While loading it is marked busy.
- **Keyboard:** A clickable badge is a Tab stop and Space or Enter clicks it; otherwise it takes no focus.
- **Name:** Its text, or `aria_label` in its place.


