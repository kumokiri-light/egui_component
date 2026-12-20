# Animation

目标变化时保持速度的弹簧动画，在任何帧率下表现都一样。

弹簧像真实的弹簧一样把一个值推向目标：缓入缓出，可能稍微冲过头；如果目标在途中改变，它会保持当前速度，而不是从头开始。组件在分段控件的指示块和 toast 的堆叠中使用它。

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

## 让一个值动起来

`animation::animate` 的用法和 egui 的 `Context::animate_value_with_time` 一样：每帧用目标值调用它，它返回这一帧的值。它把位置和速度存在 egui 内存里对应 id 的位置，并在值静止之前持续请求重绘：

```rust
use egui_component::animation::{Spring, animate};

let x = animate(ui.ctx(), ui.scope_id().with("panel"), if open { 240.0 } else { 0.0 }, Spring::SNAPPY);
```

第一次调用直接从目标值开始，所以界面刚出现时不会有东西在动。`animate_pos2`、`animate_vec2` 和 `animate_rect` 对点、向量和矩形做同样的事。

## 弹簧

`Spring` 由刚度、阻尼和质量组成。三个预设覆盖大多数用途：

- `Spring::SMOOTH`：不冲过头。
- `Spring::SNAPPY`：稍微冲过头；组件默认使用它。
- `Spring::BOUNCY`：明显的回弹。

`Spring::new(duration, bounce)` 用稳定所需的时间（秒）和 -1 到 1 的回弹程度来创建弹簧，和 SwiftUI、Motion 的做法一样。

## 自己保存运动状态

`SpringState` 保存一个值和它的速度，适合把运动放在你自己的状态里，而不是 egui 的内存里。`step(spring, target, dt)` 推进一帧，`is_at_rest(target)` 告诉你何时停止重绘。运动是精确求解的，不是逐步近似，所以在 30 帧和 144 帧下看起来一样。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
