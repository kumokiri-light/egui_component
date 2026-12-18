# Tooltip

必要なときに表示する便利なヒント。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    let response = button::render(ui, "Hover", button::Style::new_outline_md(theme), Default::default());
    tooltip::render(
        &response,
        |ui| {
            text::render(ui, "Add to library", text::Style::new(theme), Default::default());
        },
        &tooltip::Style::new(theme),
        Default::default(),
    );
}
```

## API

```rust
pub fn render(target: &Response, content: impl FnOnce(&mut Ui), style: &Style, options: Options)
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `target` | `&Response` | 表示の対象となる response。 |
| `content` | `impl FnOnce(&mut Ui)` | ツールチップの内容を描く。 |
| `style` | `&Style` | 見た目。プリセットから始める。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn tooltip(ui: &mut Ui, theme: &Theme) {
    let response = button::render(
        ui,
        "Hover",
        button::Style::new_outline_md(theme),
        Default::default(),
    );
    tooltip::render(
        &response,
        |ui| {
            ui.label("Add to library");
        },
        &tooltip::Style::new(theme),
        Default::default(),
    );
}
```

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | ポップアップを閉じるタイミング。 |

## アクセシビリティ

- **読み上げ：** 固有の役割のないポップアップで、ターゲットの説明としては結び付けられません。
- **キーボード：** ホバーだけでなく、ターゲットがキーボードフォーカスを持つ間も表示されます。Escape で、フォーカスかポインターが離れるまで隠れます。
- **名前の出どころ：** なし。アイコンだけのターゲットには自分で名前を付けます。


