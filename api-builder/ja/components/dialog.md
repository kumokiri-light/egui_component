# Dialog

注意を向けたい判断のための集中できるスペース。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let muted = TextStyle {
        color: egui_component::theme::current(ui).colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    with_state(ui, false, |ui, open: &mut bool| {
        if ui.add(Button::new("Edit profile").style(outline.clone())).clicked() {
            *open = true;
        }
        Dialog::new(ui.scope_id().with("dialog"))
            .open(open)
            .title("Edit profile")
            .footer(|ui| {
                ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                    // `ui.close()` asks the dialog to close, like the close button.
                    if ui.add(Button::new("Save")).clicked() {
                        ui.close();
                    }
                    if ui.add(Button::new("Cancel").style(outline.clone())).clicked() {
                        ui.close();
                    }
                });
            })
            .show(ui.ctx(), |ui| {
                let body = "Make changes to your profile here. Save when you're done.";
                ui.add(Text::new(body).style(muted));
            });
    });
}
```

## API

### `Dialog`

```rust
impl<'a> Dialog<'a> {
    pub fn new(id: egui::Id) -> Self
    pub fn style(mut self, style: DialogStyle) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn height(mut self, height: f32) -> Self
    pub fn open(mut self, open: &'a mut bool) -> Self
    pub fn title(mut self, title: impl Into<String>) -> Self
    pub fn close_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn header(mut self, header: impl FnOnce(&mut egui::Ui) + 'a) -> Self
    pub fn footer(mut self, footer: impl FnOnce(&mut egui::Ui) + 'a) -> Self
    pub fn close_on_escape(mut self, close_on_escape: bool) -> Self
    pub fn close_on_backdrop(mut self, close_on_backdrop: bool) -> Self
    pub fn show<R>(mut self, ctx: &Context, body: impl FnOnce(&mut Ui) -> R) -> Option<ModalResponse<R>>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | この id のダイアログ。id は一意で、フレーム間で変えない。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `width` | 内容の幅。既定は 400 で、`0.0` なら内容に合わせる。 |
| `height` | 内容の高さ。既定の `0.0` なら画面に収まる範囲で内容に合わせる。 |
| `open` | `bool` が `true` の間表示し、閉じるよう求められたら `false` にする。なければ常に表示し、閉じる要求を報告するだけ。 |
| `title` | 標準のヘッダー（このタイトルと閉じるボタン）を描く。タイトルはスクリーンリーダー用の名前にもなる。 |
| `close_aria_label` | ヘッダーの閉じるボタンをスクリーンリーダーが読む名前。 |
| `aria_label` | スクリーンリーダーが読む名前。`title` がないときに必要。 |
| `header` | `title` で足りないときの独自のヘッダー。 |
| `footer` | 本文の下に描く。本文はヘッダーとフッターの間でスクロールする。 |
| `close_on_escape` | Escape で閉じるよう求める。既定でオン。 |
| `close_on_backdrop` | 背景のクリックで閉じるよう求める。既定でオン。 |
| `show` | 内容を本文として描く。閉じている間は `None`。 |

最小の例：

```rust
pub fn dialog(ui: &mut Ui, open: &mut bool) {
    Dialog::new(ui.scope_id().with("confirm"))
        .open(open)
        .title("Delete file?")
        .show(ui.ctx(), |ui| {
            ui.label("This cannot be undone.");
        });
}
```

### `ModalResponse`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `inner` | `R` | 内容のクロージャが返した値。 |
| `response` | `egui::Response` | パネル全体の `Response`。 |
| `close_reason` | `Option<CloseReason>` | このフレームで閉じるよう求められた理由（あれば）：Escape、背景、閉じるボタン、`ui.close()`。 |

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `DialogStyle`

```rust
impl DialogStyle {
    pub fn builder() -> DialogStyleBuilder
}

impl DialogStyleBuilder {
    pub fn build(self, ui: &Ui) -> DialogStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `frame` | `egui::Frame` | 塗り、枠線、余白、影。 |
| `backdrop_color` | `egui::Color32` | 後ろのページに重ねる色。 |
| `header` | `ModalHeaderStyle` | 標準ヘッダーのスタイル。 |

### `ModalHeaderStyle`

```rust
impl ModalHeaderStyle {
    pub fn builder() -> ModalHeaderStyleBuilder
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `title` | `super::text::TextStyle` | タイトル文字のスタイル。 |
| `close_button` | `super::icon_button::IconButtonStyle` | 閉じるボタンのスタイル。 |
| `item_spacing` | `f32` | タイトルと閉じるボタンの間隔。 |

## アクセシビリティ

- **読み上げ：** モーダルダイアログ。
- **キーボード：** 開くとフォーカスが中に移り、Tab と Shift+Tab は中にとどまり、閉じると開いたコントロールにフォーカスが戻ります。`close_on_escape` をオフにしない限り、Escape で閉じるよう求めます。
- **名前の出どころ：** `title`。なければ `aria_label`。

> 例の `with_state` はギャラリーの補助関数で、フレーム間で値を保持します。実際のアプリでは、その値を自分の状態に持ちます。
