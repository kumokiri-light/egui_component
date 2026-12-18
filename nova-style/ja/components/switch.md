# Switch

オン・オフを直接切り替える設定用の操作。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, true, |ui, on: &mut bool| {
        field::render(
            ui,
            "Airplane mode",
            |ui| switch::render(ui, on, switch::Style::new(theme), Default::default()),
            field::Style::new(theme),
        );
    });
}
```

## サイズとカラー

3 つのサイズ、任意のカラースケール、無効状態。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 22.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for style in [
            switch::Style::new_sm(theme),
            switch::Style::new_md(theme),
            switch::Style::new_lg(theme),
            switch::Style::new_md_color(theme, theme.colors.green),
        ] {
            with_state(ui, true, |ui, on: &mut bool| {
                switch::render(ui, on, style, switch::Options::default().aria_label("Wi-Fi"));
            });
        }
        let mut off = false;
        let disabled = switch::Options::default().disabled(true).aria_label("Disabled");
        switch::render(ui, &mut off, switch::Style::new(theme), disabled);
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, on: &mut bool, style: Style, options: Options<'_>) -> Response
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `on` | `&mut bool` | 値。クリックで反転する。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn switch(ui: &mut Ui, theme: &Theme, dark_mode: &mut bool) {
    let options = switch::Options::default().aria_label("Dark mode");
    switch::render(ui, dark_mode, switch::Style::new_md(theme), options);
}
```

## Style

プリセット：`new` `new_sm` `new_md` `new_lg`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。 多くは `new_sm_color` のような `_color` 付きの版もあり、テーマのカラースケールで色を付ける。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | キーボードフォーカス中に描くリング。 |
| `height` | `f32` | トラックの高さ。 |
| `width` | `f32` | トラックの幅。 |
| `on_bg` | `Color32` | オンのときのトラックの色。 |
| `off_bg` | `Color32` | オフのときのトラックの色。 |
| `knob_color` | `Color32` | つまみの色。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |

## アクセシビリティ

- **読み上げ：** スイッチ。オンかオフかを伝えます。
- **キーボード：** Tab で止まり、Space で切り替えます。Enter はフォームの送信のために空けてあります。
- **名前の出どころ：** `aria_label`、または外側の `field` のラベル。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
