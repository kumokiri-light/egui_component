# Avatar

A compact visual identity for people, teams, and accounts.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 40.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 12.0;
        // With no image, or until it loads, the avatar shows the name's initial.
        avatar::render(ui, "", "Ada Lovelace", avatar::Style::new_sm(theme), Default::default());
        avatar::render(ui, "", "Grace Hopper", avatar::Style::new_md(theme), Default::default());
        avatar::render(ui, "", "Katherine Johnson", avatar::Style::new_lg(theme), Default::default());
        let clickable = avatar::Options::default().sense(egui::Sense::click());
        let style = avatar::Style::new_lg(theme)
            .bg_color(theme.colors.primary.l1)
            .text_color(theme.colors.primary.l7);
        avatar::render(ui, "", "Margaret Hamilton", style, clickable);
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    url: impl Into<String>,
    name: impl Into<String>,
    style: Style,
    options: Options,
) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `url` | `impl Into<String>` | Image URI; loading it needs the matching `egui_extras` loader. |
| `name` | `impl Into<String>` | Read by screen readers; its first letter is drawn until the image loads. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn avatar(ui: &mut Ui, theme: &Theme) {
    let url = "https://example.com/ada.png";
    avatar::render(
        ui,
        url,
        "Ada Lovelace",
        avatar::Style::new_md(theme),
        avatar::Options::default(),
    );
}
```

## Style

Presets: `new` `new_sm` `new_md` `new_lg`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `size` | `f32` | Diameter. |
| `bg_color` | `Color32` | Background behind the letter. |
| `text_color` | `Color32` | Color of the letter. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `sense` | `Sense` | `Sense::hover()` | `Sense::click()` makes it a button that Tab reaches. |

## Accessibility

- **Read as:** An image, like `<img alt>`; a button when `sense` takes clicks.
- **Keyboard:** Takes focus only when `sense` is focusable; then Space or Enter clicks it.
- **Name:** The `name` argument, which also gives the initials.


