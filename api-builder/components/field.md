# Field

Bring labels, controls, and validation into a consistent layout.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    let vertical = FieldStyle {
        direction: FieldDirection::Vertical,
        ..FieldStyle::from_theme(ui)
    };
    with_state(ui, String::new(), |ui, email: &mut String| {
        Field::new("Email").style(vertical).show(ui, |ui| {
            let style = TextEditStyle {
                width: Some(ui.available_width()),
                ..TextEditStyle::from_theme(ui, TextEditVariant::Outline, None, TextEditSize::Md)
            };
            ui.add(TextEdit::singleline(email).style(style).placeholder("you@example.com"))
        });
    });
}
```

## Horizontal

Labels sit beside the control, which suits settings lists.

```rust
pub fn horizontal(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    // Clicking a label focuses its control, and toggles a switch.
    with_state(ui, true, |ui, on: &mut bool| {
        Field::new("Notifications").show(ui, |ui| ui.add(Switch::new(on)));
    });
    with_state(ui, String::from("Ada"), |ui, name: &mut String| {
        Field::new("Display name").show(ui, |ui| ui.add(TextEdit::singleline(name)));
    });
}
```

## API

### `Field`

```rust
impl Field {
    pub fn new(label: impl Into<String>) -> Self
    pub fn style(mut self, style: FieldStyle) -> Self
    pub fn show(self, ui: &mut Ui, add_control: impl FnOnce(&mut Ui) -> Response) -> InnerResponse<Response>
}
```

| Method | Description |
| --- | --- |
| `new` | A field with this label, which names the control for screen readers. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `show` | Draws the label and the control; the closure returns the control's `Response`. |

A minimal example:

```rust
pub fn field(ui: &mut Ui, name: &mut String) {
    Field::new("Name").show(ui, |ui| ui.add(TextEdit::singleline(name)));
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `FieldStyle`

```rust
impl FieldStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The theme's field: a label column beside the control. |

| Field | Type | Description |
| --- | --- | --- |
| `direction` | `FieldDirection` | Label on the left or above. |
| `label_width` | `f32` | Width of a label on the left. |
| `label_style` | `text::TextStyle` | Style of the label text. |
| `frame` | `Frame` | Fill, border, margins and shadow. |

## Accessibility

- **Read as:** No role of its own. It ties its label to the control, like `<label for>`.
- **Keyboard:** The label is not a Tab stop. Clicking it focuses the control, or toggles a checkbox or switch.
- **Name:** The label's text names the control inside.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
