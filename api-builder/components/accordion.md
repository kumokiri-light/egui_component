# Accordion

Reveal supporting content in independently collapsible sections.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    let items = [
        ("Is it accessible?", "Yes. The header is a button and Enter or Space toggles it."),
        ("Is it styled?", "It comes with quiet defaults that match the other components."),
        ("Is it animated?", "Yes. It opens and closes smoothly."),
    ];
    // One item open at a time: the caller owns which one.
    with_state(ui, Some(0), |ui, open_item: &mut Option<usize>| {
        for (index, (title, body)) in items.into_iter().enumerate() {
            let mut open = *open_item == Some(index);
            Accordion::new(title).open(&mut open).show(ui, |ui| {
                ui.label(body);
                // The body has no padding of its own, so leave room above the line.
                ui.add_space(8.0);
            });
            if open {
                *open_item = Some(index);
            } else if *open_item == Some(index) {
                *open_item = None;
            }
            ui.add(Separator::new());
        }
    });
}
```

## Independent sections

Each section opens and closes on its own, so several can be open at once.

```rust
pub fn independent(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    // Without `open`, egui remembers each item's state by its ID.
    let style = AccordionStyle {
        show_body_guide: true,
        ..AccordionStyle::builder().build(ui)
    };
    Accordion::new("Shipping")
        .description("Times and costs")
        .default_open(true)
        .style(style)
        .show(ui, |ui| {
            ui.label("We ship to most countries within five working days.");
            ui.add_space(8.0);
        });
    ui.add(Separator::new());
    ui.add_enabled_ui(false, |ui| {
        Accordion::new("Returns").show(ui, |ui| {
            ui.label("Not available for this order.");
            ui.add_space(8.0);
        });
    });
}
```

## API

### `Accordion`

```rust
impl<'a> Accordion<'a> {
    pub fn new(title: impl Into<WidgetText>) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: AccordionStyle) -> Self
    pub fn description(mut self, description: impl Into<String>) -> Self
    pub fn default_open(mut self, default_open: bool) -> Self
    pub fn open(mut self, open: &'a mut bool) -> Self
    pub fn show<R>(self, ui: &mut Ui, body: impl FnOnce(&mut Ui) -> R) -> CollapsingResponse<R>
}
```

| Method | Description |
| --- | --- |
| `new` | An accordion with this title; the title also tells it apart unless `id_salt` is set. |
| `id_salt` | Tells apart accordions that share a title. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `description` | Second line of text under the title. |
| `default_open` | Whether one without `open` starts open. |
| `open` | Keeps the open state in your `bool`, so a group can keep one item open at a time. Without it, egui keeps each one's state. |
| `show` | Draws the header, and the body while it is open. |

A minimal example:

```rust
pub fn accordion(ui: &mut Ui, open: &mut bool) {
    Accordion::new("Is it accessible?")
        .open(open)
        .show(ui, |ui| ui.label("Yes. Enter or Space toggles it."));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `AccordionStyle`

```rust
impl AccordionStyle {
    pub fn builder() -> AccordionStyleBuilder
}

impl AccordionStyleBuilder {
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> AccordionStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's look, with no choices to make. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `fill` | `Color32` | Header background. |
| `hover_fill` | `Color32` | Header background under the pointer. |
| `text_color` | `Color32` | Title and chevron color. |
| `font` | `egui_component::font::Font` | The text's font: `family` (a font name as `font::set_default` takes, `None` for the default fonts), `size` and `weight`. |
| `stroke` | `Stroke` | Border. |
| `corner_radius` | `egui::CornerRadius` | Corner rounding. |
| `header_padding_y` | `i8` | Space above and below the title. |
| `body_indent` | `i8` | Left indent of the body when the guide is shown. |
| `show_body_guide` | `bool` | Draws a vertical line beside the open body. |

## Accessibility

- **Read as:** Each header is a disclosure button that says whether its body is open, like `aria-expanded`.
- **Keyboard:** Tab reaches each header; Space or Enter opens or closes it.
- **Name:** The header's title.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
