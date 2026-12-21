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
    let subtle = LinkStyle::builder().variant(LinkVariant::Subtle).build(ui);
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
        let solid = ButtonStyle::builder().build(ui);
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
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
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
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

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `LinkStyle`

```rust
impl LinkStyle {
    pub fn builder() -> LinkStyleBuilder
}

impl LinkStyleBuilder {
    pub fn variant(mut self, variant: LinkVariant) -> Self
    pub fn font_family(mut self, font_family: impl Into<Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> LinkStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's link in a variant: the text color or a subtle one. |
| `variant` | Which variant. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `color` | `Color32` | Text color. |
| `hover_color` | `Color32` | Text color under the pointer. |
| `size` | `f32` | Text size. |
| `font_family` | `Option<Cow<'static, str>>` | Font name, as `font::set_default` takes; `None` for the default fonts. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `underline` | `Underline` | When to underline the text. |
| `icon_spacing` | `f32` | Space between the text and the icon. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** A link.
- **Keyboard:** A Tab stop; Enter follows it.
- **Name:** Its text, or `aria_label` in its place.


