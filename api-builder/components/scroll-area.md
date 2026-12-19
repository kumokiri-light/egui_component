# Scroll Area

Give overflowing content its own carefully styled viewport.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(220.0);
    let heading = TextStyle {
        size: egui_component::theme::current(ui).text_size.md,
        ..TextStyle::from_theme(ui, TextVariant::Body)
    };
    let framed = ScrollAreaStyle::from_theme(ui, true);
    ScrollArea::vertical()
        .id_salt("tags")
        .style(framed)
        .max_height(240.0)
        .show(ui, |ui| {
            ui.set_width(ui.available_width());
            ui.add(Text::new("Tags").style(heading));
            ui.add_space(8.0);
            for index in (1..=40).rev() {
                ui.label(format!("v1.2.0-beta.{index}"));
                ui.add(Separator::new());
            }
        });
}
```

## API

### `ScrollArea`

```rust
impl ScrollArea {
    pub fn vertical() -> Self
    pub fn horizontal() -> Self
    pub fn both() -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: ScrollAreaStyle) -> Self
    pub fn max_height(mut self, height: f32) -> Self
    pub fn min_height(mut self, height: f32) -> Self
    pub fn auto_shrink(mut self, axes: [bool; 2]) -> Self
    pub fn scroll_offset(mut self, offset: egui::Vec2) -> Self
    pub fn stick_to_bottom(mut self, stick: bool) -> Self
    pub fn global_style(mut self, global_style: bool) -> Self
    pub fn id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| Method | Description |
| --- | --- |
| `vertical` | An area that scrolls up and down. |
| `horizontal` | An area that scrolls left and right. |
| `both` | An area that scrolls both ways. |
| `id_salt` | Tells scroll areas in the same `Ui` apart and keeps the scroll position. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `max_height` | Grows at most to this height; the space left by default. |
| `min_height` | Smallest height. |
| `auto_shrink` | Whether each axis shrinks to fit small content. |
| `scroll_offset` | Scrolls to this offset this frame. |
| `stick_to_bottom` | Stays at the bottom as content grows, until the user scrolls up. |
| `global_style` | Leaves the scrollbar style to the context, as `mutate_style` sets it. |
| `id` | The id of the response of the area with this `id_salt` in the `Ui`, for `scroll_to_bottom`. |
| `show` | Draws the content; the response covers the whole area, frame included. |

### Functions

```rust
pub fn scroll_to_bottom(ctx: &Context, id: Id)

pub fn mutate_style(ctx: &Context)
```

| Function | Description |
| --- | --- |
| `scroll_to_bottom` | Scrolls the area with this id to the bottom on the next frames. |
| `mutate_style` | Applies this crate's scrollbar style to the whole context. |

A minimal example:

```rust
pub fn scroll_area(ui: &mut Ui) {
    ScrollArea::vertical()
        .id_salt("log")
        .max_height(200.0)
        .show(ui, |ui| {
            for line in 1..=100 {
                ui.label(format!("Line {line}"));
            }
        });
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `ScrollAreaStyle`

```rust
impl ScrollAreaStyle {
    pub fn from_theme(ui: &Ui, framed: bool) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | A plain viewport, or one inside the theme's card frame when `framed`. |

| Field | Type | Description |
| --- | --- | --- |
| `outer_frame` | `Frame` | Border and background around the area. |
| `inner_frame` | `Frame` | Margin around the content, inside the scrolling. |

## Accessibility

- **Read as:** No role of its own; its contents are read as they are.
- **Keyboard:** Takes no focus itself; moving focus to a control inside scrolls it into view.
- **Name:** None.


