# Icon Menu Button

Compact icon triggers for contextual menus.

```rust
pub fn preview(ui: &mut egui::Ui) {
    // The first icon is the main action; the others are in the menu.
    let icons = [
        IconWithTooltip::new(lucide::TEXT_ALIGN_START, "Align left"),
        IconWithTooltip::new(lucide::TEXT_ALIGN_CENTER, "Align center"),
        IconWithTooltip::new(lucide::TEXT_ALIGN_END, "Align right"),
    ];
    let clicked = IconMenuButton::new(icons).id_salt("align").show(ui).inner;
    if let Some(index) = clicked {
        Toast::new(ToastKind::Info, format!("Picked icon {}", index + 1)).show(ui.ctx());
    }
}
```

## API

### `IconMenuButton`

```rust
impl<'a> IconMenuButton<'a> {
    pub fn new(icons: impl IntoIterator<Item = IconWithTooltip<'a>>) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: IconMenuButtonStyle) -> Self
    pub fn menu_handle_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> egui::Id
    pub fn show(self, ui: &mut Ui) -> InnerResponse<Option<usize>>
}
```

| Method | Description |
| --- | --- |
| `new` | The main icon first, then the ones in the menu. |
| `id_salt` | Names the menu, to find it with `popup_id`. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `menu_handle_aria_label` | Screen reader name of the menu handle. |
| `close_behavior` | When the popup closes; on a click by default. |
| `popup_id` | The id of the menu of a button given `id_salt` in this `Ui`. |
| `show` | Draws it; `inner` is the index of the icon clicked this frame, if any. |

A minimal example:

```rust
pub fn icon_menu_button(ui: &mut Ui) {
    let icons = [
        IconWithTooltip::new(lucide::COPY, "Copy"),
        IconWithTooltip::new(lucide::SCISSORS, "Cut"),
    ];
    let clicked = IconMenuButton::new(icons).id_salt("edit").show(ui).inner;
    if let Some(_index) = clicked {
        // Run the action at `_index`.
    }
}
```

### `IconWithTooltip`

| Field | Type | Description |
| --- | --- | --- |
| `icon` | `egui::ImageSource<'a>` | The icon. |
| `tooltip` | `String` | Text shown while it is hovered, and its screen reader name. |

```rust
impl<'a> IconWithTooltip<'a> {
    pub fn new(icon: impl Into<egui::ImageSource<'a>>, tooltip: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | An icon and the text shown while it is hovered. |

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `IconMenuButtonStyle`

```rust
impl IconMenuButtonStyle {
    pub fn builder() -> IconMenuButtonStyleBuilder
}

impl IconMenuButtonStyleBuilder {
    pub fn build(self, ui: &Ui) -> IconMenuButtonStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's look, with no choices to make. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `button` | `icon_button::IconButtonStyle` | Style of the main icon button. |
| `menu` | `MenuStyle` | Style of the menu. |
| `tooltip` | `tooltip::TooltipStyle` | Style of the tooltips. |
| `item_spacing` | `f32` | Space between the button and the menu handle. |
| `menu_handle_width` | `f32` | Width of the handle that opens the menu. |
| `menu_handle_icon_size` | `f32` | Size of the handle's arrow. |

## Accessibility

- **Read as:** Two buttons: the main action and a menu handle that says whether its menu is open, like `aria-expanded`.
- **Keyboard:** Each is a Tab stop. On the handle, Space, Enter or an arrow key opens the menu. Inside, the up and down arrows move and wrap, Home and End jump to the ends, Tab closes it, and focus goes back to the handle.
- **Name:** The main button takes the first icon's tooltip; the handle takes `menu_handle_aria_label`.


