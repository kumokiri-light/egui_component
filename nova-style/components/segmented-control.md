# Segmented Control

Choose a single option from a compact group.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let choices = [
        (Range::Day, "Day"),
        (Range::Week, "Week"),
        (Range::Month, "Month"),
        (Range::Year, "Year"),
    ];
    // The selected block slides to the new choice.
    with_state(ui, Range::Week, |ui, range| {
        segmented_control::render(ui, range, &choices, segmented_control::Style::new(theme), Default::default());
    });
    let mut range = Range::Month;
    let disabled = segmented_control::Options::default().disabled(true);
    segmented_control::render(ui, &mut range, &choices, segmented_control::Style::new(theme), disabled);
}
```

## Colors

`Style::new_color` takes any color scale from the theme.

```rust
pub fn colors(ui: &mut egui::Ui, theme: &Theme) {
    let choices = [(0, "List"), (1, "Board"), (2, "Calendar")];
    with_state(ui, 1, |ui, view: &mut i32| {
        let style = segmented_control::Style::new_color(theme, theme.colors.gray);
        segmented_control::render(ui, view, &choices, style, Default::default());
    });
    with_state(ui, 0, |ui, view: &mut i32| {
        let style = segmented_control::Style::new_color(theme, theme.colors.green);
        segmented_control::render(ui, view, &choices, style, Default::default());
    });
}
```

## Icons

`Choice::new(value, label).icon(icon)` shows an icon before the text, and `Choice::icon_only(value, icon, label)` shows the icon alone, as a square, which screen readers name by `label`. Both kinds mix with text choices in one group, and plain `(value, label)` pairs still work.

```rust
pub fn icons(ui: &mut egui::Ui, theme: &Theme) {
    // An icon before the text, or an icon alone that screen readers name by its label.
    with_state(ui, 0, |ui, page: &mut i32| {
        let choices = [
            Choice::new(0, "Home").icon(lucide::HOUSE),
            Choice::new(1, "Profile").icon(lucide::USER),
            Choice::new(2, "Settings").icon(lucide::SETTINGS),
        ];
        segmented_control::render(ui, page, &choices, segmented_control::Style::new(theme), Default::default());
    });
    // The kinds mix in one group.
    with_state(ui, 0, |ui, view: &mut i32| {
        let choices = [
            Choice::icon_only(0, lucide::LAYOUT_GRID, "Grid"),
            Choice::icon_only(1, lucide::LIST, "List"),
            Choice::new(2, "Timeline"),
        ];
        segmented_control::render(ui, view, &choices, segmented_control::Style::new(theme), Default::default());
    });
}
```

## API

```rust
pub fn render<'a, T: Copy + PartialEq + 'a, C: Clone + Into<Choice<'a, T>>>(
    ui: &mut egui::Ui,
    value: &mut T,
    choices: &[C],
    style: Style,
    options: Options,
) -> egui::Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut egui::Ui` | The `Ui` to draw in. |
| `value` | `&mut T` | The picked value, written when the user picks. |
| `choices` | `&[C]` | The choices, as `(value, label)` pairs or `Choice`. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn segmented_control(ui: &mut Ui, theme: &Theme, view: &mut u8) {
    let choices = [(0, "List"), (1, "Board")];
    let style = segmented_control::Style::new(theme);
    segmented_control::render(ui, view, &choices, style, Default::default());
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in. Most also come with a `_color` suffix, such as `new_color`, to take a color scale from the theme.

| Field | Type | Description |
| --- | --- | --- |
| `selected` | `button::Style` | Style of the picked choice; its background is the sliding indicator. |
| `unselected` | `button::Style` | Style of the other choices. |
| `track_fill` | `Color32` | Background of the track behind the choices. |
| `track_stroke` | `Stroke` | Border of the track. |
| `track_corner_radius` | `CornerRadius` | Corner rounding of the track. |
| `track_padding` | `f32` | Space between the track's edge and the choices. |
| `gap` | `f32` | Space between two choices. |
| `animation` | `Option<Spring>` | How the indicator slides to a new choice; `None` moves it at once. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |

## Accessibility

- **Read as:** A radio group; each choice is a radio button, checked when selected.
- **Keyboard:** The group is one Tab stop, on the selected choice. The arrow keys move and select, wrapping at the ends.
- **Name:** Each choice's label, also for a choice that shows only an icon. The group has no name of its own; put it in a `field` to give it one.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
