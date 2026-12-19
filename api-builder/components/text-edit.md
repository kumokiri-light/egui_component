# Text Edit

Text inputs with flexible visual styles and password support.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        ui.add(TextEdit::singleline(email).placeholder("Email"));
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
        ..FieldStyle::from_theme(ui)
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
    pub fn placeholder(mut self, placeholder: impl Into<String>) -> Self
    pub fn rows(mut self, rows: usize) -> Self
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
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `placeholder` | Shown while it holds nothing. |
| `rows` | Multiline only: rows shown at least; it grows to `max_rows`, then scrolls. |
| `password` | One-line only: hides the text and adds a show button. |
| `read_only` | Can be focused, selected and copied, not edited. |
| `invalid` | Draws the invalid border and tells screen readers the value is invalid. |
| `password_toggle_aria_label` | Screen reader name of the show-password button. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |

A minimal example:

```rust
pub fn text_edit(ui: &mut Ui, email: &mut String) {
    ui.add(TextEdit::singleline(email).placeholder("you@example.com"));
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `TextEditStyle`

```rust
impl TextEditStyle {
    pub fn from_theme(ui: &Ui, variant: TextEditVariant, color: Option<Color>, size: TextEditSize) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The theme's input in a variant, color and size; the color tints the focus border. |

| Field | Type | Description |
| --- | --- | --- |
| `height` | `f32` | Height. |
| `padding_x` | `f32` | Space left and right of the content. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `text_size` | `f32` | Text size. |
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
