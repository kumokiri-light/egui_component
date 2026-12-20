# Virtual List

表示範囲付近の行だけを描画し、数千行のリストにも対応。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    ScrollArea::vertical()
        .id_salt("rows")
        .style(ScrollAreaStyle::builder().framed(true).build(ui))
        .min_height(240.0)
        .max_height(240.0)
        .show(ui, |ui| {
            ui.set_width(ui.available_width());
            // Only the rows in view are laid out.
            VirtualList::new("rows").show(ui, 1..=10_000, |i| *i, |ui, i| {
                ui.label(format!("Row {i}"));
            });
        });
}
```

## API

### `VirtualList`

```rust
impl VirtualList {
    pub fn new(id_salt: impl egui::AsIdSalt) -> Self
    pub fn overscan(mut self, overscan: f32) -> Self
    pub fn estimated_height(mut self, height: f32) -> Self
    pub fn anchor(mut self, anchor: bool) -> Self
    pub fn show<T, K: egui::AsIdSalt>(self, ui: &mut Ui, rows: impl IntoIterator<Item = T>, key: impl Fn(&T) -> K, mut row: impl FnMut(&mut Ui, T)) -> egui::Response
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | リスト。`id_salt` が測った行の高さをフレーム間で保つ。 |
| `overscan` | 表示範囲の各端から先、行を描き続ける距離。 |
| `estimated_height` | 測る前の行の高さ。 |
| `anchor` | 上の行の高さが変わっても、見えている内容を動かさない。 |
| `show` | 表示範囲の近くの行を描く。キーで行を区別し、ほかの行が動いても行が測った高さと状態を保つ。 |

最小の例：

```rust
pub fn virtual_list(ui: &mut Ui) {
    VirtualList::new("rows").show(
        ui,
        1..=10_000,
        |i| *i,
        |ui, i| {
            ui.label(format!("Row {i}"));
        },
    );
}
```

## アクセシビリティ

- **読み上げ：** 独自のロールはありません。表示範囲の近くに描いた行だけが存在するので、スクリーンリーダーが届くのもそれだけです。
- **キーボード：** 自身はフォーカスを受けません。
- **名前の出どころ：** なし。


