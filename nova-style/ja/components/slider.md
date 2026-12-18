# Slider

ポインターやキーボードで範囲内の値を調整します。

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

## ステップ

`step` を指定すると値が刻みに合わせて動きます。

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

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `value` | `&mut f32` | 値。ユーザーがドラッグすると書き込まれる。 |
| `range` | `RangeInclusive<f32>` | 最小値と最大値。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn slider(ui: &mut Ui, theme: &Theme, volume: &mut f32) {
    let options = slider::Options::default().aria_label("Volume");
    slider::render(ui, volume, 0.0..=100.0, slider::Style::new(theme), options);
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `width` | `f32` | 幅。 |
| `height` | `f32` | ポインターに反応する領域の高さ。 |
| `track_height` | `f32` | トラックの太さ。 |
| `thumb_radius` | `f32` | つまみの半径。 |
| `track_color` | `Color32` | 空のトラックの色。 |
| `fill_color` | `Color32` | 埋まった部分の色。 |
| `thumb_color` | `Color32` | つまみの色。 |
| `thumb_stroke` | `egui::Stroke` | つまみの枠線。 |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `step` | `Option<f32>` | `None` | 矢印キー 1 回で動く量。ドラッグはステップに揃えない。 |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |

## アクセシビリティ

- **読み上げ：** スライダー。値、範囲、刻みを伝えます。
- **キーボード：** Tab で止まります。矢印キーで 1 刻み動き、Home と End で端へ行きます。
- **名前の出どころ：** `aria_label`、または外側の `field` のラベル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
