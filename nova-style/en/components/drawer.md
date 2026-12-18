# Drawer

Animated side panels with a scrollable body and fixed actions.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Open filters", button::Style::new_outline_md(theme), Default::default())
            .clicked()
        {
            *open = true;
        }
        let response = drawer::render(
            ui.ctx(),
            ui.scope_id().with("drawer"),
            *open,
            |slots| {
                slots.header(|ui| {
                    modal::render_header(ui, theme, "Filters", Default::default());
                });
                slots.body(|ui| {
                    for index in 1..=30 {
                        ui.label(format!("Filter {index}"));
                    }
                });
                slots.footer(|ui| {
                    ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                        if button::render(ui, "Apply", button::Style::new_solid_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                        if button::render(ui, "Reset", button::Style::new_outline_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                    });
                });
            },
            drawer::Style::new(theme),
            Default::default(),
        );
        if response.should_close() {
            *open = false;
        }
    });
}
```

## API

```rust
pub fn render<'a, R>(
    ctx: &Context,
    id: impl std::hash::Hash + std::fmt::Debug,
    open: bool,
    renderer: impl FnOnce(&mut Slots<'a>) -> R,
    style: Style,
    options: Options<'_>,
) -> DrawerResponse<R>
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ctx` | `&Context` | The `egui::Context`; it draws in its own layer. |
| `id` | `impl std::hash::Hash + std::fmt::Debug` | Keeps its focus and animation between frames. |
| `open` | `bool` | Whether it is shown; set it to `false` when `should_close()`. |
| `renderer` | `impl FnOnce(&mut Slots<'a>) -> R` | Fills the header, body and footer through `Slots`. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn drawer(ui: &mut Ui, theme: &Theme, open: &mut bool) {
    let response = drawer::render(
        ui.ctx(),
        "filters",
        *open,
        |slots| {
            slots.header(|ui| {
                modal::render_header(ui, theme, "Filters", Default::default());
            });
            slots.body(|ui| {
                ui.label("Drawer content");
            });
        },
        drawer::Style::new(theme),
        drawer::Options::default(),
    );
    if response.should_close() {
        *open = false;
    }
}
```

### `DrawerResponse`

| Field | Type | Description |
| --- | --- | --- |
| `inner` | `Option<R>` | What the content closure returned, while it is drawn. |
| `response` | `Option<egui::Response>` | The `Response` of the panel, while it is drawn. |

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `frame` | `egui::Frame` | Fill, border, margins and shadow. |
| `side` | `Side` | The edge it slides in from. |
| `width` | `f32` | Width of the panel. |
| `backdrop_color` | `egui::Color32` | Color laid over the page behind it. |
| `animation_duration` | `f32` | Seconds the slide takes; `0.0` turns it off. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |
| `close_on_escape` | `bool` | `true` | Escape asks it to close. |
| `close_on_backdrop` | `bool` | `true` | A click on the backdrop asks it to close. |

## Accessibility

- **Read as:** A modal dialog that slides in from a side.
- **Keyboard:** Focus moves inside when it opens, Tab and Shift+Tab stay inside, and focus goes back to the control that opened it when it closes. Escape asks it to close unless `close_on_escape` is off.
- **Name:** The title of `modal::render_header` when the header uses it; otherwise `aria_label`.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
