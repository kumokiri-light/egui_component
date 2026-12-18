# Virtual List

表示範囲付近の行だけを描画し、数千行のリストにも対応。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    scroll_area::render(
        ui,
        "rows",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            ui.set_width(ui.available_width());
            // Only the rows in view are laid out.
            virtual_list::render(ui, "rows", virtual_list::Options::default(), 1..=10_000, |i| *i, |ui, i| {
                ui.label(format!("Row {i}"));
            });
        },
        scroll_area::Style::new_with_frame(theme).min_height(240.0).max_height(240.0),
        Default::default(),
    );
}
```

## API

```rust
pub fn render<T, K: egui::AsIdSalt>(
    ui: &mut Ui,
    id_salt: impl egui::AsIdSalt,
    options: Options,
    rows: impl IntoIterator<Item = T>,
    key: impl Fn(&T) -> K,
    mut row: impl FnMut(&mut Ui, T),
) -> egui::Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id_salt` | `impl egui::AsIdSalt` | 測った行の高さをフレーム間で保持する。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |
| `rows` | `impl IntoIterator<Item = T>` | 行のデータ。 |
| `key` | `impl Fn(&T) -> K` | 行を区別し、他の行が動いても測った高さを保てるようにする。 |
| `row` | `impl FnMut(&mut Ui, T)` | 1 行を描く。 |

最小の例：

```rust
pub fn virtual_list(ui: &mut Ui) {
    let options = virtual_list::Options::default();
    virtual_list::render(
        ui,
        "rows",
        options,
        1..=10_000,
        |i| *i,
        |ui, i| {
            ui.label(format!("Row {i}"));
        },
    );
}
```

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `overscan` | `f32` | `120.0` | 表示範囲の各端からどこまで先の行を描くか。 |
| `estimated_height` | `f32` | `24.0` | 測る前の行の高さ。 |
| `anchor` | `bool` | `true` | 上の行の高さが変わっても、表示中の内容を動かさない。 |

## アクセシビリティ

- **読み上げ：** 固有の役割はありません。表示範囲の近くに描かれた行だけが存在するので、スクリーンリーダーが読めるのもその行だけです。
- **キーボード：** 自身はフォーカスを受けません。
- **名前の出どころ：** なし。


