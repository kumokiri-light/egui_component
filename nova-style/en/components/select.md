# Select

Let people choose from a compact set of options.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let fruits = ["Apple", "Banana", "Blueberry", "Grapes", "Pineapple"];
    with_state(ui, None, |ui, picked: &mut Option<usize>| {
        let style = select::Style::new(theme, None, SelectSize::Md).width(Some(200.0));
        let id = ui.scope_id().with("fruit");
        let text = picked.map_or("", |i| fruits[i]);
        let options = select::Options::default().placeholder("Select a fruit");
        select::render(ui, id, text, style.clone(), options, |ui| {
            for (index, fruit) in fruits.into_iter().enumerate() {
                if select::render_item(ui, fruit, *picked == Some(index), &style, theme).clicked() {
                    *picked = Some(index);
                    egui::Popup::close_id(ui.ctx(), id);
                }
            }
        });
    });
}
```

## Sizes

Four sizes, the same heights as buttons and inputs.

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (size, label) in [
            (SelectSize::Xs, "Extra small"),
            (SelectSize::Sm, "Small"),
            (SelectSize::Md, "Medium"),
            (SelectSize::Lg, "Large"),
        ] {
            let style = select::Style::new(theme, None, size).width(Some(128.0));
            select::render(ui, ui.scope_id().with(label), label, style, Default::default(), |_| {});
        }
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    id: egui::Id,
    selected_text: &str,
    style: Style,
    options: Options<'_>,
    menu_render: impl FnOnce(&mut Ui),
) -> Response

pub fn render_item(
    ui: &mut Ui,
    text: &str,
    selected: bool,
    style: &Style,
    theme: &Theme,
) -> Response
```

| Function | Description |
| --- | --- |
| `render` | Draws the trigger and its popup. |
| `render_item` | Draws one item in the popup; call it from `menu_render`. |

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `id` | `egui::Id` | Keeps whether the popup is open. |
| `selected_text` | `&str` | The trigger's text; empty shows the placeholder. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |
| `menu_render` | `impl FnOnce(&mut Ui)` | Draws the popup's items. |

A minimal example:

```rust
pub fn select(ui: &mut Ui, theme: &Theme, picked: &mut usize) {
    let fruits = ["Apple", "Banana"];
    let id = ui.scope_id().with("fruit");
    let style = select::Style::new(theme, None, select::SelectSize::Md);
    select::render(
        ui,
        id,
        fruits[*picked],
        style.clone(),
        Default::default(),
        |ui| {
            for (index, fruit) in fruits.into_iter().enumerate() {
                if select::render_item(ui, fruit, *picked == index, &style, theme).clicked() {
                    *picked = index;
                    egui::Popup::close_id(ui.ctx(), id);
                }
            }
        },
    );
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |
| `height` | `f32` | Height. |
| `padding_x` | `f32` | Space left and right of the content. |
| `corner_radius` | `CornerRadius` | Corner rounding. |
| `text_size` | `f32` | Text size. |
| `icon_size` | `f32` | Size of the icons. |
| `gap` | `f32` | Space between the text and the arrow. |
| `width` | `Option<f32>` | Fixed width; `None` fits the content. |
| `palette` | `InputPalette` | Background, text and border colors for each state. |
| `arrow_icon_size` | `f32` | Size of the arrow. |
| `arrow_icon_color` | `Color32` | Color of the arrow. |
| `popup_align` | `egui::RectAlign` | Where the popup opens relative to the trigger. |
| `popup_gap` | `f32` | Space between the trigger and the popup. |
| `popup_frame` | `egui::Frame` | The popup's frame. |
| `popup_max_height` | `f32` | The popup scrolls past this height. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `placeholder` | `&'a str` | `"Select..."` | Shown while it holds nothing. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `is_invalid` | `bool` | `false` | Draws the invalid border and tells screen readers the value is invalid. |
| `popup_close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | When the popup closes. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |

## Accessibility

- **Read as:** A combo box whose value is the selected text. It is marked open or closed, and invalid with `is_invalid`. Its options are list options, the chosen one marked selected.
- **Keyboard:** Space, Enter or an arrow key opens it and focuses the selected option. Inside, the up and down arrows move and wrap, Home and End jump to the ends, Space or Enter picks, and Tab closes it back to the trigger.
- **Name:** `aria_label`, or the label of a `field` around it.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
