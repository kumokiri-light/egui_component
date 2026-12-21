# Text

Typography with theme-aware colors, weights, underline and strikethrough, clickable text, and managed fonts.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    let theme = egui_component::theme::current(ui);
    let heading = TextStyle::builder().variant(TextVariant::Heading).build(ui);
    ui.add(Text::new("The quick brown fox").style(heading));
    ui.add(Text::new("Jumps over the lazy dog. Text wraps to the width it is given."));
    let muted = TextStyle {
        size: theme.text_size.sm,
        color: theme.colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    ui.add(Text::new("Last updated two days ago").style(muted));
}
```

## Sizes

Sizes come from the theme, from `xs` to `xl`.

```rust
pub fn sizes(ui: &mut egui::Ui) {
    let sizes = egui_component::theme::current(ui).text_size;
    for (size, font_weight) in [
        (sizes.xl, FontWeight::Bold),
        (sizes.lg, FontWeight::Medium),
        (sizes.md, FontWeight::Regular),
        (sizes.sm, FontWeight::Regular),
        (sizes.xs, FontWeight::Regular),
    ] {
        let style = TextStyle {
            size,
            font_weight,
            ..TextStyle::builder().build(ui)
        };
        ui.add(Text::new(format!("{size}pt text")).style(style));
    }
}
```

## API

### `Text`

```rust
impl Text {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: TextStyle) -> Self
    pub fn selectable(mut self, selectable: bool) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | Text to show. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `selectable` | Can be selected and copied; on by default. |
| `sense` | Input it reacts to; a click makes it focusable. |

A minimal example:

```rust
pub fn text(ui: &mut Ui) {
    ui.add(Text::new("Hello"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `TextStyle`

```rust
impl TextStyle {
    pub fn builder() -> TextStyleBuilder
}

impl TextStyleBuilder {
    pub fn variant(mut self, variant: TextVariant) -> Self
    pub fn font_family(mut self, font_family: impl Into<Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> TextStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | Body or heading text in the foreground color. |
| `variant` | Which variant. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `color` | `Color32` | Text color. |
| `size` | `f32` | Text size. |
| `font_family` | `Option<Cow<'static, str>>` | Font name, as `font::set_default` takes; `None` for the default fonts. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `underline` | `Stroke` | Line under the text. |
| `strikethrough` | `Stroke` | Line through the text. |
| `truncate` | `bool` | Keeps it on one line and ends it with an ellipsis. |

## Accessibility

- **Read as:** Text, read as it is.
- **Keyboard:** Takes no focus.
- **Name:** Its own text.


