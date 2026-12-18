# Virtual List

Draw only the rows near the view, for lists of thousands.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    scroll_area::render(
        ui,
        "rows",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            ui.set_width(ui.available_width());
            // Only the rows in view are laid out.
            virtual_list::render(ui, "rows", virtual_list::Options::default(), 1..=10_000, |i| *i, |ui, i| {
                ui.label(format!("Row {i}"));
            });
        },
        scroll_area::Style::new_with_frame(theme).min_height(240.0).max_height(240.0),
        Default::default(),
    );
}
```

## API

```rust
pub fn render<T, K: egui::AsIdSalt>(
    ui: &mut Ui,
    id_salt: impl egui::AsIdSalt,
    options: Options,
    rows: impl IntoIterator<Item = T>,
    key: impl Fn(&T) -> K,
    mut row: impl FnMut(&mut Ui, T),
) -> egui::Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id_salt` | `impl egui::AsIdSalt` | Keeps the measured rows between frames. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |
| `rows` | `impl IntoIterator<Item = T>` | The rows. |
| `key` | `impl Fn(&T) -> K` | Tells rows apart, so a row keeps its measured height as others move. |
| `row` | `impl FnMut(&mut Ui, T)` | Draws one row. |

A minimal example:

```rust
pub fn virtual_list(ui: &mut Ui) {
    let options = virtual_list::Options::default();
    virtual_list::render(
        ui,
        "rows",
        options,
        1..=10_000,
        |i| *i,
        |ui, i| {
            ui.label(format!("Row {i}"));
        },
    );
}
```

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `overscan` | `f32` | `120.0` | How far past each edge of the view rows are still drawn. |
| `estimated_height` | `f32` | `24.0` | Height of a row before it is measured. |
| `anchor` | `bool` | `true` | Keeps what is in view still when rows above it change height. |

## Accessibility

- **Read as:** No role of its own. Only the rows drawn near the view exist, so a screen reader reaches only those.
- **Keyboard:** Takes no focus itself.
- **Name:** None.


