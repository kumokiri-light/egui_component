# Card

A quiet surface for grouping related content and controls.

```rust
pub fn preview(ui: &mut egui::Ui) {
    Card::new().show(ui, |ui| {
        ui.set_width(320.0);
        let theme = egui_component::theme::current(ui);
        let body = TextStyle::builder().build(ui);
        let title = TextStyle {
            size: theme.text_size.lg,
            font_weight: FontWeight::Medium,
            ..body.clone()
        };
        ui.add(Text::new("Create a project").style(title));
        let muted = TextStyle {
            color: theme.colors.gray.l6,
            ..body
        };
        ui.add(Text::new("Deploy a new project in one click.").style(muted));
        ui.add_space(12.0);
        let vertical = FieldStyle {
            direction: FieldDirection::Vertical,
            ..FieldStyle::builder().build(ui)
        };
        with_state(ui, String::new(), |ui, name: &mut String| {
            Field::new("Name").style(vertical).show(ui, |ui| {
                ui.add(TextEdit::singleline(name).hint_text("My project"))
            });
        });
        ui.add_space(12.0);
        ui.horizontal(|ui| {
            let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
            ui.add(Button::new("Cancel").style(outline));
            ui.add(Button::new("Deploy"));
        });
    });
}
```

## Sizes

`sm`, `md` and `lg` change the padding and the corner radius.

```rust
pub fn sizes(ui: &mut egui::Ui) {
    ui.horizontal_top(|ui| {
        for (label, size) in [
            ("Small", CardSize::Sm),
            ("Medium", CardSize::Md),
            ("Large", CardSize::Lg),
        ] {
            let style = CardStyle::builder().size(size).build(ui);
            Card::new().style(style).show(ui, |ui| ui.label(label));
        }
    });
}
```

## API

### `Card`

```rust
impl Card {
    pub fn new() -> Self
    pub fn style(mut self, style: CardStyle) -> Self
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| Method | Description |
| --- | --- |
| `new` | A card. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `show` | Draws the content inside the card's frame; returns its value and the card's response. |

A minimal example:

```rust
pub fn card(ui: &mut Ui) {
    Card::new()
        .style(CardStyle::builder().build(ui))
        .show(ui, |ui| ui.label("Inside a card"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `CardStyle`

```rust
impl CardStyle {
    pub fn builder() -> CardStyleBuilder
}

impl CardStyleBuilder {
    pub fn size(mut self, size: CardSize) -> Self
    pub fn build(self, ui: &Ui) -> CardStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's card at a size; padding and corner radius grow with it. |
| `size` | Which size; `Md` unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `frame` | `egui::Frame` | The card's frame: padding, fill, border and rounding. |

## Accessibility

- **Read as:** No role of its own; its contents are read as they are.
- **Keyboard:** Takes no focus.
- **Name:** None; put a heading inside when it needs one.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
