# Icon Button

A compact action with an icon and customizable interaction states.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let style = |ui: &egui::Ui, variant| IconButtonStyle::from_theme(ui, variant, None, ButtonSize::Md);
        ui.add(IconButton::new(lucide::PLUS, "Add"));
        ui.add(IconButton::new(lucide::PENCIL, "Edit").style(style(ui, ButtonVariant::Surface)));
        ui.add(IconButton::new(lucide::SHARE, "Share").style(style(ui, ButtonVariant::Outline)));
        let delete = IconButton::new(lucide::TRASH, "Delete").style(style(ui, ButtonVariant::Ghost));
        let response = ui.add(delete);
        // The aria label is not drawn, so a tooltip names the action for sighted users.
        Tooltip::new(&response).show(|ui| ui.add(Text::new("Delete")));
    });
}
```

## Sizes

Square buttons that match the button sizes.

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for size in [ButtonSize::Xs, ButtonSize::Sm, ButtonSize::Md, ButtonSize::Lg] {
            let style = IconButtonStyle::from_theme(ui, ButtonVariant::Outline, None, size);
            ui.add(IconButton::new(lucide::SETTINGS, "Settings").style(style));
        }
    });
}
```

## API

### `IconButton`

```rust
impl<'a> IconButton<'a> {
    pub fn new(icon: impl Into<ImageSource<'a>>, aria_label: impl Into<String>) -> Self
    pub fn style(mut self, style: IconButtonStyle) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A button with this icon and a screen reader name, required as it shows no text. |
| `style` | How it looks. `from_theme` gives the theme's look; change any field before passing it in. |

A minimal example:

```rust
pub fn icon_button(ui: &mut Ui) {
    if ui.add(IconButton::new(lucide::TRASH, "Delete")).clicked() {
        // Delete.
    }
}
```

## Style

A style is plain data. `from_theme` builds it from the theme set with `egui_component::set_theme`, light or dark as the `Ui` is; every field is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`, and pass it to `.style()`.

### `IconButtonStyle`

```rust
impl IconButtonStyle {
    pub fn from_theme(ui: &Ui, variant: ButtonVariant, color: Option<Color>, size: ButtonSize) -> Self
}
```

| Method | Description |
| --- | --- |
| `from_theme` | The theme's icon button in a variant, color and size; without a color it takes the foreground. |

| Field | Type | Description |
| --- | --- | --- |
| `palette` | `ButtonPalette` | Background, text and border colors for each state. |
| `width` | `f32` | Width. |
| `height` | `f32` | Height. |
| `icon_size` | `f32` | Size of the icon. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** A button.
- **Keyboard:** A Tab stop; Space or Enter clicks it.
- **Name:** The name given to `new`, which it needs because it shows only an icon.


