# Progress

Display determinate or indeterminate task progress.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.spacing_mut().item_spacing.y = 16.0;
    for value in [0.25, 0.6, 1.0] {
        progress::render(ui, Some(value), progress::Style::new(theme), Default::default());
    }
}
```

## Indeterminate

Pass `None` when the total is unknown.

```rust
pub fn indeterminate(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    // `None` when the total is unknown.
    let options = progress::Options::default().aria_label("Loading");
    progress::render(ui, None, progress::Style::new(theme), options);
}
```

## API

```rust
pub fn render(ui: &mut Ui, value: Option<f32>, style: Style, options: Options<'_>) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `value` | `Option<f32>` | From `0.0` to `1.0`; `None` animates an unknown amount. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn progress(ui: &mut Ui, theme: &Theme) {
    let options = progress::Options::default().aria_label("Upload");
    progress::render(ui, Some(0.4), progress::Style::new(theme), options);
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `width` | `f32` | Width; capped by the space available. |
| `height` | `f32` | Thickness. |
| `track_color` | `Color32` | Color of the empty track. |
| `fill_color` | `Color32` | Color of the filled part. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |

## Accessibility

- **Read as:** A progress indicator whose value is the percent done; it has no value while indeterminate.
- **Keyboard:** Takes no focus.
- **Name:** `aria_label`.


