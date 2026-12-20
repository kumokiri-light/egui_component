# Slider

ポインターやキーボードで範囲内の値を調整します。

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

## ステップ

`step` を指定すると値が刻みに合わせて動きます。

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

| メソッド | 説明 |
| --- | --- |
| `new` | ユーザーがドラッグすると、範囲の最小値から最大値の間で値を書き込む。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `step` | 矢印キー 1 回で動く量。ドラッグは刻みに合わせない。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |

最小の例：

```rust
pub fn slider(ui: &mut Ui, volume: &mut f32) {
    ui.add(Slider::new(volume, 0.0..=100.0).aria_label("Volume"));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `SliderStyle`

```rust
impl SliderStyle {
    pub fn builder() -> SliderStyleBuilder
}

impl SliderStyleBuilder {
    pub fn build(self, ui: &Ui) -> SliderStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのスライダー：プライマリ色で縁取った明るいつまみ。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `width` | `f32` | 幅。 |
| `height` | `f32` | ポインターに反応する領域の高さ。 |
| `track_height` | `f32` | トラックの太さ。 |
| `thumb_radius` | `f32` | つまみの半径。 |
| `track_fill` | `Color32` | 空のトラックの色。 |
| `fill` | `Color32` | 埋まった部分の色。 |
| `thumb_fill` | `Color32` | つまみの色。 |
| `thumb_stroke` | `egui::Stroke` | つまみの枠線。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** 値、範囲、刻みを持つスライダー。
- **キーボード：** Tab で止まります。矢印キーで 1 刻み動き、Home と End で端へ移ります。
- **名前の出どころ：** `aria_label`、または外側の `Field` のラベル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
