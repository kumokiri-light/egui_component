# Progress

確定または不確定のタスク進捗を表示します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    ui.spacing_mut().item_spacing.y = 16.0;
    for value in [0.25, 0.6, 1.0] {
        progress::render(ui, Some(value), progress::Style::new(theme), Default::default());
    }
}
```

## 不確定

全体量がわからないときは `None` を渡します。

```rust
pub fn indeterminate(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    // `None` when the total is unknown.
    let options = progress::Options::default().aria_label("Loading");
    progress::render(ui, None, progress::Style::new(theme), options);
}
```

## API

```rust
pub fn render(ui: &mut Ui, value: Option<f32>, style: Style, options: Options<'_>) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `value` | `Option<f32>` | `0.0`〜`1.0`。`None` なら量のわからない進行をアニメーションで示す。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn progress(ui: &mut Ui, theme: &Theme) {
    let options = progress::Options::default().aria_label("Upload");
    progress::render(ui, Some(0.4), progress::Style::new(theme), options);
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `width` | `f32` | 幅。使える幅を超えない。 |
| `height` | `f32` | 太さ。 |
| `track_color` | `Color32` | 空のトラックの色。 |
| `fill_color` | `Color32` | 埋まった部分の色。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |

## アクセシビリティ

- **読み上げ：** 進捗インジケーター。値は完了した割合（%）で、不確定のときは値がありません。
- **キーボード：** フォーカスを受けません。
- **名前の出どころ：** `aria_label`。


