# Switch

A direct control for a setting that is either on or off.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, true, |ui, on: &mut bool| {
        field::render(
            ui,
            "Airplane mode",
            |ui| switch::render(ui, on, switch::Style::new(theme), Default::default()),
            field::Style::new(theme),
        );
    });
}
```

## Sizes and colors

Three sizes, any color scale, and a disabled state.

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 22.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for style in [
            switch::Style::new_sm(theme),
            switch::Style::new_md(theme),
            switch::Style::new_lg(theme),
            switch::Style::new_md_color(theme, theme.colors.green),
        ] {
            with_state(ui, true, |ui, on: &mut bool| {
                switch::render(ui, on, style, switch::Options::default().aria_label("Wi-Fi"));
            });
        }
        let mut off = false;
        let disabled = switch::Options::default().disabled(true).aria_label("Disabled");
        switch::render(ui, &mut off, switch::Style::new(theme), disabled);
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, on: &mut bool, style: Style, options: Options<'_>) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `on` | `&mut bool` | The value, flipped when clicked. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn switch(ui: &mut Ui, theme: &Theme, dark_mode: &mut bool) {
    let options = switch::Options::default().aria_label("Dark mode");
    switch::render(ui, dark_mode, switch::Style::new_md(theme), options);
}
```

## Style

Presets: `new` `new_sm` `new_md` `new_lg`. Every field is public, so a preset can be changed before it is passed in. Most also come with a `_color` suffix, such as `new_sm_color`, to take a color scale from the theme.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `height` | `f32` | Height of the track. |
| `width` | `f32` | Width of the track. |
| `on_bg` | `Color32` | Track color while on. |
| `off_bg` | `Color32` | Track color while off. |
| `knob_color` | `Color32` | Color of the knob. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |

## Accessibility

- **Read as:** A switch, on or off.
- **Keyboard:** A Tab stop; Space toggles it. Enter does not, so it stays free for submitting a form.
- **Name:** `aria_label`, or the label of a `field` around it.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
