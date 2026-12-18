# Navigation

サイドバーや目次に適した、キーボード対応のナビゲーション。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        navigation::group(ui, "Settings", |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                let style = navigation::Style::new(theme);
                if navigation::render(ui, label, *current == index, style, Default::default()).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

## API

```rust
pub fn group<R>(ui: &mut Ui, label: &str, add_contents: impl FnOnce(&mut Ui) -> R) -> R

pub fn render(ui: &mut Ui, label: &str, current: bool, style: Style, options: Options) -> Response
```

| 関数 | 説明 |
| --- | --- |
| `group` | 中で描いた項目を 1 つのナビゲーションランドマークにまとめる。 |
| `render` | 項目を 1 つ描く。 |

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `label` | `&str` | 項目の文字。 |
| `current` | `bool` | 現在の項目か。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn navigation(ui: &mut Ui, theme: &Theme, page: &mut usize) {
    for (index, label) in ["Home", "Settings"].into_iter().enumerate() {
        let style = navigation::Style::new(theme);
        if navigation::render(ui, label, *page == index, style, Default::default()).clicked() {
            *page = index;
        }
    }
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `height` | `f32` | 項目の高さ。 |
| `padding` | `f32` | 文字の左右の余白。 |
| `radius` | `u8` | 角丸。 |
| `text` | `text::Style` | 文字のスタイル。 |
| `selected_background` | `Color32` | 現在の項目の背景。 |
| `hover_background` | `Color32` | ポインターが乗った他の項目の背景。 |
| `selected_hover_background` | `Color32` | ポインターが乗った現在の項目の背景。 |
| `selected_color` | `Color32` | 現在の項目の文字色。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `current_kind` | `Current` | `Current::Page` | スクリーンリーダーが現在の項目をどう読むか：page、location、step。 |

## アクセシビリティ

- **読み上げ：** 各項目はリンクで、現在の項目は `aria-current` のように示されます。`group` はナビゲーションのランドマークを作ります（`<nav>` と同様）。
- **キーボード：** 各項目が Tab で止まり、Space か Enter で開きます。
- **名前の出どころ：** 項目のテキスト。`group` は引数 `label` でランドマークに名前を付けます。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
