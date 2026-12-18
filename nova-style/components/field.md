# Field

Bring labels, controls, and validation into a consistent layout.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        field::render(
            ui,
            "Email",
            |ui| {
                let style = text_edit::Style::new_outline_md(theme).width(Some(ui.available_width()));
                let options = text_edit::Options::default().placeholder("you@example.com");
                text_edit::render(ui, email, style, options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
}
```

## Horizontal

Labels sit beside the control, which suits settings lists.

```rust
pub fn horizontal(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    // Clicking a label focuses its control, and toggles a switch.
    with_state(ui, true, |ui, on: &mut bool| {
        field::render(
            ui,
            "Notifications",
            |ui| switch::render(ui, on, switch::Style::new(theme), Default::default()),
            field::Style::new(theme),
        );
    });
    with_state(ui, String::from("Ada"), |ui, name: &mut String| {
        field::render(
            ui,
            "Display name",
            |ui| text_edit::render(ui, name, text_edit::Style::new_outline_md(theme), Default::default()),
            field::Style::new(theme),
        );
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    label: &str,
    input_content: impl FnOnce(&mut Ui) -> Response,
    style: Style,
) -> InnerResponse<Response>
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `label` | `&str` | The label; it names the control for screen readers. |
| `input_content` | `impl FnOnce(&mut Ui) -> Response` | Draws the control and returns its `Response`. |
| `style` | `Style` | How it looks; start from a preset. |

A minimal example:

```rust
pub fn field(ui: &mut Ui, theme: &Theme, name: &mut String) {
    field::render(
        ui,
        "Name",
        |ui| {
            text_edit::render(
                ui,
                name,
                text_edit::Style::new_outline_md(theme),
                Default::default(),
            )
        },
        field::Style::new(theme),
    );
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `direction` | `FieldDirection` | Label on the left or above. |
| `label_width` | `f32` | Width of a label on the left. |
| `label_style` | `text::Style` | Style of the label text. |
| `frame` | `Frame` | Fill, border, margins and shadow. |

## Accessibility

- **Read as:** No role of its own. It ties its label to the control, like `<label for>`.
- **Keyboard:** The label is not a Tab stop. Clicking it focuses the control, or toggles a checkbox or switch.
- **Name:** The label's text names the control inside.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
