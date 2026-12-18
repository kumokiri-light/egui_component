# Card

A quiet surface for grouping related content and controls.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    card::render(
        ui,
        |ui| {
            ui.set_width(320.0);
            let title = text::Style::new(theme)
                .size(theme.text_size.lg)
                .font_weight(FontWeight::Medium);
            text::render(ui, "Create a project", title, Default::default());
            let muted = text::Style::new(theme).color(theme.colors.gray.l6);
            text::render(ui, "Deploy a new project in one click.", muted, Default::default());
            ui.add_space(12.0);
            let vertical = field::Style::new(theme).direction(field::FieldDirection::Vertical);
            with_state(ui, String::new(), |ui, name: &mut String| {
                field::render(
                    ui,
                    "Name",
                    |ui| {
                        let style = text_edit::Style::new_outline_md(theme).width(Some(ui.available_width()));
                        let options = text_edit::Options::default().placeholder("My project");
                        text_edit::render(ui, name, style, options)
                    },
                    vertical,
                );
            });
            ui.add_space(12.0);
            ui.horizontal(|ui| {
                button::render(ui, "Cancel", button::Style::new_outline_md(theme), Default::default());
                button::render(ui, "Deploy", button::Style::new_solid_md(theme), Default::default());
            });
        },
        card::Style::new_md(theme),
    );
}
```

## Sizes

`sm`, `md` and `lg` change the padding and the corner radius.

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal_top(|ui| {
        for (label, style) in [
            ("Small", card::Style::new_sm(theme)),
            ("Medium", card::Style::new_md(theme)),
            ("Large", card::Style::new_lg(theme)),
        ] {
            card::render(ui, |ui| ui.label(label), style);
        }
    });
}
```

## API

```rust
pub fn render<R>(
    ui: &mut Ui,
    renderer: impl FnOnce(&mut Ui) -> R,
    style: Style,
) -> egui::InnerResponse<R>
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `renderer` | `impl FnOnce(&mut Ui) -> R` | Draws the card's content. |
| `style` | `Style` | How it looks; start from a preset. |

A minimal example:

```rust
pub fn card(ui: &mut Ui, theme: &Theme) {
    card::render(
        ui,
        |ui| ui.label("Inside a card"),
        card::Style::new(theme, CardSize::Md),
    );
}
```

## Style

Presets: `new` `new_sm` `new_md` `new_lg`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `frame` | `egui::Frame` | The card's frame: padding, fill, border and rounding. |

## Accessibility

- **Read as:** No role of its own; its contents are read as they are.
- **Keyboard:** Takes no focus.
- **Name:** None; put a heading inside when it needs one.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
