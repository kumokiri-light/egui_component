# Slider

Adjust a bounded value with pointer or keyboard.

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    with_state(ui, 50.0, |ui, volume: &mut f32| {
        let options = slider::Options::default().aria_label("Volume");
        slider::render(ui, volume, 0.0..=100.0, slider::Style::new(theme), options);
    });
    let mut value = 30.0;
    let disabled = slider::Options::default().disabled(true);
    slider::render(ui, &mut value, 0.0..=100.0, slider::Style::new(theme), disabled);
}
```

## Steps

With `step`, the value snaps to whole steps.

```rust
pub fn step(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, 2.0, |ui, rating: &mut f32| {
        ui.horizontal(|ui| {
            let options = slider::Options::default().step(1.0).aria_label("Rating");
            slider::render(ui, rating, 0.0..=5.0, slider::Style::new(theme).width(200.0), options);
            ui.label(format!("{rating:.0} / 5"));
        });
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    value: &mut f32,
    range: RangeInclusive<f32>,
    style: Style,
    options: Options<'_>,
) -> Response
```

Parameters of `render`:

| Parameter | Type | Description |
| --- | --- | --- |
| `ui` | `&mut Ui` | The `Ui` to draw in. |
| `value` | `&mut f32` | The value, written as the user drags. |
| `range` | `RangeInclusive<f32>` | Smallest and largest value. |
| `style` | `Style` | How it looks; start from a preset. |
| `options` | `Options<'_>` | What it does besides its look; `Default::default()` for the defaults. |

A minimal example:

```rust
pub fn slider(ui: &mut Ui, theme: &Theme, volume: &mut f32) {
    let options = slider::Options::default().aria_label("Volume");
    slider::render(ui, volume, 0.0..=100.0, slider::Style::new(theme), options);
}
```

## Style

Presets: `new`. Every field is public, so a preset can be changed before it is passed in.

| Field | Type | Description |
| --- | --- | --- |
| `width` | `f32` | Width. |
| `height` | `f32` | Height of the area that reacts to the pointer. |
| `track_height` | `f32` | Thickness of the track. |
| `thumb_radius` | `f32` | Radius of the thumb. |
| `track_color` | `Color32` | Color of the empty track. |
| `fill_color` | `Color32` | Color of the filled part. |
| `thumb_color` | `Color32` | Color of the thumb. |
| `thumb_stroke` | `egui::Stroke` | Border of the thumb. |
| `focus_ring` | `FocusRing` | The ring drawn while it has keyboard focus. |

## Options

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `step` | `Option<f32>` | `None` | Amount an arrow key moves it; dragging is not snapped. |
| `aria_label` | `Option<&'a str>` | `None` | Screen reader name, like `aria-label`; never drawn. |

## Accessibility

- **Read as:** A slider with its value, its range and its step.
- **Keyboard:** A Tab stop. The arrow keys move one step, and Home and End go to the ends.
- **Name:** `aria_label`, or the label of a `field` around it.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
