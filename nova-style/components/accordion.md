# Accordion

Reveal supporting content in independently collapsible sections.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    let items = [
        ("Is it accessible?", "Yes. The header is a button and Enter or Space toggles it."),
        ("Is it styled?", "It comes with quiet defaults that match the other components."),
        ("Is it animated?", "Yes. It opens and closes smoothly."),
    ];
    // One item open at a time: the caller owns which one.
    with_state(ui, Some(0), |ui, open_item: &mut Option<usize>| {
        for (index, (title, body)) in items.into_iter().enumerate() {
            let mut open = *open_item == Some(index);
            accordion::render(
                ui,
                ui.scope_id().with(index),
                title,
                Some(&mut open),
                |ui| {
                    ui.label(body);
                    // The body has no padding of its own, so leave room above the line.
                    ui.add_space(8.0);
                },
                accordion::Style::new(theme),
                Default::default(),
            );
            if open {
                *open_item = Some(index);
            } else if *open_item == Some(index) {
                *open_item = None;
            }
            separator::render(ui, 1.0);
        }
    });
}
```

## Independent sections

Each section opens and closes on its own, so several can be open at once.

```rust
pub fn independent(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    // Without `open`, egui remembers each item's state by its ID.
    accordion::render(
        ui,
        ui.scope_id().with("shipping"),
        "Shipping",
        None,
        |ui| {
            ui.label("We ship to most countries within five working days.");
            ui.add_space(8.0);
        },
        accordion::Style::new(theme).show_body_guide(true),
        accordion::Options::default()
            .default_open(true)
            .description("Times and costs"),
    );
    separator::render(ui, 1.0);
    accordion::render(
        ui,
        ui.scope_id().with("returns"),
        "Returns",
        None,
        |ui| {
            ui.label("Not available for this order.");
            ui.add_space(8.0);
        },
        accordion::Style::new(theme),
        accordion::Options::default().disabled(true),
    );
}
```

## API

```rust
pub fn render<R>(
    ui: &mut Ui,
    id: Id,
    title: impl Into<WidgetText>,
    open: Option<&mut bool>,
    body: impl FnOnce(&mut Ui) -> R,
    style: Style,
    options: Options<'_>,
) -> egui::CollapsingResponse<R>
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id` | `Id` | Keeps whether it is open between frames. |
| `title` | `impl Into<WidgetText>` | The header's text. |
| `open` | `Option<&mut bool>` | The open state the caller keeps; `None` lets the accordion keep it. |
| `body` | `impl FnOnce(&mut Ui) -> R` | Draws the body while it is open. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn accordion(ui: &mut Ui, theme: &Theme, open: &mut bool) {
    accordion::render(
        ui,
        ui.scope_id().with("faq"),
        "Is it accessible?",
        Some(open),
        |ui| ui.label("Yes. Enter or Space toggles it."),
        accordion::Style::new(theme),
        accordion::Options::default(),
    );
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `background` | `Color32` | Header background. |
| `hover_background` | `Color32` | Header background under the pointer. |
| `foreground` | `Color32` | Title and chevron color. |
| `stroke` | `Stroke` | Border. |
| `corner_radius` | `egui::CornerRadius` | Corner rounding. |
| `header_padding_y` | `i8` | Space above and below the title. |
| `body_indent` | `i8` | Left indent of the body when the guide is shown. |
| `show_body_guide` | `bool` | Draws a vertical line beside the open body. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `description` | `Option<&'a str>` | `None` | Second line of text under the title. |
| `default_open` | `bool` | `false` | Whether an item without `open` starts open. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |

## Accessibility

- **Read as:** Each header is a disclosure button that says whether its body is open, like `aria-expanded`.
- **Keyboard:** Tab reaches each header; Space or Enter opens or closes it.
- **Name:** The header's title.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
