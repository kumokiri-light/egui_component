# Menu Button

Keep related actions together in a contextual menu.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
    let item = ButtonStyle {
        font_weight: FontWeight::Regular,
        ..ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Sm)
    };
    let actions = ui.add(Button::new("Actions").style(outline).icon_right(lucide::CHEVRON_DOWN));
    MenuButton::new(&actions).show(|ui| {
        ui.set_width(180.0);
        ui.spacing_mut().item_spacing.y = 0.0;
        for action in ["New file", "Duplicate", "Archive"] {
            let button = Button::new(action)
                .style(item)
                .width(ui.available_width())
                .content_align(egui::Align::Min);
            if ui.add(button).clicked() {
                Toast::new(ToastKind::Info, action).show(ui.ctx());
            }
        }
    });
}
```

## With an icon

Menu items can carry an icon.

```rust
pub fn icon(ui: &mut egui::Ui) {
    let outline = IconButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
    let item = ButtonStyle::from_theme(ui, ButtonVariant::Ghost, None, ButtonSize::Sm);
    let more = ui.add(IconButton::new(lucide::ELLIPSIS, "More options").style(outline));
    MenuButton::new(&more).show(|ui| {
        ui.set_width(160.0);
        ui.spacing_mut().item_spacing.y = 0.0;
        for (label, image) in [("Edit", lucide::PENCIL), ("Share", lucide::SHARE), ("Delete", lucide::TRASH)] {
            let button = Button::new(label)
                .style(item)
                .width(ui.available_width())
                .content_align(egui::Align::Min)
                .icon_left(image);
            ui.add(button);
        }
    });
}
```

## API

### `MenuButton`

```rust
impl<'a> MenuButton<'a> {
    pub fn new(button: &'a Response) -> Self
    pub fn id(mut self, id: egui::Id) -> Self
    pub fn style(mut self, style: MenuStyle) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn show<R>(self, menu: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<R>>
}
```

| Method | Description |
| --- | --- |
| `new` | A menu that opens from a button's response. |
| `id` | The popup's id, to open or close it with `egui::Popup::open_id` and the like. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |
| `close_behavior` | When the popup closes; on a click by default. |
| `show` | Draws the menu while it is open; `None` while closed. |

A minimal example:

```rust
pub fn menu_button(ui: &mut Ui) {
    let style = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
    let response = ui.add(Button::new("Actions").style(style));
    MenuButton::new(&response).show(|ui| {
        ui.label("Menu items");
    });
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `MenuStyle`

```rust
impl MenuStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The look the theme set with `set_theme` gives, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `align` | `egui::RectAlign` | Where the menu opens relative to the button. |
| `gap` | `f32` | Space between the button and the menu. |
| `frame` | `egui::Frame` | The menu's frame. |

## Accessibility

- **Read as:** The trigger is your own button, marked open or closed like `aria-expanded`. The menu's items are buttons.
- **Keyboard:** On the trigger, Space, Enter or an arrow key opens the menu. Inside, the up and down arrows move and wrap, Home and End jump to the ends, Tab closes it, and focus goes back to the trigger.
- **Name:** The trigger's own name; each item's text.


