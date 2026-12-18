# Scroll Area

あふれるコンテンツに専用のスクロール領域を。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    scroll_area::render(
        ui,
        "tags",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            ui.set_width(ui.available_width());
            text::render(ui, "Tags", text::Style::new(theme).size(theme.text_size.md), Default::default());
            ui.add_space(8.0);
            for index in (1..=40).rev() {
                ui.label(format!("v1.2.0-beta.{index}"));
                separator::render(ui, 1.0);
            }
        },
        scroll_area::Style::new_with_frame(theme).max_height(240.0),
        Default::default(),
    );
}
```

## API

```rust
pub fn scroll_to_bottom(ctx: &Context, id: Id)

pub fn render(
    ui: &mut Ui,
    id_salt: impl egui::AsIdSalt,
    scroll_axes: ScrollAxes,
    renderer: impl FnOnce(&mut Ui),
    style: Style,
    options: Options,
) -> Response

pub fn mutate_style(ctx: &Context)
```

| 関数 | 説明 |
| --- | --- |
| `scroll_to_bottom` | この id の領域を次のフレームで一番下までスクロールする。 |
| `render` | スクロール領域を描く。 |
| `mutate_style` | このクレートのスクロールバーのスタイルを context 全体に適用する。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id_salt` | `impl egui::AsIdSalt` | スクロール位置をフレーム間で保持する。 |
| `scroll_axes` | `ScrollAxes` | 縦、横、または両方。 |
| `renderer` | `impl FnOnce(&mut Ui)` | 内容を描く。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn scroll_area(ui: &mut Ui, theme: &Theme) {
    scroll_area::render(
        ui,
        "log",
        scroll_area::ScrollAxes::Vertical,
        |ui| {
            for line in 1..=100 {
                ui.label(format!("Line {line}"));
            }
        },
        scroll_area::Style::new_with_frame(theme).max_height(200.0),
        scroll_area::Options::default(),
    );
}
```

## Style

プリセット：`new` `new_with_frame`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `outer_frame` | `Frame` | 領域の周りの枠線と背景。 |
| `inner_frame` | `Frame` | スクロールする範囲の内側で、内容の周りに取る余白。 |
| `max_height` | `Option<f32>` | この高さまで伸びる。`None` なら残りの空間。 |
| `min_height` | `Option<f32>` | 最小の高さ。 |
| `auto_shrink` | `[bool; 2]` | 内容が少ないときに各方向を縮めるか。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `scroll_offset` | `Option<egui::Vec2>` | `None` | このオフセットまでスクロールする。 |
| `stick_to_bottom` | `bool` | `false` | 内容が増えても、ユーザーが上にスクロールするまで一番下に留まる。 |
| `global_style` | `bool` | `false` | スクロールバーのスタイルを、`mutate_style` が設定する context に任せる。 |

## アクセシビリティ

- **読み上げ：** 固有の役割はなく、中身がそのまま読まれます。
- **キーボード：** 自身はフォーカスを受けません。中のコントロールにフォーカスが移ると、そこまでスクロールします。
- **名前の出どころ：** なし。


