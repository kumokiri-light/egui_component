# Slider

Adjust a bounded value with pointer or keyboard.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    with_state(ui, 50.0, |ui, volume: &mut f32| {
        ui.add(Slider::new(volume, 0.0..=100.0).aria_label("Volume"));
    });
    let mut value = 30.0;
    ui.add_enabled(false, Slider::new(&mut value, 0.0..=100.0));
}
```

## Steps

With `step`, the value snaps to whole steps.

```rust
pub fn step(ui: &mut egui::Ui) {
    with_state(ui, 2.0, |ui, rating: &mut f32| {
        ui.horizontal(|ui| {
            let style = SliderStyle {
                width: 200.0,
                ..SliderStyle::builder().build(ui)
            };
            let slider = Slider::new(rating, 0.0..=5.0).style(style).step(1.0).aria_label("Rating");
            ui.add(slider);
            ui.label(format!("{rating:.0} / 5"));
        });
    });
}
```

## API

### `Slider`

```rust
impl<'a> Slider<'a> {
    pub fn new(value: &'a mut f32, range: RangeInclusive<f32>) -> Self
    pub fn style(mut self, style: SliderStyle) -> Self
    pub fn step(mut self, step: f32) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| Method | Description |
| --- | --- |
| `new` | Writes the value as the user drags, between the smallest and largest value of the range. |
| `style` | How it looks. `XStyle::builder().build(ui)` gives the theme's look; change any field before passing it in. |
| `step` | Amount an arrow key moves it; dragging is not snapped. |
| `aria_label` | Screen reader name, like `aria-label`; never drawn. |

A minimal example:

```rust
pub fn slider(ui: &mut Ui, volume: &mut f32) {
    ui.add(Slider::new(volume, 0.0..=100.0).aria_label("Volume"));
}
```

## Style

A style is plain data. `XStyle::builder()` takes the choices a style is made from, such as a variant, a size and a color, each with a default, and `build(ui)` resolves them against the theme set with `egui_component::set_theme`, light or dark as the `Ui` is. Every field of the result is public, so change any with struct update syntax, `XStyle { width: 200.0, ..XStyle::builder().build(ui) }`, and pass it to `.style()`.

### `SliderStyle`

```rust
impl SliderStyle {
    pub fn builder() -> SliderStyleBuilder
}

impl SliderStyleBuilder {
    pub fn build(self, ui: &Ui) -> SliderStyle
}
```

| Method | Description |
| --- | --- |
| `builder` | The theme's slider: a light knob ringed in the primary color. |
| `build` | Resolves the choices against the theme set with `set_theme`, for the `Ui`'s light or dark mode. |

| Field | Type | Description |
| --- | --- | --- |
| `width` | `f32` | Width. |
| `height` | `f32` | Height of the area that reacts to the pointer. |
| `track_height` | `f32` | Thickness of the track. |
| `thumb_radius` | `f32` | Radius of the thumb. |
| `track_fill` | `Color32` | Color of the empty track. |
| `fill` | `Color32` | Color of the filled part. |
| `thumb_fill` | `Color32` | Color of the thumb. |
| `thumb_stroke` | `egui::Stroke` | Border of the thumb. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Accessibility

- **Read as:** A slider with its value, its range and its step.
- **Keyboard:** A Tab stop. The arrow keys move one step, and Home and End go to the ends.
- **Name:** `aria_label`, or the label of a `Field` around it.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
