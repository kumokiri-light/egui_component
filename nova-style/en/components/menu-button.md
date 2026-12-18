# Menu Button

Keep related actions together in a contextual menu.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    menu_button::render(
        ui,
        ui.scope_id().with("menu"),
        |ui| {
            let style = button::Style::new_outline_md(theme)
                .icon_right(button::ButtonIcon::Some(lucide::CHEVRON_DOWN));
            button::render(ui, "Actions", style, Default::default())
        },
        |ui| {
            ui.set_width(180.0);
            ui.spacing_mut().item_spacing.y = 0.0;
            for action in ["New file", "Duplicate", "Archive"] {
                let style = button::Style::new_ghost_sm(theme)
                    .width(Some(ui.available_width()))
                    .content_align(egui::Align::Min)
                    .font_weight(egui_component::font::weight::FontWeight::Regular);
                if button::render(ui, action, style, Default::default()).clicked() {
                    toast::create(ui.ctx(), action, toast::ToastKind::Info);
                }
            }
        },
        menu_button::Style::new(theme),
        Default::default(),
    );
}
```

## With an icon

Menu items can carry an icon.

```rust
pub fn icon(ui: &mut egui::Ui, theme: &Theme) {
    menu_button::render(
        ui,
        ui.scope_id().with("more"),
        |ui| icon_button::render(ui, lucide::ELLIPSIS, "More options", icon_button::Style::new_outline_md(theme)),
        |ui| {
            ui.set_width(160.0);
            ui.spacing_mut().item_spacing.y = 0.0;
            for (label, image) in [("Edit", lucide::PENCIL), ("Share", lucide::SHARE), ("Delete", lucide::TRASH)] {
                let style = button::Style::new_ghost_sm(theme)
                    .width(Some(ui.available_width()))
                    .content_align(egui::Align::Min)
                    .icon_left(button::ButtonIcon::Some(image));
                button::render(ui, label, style, Default::default());
            }
        },
        menu_button::Style::new(theme),
        Default::default(),
    );
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    id: egui::Id,
    button_render: impl FnOnce(&mut Ui) -> Response,
    menu_render: impl FnOnce(&mut Ui),
    style: Style,
    options: Options,
)
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id` | `egui::Id` | Keeps whether the menu is open. |
| `button_render` | `impl FnOnce(&mut Ui) -> Response` | Draws the button that opens the menu. |
| `menu_render` | `impl FnOnce(&mut Ui)` | Draws the menu's content. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn menu_button(ui: &mut Ui, theme: &Theme) {
    menu_button::render(
        ui,
        ui.scope_id().with("actions"),
        |ui| {
            button::render(
                ui,
                "Actions",
                button::Style::new_outline_md(theme),
                Default::default(),
            )
        },
        |ui| {
            ui.label("Menu items");
        },
        menu_button::Style::new(theme),
        menu_button::Options::default(),
    );
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | When the popup closes. |

## Accessibility

- **Read as:** The trigger is your own button, marked open or closed like `aria-expanded`. The menu's items are buttons.
- **Keyboard:** On the trigger, Space, Enter or an arrow key opens the menu. Inside, the up and down arrows move and wrap, Home and End jump to the ends, Tab closes it, and focus goes back to the trigger.
- **Name:** The trigger's own name; each item's text.


