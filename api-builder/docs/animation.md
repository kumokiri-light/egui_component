# Animation

Spring animations that keep their speed when the target moves, the same at any frame rate.

Springs move a value toward a target the way a physical spring would: they ease in and out, may overshoot a little, and when the target changes on the way, they keep their speed instead of starting over. Components use them for the segmented control's indicator and the toasts' stacking.

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    with_state(ui, false, |ui, right: &mut bool| {
        let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
        if ui.add(Button::new("Move").style(outline)).clicked() {
            *right = !*right;
        }
        let primary = theme::current(ui).colors.primary.l6;
        let (track, _) = ui.allocate_exact_size(egui::vec2(ui.available_width(), 40.0), egui::Sense::hover());
        for (row, spring) in [Spring::SMOOTH, Spring::SNAPPY, Spring::BOUNCY].into_iter().enumerate() {
            let target = if *right { track.width() - 12.0 } else { 0.0 };
            let id = ui.scope_id().with(("ball", row));
            let x = animate(ui.ctx(), id, target, spring);
            let center = egui::pos2(track.left() + 6.0 + x, track.top() + 6.0 + row as f32 * 14.0);
            ui.painter().circle_filled(center, 5.0, primary);
        }
    });
}
```

## Animate a value

`animation::animate` works like egui's `Context::animate_value_with_time`: call it every frame with the target, and it returns the value for this frame. It keeps the position and speed in egui's memory under the id, and asks for repaints until the value comes to rest:

```rust
use egui_component::animation::{Spring, animate};

let x = animate(ui.ctx(), ui.scope_id().with("panel"), if open { 240.0 } else { 0.0 }, Spring::SNAPPY);
```

The first call starts at its target, so nothing moves when a view first appears. `animate_pos2`, `animate_vec2` and `animate_rect` do the same for points, vectors and rectangles.

## Springs

A `Spring` is its stiffness, damping and mass. Three presets cover most uses:

- `Spring::SMOOTH`: no overshoot.
- `Spring::SNAPPY`: a slight overshoot; the default for components.
- `Spring::BOUNCY`: a visible bounce.

`Spring::new(duration, bounce)` makes one from how long it takes to settle, in seconds, and a bounce from -1 to 1, as SwiftUI and Motion do.

## Keep the motion yourself

`SpringState` holds a value and its speed, for when the motion belongs in your own state rather than egui's memory. `step(spring, target, dt)` moves it by one frame, and `is_at_rest(target)` says when to stop repainting. The motion is solved exactly, not step by step, so it looks the same at 30 and at 144 frames per second.

> `with_state` in these examples is the gallery's helper: it keeps a value between frames, as your app would keep it in its own state.
