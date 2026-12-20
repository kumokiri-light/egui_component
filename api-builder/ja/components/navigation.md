# Navigation

サイドバーや目次に適した、キーボード対応のナビゲーション。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        Navigation::new("Settings").show(ui, |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                if ui.add(NavigationItem::new(label).current(*current == index)).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

## API

### `Navigation`

```rust
impl Navigation {
    pub fn new(aria_label: impl Into<String>) -> Self
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | スクリーンリーダー用にこの名前を持つナビゲーションのランドマーク。 |
| `show` | 中に項目を描く。 |

### `NavigationItem`

```rust
impl NavigationItem {
    pub fn new(label: impl Into<String>) -> Self
    pub fn current(mut self, current: bool) -> Self
    pub fn current_kind(mut self, kind: Current) -> Self
    pub fn style(mut self, style: NavigationItemStyle) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この文字の項目。 |
| `current` | 現在のページや場所として示す。 |
| `current_kind` | 現在の項目をスクリーンリーダーがどう伝えるか：ページ、場所、ステップ。 |
| `style` | 見た目。既定は `NavigationItemStyle::builder().build(ui)`。 |

最小の例：

```rust
pub fn navigation(ui: &mut Ui, page: &mut usize) {
    Navigation::new("Main").show(ui, |ui| {
        for (index, label) in ["Home", "Settings"].into_iter().enumerate() {
            let item = NavigationItem::new(label).current(*page == index);
            if ui.add(item).clicked() {
                *page = index;
            }
        }
    });
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `NavigationItemStyle`

```rust
impl NavigationItemStyle {
    pub fn builder() -> NavigationItemStyleBuilder
}

impl NavigationItemStyleBuilder {
    pub fn build(self, ui: &Ui) -> NavigationItemStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |
| `min_height` | `f32` | 高さ。中身と `inner_margin` がそれ以上を必要とするときは高くなる。 |
| `inner_margin` | `egui::Margin` | 端と中身の間の余白。上下は `min_height` より高くなるときだけ効く。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `text` | `text::TextStyle` | 文字のスタイル。 |
| `selected_fill` | `Color32` | 現在の項目の背景。 |
| `hover_fill` | `Color32` | ポインターが乗ったほかの項目の背景。 |
| `selected_hover_fill` | `Color32` | ポインターが乗った現在の項目の背景。 |
| `selected_text_color` | `Color32` | 現在の項目の文字色。 |

## アクセシビリティ

- **読み上げ：** 各項目はリンクで、現在のものは `aria-current` のように示されます。`Navigation` は `<nav>` のようなナビゲーションのランドマークを作ります。
- **キーボード：** 各項目は Tab で止まり、Space か Enter で開きます。
- **名前の出どころ：** 項目はその文字。`Navigation` はランドマークに `new` に渡した名前を付けます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
