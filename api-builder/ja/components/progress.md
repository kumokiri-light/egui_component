# Progress

確定または不確定のタスク進捗を表示します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    ui.spacing_mut().item_spacing.y = 16.0;
    for value in [0.25, 0.6, 1.0] {
        ui.add(Progress::new(Some(value)));
    }
}
```

## 不確定

全体量がわからないときは `None` を渡します。

```rust
pub fn indeterminate(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    // `None` when the total is unknown.
    ui.add(Progress::new(None).aria_label("Loading"));
}
```

## API

### `Progress`

```rust
impl Progress {
    pub fn new(value: Option<f32>) -> Self
    pub fn style(mut self, style: ProgressStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | `0.0` から `1.0`。`None` なら量のわからない進行をアニメーションで示す。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |

最小の例：

```rust
pub fn progress(ui: &mut Ui) {
    ui.add(Progress::new(Some(0.4)).aria_label("Upload"));
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `ProgressStyle`

```rust
impl ProgressStyle {
    pub fn builder() -> ProgressStyleBuilder
}

impl ProgressStyleBuilder {
    pub fn build(self, ui: &Ui) -> ProgressStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマのバー。スライダーのトラックと同じ細さ。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `width` | `f32` | 幅。使える幅が上限。 |
| `height` | `f32` | 太さ。 |
| `track_fill` | `Color32` | 空のトラックの色。 |
| `fill` | `Color32` | 進んだ部分の色。 |

## アクセシビリティ

- **読み上げ：** 値が完了率の進捗インジケーター。量がわからない間は値を持ちません。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** `aria_label`。


