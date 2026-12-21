# Segmented Control

Choose a single option from a compact group.

```rust
pub fn preview(ui: &mut egui::Ui) {
    let choices = [
        (Range::Day, "Day"),
        (Range::Week, "Week"),
        (Range::Month, "Month"),
        (Range::Year, "Year"),
    ];
    // The selected block slides to the new choice.
    with_state(ui, Range::Week, |ui, range| {
        ui.add(SegmentedControl::new(range, choices));
    });
    let mut range = Range::Month;
    ui.add_enabled(false, SegmentedControl::new(&mut range, choices));
}
```

## Colors

`SegmentedControlStyle::builder().color(colors.green).build(ui)` takes any color scale from the theme. Its `selected` and `unselected` fields are whole `ButtonStyle`s, the look of a choice in either state.

```rust
pub fn colors(ui: &mut egui::Ui) {
    let colors = egui_component::theme::current(ui).colors;
    let choices = [(0, "List"), (1, "Board"), (2, "Calendar")];
    with_state(ui, 1, |ui, view: &mut i32| {
        let style = SegmentedControlStyle::builder().color(colors.gray).build(ui);
        ui.add(SegmentedControl::new(view, choices).style(style));
    });
    with_state(ui, 0, |ui, view: &mut i32| {
        let style = SegmentedControlStyle::builder().color(colors.green).build(ui);
        ui.add(SegmentedControl::new(view, choices).style(style));
    });
}
```

## Icons

`Choice::new(value, label).icon(icon)` shows an icon before the text, and `Choice::icon_only(value, icon, label)` shows the icon alone, as a square, which screen readers name by `label`. Both kinds mix with text choices in one group, and plain `(value, label)` pairs still work.

```rust
pub fn icons(ui: &mut egui::Ui) {
    // An icon before the text, or an icon alone that screen readers name by its label.
    with_state(ui, 0, |ui, page: &mut i32| {
        let choices = [
            Choice::new(0, "Home").icon(lucide::HOUSE),
            Choice::new(1, "Profile").icon(lucide::USER),
            Choice::new(2, "Settings").icon(lucide::SETTINGS),
        ];
        ui.add(SegmentedControl::new(page, choices));
    });
    // The kinds mix in one group.
    with_state(ui, 0, |ui, view: &mut i32| {
        let choices = [
            Choice::icon_only(0, lucide::LAYOUT_GRID, "Grid"),
            Choice::icon_only(1, lucide::LIST, "List"),
            Choice::new(2, "Timeline"),
        ];
        ui.add(SegmentedControl::new(view, choices));
    });
}
```

## API

### `Choice`

```rust
impl<'a, T> Choice<'a, T> {
    pub fn new(value: T, label: impl Into<String>) -> Self
    pub fn icon_only(value: T, icon: impl Into<egui::ImageSource<'a>>, label: impl Into<String>) -> Self
    pub fn icon(mut self, icon: impl Into<egui::ImageSource<'a>>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | A choice that shows this label. |
| `icon_only` | A square choice that shows only an icon; the label is its screen reader name. |
| `icon` | Shows an icon before the label, or in place of an `icon_only` choice's icon. |

### `SegmentedControl`

```rust
impl<'a, T: Copy + PartialEq> SegmentedControl<'a, T> {
    pub fn new<C: Into<Choice<'a, T>>>(value: &'a mut T, choices: impl IntoIterator<Item = C>) -> Self
    pub fn style(mut self, style: SegmentedControlStyle) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | Writes the picked value as the user picks; the choices are `(value, label)` pairs or `Choice`. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |

A minimal example:

```rust
pub fn segmented_control(ui: &mut Ui, view: &mut u8) {
    ui.add(SegmentedControl::new(view, [(0, "List"), (1, "Board")]));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `SegmentedControlStyle`

```rust
impl SegmentedControlStyle {
    pub fn builder() -> SegmentedControlStyleBuilder
}

impl SegmentedControlStyleBuilder {
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> SegmentedControlStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | Choices on a muted track, the picked one on a pill in a color; the primary color by default. |
| `color` | A color scale from the theme, such as `colors.red`, or `None` for the default. |
| `font_family` | The font to draw with, as `font::set_default` names one; the default fonts unless set. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `selected` | `ButtonStyle` | Style of the picked choice; its background is the sliding indicator. |
| `unselected` | `ButtonStyle` | Style of the other choices. |
| `track_fill` | `Color32` | Background of the track behind the choices. |
| `track_stroke` | `Stroke` | Border of the track. |
| `track_corner_radius` | `CornerRadius` | Corner rounding of the track. |
| `track_inner_margin` | `Margin` | Space between the track's edge and the choices. |
| `item_spacing` | `f32` | Space between two choices. |
| `animation` | `Option<Spring>` | How the indicator slides to a new choice; `None` moves it at once. |

## Accessibility

- **Read as:** A radio group; each choice is a radio button, checked when selected.
- **Keyboard:** The group is one Tab stop, on the selected choice. The arrow keys move and select, wrapping at the ends.
- **Name:** Each choice's label, also for a choice that shows only an icon. The group has no name of its own; put it in a `Field` to give it one.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
