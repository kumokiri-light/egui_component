# Select

コンパクトな選択肢から項目を選べます。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let fruits = ["Apple", "Banana", "Blueberry", "Grapes", "Pineapple"];
    with_state(ui, None, |ui, picked: &mut Option<usize>| {
        let style = SelectStyle {
            width: Some(200.0),
            ..SelectStyle::from_theme(ui, None, SelectSize::Md)
        };
        let text = picked.map_or("", |i| fruits[i]);
        // Clicking an item closes the popup.
        Select::new("fruit", text)
            .style(style)
            .placeholder("Select a fruit")
            .show(ui, |ui| {
                for (index, fruit) in fruits.into_iter().enumerate() {
                    if ui.add(SelectItem::new(fruit, *picked == Some(index))).clicked() {
                        *picked = Some(index);
                    }
                }
            });
    });
}
```

## サイズ

ボタンや入力と同じ高さの 4 サイズ。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (size, label) in [
            (SelectSize::Xs, "Extra small"),
            (SelectSize::Sm, "Small"),
            (SelectSize::Md, "Medium"),
            (SelectSize::Lg, "Large"),
        ] {
            let style = SelectStyle {
                width: Some(128.0),
                ..SelectStyle::from_theme(ui, None, size)
            };
            Select::new(label, label).style(style).show(ui, |_| {});
        }
    });
}
```

## API

### `Select`

```rust
impl Select {
    pub fn new(id_salt: impl egui::AsIdSalt, selected_text: impl Into<String>) -> Self
    pub fn style(mut self, style: SelectStyle) -> Self
    pub fn placeholder(mut self, placeholder: impl Into<String>) -> Self
    pub fn invalid(mut self, invalid: bool) -> Self
    pub fn close_behavior(mut self, behavior: PopupCloseBehavior) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> Id
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<Option<R>>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この文字を表示するセレクト。文字が空ならプレースホルダーを表示する。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `placeholder` | 何もないときに表示する。 |
| `invalid` | 無効の枠線を描き、値が無効だとスクリーンリーダーに伝える。 |
| `close_behavior` | ポップアップが閉じるタイミング。既定ではクリックで閉じる。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |
| `popup_id` | ポップアップの id。`egui::Popup::open_id` や `close_id` などに使う。 |
| `show` | トリガーを描き、開いている間は項目のポップアップを描く。開いている間クロージャの値は `Some`。 |

### `SelectItem`

```rust
impl SelectItem {
    pub fn new(text: impl Into<String>, selected: bool) -> Self
    pub fn style(mut self, style: SelectStyle) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この文字の項目。選ばれているものは示される。クリックするとポップアップが閉じる。 |
| `style` | 見た目。既定は外側の `Select` のスタイル。 |

最小の例：

```rust
pub fn select(ui: &mut Ui, picked: &mut usize) {
    let fruits = ["Apple", "Banana"];
    Select::new("fruit", fruits[*picked]).show(ui, |ui| {
        for (index, fruit) in fruits.into_iter().enumerate() {
            if ui.add(SelectItem::new(fruit, *picked == index)).clicked() {
                *picked = index;
            }
        }
    });
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `SelectStyle`

```rust
impl SelectStyle {
    pub fn from_theme(ui: &Ui, color: Option<Color>, size: SelectSize) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマの色とサイズのセレクト。同じサイズのボタンと同じ高さで、色は開いたときの枠線に使う。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |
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
| `item_hover_fill` | `Color32` | ポインターが乗った項目の背景。 |
| `item_corner_radius` | `CornerRadius` | 項目の角丸。 |

## アクセシビリティ

- **読み上げ：** 値が選んだ文字のコンボボックス。開閉が示され、`invalid` で無効と示されます。項目はリストの選択肢で、選ばれたものが選択済みと示されます。
- **キーボード：** Space、Enter、矢印キーで開き、選ばれた項目にフォーカスします。中では上下の矢印で移動して端で折り返し、Home と End で端へ移り、Space か Enter で選び、Tab で閉じてトリガーに戻ります。
- **名前の出どころ：** `aria_label`、または外側の `Field` のラベル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
