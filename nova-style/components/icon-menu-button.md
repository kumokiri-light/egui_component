# Icon Menu Button

Compact icon triggers for contextual menus.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let ctx = ui.ctx().clone();
    // The first icon is the main action; the others are in the menu.
    let icons = vec![
        IconWithTooltip { icon: lucide::TEXT_ALIGN_START, tooltip: "Align left".into() },
        IconWithTooltip { icon: lucide::TEXT_ALIGN_CENTER, tooltip: "Align center".into() },
        IconWithTooltip { icon: lucide::TEXT_ALIGN_END, tooltip: "Align right".into() },
    ];
    icon_menu_button::render(
        ui,
        ui.scope_id().with("align"),
        icons,
        |index| toast::create(&ctx, format!("Picked icon {}", index + 1), toast::ToastKind::Info),
        theme,
        icon_menu_button::Style::new(theme),
        Default::default(),
    );
}
```

## API

```rust
pub fn render<'a>(
    ui: &mut Ui,
    id: egui::Id,
    icons: Vec<IconWithTooltip<'a>>,
    mut on_click: impl FnMut(usize),
    theme: &Theme,
    style: Style,
    options: Options<'_>,
)
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id` | `egui::Id` | Keeps its state between frames; unique among its siblings. |
| `icons` | `Vec<IconWithTooltip<'a>>` | The main icon first, then the ones in the menu. |
| `on_click` | `impl FnMut(usize)` | Called with the index of the icon picked. |
| `theme` | `&Theme` | The theme its parts take their colors from. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn icon_menu_button(ui: &mut Ui, theme: &Theme) {
    let icons = vec![
        icon_menu_button::IconWithTooltip {
            icon: lucide::COPY,
            tooltip: "Copy".into(),
        },
        icon_menu_button::IconWithTooltip {
            icon: lucide::SCISSORS,
            tooltip: "Cut".into(),
        },
    ];
    let id = ui.scope_id().with("edit");
    let style = icon_menu_button::Style::new(theme);
    icon_menu_button::render(ui, id, icons, |_index| {}, theme, style, Default::default());
}
```

### `MenuStyle`

| Field | Type | Description |
| --- | --- | --- |
| `align` | `egui::RectAlign` | Where the menu opens relative to the button. |
| `gap` | `f32` | Space between the button and the menu. |
| `frame` | `egui::Frame` | The menu's frame. |

### `IconWithTooltip`

| Field | Type | Description |
| --- | --- | --- |
| `icon` | `egui::ImageSource<'a>` | The icon. |
| `tooltip` | `String` | Text shown while it is hovered, and its screen reader name. |

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `button` | `icon_button::Style` | Style of the main icon button. |
| `menu` | `MenuStyle` | Style of the menu. |
| `gap` | `f32` | Space between the button and the menu handle. |
| `menu_handle_width` | `f32` | Width of the handle that opens the menu. |
| `menu_handle_icon_size` | `f32` | Size of the handle's arrow. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `menu_handle_aria_label` | `&'a str` | `"More options"` | Screen reader name of the menu handle. |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | When the popup closes. |

## Accessibility

- **Read as:** Two buttons: the main action and a menu handle that says whether its menu is open, like `aria-expanded`.
- **Keyboard:** Each is a Tab stop. On the handle, Space, Enter or an arrow key opens the menu. Inside, the up and down arrows move and wrap, Home and End jump to the ends, Tab closes it, and focus goes back to the handle.
- **Name:** The main button takes the first icon's tooltip; the handle takes `menu_handle_aria_label`.


