# Window

ヘッダーと閉じるボタンを備えた、移動できるフローティングパネル。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, false, |ui, open: &mut bool| {
        if button::render(ui, "Open window", button::Style::new_outline_md(theme), Default::default()).clicked() {
            *open = true;
        }
        if *open {
            let id = ui.scope_id().with("window");
            window::render(
                ui.ctx(),
                id,
                Some(open),
                |ui, _| {
                    ui.label("Inspector");
                },
                |ui, _| {
                    // The body has no padding of its own, so give it some.
                    egui::Frame::NONE
                        .inner_margin(egui::Margin {
                            left: 12,
                            right: 12,
                            top: 4,
                            bottom: 12,
                        })
                        .show(ui, |ui| {
                            ui.label("Drag the header to move the window.");
                        });
                },
                window::Style::new(theme),
                window::Options {
                    init_pos: ui.min_rect().left_top() + egui::vec2(0.0, 48.0),
                    ..Default::default()
                },
            );
        }
    });
}
```

## API

```rust
pub fn render(
    ctx: &Context,
    id: egui::Id,
    mut open: Option<&mut bool>,
    title: impl FnOnce(&mut Ui, &mut WindowState),
    content: impl FnOnce(&mut Ui, &mut WindowState),
    style: Style,
    options: Options<'_>,
)
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ctx` | `&Context` | `egui::Context`。独自のレイヤーに描画する。 |
| `id` | `egui::Id` | 位置とサイズをフレーム間で保持する。 |
| `open` | `Option<&mut bool>` | 開いているか。閉じるボタンが `false` にする。`None` なら閉じるボタンがない。 |
| `title` | `impl FnOnce(&mut Ui, &mut WindowState)` | ヘッダーのタイトルを描く。 |
| `content` | `impl FnOnce(&mut Ui, &mut WindowState)` | 本文を描く。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options<'_>` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn window(ctx: &egui::Context, theme: &Theme, open: &mut bool) {
    window::render(
        ctx,
        egui::Id::unique("inspector"),
        Some(open),
        |ui, _| {
            ui.label("Inspector");
        },
        |ui, _| {
            ui.label("Window content");
        },
        window::Style::new(theme),
        window::Options::default(),
    );
}
```

### `WindowState`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `pos` | `egui::Pos2` | 現在の位置。 |
| `is_collapsed` | `bool` | 折りたたまれているか。 |
| `is_open` | `bool` | 開いているか。 |
| `min_size` | `egui::Vec2` | リサイズできる最小のサイズ。 |
| `header_title_width` | `f32` | タイトルの幅。 |

## Style

プリセット：`new`。フィールドはすべて公開されているので、渡す前にプリセットを変更できる。

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 塗り、枠線、余白、影。 |
| `header_frame` | `egui::Frame` | ヘッダーの枠。 |
| `min_width` | `Option<f32>` | リサイズできる最小の幅。`None` ならヘッダーの幅。 |
| `min_height` | `Option<f32>` | リサイズできる最小の高さ。`None` ならヘッダーと内容の高さ。 |
| `width` | `Option<f32>` | リサイズできない固定幅。`None` ならリサイズできる。 |
| `height` | `Option<f32>` | リサイズできない固定の高さ。`None` ならリサイズできる。 |
| `header_height` | `f32` | ヘッダーの高さ。 |
| `close_button_style` | `icon_button::Style` | 閉じるボタンのスタイル。 |

## Options

| フィールド | 型 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `init_pos` | `egui::Pos2` | `pos2(150.0, 150.0)` | 最初に表示する位置。 |
| `collapsible` | `bool` | `true` | 折りたためるか。 |
| `close_aria_label` | `&'a str` | `"Close"` | 閉じるボタンのスクリーンリーダー用の名前。 |
| `collapse_aria_label` | `&'a str` | `"Collapse"` | 折りたたみボタンのスクリーンリーダー用の名前。 |

## アクセシビリティ

- **読み上げ：** ヘッダーに折りたたみボタン（開閉を伝える開閉ボタン）と閉じるボタンがあります。
- **キーボード：** ヘッダーのボタンはそれぞれ Tab で止まり、Space か Enter で押します。
- **名前の出どころ：** 折りたたみボタンは `collapse_aria_label`、閉じるボタンは `close_aria_label`。タイトルは自分で描く内容です。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
