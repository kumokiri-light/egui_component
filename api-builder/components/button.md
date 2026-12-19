# Button

Starts an action. Four variants and four sizes, with disabled and loading states and an icon on either side.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        for (text, variant) in [
            ("Solid", ButtonVariant::Solid),
            ("Surface", ButtonVariant::Surface),
            ("Outline", ButtonVariant::Outline),
            ("Ghost", ButtonVariant::Ghost),
        ] {
            let style = ButtonStyle::from_theme(ui, variant, None, ButtonSize::Md);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## Sizes

Four sizes from `xs` to `lg`, with the same height as inputs and selects of that size.

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (text, size) in [
            ("Extra small", ButtonSize::Xs),
            ("Small", ButtonSize::Sm),
            ("Medium", ButtonSize::Md),
            ("Large", ButtonSize::Lg),
        ] {
            let style = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, size);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## With an icon

An icon can sit on either side of the text.

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
        ui.add(Button::new("New branch").style(outline).icon_left(lucide::GIT_BRANCH));
        ui.add(Button::new("Continue").icon_right(lucide::ARROW_RIGHT));
    });
}
```

## States

A disabled button is added with `ui.add_enabled(false, ..)`, and `.loading(true)` shows a spinner. Neither is part of the style, so one `ButtonStyle` serves every state.

```rust
pub fn states(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
        ui.add_enabled(false, Button::new("Disabled").style(outline));
        ui.add(Button::new("Saving").loading(true));
        // The spinner can go at the end instead, in place of the icon there.
        let sending = Button::new("Sending")
            .style(outline)
            .icon_right(lucide::ARROW_RIGHT)
            .loading(true)
            .spinner_side(Side::End);
        ui.add(sending);
    });
}
```

## Variants

`ButtonStyle::from_theme` takes a variant, a size and an optional color scale. The variants are neutral grays by default, and a scale from the theme, such as `colors.red`, colors them:

```rust
let solid = ButtonStyle::from_theme(ui, ButtonVariant::Solid, None, ButtonSize::Md);
let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
let red = theme::current(ui).colors.red;
let danger = ButtonStyle::from_theme(ui, ButtonVariant::Solid, Some(red), ButtonSize::Md);
```

> [!TIP]
> `ButtonStyle` is only the look: its `palette` holds the colors and its `metrics` the
> sizes. The text, icons, loading state and screen reader name are set on `Button`.

## API

### `Button`

```rust
impl<'a> Button<'a> {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: ButtonStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn content_align(mut self, align: Align) -> Self
    pub fn loading(mut self, loading: bool) -> Self
    pub fn spinner_side(mut self, side: Side) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A button with this text; an empty text makes an icon-only button. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `icon_left` | Icon before the text. |
| `icon_right` | Icon after the text. |
| `width` | Fixed width; text that does not fit ends in an ellipsis. Without it the button fits its content. |
| `content_align` | Where the icon and text sit when the button is wider than them. |
| `loading` | Shows a spinner in place of an icon; the button keeps focus but ignores clicks. |
| `spinner_side` | Which icon the loading spinner replaces; the one before the text by default. |
| `aria_label` | Screen reader name in place of the text; needed when it shows only an icon. |

A minimal example:

```rust
pub fn button(ui: &mut Ui) {
    if ui.add(Button::new("Save")).clicked() {
        // Save.
    }
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `ButtonStyle`

```rust
impl ButtonStyle {
    pub fn from_theme(ui: &Ui, variant: ButtonVariant, color: Option<Color>, size: ButtonSize) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The theme's button in a variant, color and size; without a color it takes the foreground. |

| Field | Type | Description |
| --- | --- | --- |
| `palette` | `ButtonPalette` | Background, text and border colors for each state. |
| `metrics` | `ButtonMetrics` | Height, padding, text and icon sizes, corner radius and gap. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `font_weight` | `FontWeight` | Weight of the text. |

## Accessibility

- **Read as:** A button.
- **Keyboard:** A Tab stop; Space or Enter clicks it. A disabled button, added with `ui.add_enabled(false, ..)`, ignores both.
- **Name:** Its text, or `aria_label` in its place. A button that shows only an icon needs `aria_label`.


