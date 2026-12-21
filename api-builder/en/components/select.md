# Select

Let people choose from a compact set of options.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let fruits = ["Apple", "Banana", "Blueberry", "Grapes", "Pineapple"];
    with_state(ui, None, |ui, picked: &mut Option<usize>| {
        let style = SelectStyle {
            width: Some(200.0),
            ..SelectStyle::builder().build(ui)
        };
        let text = picked.map_or("", |i| fruits[i]);
        // Clicking an item closes the popup.
        Select::new("fruit", text)
            .style(style)
            .hint_text("Select a fruit")
            .show(ui, |ui| {
                for (index, fruit) in fruits.into_iter().enumerate() {
                    if ui.add(SelectItem::new(fruit, *picked == Some(index))).clicked() {
                        *picked = Some(index);
                    }
                }
            });
    });
}
```

## Sizes

Four sizes, the same heights as buttons and inputs.

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (size, label) in [
            (SelectSize::Xs, "Extra small"),
            (SelectSize::Sm, "Small"),
            (SelectSize::Md, "Medium"),
            (SelectSize::Lg, "Large"),
        ] {
            let style = SelectStyle {
                width: Some(128.0),
                ..SelectStyle::builder().size(size).build(ui)
            };
            Select::new(label, label).style(style).show(ui, |_| {});
        }
    });
}
```

## API

### `Select`

```rust
impl Select {
    pub fn new(id_salt: impl egui::AsIdSalt, selected_text: impl Into<String>) -> Self
    pub fn style(mut self, style: SelectStyle) -> Self
    pub fn hint_text(mut self, hint_text: impl Into<String>) -> Self
    pub fn invalid(mut self, invalid: bool) -> Self
    pub fn close_behavior(mut self, behavior: PopupCloseBehavior) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<Option<R>>
}
```

| Method | Description |
| --- | --- |
| `new` | A select that shows this text; an empty text shows the placeholder. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `hint_text` | Shown while it holds nothing. |
| `invalid` | Draws the invalid border and tells screen readers the value is invalid. |
| `close_behavior` | When the popup closes; on a click by default. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |
| `popup_id` | The id of its popup, for `egui::Popup::open_id`, `close_id` and the like. |
| `show` | Draws the trigger and, while open, the popup with the items; the closure's value is `Some` while open. |

### `SelectItem`

```rust
impl SelectItem {
    pub fn new(text: impl Into<String>, selected: bool) -> Self
    pub fn style(mut self, style: SelectStyle) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | An item with this text, marked when it is the selected one; a click closes the popup. |
| `style` | How it looks; the style of the `Select` around it by default. |

A minimal example:

```rust
pub fn select(ui: &mut Ui, picked: &mut usize) {
    let fruits = ["Apple", "Banana"];
    Select::new("fruit", fruits[*picked]).show(ui, |ui| {
        for (index, fruit) in fruits.into_iter().enumerate() {
            if ui.add(SelectItem::new(fruit, *picked == index)).clicked() {
                *picked = index;
            }
        }
    });
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `SelectStyle`

```rust
impl SelectStyle {
    pub fn builder() -> SelectStyleBuilder
}

impl SelectStyleBuilder {
    pub fn size(mut self, size: SelectSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> SelectStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's select in a color and size, as tall as a button of that size; the color draws the open border. |
| `size` | Which size; `Md` unless set. |
| `color` | A color scale from the theme, such as `colors.red`, or `None` for the default. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `min_height` | `f32` | Height, or more when the content and `inner_margin` need it. |
| `inner_margin` | `egui::Margin` | Space between the edge and the content; top and bottom count only when they make it taller than `min_height`. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `font` | `egui_component::font::Font` | The text's font: `family` (a font name as `font::set_default` takes, `None` for the default fonts), `size` and `weight`. |
| `icon_size` | `f32` | Size of the icons. |
| `icon_spacing` | `f32` | Space between the text and the arrow. |
| `width` | `Option<f32>` | Fixed width; `None` fits the content. |
| `palette` | `InputPalette` | Background, text and border colors for each state. |
| `arrow_icon_size` | `f32` | Size of the arrow. |
| `arrow_icon_color` | `Color32` | Color of the arrow. |
| `popup_align` | `egui::RectAlign` | Where the popup opens relative to the trigger. |
| `popup_gap` | `f32` | Space between the trigger and the popup. |
| `popup_frame` | `egui::Frame` | The popup's frame. |
| `popup_max_height` | `f32` | The popup scrolls past this height. |
| `item_hover_fill` | `Color32` | Background of an item under the pointer. |
| `item_corner_radius` | `CornerRadius` | Corner rounding of an item. |

## Accessibility

- **Read as:** A combo box whose value is the selected text. It is marked open or closed, and invalid with `invalid`. Its items are list options, the chosen one marked selected.
- **Keyboard:** Space, Enter or an arrow key opens it and focuses the selected item. Inside, the up and down arrows move and wrap, Home and End jump to the ends, Space or Enter picks, and Tab closes it back to the trigger.
- **Name:** `aria_label`, or the label of a `Field` around it.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
