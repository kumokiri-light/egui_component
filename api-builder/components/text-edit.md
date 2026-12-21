# Text Edit

Text inputs with flexible visual styles and password support.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        ui.add(TextEdit::singleline(email).hint_text("Email"));
    });
}
```

## States

Password input, an invalid value, and a disabled field.

```rust
pub fn states(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    ui.spacing_mut().item_spacing.y = 12.0;
    let vertical = FieldStyle {
        direction: FieldDirection::Vertical,
        ..FieldStyle::builder().build(ui)
    };
    with_state(ui, String::from("hunter2"), |ui, password: &mut String| {
        Field::new("Password")
            .style(vertical)
            .show(ui, |ui| ui.add(TextEdit::singleline(password).password(true)));
    });
    with_state(ui, String::from("not-an-email"), |ui, email: &mut String| {
        ui.add(TextEdit::singleline(email).invalid(true));
    });
    let mut locked = String::from("Disabled");
    ui.add_enabled(false, TextEdit::singleline(&mut locked));
}
```

## API

### `TextEdit`

```rust
impl<'t> TextEdit<'t> {
    pub fn singleline(text: &'t mut String) -> Self
    pub fn multiline(text: &'t mut String) -> Self
    pub fn style(mut self, style: TextEditStyle) -> Self
    pub fn hint_text(mut self, hint_text: impl Into<String>) -> Self
    pub fn desired_rows(mut self, desired_rows: usize) -> Self
    pub fn password(mut self, password: bool) -> Self
    pub fn read_only(mut self, read_only: bool) -> Self
    pub fn invalid(mut self, invalid: bool) -> Self
    pub fn password_toggle_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `singleline` | A one-line input that edits the `String` in place. |
| `multiline` | A multiline input that edits the `String` in place, showing at least 4 rows. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `hint_text` | Shown while it holds nothing. |
| `desired_rows` | Multiline only: rows shown at least; it grows to `max_rows`, then scrolls. |
| `password` | One-line only: hides the text and adds a show button. |
| `read_only` | Can be focused, selected and copied, not edited. |
| `invalid` | Draws the invalid border and tells screen readers the value is invalid. |
| `password_toggle_aria_label` | Screen reader name of the show-password button. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |

A minimal example:

```rust
pub fn text_edit(ui: &mut Ui, email: &mut String) {
    ui.add(TextEdit::singleline(email).hint_text("you@example.com"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `TextEditStyle`

```rust
impl TextEditStyle {
    pub fn builder() -> TextEditStyleBuilder
}

impl TextEditStyleBuilder {
    pub fn variant(mut self, variant: TextEditVariant) -> Self
    pub fn size(mut self, size: TextEditSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> TextEditStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's input in a variant, color and size; the color tints the focus border. |
| `variant` | Which variant. |
| `size` | Which size; `Md` unless set. |
| `color` | A color scale from the theme, such as `colors.red`, or `None` for the default. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `min_height` | `f32` | Height, or more when the content and `inner_margin` need it. |
| `inner_margin` | `egui::Margin` | Space between the edge and the content; top and bottom count only when they make it taller than `min_height`. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `font` | `egui_component::font::Font` | The text's font: `family` (a font name as `font::set_default` takes, `None` for the default fonts), `size` and `weight`. |
| `palette` | `InputPalette` | Background, text and border colors for each state. |
| `width` | `Option<f32>` | Fixed width; `None` takes the width available. |
| `variant` | `TextEditVariant` | Subtle, outline or flushed. |
| `password_toggle_style` | `icon_button::IconButtonStyle` | Style of the show-password button. |
| `max_rows` | `Option<usize>` | Rows a multiline input grows to before it scrolls. |

## Accessibility

- **Read as:** A text input; a multiline input with `TextEdit::multiline`, or a password input. It is marked invalid with `invalid`. The password toggle is a button, pressed while the password shows.
- **Keyboard:** A Tab stop, and the password toggle is the next one. Escape gives up focus.
- **Name:** `aria_label`, or the label of a `Field` around it. The toggle takes `password_toggle_aria_label`.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
