# Virtual List

Draw only the rows near the view, for lists of thousands.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    ScrollArea::vertical()
        .id_salt("rows")
        .style(ScrollAreaStyle::builder().framed(true).build(ui))
        .min_height(240.0)
        .max_height(240.0)
        .show(ui, |ui| {
            ui.set_width(ui.available_width());
            // Only the rows in view are laid out.
            VirtualList::new("rows").show(ui, 1..=10_000, |i| *i, |ui, i| {
                ui.label(format!("Row {i}"));
            });
        });
}
```

## API

### `VirtualList`

```rust
impl VirtualList {
    pub fn new(id_salt: impl egui::AsIdSalt) -> Self
    pub fn overscan(mut self, overscan: f32) -> Self
    pub fn estimated_height(mut self, height: f32) -> Self
    pub fn anchor(mut self, anchor: bool) -> Self
    pub fn show<T, K: egui::AsIdSalt>(self, ui: &mut Ui, rows: impl IntoIterator<Item = T>, key: impl Fn(&T) -> K, mut row: impl FnMut(&mut Ui, T)) -> egui::Response
}
```

| Method | Description |
| --- | --- |
| `new` | A list; `id_salt` keeps its measured rows between frames. |
| `overscan` | How far past each edge of the view rows are still drawn. |
| `estimated_height` | Height of a row before it is measured. |
| `anchor` | Keeps what is in view still when rows above it change height. |
| `show` | Draws the rows near the view. The key tells rows apart, so a row keeps its measured height and state as others move. |

A minimal example:

```rust
pub fn virtual_list(ui: &mut Ui) {
    VirtualList::new("rows").show(
        ui,
        1..=10_000,
        |i| *i,
        |ui, i| {
            ui.label(format!("Row {i}"));
        },
    );
}
```

## Accessibility

- **Read as:** No role of its own. Only the rows drawn near the view exist, so a screen reader reaches only those.
- **Keyboard:** Takes no focus itself.
- **Name:** None.


