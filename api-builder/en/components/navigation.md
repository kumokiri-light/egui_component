# Navigation

A focused, keyboard-friendly navigation item for sidebars and outlines.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        Navigation::new("Settings").show(ui, |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                if ui.add(NavigationItem::new(label).current(*current == index)).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

## API

### `Navigation`

```rust
impl Navigation {
    pub fn new(aria_label: impl Into<String>) -> Self
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| Method | Description |
| --- | --- |
| `new` | A navigation landmark with this screen reader name. |
| `show` | Draws the items inside it. |

### `NavigationItem`

```rust
impl NavigationItem {
    pub fn new(label: impl Into<String>) -> Self
    pub fn current(mut self, current: bool) -> Self
    pub fn current_kind(mut self, kind: Current) -> Self
    pub fn style(mut self, style: NavigationItemStyle) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | An item with this text. |
| `current` | Marks it as the current page or location. |
| `current_kind` | How screen readers announce the current item: page, location or step. |
| `style` | How it looks; `NavigationItemStyle::builder().build(ui)` by default. |

A minimal example:

```rust
pub fn navigation(ui: &mut Ui, page: &mut usize) {
    Navigation::new("Main").show(ui, |ui| {
        for (index, label) in ["Home", "Settings"].into_iter().enumerate() {
            let item = NavigationItem::new(label).current(*page == index);
            if ui.add(item).clicked() {
                *page = index;
            }
        }
    });
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `NavigationItemStyle`

```rust
impl NavigationItemStyle {
    pub fn builder() -> NavigationItemStyleBuilder
}

impl NavigationItemStyleBuilder {
    pub fn build(self, ui: &Ui) -> NavigationItemStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's look, with no choices to make. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `min_height` | `f32` | Height, or more when the content and `inner_margin` need it. |
| `inner_margin` | `egui::Margin` | Space between the edge and the content; top and bottom count only when they make it taller than `min_height`. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `text` | `text::TextStyle` | Style of the text. |
| `selected_fill` | `Color32` | Background of the current item. |
| `hover_fill` | `Color32` | Background of another item under the pointer. |
| `selected_hover_fill` | `Color32` | Background of the current item under the pointer. |
| `selected_text_color` | `Color32` | Text color of the current item. |

## Accessibility

- **Read as:** Each item is a link, and the current one is marked like `aria-current`. `Navigation` makes a navigation landmark, like `<nav>`.
- **Keyboard:** Each item is a Tab stop; Space or Enter follows it.
- **Name:** An item's text; `Navigation` names its landmark with the name given to `new`.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
