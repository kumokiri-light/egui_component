# Tooltip

Helpful context, revealed when it is needed.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let response = button::render(ui, "Hover", button::Style::new_outline_md(theme), Default::default());
    tooltip::render(
        &response,
        |ui| {
            text::render(ui, "Add to library", text::Style::new(theme), Default::default());
        },
        &tooltip::Style::new(theme),
        Default::default(),
    );
}
```

## API

```rust
pub fn render(target: &Response, content: impl FnOnce(&mut Ui), style: &Style, options: Options)
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `target` | `&Response` | The response it is shown for. |
| `content` | `impl FnOnce(&mut Ui)` | Draws the tooltip's content. |
| `style` | `&Style` | How it looks; start from a preset. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn tooltip(ui: &mut Ui, theme: &Theme) {
    let response = button::render(
        ui,
        "Hover",
        button::Style::new_outline_md(theme),
        Default::default(),
    );
    tooltip::render(
        &response,
        |ui| {
            ui.label("Add to library");
        },
        &tooltip::Style::new(theme),
        Default::default(),
    );
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | When the popup closes. |

## Accessibility

- **Read as:** A popup with no role of its own; it is not tied to its target as a description.
- **Keyboard:** It shows while its target has keyboard focus as well as on hover. Escape hides it until focus or the pointer leaves.
- **Name:** None. Give a target that shows only an icon its own name.


