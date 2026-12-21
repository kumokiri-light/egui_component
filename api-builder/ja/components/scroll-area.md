# Scroll Area

あふれるコンテンツに専用のスクロール領域を。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(220.0);
    let heading = TextStyle {
        font: Font::new(egui_component::theme::current(ui).text_size.md, FontWeight::Regular),
        ..TextStyle::builder().build(ui)
    };
    let framed = ScrollAreaStyle::builder().framed(true).build(ui);
    ScrollArea::vertical()
        .id_salt("tags")
        .style(framed)
        .max_height(240.0)
        .show(ui, |ui| {
            ui.set_width(ui.available_width());
            ui.add(Text::new("Tags").style(heading));
            ui.add_space(8.0);
            for index in (1..=40).rev() {
                ui.label(format!("v1.2.0-beta.{index}"));
                ui.add(Separator::new());
            }
        });
}
```

## API

### `ScrollArea`

```rust
impl ScrollArea {
    pub fn vertical() -> Self
    pub fn horizontal() -> Self
    pub fn both() -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: ScrollAreaStyle) -> Self
    pub fn max_height(mut self, height: f32) -> Self
    pub fn min_height(mut self, height: f32) -> Self
    pub fn auto_shrink(mut self, axes: [bool; 2]) -> Self
    pub fn scroll_offset(mut self, offset: egui::Vec2) -> Self
    pub fn stick_to_bottom(mut self, stick: bool) -> Self
    pub fn global_style(mut self, global_style: bool) -> Self
    pub fn id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| メソッド | 説明 |
| --- | --- |
| `vertical` | 上下にスクロールする領域。 |
| `horizontal` | 左右にスクロールする領域。 |
| `both` | 両方向にスクロールする領域。 |
| `id_salt` | 同じ `Ui` のスクロール領域を区別し、スクロール位置を保つ。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `max_height` | この高さまで伸びる。既定は残りの空間。 |
| `min_height` | 最小の高さ。 |
| `auto_shrink` | 内容が小さいとき各方向で縮むか。 |
| `scroll_offset` | このフレームでこの位置までスクロールする。 |
| `stick_to_bottom` | 内容が増えても一番下にとどまる。ユーザーが上にスクロールするまで。 |
| `global_style` | スクロールバーのスタイルを `mutate_style` が設定するようにコンテキストに任せる。 |
| `id` | `Ui` の中でこの `id_salt` の領域のレスポンスの id。`scroll_to_bottom` に使う。 |
| `show` | 内容を描く。レスポンスは枠を含む領域全体。 |

### 関数

```rust
pub fn scroll_to_bottom(ctx: &Context, id: Id)

pub fn mutate_style(ctx: &Context)
```

| 関数 | 説明 |
| --- | --- |
| `scroll_to_bottom` | この id の領域を次のフレームで一番下までスクロールする。 |
| `mutate_style` | このクレートのスクロールバーのスタイルをコンテキスト全体に適用する。 |

最小の例：

```rust
pub fn scroll_area(ui: &mut Ui) {
    ScrollArea::vertical()
        .id_salt("log")
        .max_height(200.0)
        .show(ui, |ui| {
            for line in 1..=100 {
                ui.label(format!("Line {line}"));
            }
        });
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `ScrollAreaStyle`

```rust
impl ScrollAreaStyle {
    pub fn builder() -> ScrollAreaStyleBuilder
}

impl ScrollAreaStyleBuilder {
    pub fn framed(mut self, framed: bool) -> Self
    pub fn build(self, ui: &Ui) -> ScrollAreaStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | ただのビューポート。`framed` ならテーマのカードの枠の中に入れる。 |
| `framed` | テーマのカード枠に入れ、少し余白をとる。設定しなければ枠のないビューポート。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `outer_frame` | `Frame` | 領域の周りの枠線と背景。 |
| `inner_frame` | `Frame` | スクロールする内側の、内容の周りの余白。 |

## アクセシビリティ

- **読み上げ：** 独自のロールはなく、中身がそのまま読まれます。
- **キーボード：** 自身はフォーカスを受けません。中のコントロールにフォーカスが移ると、それが見えるようにスクロールします。
- **名前の出どころ：** なし。


