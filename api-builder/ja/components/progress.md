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
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |

最小の例：

```rust
pub fn progress(ui: &mut Ui) {
    ui.add(Progress::new(Some(0.4)).aria_label("Upload"));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `ProgressStyle`

```rust
impl ProgressStyle {
    pub fn from_theme(ui: &Ui) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマのバー。スライダーのトラックと同じ細さ。 |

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


