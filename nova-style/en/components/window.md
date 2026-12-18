# Window

A floating panel that people can move, with a header and a close button.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Open window", button::Style::new_outline_md(theme), Default::default()).clicked() {
            *open = true;
        }
        if *open {
            let id = ui.scope_id().with("window");
            window::render(
                ui.ctx(),
                id,
                Some(open),
                |ui, _| {
                    ui.label("Inspector");
                },
                |ui, _| {
                    // The body has no padding of its own, so give it some.
                    egui::Frame::NONE
                        .inner_margin(egui::Margin {
                            left: 12,
                            right: 12,
                            top: 4,
                            bottom: 12,
                        })
                        .show(ui, |ui| {
                            ui.label("Drag the header to move the window.");
                        });
                },
                window::Style::new(theme),
                window::Options {
                    init_pos: ui.min_rect().left_top() + egui::vec2(0.0, 48.0),
                    ..Default::default()
                },
            );
        }
    });
}
```

## API

```rust
pub fn render(
    ctx: &Context,
    id: egui::Id,
    mut open: Option<&mut bool>,
    title: impl FnOnce(&mut Ui, &mut WindowState),
    content: impl FnOnce(&mut Ui, &mut WindowState),
    style: Style,
    options: Options<'_>,
)
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ctx` | `&Context` | The `egui::Context`; it draws in its own layer. |
| `id` | `egui::Id` | Keeps its position and size between frames. |
| `open` | `Option<&mut bool>` | Whether it is open; the close button sets it to `false`. `None` has no close button. |
| `title` | `impl FnOnce(&mut Ui, &mut WindowState)` | Draws the header's title. |
| `content` | `impl FnOnce(&mut Ui, &mut WindowState)` | Draws the body. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn window(ctx: &egui::Context, theme: &Theme, open: &mut bool) {
    window::render(
        ctx,
        egui::Id::unique("inspector"),
        Some(open),
        |ui, _| {
            ui.label("Inspector");
        },
        |ui, _| {
            ui.label("Window content");
        },
        window::Style::new(theme),
        window::Options::default(),
    );
}
```

### `WindowState`

| Field | Type | Description |
| --- | --- | --- |
| `pos` | `egui::Pos2` | Where it is. |
| `is_collapsed` | `bool` | Whether it is collapsed. |
| `is_open` | `bool` | Whether it is open. |
| `min_size` | `egui::Vec2` | Smallest size it can be resized to. |
| `header_title_width` | `f32` | Width of the title. |

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `frame` | `egui::Frame` | Fill, border, margins and shadow. |
| `header_frame` | `egui::Frame` | The header's frame. |
| `min_width` | `Option<f32>` | Smallest width it can be resized to; `None` is the header's width. |
| `min_height` | `Option<f32>` | Smallest height it can be resized to; `None` is the header's and content's. |
| `width` | `Option<f32>` | Fixed width, not resizable; `None` can be resized. |
| `height` | `Option<f32>` | Fixed height, not resizable; `None` can be resized. |
| `header_height` | `f32` | Height of the header. |
| `close_button_style` | `icon_button::Style` | Style of the close button. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `init_pos` | `egui::Pos2` | `pos2(150.0, 150.0)` | Where it first shows. |
| `collapsible` | `bool` | `true` | Whether it can be collapsed. |
| `close_aria_label` | `&'a str` | `"Close"` | Screen reader name of the close button. |
| `collapse_aria_label` | `&'a str` | `"Collapse"` | Screen reader name of the collapse button. |

## Accessibility

- **Read as:** Its header holds a collapse toggle, a disclosure button marked open or closed, and a close button.
- **Keyboard:** Each header button is a Tab stop; Space or Enter presses it.
- **Name:** The toggle takes `collapse_aria_label` and the close button `close_aria_label`; the title is content you draw.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
