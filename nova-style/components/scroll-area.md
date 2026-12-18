# Scroll Area

Give overflowing content its own carefully styled viewport.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    scroll_area::render(
        ui,
        "tags",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            ui.set_width(ui.available_width());
            text::render(ui, "Tags", text::Style::new(theme).size(theme.text_size.md), Default::default());
            ui.add_space(8.0);
            for index in (1..=40).rev() {
                ui.label(format!("v1.2.0-beta.{index}"));
                separator::render(ui, 1.0);
            }
        },
        scroll_area::Style::new_with_frame(theme).max_height(240.0),
        Default::default(),
    );
}
```

## API

```rust
pub fn scroll_to_bottom(ctx: &Context, id: Id)

pub fn render(
    ui: &mut Ui,
    id_salt: impl egui::AsIdSalt,
    scroll_axes: ScrollAxes,
    renderer: impl FnOnce(&mut Ui),
    style: Style,
    options: Options,
) -> Response

pub fn mutate_style(ctx: &Context)
```

| Function | Description |
| --- | --- |
| `scroll_to_bottom` | Scrolls the area with this id to the bottom on the next frames. |
| `render` | Draws the scrolled area. |
| `mutate_style` | Applies this crate's scrollbar style to the whole context. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id_salt` | `impl egui::AsIdSalt` | Keeps the scroll position between frames. |
| `scroll_axes` | `ScrollAxes` | Vertical, horizontal or both. |
| `renderer` | `impl FnOnce(&mut Ui)` | Draws the content. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn scroll_area(ui: &mut Ui, theme: &Theme) {
    scroll_area::render(
        ui,
        "log",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            for line in 1..=100 {
                ui.label(format!("Line {line}"));
            }
        },
        scroll_area::Style::new_with_frame(theme).max_height(200.0),
        scroll_area::Options::default(),
    );
}
```

## Style

Presets: `new` `new_with_frame`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `outer_frame` | `Frame` | Border and background around the area. |
| `inner_frame` | `Frame` | Margin around the content, inside the scrolling. |
| `max_height` | `Option<f32>` | Grows at most to this height; `None` is the space left. |
| `min_height` | `Option<f32>` | Smallest height. |
| `auto_shrink` | `[bool; 2]` | Whether each axis shrinks to fit small content. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scroll_offset` | `Option<egui::Vec2>` | `None` | Scrolls to this offset. |
| `stick_to_bottom` | `bool` | `false` | Stays at the bottom as content grows, until the user scrolls up. |
| `global_style` | `bool` | `false` | Leaves the scrollbar style to the context, as `mutate_style` sets it. |

## Accessibility

- **Read as:** No role of its own; its contents are read as they are.
- **Keyboard:** Takes no focus itself; moving focus to a control inside scrolls it into view.
- **Name:** None.


