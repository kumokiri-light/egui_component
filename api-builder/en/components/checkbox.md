# Checkbox

Select one or more options, with a mixed state for partial selection.

```rust
pub fn preview(ui: &mut egui::Ui) {
    with_state(ui, true, |ui, accepted: &mut bool| {
        ui.add(Checkbox::new(accepted, "Accept terms and conditions"));
    });
    with_state(ui, false, |ui, notify: &mut bool| {
        ui.add(Checkbox::new(notify, "Email me about updates"));
    });
    let mut off = false;
    ui.add_enabled(false, Checkbox::new(&mut off, "Disabled"));
}
```

## Select all

The parent shows a mixed state when only some children are checked.

```rust
pub fn select_all(ui: &mut egui::Ui) {
    with_state(ui, [true, false, true], |ui, items: &mut [bool; 3]| {
        let checked = items.iter().filter(|c| **c).count();
        let mut all = checked == items.len();
        // A dash while only some are checked.
        let some = checked > 0 && !all;
        let parent = Checkbox::new(&mut all, "All files").indeterminate(some);
        if ui.add(parent).changed() {
            *items = [all; 3];
        }
        ui.indent("files", |ui| {
            for (item, name) in items.iter_mut().zip(["notes.md", "draft.pdf", "photo.png"]) {
                ui.add(Checkbox::new(item, name));
            }
        });
    });
}
```

## API

### `Checkbox`

```rust
impl<'a> Checkbox<'a> {
    pub fn new(checked: &'a mut bool, label: impl Into<String>) -> Self
    pub fn without_text(checked: &'a mut bool) -> Self
    pub fn style(mut self, style: CheckboxStyle) -> Self
    pub fn indeterminate(mut self, indeterminate: bool) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A checkbox with a label beside it; a click flips the `bool`, also on the label. |
| `without_text` | Only the box, with no label. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `indeterminate` | Shows a dash for a partly checked group; a click checks it. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |

A minimal example:

```rust
pub fn checkbox(ui: &mut Ui, agreed: &mut bool) {
    ui.add(Checkbox::new(agreed, "I agree to the terms"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `CheckboxStyle`

```rust
impl CheckboxStyle {
    pub fn builder() -> CheckboxStyleBuilder
}

impl CheckboxStyleBuilder {
    pub fn size(mut self, size: CheckboxSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn build(self, ui: &Ui) -> CheckboxStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's checkbox at a size, filled with a color when checked; the primary color by default. |
| `size` | Which size; `Md` unless set. |
| `color` | A color scale from the theme, such as `colors.red`, or `None` for the default. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `icon_width` | `f32` | Size of the box. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `checked_fill` | `Color32` | Box color while checked. |
| `stroke` | `Stroke` | Box border while unchecked. |
| `check_color` | `Color32` | Color of the check mark. |
| `label_style` | `text::TextStyle` | Style of the label text. |
| `icon_spacing` | `f32` | Space between the box and the label. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** A checkbox, checked or not.
- **Keyboard:** A Tab stop; Space toggles it. Enter does not, so it stays free for submitting a form.
- **Name:** Its label, or `aria_label` in its place. Clicking the label toggles it too.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
