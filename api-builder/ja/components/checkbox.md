# Checkbox

1 つ以上の選択肢を選び、部分選択には中間状態を表示します。

```rust
pub fn preview(ui: &mut egui::Ui) {
    with_state(ui, true, |ui, accepted: &mut bool| {
        ui.add(Checkbox::new(accepted, "Accept terms and conditions"));
    });
    with_state(ui, false, |ui, notify: &mut bool| {
        ui.add(Checkbox::new(notify, "Email me about updates"));
    });
    let mut off = false;
    ui.add_enabled(false, Checkbox::new(&mut off, "Disabled"));
}
```

## すべて選択

子の一部だけが選ばれているとき、親は中間状態になります。

```rust
pub fn select_all(ui: &mut egui::Ui) {
    with_state(ui, [true, false, true], |ui, items: &mut [bool; 3]| {
        let checked = items.iter().filter(|c| **c).count();
        let mut all = checked == items.len();
        // A dash while only some are checked.
        let some = checked > 0 && !all;
        let parent = Checkbox::new(&mut all, "All files").indeterminate(some);
        if ui.add(parent).changed() {
            *items = [all; 3];
        }
        ui.indent("files", |ui| {
            for (item, name) in items.iter_mut().zip(["notes.md", "draft.pdf", "photo.png"]) {
                ui.add(Checkbox::new(item, name));
            }
        });
    });
}
```

## API

### `Checkbox`

```rust
impl<'a> Checkbox<'a> {
    pub fn new(checked: &'a mut bool, label: impl Into<String>) -> Self
    pub fn without_text(checked: &'a mut bool) -> Self
    pub fn style(mut self, style: CheckboxStyle) -> Self
    pub fn indeterminate(mut self, indeterminate: bool) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | 横にラベルのあるチェックボックス。クリックで `bool` を反転し、ラベルのクリックでも同じ。 |
| `without_text` | ラベルのない箱だけ。 |
| `style` | 見た目。`from_theme` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `indeterminate` | 一部だけチェックされたグループとして横線を表示する。クリックするとチェックされる。 |
| `aria_label` | スクリーンリーダーが読む名前。`aria-label` と同じで、描画されない。 |

最小の例：

```rust
pub fn checkbox(ui: &mut Ui, agreed: &mut bool) {
    ui.add(Checkbox::new(agreed, "I agree to the terms"));
}
```

## スタイル

スタイルはただのデータ。`from_theme` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて作る。フィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }` でどれでも変更し、`.style()` に渡す。

### `CheckboxStyle`

```rust
impl CheckboxStyle {
    pub fn from_theme(ui: &Ui, size: CheckboxSize, color: Option<Color>) -> Self
}
```

| メソッド | 説明 |
| --- | --- |
| `from_theme` | テーマのサイズ別のチェックボックス。チェック時は色で塗る。既定はプライマリ色。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `box_size` | `f32` | 箱のサイズ。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `checked_fill` | `Color32` | チェック時の箱の色。 |
| `border_color` | `Color32` | 未チェック時の箱の枠線。 |
| `check_color` | `Color32` | チェックマークの色。 |
| `label_style` | `text::TextStyle` | ラベル文字のスタイル。 |
| `gap` | `f32` | 箱とラベルの間隔。 |
| `focus_ring` | `FocusRing` | キーボードフォーカスがあるときに描くリング。 |

## アクセシビリティ

- **読み上げ：** チェックボックス。チェックの有無を伝えます。
- **キーボード：** Tab で止まり、Space で切り替えます。Enter はフォーム送信のために空けてあり、切り替えません。
- **名前の出どころ：** ラベル、または代わりに `aria_label`。ラベルのクリックでも切り替わります。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
