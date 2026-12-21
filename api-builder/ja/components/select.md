# Select

コンパクトな選択肢から項目を選べます。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let fruits = ["Apple", "Banana", "Blueberry", "Grapes", "Pineapple"];
    with_state(ui, None, |ui, picked: &mut Option<usize>| {
        let style = SelectStyle {
            width: Some(200.0),
            ..SelectStyle::builder().build(ui)
        };
        let text = picked.map_or("", |i| fruits[i]);
        // Clicking an item closes the popup.
        Select::new("fruit", text)
            .style(style)
            .hint_text("Select a fruit")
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
                ..SelectStyle::builder().size(size).build(ui)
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
    pub fn hint_text(mut self, hint_text: impl Into<String>) -> Self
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
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `hint_text` | 何もないときに表示する。 |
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

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `SelectStyle`

```rust
impl SelectStyle {
    pub fn builder() -> SelectStyleBuilder
}

impl SelectStyleBuilder {
    pub fn size(mut self, size: SelectSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> SelectStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの色とサイズのセレクト。同じサイズのボタンと同じ高さで、色は開いたときの枠線に使う。 |
| `size` | サイズ。設定しなければ `Md`。 |
| `color` | テーマの色スケール（`colors.red` など）。`None` で既定の色。 |
| `font_family` | 描くフォント。名前は `font::set_default` と同じ。設定しなければ既定のフォント。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |
| `min_height` | `f32` | 高さ。中身と `inner_margin` がそれ以上を必要とするときは高くなる。 |
| `inner_margin` | `egui::Margin` | 端と中身の間の余白。上下は `min_height` より高くなるときだけ効く。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `font` | `egui_component::font::Font` | 文字のフォント：`family`（`font::set_default` と同じフォント名。`None` は既定のフォント）、`size`、`weight`。 |
| `icon_size` | `f32` | アイコンのサイズ。 |
| `icon_spacing` | `f32` | 文字と矢印の間隔。 |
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
