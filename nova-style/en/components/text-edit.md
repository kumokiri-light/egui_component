# Text Edit

Text inputs with flexible visual styles and password support.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        let options = text_edit::Options::default().placeholder("Email");
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
}
```

## States

Password input, an invalid value, and a disabled field.

```rust
pub fn states(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    ui.spacing_mut().item_spacing.y = 12.0;
    with_state(ui, String::from("hunter2"), |ui, password: &mut String| {
        field::render(
            ui,
            "Password",
            |ui| {
                let options = text_edit::Options::default().input_type(text_edit::InputType::Password);
                text_edit::render(ui, password, text_edit::Style::new_outline_md(theme), options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
    with_state(ui, String::from("not-an-email"), |ui, email: &mut String| {
        let options = text_edit::Options::default().is_invalid(true);
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
    let mut locked = String::from("Disabled");
    let options = text_edit::Options::default().disabled(true);
    text_edit::render(ui, &mut locked, text_edit::Style::new_outline_md(theme), options);
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    text: &mut String,
    style: Style,
    options: Options<'_>,
) -> egui::Response

pub fn match_text_edit_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: &TextEditVariant,
) -> InputPalette
```

| Function | Description |
| --- | --- |
| `render` | Draws the field. |
| `match_text_edit_palette` | The colors a variant and color scale give. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `text` | `&mut String` | The text, edited in place. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn text_edit(ui: &mut Ui, theme: &Theme, email: &mut String) {
    let options = text_edit::Options::default().placeholder("you@example.com");
    text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
}
```

## Style

Presets: `new` `new_subtle_xs` `new_subtle_sm` `new_subtle_md` `new_subtle_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_flushed_xs` `new_flushed_sm` `new_flushed_md` `new_flushed_lg`. Every field is public, so a preset can be changed before it is passed in. Most also come with a `_color` suffix, such as `new_subtle_xs_color`, to take a color scale from the theme.

| Field | Type | Description |
| --- | --- | --- |
| `padding_x` | `f32` | Space left and right of the content. |
| `height` | `f32` | Height. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `text_size` | `f32` | Text size. |
| `palette` | `InputPalette` | Background, text and border colors for each state. |
| `width` | `Option<f32>` | Fixed width; `None` takes the width available. |
| `variant` | `TextEditVariant` | Subtle, outline or flushed. |
| `password_toggle_style` | `icon_button::Style` | Style of the show-password button. |
| `max_rows` | `Option<usize>` | Rows a multiline field grows to before it scrolls. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `placeholder` | `&'a str` | `""` | Shown while it holds nothing. |
| `input_type` | `InputType` | `InputType::Text` | `Password` hides the text and adds a show button. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `read_only` | `bool` | `false` | Can be focused, selected and copied, not edited. |
| `is_invalid` | `bool` | `false` | Draws the invalid border and tells screen readers the value is invalid. |
| `password_toggle_aria_label` | `&'a str` | `"Show password"` | Screen reader name of the show-password button. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |
| `multiline` | `Option<usize>` | `None` | Rows shown at least; `None` is a single-line field. |

## Accessibility

- **Read as:** A text input; a multiline input with `multiline`, or a password input. It is marked invalid with `is_invalid`. The password toggle is a button, pressed while the password shows.
- **Keyboard:** A Tab stop, and the password toggle is the next one. Escape gives up focus.
- **Name:** `aria_label`, or the label of a `field` around it. The toggle takes `password_toggle_aria_label`.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
