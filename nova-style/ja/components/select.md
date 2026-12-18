# Select

コンパクトな選択肢から項目を選べます。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let fruits = ["Apple", "Banana", "Blueberry", "Grapes", "Pineapple"];
    with_state(ui, None, |ui, picked: &mut Option<usize>| {
        let style = select::Style::new(theme, None, SelectSize::Md).width(Some(200.0));
        let id = ui.scope_id().with("fruit");
        let text = picked.map_or("", |i| fruits[i]);
        let options = select::Options::default().placeholder("Select a fruit");
        select::render(ui, id, text, style.clone(), options, |ui| {
            for (index, fruit) in fruits.into_iter().enumerate() {
                if select::render_item(ui, fruit, *picked == Some(index), &style, theme).clicked() {
                    *picked = Some(index);
                    egui::Popup::close_id(ui.ctx(), id);
                }
            }
        });
    });
}
```

## サイズ

ボタンや入力と同じ高さの 4 サイズ。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (size, label) in [
            (SelectSize::Xs, "Extra small"),
            (SelectSize::Sm, "Small"),
            (SelectSize::Md, "Medium"),
            (SelectSize::Lg, "Large"),
        ] {
            let style = select::Style::new(theme, None, size).width(Some(128.0));
            select::render(ui, ui.scope_id().with(label), label, style, Default::default(), |_| {});
        }
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    id: egui::Id,
    selected_text: &str,
    style: Style,
    options: Options<'_>,
    menu_render: impl FnOnce(&mut Ui),
) -> Response

pub fn render_item(
    ui: &mut Ui,
    text: &str,
    selected: bool,
    style: &Style,
    theme: &Theme,
) -> Response
```

| 関数 | 説明 |
| --- | --- |
| `render` | トリガーとポップアップを描く。 |
| `render_item` | ポップアップの項目を 1 つ描く。`menu_render` の中で呼ぶ。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id` | `egui::Id` | ポップアップが開いているかを保持する。 |
| `selected_text` | `&str` | トリガーの文字。空ならプレースホルダーを表示する。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |
| `menu_render` | `impl FnOnce(&mut Ui)` | ポップアップの項目を描く。 |

最小の例：

```rust
pub fn select(ui: &mut Ui, theme: &Theme, picked: &mut usize) {
    let fruits = ["Apple", "Banana"];
    let id = ui.scope_id().with("fruit");
    let style = select::Style::new(theme, None, select::SelectSize::Md);
    select::render(
        ui,
        id,
        fruits[*picked],
        style.clone(),
        Default::default(),
        |ui| {
            for (index, fruit) in fruits.into_iter().enumerate() {
                if select::render_item(ui, fruit, *picked == index, &style, theme).clicked() {
                    *picked = index;
                    egui::Popup::close_id(ui.ctx(), id);
                }
            }
        },
    );
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `height` | `f32` | 高さ。 |
| `padding_x` | `f32` | 内容の左右の余白。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `text_size` | `f32` | 文字サイズ。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `gap` | `f32` | 文字と矢印の間隔。 |
| `width` | `Option<f32>` | 固定幅。`None` なら内容に合わせる。 |
| `palette` | `InputPalette` | 状態ごとの背景、文字、枠線の色。 |
| `arrow_icon_size` | `f32` | 矢印のサイズ。 |
| `arrow_icon_color` | `Color32` | 矢印の色。 |
| `popup_align` | `egui::RectAlign` | トリガーに対してポップアップを開く位置。 |
| `popup_gap` | `f32` | トリガーとポップアップの間隔。 |
| `popup_frame` | `egui::Frame` | ポップアップの枠。 |
| `popup_max_height` | `f32` | この高さを超えるとポップアップがスクロールする。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `placeholder` | `&'a str` | `"Select..."` | 何も入っていないときに表示する文字。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `is_invalid` | `bool` | `false` | 無効な値の枠線を描き、スクリーンリーダーに値が無効だと伝える。 |
| `popup_close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | ポップアップを閉じるタイミング。 |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |

## アクセシビリティ

- **読み上げ：** コンボボックスで、値は選択中のテキストです。開閉と、`is_invalid` のときは無効であることを伝えます。選択肢はリストの項目で、選んだものが選択済みになります。
- **キーボード：** Space、Enter か矢印キーで開き、選択中の選択肢にフォーカスします。中では上下の矢印で移動して循環し、Home と End で端へ、Space か Enter で選び、Tab で閉じてトリガーに戻ります。
- **名前の出どころ：** `aria_label`、または外側の `field` のラベル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
