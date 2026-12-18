# Text

Typography with theme-aware colors, weights, underline and strikethrough, clickable text, and managed fonts.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    text::render(ui, "The quick brown fox", text::Style::new_heading(theme), Default::default());
    text::render(
        ui,
        "Jumps over the lazy dog. Text wraps to the width it is given.",
        text::Style::new(theme),
        Default::default(),
    );
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    text::render(ui, "Last updated two days ago", muted, Default::default());
}
```

## Sizes

Sizes come from the theme, from `xs` to `xl`.

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    for (size, weight) in [
        (theme.text_size.xl, FontWeight::Bold),
        (theme.text_size.lg, FontWeight::Medium),
        (theme.text_size.md, FontWeight::Regular),
        (theme.text_size.sm, FontWeight::Regular),
        (theme.text_size.xs, FontWeight::Regular),
    ] {
        let style = text::Style::new(theme).size(size).font_weight(weight);
        text::render(ui, &format!("{size}pt text"), style, Default::default());
    }
}
```

## API

```rust
pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `text` | `&str` | The text. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn text(ui: &mut Ui, theme: &Theme) {
    text::render(
        ui,
        "Hello",
        text::Style::new(theme),
        text::Options::default(),
    );
}
```

## Style

Presets: `new` `new_heading`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `truncate` | `bool` | Keeps it on one line and ends it with an ellipsis. |
| `color` | `Color32` | Text color. |
| `size` | `f32` | Text size. |
| `font_family` | `String` | Font family registered with `FontManager`. |
| `font_weight` | `FontWeight` | Weight of the text. |
| `underline` | `Stroke` | Line under the text. |
| `strikethrough` | `Stroke` | Line through the text. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `selectable` | `bool` | `true` | Can be selected and copied. |
| `sense` | `Sense` | `Sense::hover()` | Input it reacts to; a click makes it focusable. |

## Accessibility

- **Read as:** Text, read as it is.
- **Keyboard:** Takes no focus.
- **Name:** Its own text.


