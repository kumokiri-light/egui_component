# Checkbox

1 つ以上の選択肢を選び、部分選択には中間状態を表示します。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, true, |ui, accepted: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Accept terms and conditions");
        checkbox::render(ui, accepted, style, options);
    });
    with_state(ui, false, |ui, notify: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Email me about updates");
        checkbox::render(ui, notify, style, options);
    });
    let mut off = false;
    let disabled = checkbox::Options::default().label("Disabled").disabled(true);
    checkbox::render(ui, &mut off, checkbox::Style::new_md(theme), disabled);
}
```

## すべて選択

子の一部だけが選ばれているとき、親は中間状態になります。

```rust
pub fn select_all(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, [true, false, true], |ui, items: &mut [bool; 3]| {
        let checked = items.iter().filter(|c| **c).count();
        let mut all = checked == items.len();
        // A dash while only some are checked.
        let options = checkbox::Options::default()
            .label("All files")
            .indeterminate(checked > 0 && !all);
        if checkbox::render(ui, &mut all, checkbox::Style::new_md(theme), options).changed()
        {
            *items = [all; 3];
        }
        ui.indent("files", |ui| {
            for (item, name) in items.iter_mut().zip(["notes.md", "draft.pdf", "photo.png"]) {
                let options = checkbox::Options::default().label(name);
                checkbox::render(ui, item, checkbox::Style::new_md(theme), options);
            }
        });
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, checked: &mut bool, style: Style, options: Options<'_>) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `checked` | `&mut bool` | 値。クリックで反転する。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn checkbox(ui: &mut Ui, theme: &Theme, agreed: &mut bool) {
    let options = checkbox::Options::default().label("I agree to the terms");
    checkbox::render(ui, agreed, checkbox::Style::new_md(theme), options);
}
```

## Style

プリセット：`new` `new_sm` `new_md` `new_lg`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。 多くは `new_sm_color` のような `_color` 付きの版もあり、テーマのカラースケールで色を付ける。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `box_size` | `f32` | ボックスのサイズ。 |
| `corner_radius` | `CornerRadius` | 角丸。 |
| `checked_bg` | `Color32` | チェック中のボックスの色。 |
| `border_color` | `Color32` | 未チェックのボックスの枠線。 |
| `check_color` | `Color32` | チェックマークの色。 |
| `label_style` | `text::Style` | ラベルの文字のスタイル。 |
| `gap` | `f32` | ボックスとラベルの間隔。 |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `indeterminate` | `bool` | `false` | 一部だけチェックされたグループに横線を表示する。クリックでチェックになる。 |
| `label` | `Option<&'a str>` | `None` | ボックスの横の文字。文字をクリックしても切り替わる。 |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |

## アクセシビリティ

- **読み上げ：** チェックボックス。オンかオフかを伝えます。
- **キーボード：** Tab で止まり、Space で切り替えます。Enter はフォームの送信のために空けてあります。
- **名前の出どころ：** `label`、または代わりに `aria_label`。ラベルをクリックしても切り替わります。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
