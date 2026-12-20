# Progress

Display determinate or indeterminate task progress.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    ui.spacing_mut().item_spacing.y = 16.0;
    for value in [0.25, 0.6, 1.0] {
        ui.add(Progress::new(Some(value)));
    }
}
```

## Indeterminate

Pass `None` when the total is unknown.

```rust
pub fn indeterminate(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    // `None` when the total is unknown.
    ui.add(Progress::new(None).aria_label("Loading"));
}
```

## API

### `Progress`

```rust
impl Progress {
    pub fn new(value: Option<f32>) -> Self
    pub fn style(mut self, style: ProgressStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | From `0.0` to `1.0`; `None` animates an unknown amount. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |

A minimal example:

```rust
pub fn progress(ui: &mut Ui) {
    ui.add(Progress::new(Some(0.4)).aria_label("Upload"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `ProgressStyle`

```rust
impl ProgressStyle {
    pub fn builder() -> ProgressStyleBuilder
}

impl ProgressStyleBuilder {
    pub fn build(self, ui: &Ui) -> ProgressStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's bar, as thin as a slider's track. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `width` | `f32` | Width; capped by the space available. |
| `height` | `f32` | Thickness. |
| `track_fill` | `Color32` | Color of the empty track. |
| `fill` | `Color32` | Color of the filled part. |

## Accessibility

- **Read as:** A progress indicator whose value is the percent done; it has no value while indeterminate.
- **Keyboard:** Takes no focus.
- **Name:** `aria_label`.


