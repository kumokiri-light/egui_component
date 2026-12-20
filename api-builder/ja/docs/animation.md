# Animation

目標が変わっても速度を保つスプリングアニメーション。どのフレームレートでも同じ動きです。

スプリングは本物のばねのように値を目標へ動かします。滑らかに加速と減速をし、少し行き過ぎることもあります。途中で目標が変わっても、最初からやり直さず今の速度を保ちます。コンポーネントでは、セグメントコントロールのインジケーターと toast の積み重ねに使っています。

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

## 値を動かす

`animation::animate` は egui の `Context::animate_value_with_time` と同じ使い方です。毎フレーム目標を渡して呼ぶと、このフレームの値を返します。位置と速度は egui のメモリーに id ごとに保存され、値が止まるまで再描画を求めます：

```rust
use egui_component::animation::{Spring, animate};

let x = animate(ui.ctx(), ui.scope_id().with("panel"), if open { 240.0 } else { 0.0 }, Spring::SNAPPY);
```

最初の呼び出しは目標から始まるので、画面が出たときに何かが動くことはありません。`animate_pos2`、`animate_vec2`、`animate_rect` は点、ベクトル、矩形に同じことをします。

## スプリング

`Spring` は硬さ、減衰、質量でできています。ほとんどの用途は 3 つのプリセットで足ります：

- `Spring::SMOOTH`：行き過ぎない。
- `Spring::SNAPPY`：少し行き過ぎる。コンポーネントの既定です。
- `Spring::BOUNCY`：はっきり弾む。

`Spring::new(duration, bounce)` は、落ち着くまでの秒数と -1 から 1 の弾み具合からスプリングを作ります。SwiftUI や Motion と同じです。

## 動きを自分で持つ

`SpringState` は値とその速度を持ちます。動きを egui のメモリーではなく自分の状態に置きたいときに使います。`step(spring, target, dt)` で 1 フレーム進め、`is_at_rest(target)` で再描画をやめる時がわかります。動きは少しずつ近似せず厳密に解くので、30 fps でも 144 fps でも同じに見えます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
