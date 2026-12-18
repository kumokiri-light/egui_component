# Navigation

A focused, keyboard-friendly navigation item for sidebars and outlines.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        navigation::group(ui, "Settings", |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                let style = navigation::Style::new(theme);
                if navigation::render(ui, label, *current == index, style, Default::default()).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

## API

```rust
pub fn group<R>(ui: &mut Ui, label: &str, add_contents: impl FnOnce(&mut Ui) -> R) -> R

pub fn render(ui: &mut Ui, label: &str, current: bool, style: Style, options: Options) -> Response
```

| Function | Description |
| --- | --- |
| `group` | Groups the items drawn inside into one navigation landmark. |
| `render` | Draws one item. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `label` | `&str` | The item's text. |
| `current` | `bool` | Whether it is the current item. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn navigation(ui: &mut Ui, theme: &Theme, page: &mut usize) {
    for (index, label) in ["Home", "Settings"].into_iter().enumerate() {
        let style = navigation::Style::new(theme);
        if navigation::render(ui, label, *page == index, style, Default::default()).clicked() {
            *page = index;
        }
    }
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `height` | `f32` | Height of an item. |
| `padding` | `f32` | Space left and right of the text. |
| `radius` | `u8` | Corner rounding. |
| `text` | `text::Style` | Style of the text. |
| `selected_background` | `Color32` | Background of the current item. |
| `hover_background` | `Color32` | Background of another item under the pointer. |
| `selected_hover_background` | `Color32` | Background of the current item under the pointer. |
| `selected_color` | `Color32` | Text color of the current item. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `current_kind` | `Current` | `Current::Page` | How screen readers announce the current item: page, location or step. |

## Accessibility

- **Read as:** Each item is a link, and the current one is marked like `aria-current`. `group` makes a navigation landmark, like `<nav>`.
- **Keyboard:** Each item is a Tab stop; Space or Enter follows it.
- **Name:** An item's text; `group` names its landmark with its `label` argument.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
