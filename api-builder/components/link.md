# Link

Text or a button that opens a URL, announced as a link.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let new_tab = Some(Target::NewTab);
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 4.0;
        ui.add(Text::new("Built with"));
        ui.add(Link::new("egui", "https://github.com/emilk/egui").open(new_tab));
    });
    let subtle = LinkStyle::from_theme(ui, LinkVariant::Subtle);
    let docs = Link::new("Read the docs", "https://docs.rs/egui")
        .style(subtle)
        .icon_right(lucide::ARROW_RIGHT)
        .open(new_tab);
    ui.add(docs);
}
```

## As a button

A link can look like a button and still be announced as a link.

```rust
pub fn buttons(ui: &mut egui::Ui) {
    // A link that looks like a button is still announced as a link.
    let new_tab = Some(Target::NewTab);
    ui.horizontal(|ui| {
        let solid = ButtonStyle::from_theme(ui, ButtonVariant::Solid, None, ButtonSize::Md);
        let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
        let start = Link::new("Get started", "https://docs.rs/egui_component");
        ui.add(start.button(solid).open(new_tab));
        let github = Link::new("GitHub", "https://github.com/March-mitsuki/egui_component");
        ui.add(github.button(outline).open(new_tab));
    });
}
```

## API

### `Link`

```rust
impl<'a> Link<'a> {
    pub fn new(text: impl Into<String>, href: impl Into<String>) -> Self
    pub fn style(mut self, style: LinkStyle) -> Self
    pub fn button(mut self, style: ButtonStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn open(mut self, open: Option<Target>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A link with this text to this URL. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `button` | Draws the link as a button with this style; it still opens its URL and is read as a link. |
| `icon_left` | Icon before the text of a link drawn as a button; a text link draws none. |
| `icon_right` | Icon after the text, such as an arrow for a link that leaves the app. |
| `open` | Where the URL opens; `None` opens nothing, for a link handled in the app. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |

A minimal example:

```rust
pub fn link(ui: &mut Ui) {
    ui.add(Link::new("egui on GitHub", "https://github.com/emilk/egui"));
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `LinkStyle`

```rust
impl LinkStyle {
    pub fn from_theme(ui: &Ui, variant: LinkVariant) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The theme's link in a variant: the text color or a subtle one. |

| Field | Type | Description |
| --- | --- | --- |
| `color` | `Color32` | Text color. |
| `hover_color` | `Color32` | Text color under the pointer. |
| `size` | `f32` | Text size. |
| `font_family` | `String` | Font family registered with `FontManager`. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `underline` | `Underline` | When to underline the text. |
| `gap` | `f32` | Space between the text and the icon. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** A link.
- **Keyboard:** A Tab stop; Enter follows it.
- **Name:** Its text, or `aria_label` in its place.


