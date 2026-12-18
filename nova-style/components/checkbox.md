# Checkbox

Select one or more options, with a mixed state for partial selection.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, true, |ui, accepted: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Accept terms and conditions");
        checkbox::render(ui, accepted, style, options);
    });
    with_state(ui, false, |ui, notify: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Email me about updates");
        checkbox::render(ui, notify, style, options);
    });
    let mut off = false;
    let disabled = checkbox::Options::default().label("Disabled").disabled(true);
    checkbox::render(ui, &mut off, checkbox::Style::new_md(theme), disabled);
}
```

## Select all

The parent shows a mixed state when only some children are checked.

```rust
pub fn select_all(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, [true, false, true], |ui, items: &mut [bool; 3]| {
        let checked = items.iter().filter(|c| **c).count();
        let mut all = checked == items.len();
        // A dash while only some are checked.
        let options = checkbox::Options::default()
            .label("All files")
            .indeterminate(checked > 0 && !all);
        if checkbox::render(ui, &mut all, checkbox::Style::new_md(theme), options).changed()
        {
            *items = [all; 3];
        }
        ui.indent("files", |ui| {
            for (item, name) in items.iter_mut().zip(["notes.md", "draft.pdf", "photo.png"]) {
                let options = checkbox::Options::default().label(name);
                checkbox::render(ui, item, checkbox::Style::new_md(theme), options);
            }
        });
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, checked: &mut bool, style: Style, options: Options<'_>) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `checked` | `&mut bool` | The value, flipped when clicked. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn checkbox(ui: &mut Ui, theme: &Theme, agreed: &mut bool) {
    let options = checkbox::Options::default().label("I agree to the terms");
    checkbox::render(ui, agreed, checkbox::Style::new_md(theme), options);
}
```

## Style

Presets: `new` `new_sm` `new_md` `new_lg`. Every field is public, so a preset can be changed before it is passed in. Most also come with a `_color` suffix, such as `new_sm_color`, to take a color scale from the theme.

| Field | Type | Description |
| --- | --- | --- |
| `box_size` | `f32` | Size of the box. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `checked_bg` | `Color32` | Box color while checked. |
| `border_color` | `Color32` | Box border while unchecked. |
| `check_color` | `Color32` | Color of the check mark. |
| `label_style` | `text::Style` | Style of the label text. |
| `gap` | `f32` | Space between the box and the label. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `indeterminate` | `bool` | `false` | Shows a dash for a partly checked group; a click checks it. |
| `label` | `Option<&'a str>` | `None` | Text beside the box; clicking it toggles the box too. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |

## Accessibility

- **Read as:** A checkbox, checked or not.
- **Keyboard:** A Tab stop; Space toggles it. Enter does not, so it stays free for submitting a form.
- **Name:** Its `label`, or `aria_label` in its place. Clicking the label toggles it too.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
