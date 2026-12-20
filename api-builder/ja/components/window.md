# Window

ヘッダーと閉じるボタンを備えた、移動できるフローティングパネル。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    with_state(ui, false, |ui, open: &mut bool| {
        if ui.add(Button::new("Open window").style(outline)).clicked() {
            *open = true;
        }
        let pos = ui.min_rect().left_top() + egui::vec2(0.0, 48.0);
        Window::new("Inspector")
            .id(ui.scope_id().with("window"))
            .open(open)
            .default_pos(pos)
            .show(ui.ctx(), |ui| {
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
            });
    });
}
```

## API

### `Window`

```rust
impl<'a> Window<'a> {
    pub fn new(title: impl Into<String>) -> Self
    pub fn id(mut self, id: egui::Id) -> Self
    pub fn open(mut self, open: &'a mut bool) -> Self
    pub fn style(mut self, style: WindowStyle) -> Self
    pub fn default_pos(mut self, pos: impl Into<egui::Pos2>) -> Self
    pub fn collapsible(mut self, collapsible: bool) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn height(mut self, height: f32) -> Self
    pub fn min_width(mut self, min_width: f32) -> Self
    pub fn min_height(mut self, min_height: f32) -> Self
    pub fn close_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn collapse_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn show<R>(self, ctx: &Context, content: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<Option<R>>>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | このタイトルのウィンドウ。`id` がなければタイトルから id も作る。 |
| `id` | id。同じタイトルのウィンドウに使う。 |
| `open` | `bool` が `true` の間表示し、閉じるボタンで `false` にする。なければ閉じるボタンはない。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `default_pos` | 最初に表示する位置。 |
| `collapsible` | 折りたためるか。 |
| `width` | 固定幅。上下にだけサイズ変更できる。 |
| `height` | 固定の高さ。左右にだけサイズ変更できる。 |
| `min_width` | サイズ変更できる最小の幅。既定はヘッダーの幅。 |
| `min_height` | サイズ変更できる最小の高さ。既定はヘッダーと内容の高さ。 |
| `close_aria_label` | 閉じるボタンをスクリーンリーダーが読む名前。 |
| `collapse_aria_label` | 折りたたみボタンをスクリーンリーダーが読む名前。 |
| `show` | 本文を描く。閉じている間は `None`、折りたたまれている間は `inner` が `None`。 |

最小の例：

```rust
pub fn window(ctx: &egui::Context, open: &mut bool) {
    Window::new("Inspector").open(open).show(ctx, |ui| {
        ui.label("Window content");
    });
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `WindowStyle`

```rust
impl WindowStyle {
    pub fn builder() -> WindowStyleBuilder
}

impl WindowStyleBuilder {
    pub fn build(self, ui: &Ui) -> WindowStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 塗り、枠線、余白、影。 |
| `header_frame` | `egui::Frame` | ヘッダーの枠。 |
| `header_height` | `f32` | ヘッダーの高さ。 |
| `title` | `text::TextStyle` | タイトル文字のスタイル。 |
| `close_button` | `icon_button::IconButtonStyle` | 閉じるボタンのスタイル。 |

## アクセシビリティ

- **読み上げ：** ヘッダーには折りたたみの切り替え（開閉を示す開閉ボタン）と閉じるボタンがあります。
- **キーボード：** ヘッダーの各ボタンは Tab で止まり、Space か Enter で押します。
- **名前の出どころ：** 切り替えは `collapse_aria_label`、閉じるボタンは `close_aria_label` を使います。タイトルは描いた文字です。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
