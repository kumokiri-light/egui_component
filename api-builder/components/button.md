# Button

Starts an action. Four variants and four sizes, with disabled and loading states and an icon on either side.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        for (text, variant) in [
            ("Solid", ButtonVariant::Solid),
            ("Surface", ButtonVariant::Surface),
            ("Outline", ButtonVariant::Outline),
            ("Ghost", ButtonVariant::Ghost),
        ] {
            let style = ButtonStyle::builder().variant(variant).build(ui);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## Sizes

Four sizes from `xs` to `lg`, with the same height as inputs and selects of that size.

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (text, size) in [
            ("Extra small", ButtonSize::Xs),
            ("Small", ButtonSize::Sm),
            ("Medium", ButtonSize::Md),
            ("Large", ButtonSize::Lg),
        ] {
            let style = ButtonStyle::builder().variant(ButtonVariant::Outline).size(size).build(ui);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## With an icon

An icon can sit on either side of the text.

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
        ui.add(Button::new("New branch").style(outline).icon_left(lucide::GIT_BRANCH));
        ui.add(Button::new("Continue").icon_right(lucide::ARROW_RIGHT));
    });
}
```

## States

A disabled button is added with `ui.add_enabled(false, ..)`, and `.loading(true)` shows a spinner. Neither is part of the style, so one `ButtonStyle` serves every state.

```rust
pub fn states(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
        ui.add_enabled(false, Button::new("Disabled").style(outline.clone()));
        ui.add(Button::new("Saving").loading(true));
        // The spinner can go at the end instead, in place of the icon there.
        let sending = Button::new("Sending")
            .style(outline)
            .icon_right(lucide::ARROW_RIGHT)
            .loading(true)
            .spinner_side(Side::End);
        ui.add(sending);
    });
}
```

## Variants

`ButtonStyle::builder()` takes a variant, a size and an optional color scale. The variants are neutral grays by default, and a scale from the theme, such as `colors.red`, colors them:

```rust
let solid = ButtonStyle::builder().build(ui);
let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
let red = theme::current(ui).colors.red;
let danger = ButtonStyle::builder().color(red).build(ui);
```

> [!TIP]
> `ButtonStyle` is only the look: its `palette` holds the colors and its `metrics` the
> sizes. The text, icons, loading state and screen reader name are set on `Button`.

## API

### `Button`

```rust
impl<'a> Button<'a> {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: ButtonStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn content_align(mut self, align: Align) -> Self
    pub fn loading(mut self, loading: bool) -> Self
    pub fn spinner_side(mut self, side: Side) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A button with this text; an empty text makes an icon-only button. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `icon_left` | Icon before the text. |
| `icon_right` | Icon after the text. |
| `width` | Fixed width; text that does not fit ends in an ellipsis. Without it the button fits its content. |
| `content_align` | Where the icon and text sit when the button is wider than them. |
| `loading` | Shows a spinner in place of an icon; the button keeps focus but ignores clicks. |
| `spinner_side` | Which icon the loading spinner replaces; the one before the text by default. |
| `aria_label` | Screen reader name in place of the text; needed when it shows only an icon. |

A minimal example:

```rust
pub fn button(ui: &mut Ui) {
    if ui.add(Button::new("Save")).clicked() {
        // Save.
    }
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `ButtonStyle`

```rust
impl ButtonStyle {
    pub fn builder() -> ButtonStyleBuilder
}

impl ButtonStyleBuilder {
    pub fn variant(mut self, variant: ButtonVariant) -> Self
    pub fn size(mut self, size: ButtonSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> ButtonStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's button in a variant, color and size; without a color it takes the foreground. |
| `variant` | Which variant. |
| `size` | Which size; `Md` unless set. |
| `color` | A color scale from the theme, such as `colors.red`, or `None` for the default. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `palette` | `ButtonPalette` | Background, text and border colors for each state. |
| `metrics` | `ButtonMetrics` | Minimum height, inner margin, text and icon sizes, corner radius and icon spacing. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `font` | `Font` | The text's font: `family` (a font name as `font::set_default` takes, `None` for the default fonts), `size` and `weight`. |

## Accessibility

- **Read as:** A button.
- **Keyboard:** A Tab stop; Space or Enter clicks it. A disabled button, added with `ui.add_enabled(false, ..)`, ignores both.
- **Name:** Its text, or `aria_label` in its place. A button that shows only an icon needs `aria_label`.


