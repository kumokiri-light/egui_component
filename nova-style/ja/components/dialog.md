# Dialog

注意を向けたい判断のための集中できるスペース。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Edit profile", button::Style::new_outline_md(theme), Default::default())
            .clicked()
        {
            *open = true;
        }
        let response = dialog::render(
            ui.ctx(),
            ui.scope_id().with("dialog"),
            *open,
            |slots| {
                slots.header(|ui| {
                    modal::render_header(ui, theme, "Edit profile", Default::default());
                });
                slots.body(|ui| {
                    let muted = text::Style::new(theme).color(theme.colors.gray.l6);
                    let body = "Make changes to your profile here. Save when you're done.";
                    text::render(ui, body, muted, Default::default());
                });
                slots.footer(|ui| {
                    ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                        // `ui.close()` asks the dialog to close, like the close button.
                        if button::render(ui, "Save", button::Style::new_solid_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                        if button::render(ui, "Cancel", button::Style::new_outline_md(theme), Default::default())
                            .clicked()
                        {
                            ui.close();
                        }
                    });
                });
            },
            dialog::Style::new(theme),
            Default::default(),
        );
        if response.should_close() {
            *open = false;
        }
    });
}
```

## API

```rust
pub fn render<'a, R>(
    ctx: &Context,
    id: impl std::hash::Hash + std::fmt::Debug,
    open: bool,
    renderer: impl FnOnce(&mut Slots<'a>) -> R,
    style: Style,
    options: Options<'_>,
) -> DialogResponse<R>
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ctx` | `&Context` | `egui::Context`。独自のレイヤーに描画する。 |
| `id` | `impl std::hash::Hash + std::fmt::Debug` | フォーカスとサイズをフレーム間で保持する。 |
| `open` | `bool` | 表示するか。`should_close()` のときに `false` にする。 |
| `renderer` | `impl FnOnce(&mut Slots<'a>) -> R` | `Slots` でヘッダー、本文、フッターを描く。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn dialog(ui: &mut Ui, theme: &Theme, open: &mut bool) {
    let response = dialog::render(
        ui.ctx(),
        "confirm",
        *open,
        |slots| {
            slots.header(|ui| {
                modal::render_header(ui, theme, "Delete file?", Default::default());
            });
            slots.body(|ui| {
                ui.label("This cannot be undone.");
            });
        },
        dialog::Style::new(theme),
        dialog::Options::default(),
    );
    if response.should_close() {
        *open = false;
    }
}
```

### `DialogResponse`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `inner` | `Option<R>` | 描画中に内容のクロージャが返した値。 |
| `response` | `Option<egui::Response>` | 描画中のダイアログ領域の `Response`。 |

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 塗り、枠線、余白、影。 |
| `size` | `(f32, f32)` | 幅と高さ。高さが `0.0` なら内容に合わせる。 |
| `backdrop_color` | `egui::Color32` | 背後のページに重ねる色。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | `aria-label` にあたるスクリーンリーダー用の名前。描画はされない。 |
| `close_on_escape` | `bool` | `true` | Escape で閉じるよう求める。 |
| `close_on_backdrop` | `bool` | `true` | 背景のクリックで閉じるよう求める。 |

## アクセシビリティ

- **読み上げ：** モーダルダイアログ。
- **キーボード：** 開くとフォーカスが中へ移り、Tab と Shift+Tab は中で循環し、閉じると開いたコントロールに戻ります。`close_on_escape` を切っていなければ Escape で閉じるよう求めます。
- **名前の出どころ：** 見出しに `modal::render_header` を使うときはそのタイトル、それ以外は `aria_label`。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
