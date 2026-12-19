# Toast

作業を中断せずに伝える、軽く素早いフィードバック。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
    ui.horizontal_wrapped(|ui| {
        for (label, kind, message) in [
            ("Info", ToastKind::Info, "Event has been created"),
            ("Success", ToastKind::Success, "Changes saved"),
            ("Warning", ToastKind::Warning, "Storage is almost full"),
            ("Error", ToastKind::Error, "Something went wrong"),
        ] {
            if ui.add(Button::new(label).style(outline)).clicked() {
                Toast::new(kind, message).show(ui.ctx());
            }
        }
    });
}
```

## API

### `Toast`

```rust
impl Toast {
    pub fn new(kind: ToastKind, message: impl Into<String>) -> Self
    pub fn content(mut self, content: impl Fn(&mut Ui) + Send + Sync + 'static) -> Self
    pub fn duration(mut self, duration: Option<Duration>) -> Self
    pub fn show(self, ctx: &Context) -> u64
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | 種類（情報、成功、警告、エラー）とこのメッセージのトースト。 |
| `content` | メッセージの代わりにこれを描く。メッセージはスクリーンリーダー用の名前として残る。 |
| `duration` | 表示しておく時間。既定は 3 秒で、`None` なら `dismiss` まで残る。 |
| `show` | 表示する。`dismiss` に使う id を返す。 |

### 関数

```rust
pub fn set_position(ctx: &Context, position: ToastPosition)

pub fn dismiss(ctx: &Context, id: u64)

pub fn draw(ctx: &Context)
```

| 関数 | 説明 |
| --- | --- |
| `set_position` | トーストを表示する位置。 |
| `dismiss` | id でトーストを閉じる。 |
| `draw` | トーストを描く。毎フレーム、ほかの UI のあとに 1 回呼ぶ。 |

最小の例：

```rust
pub fn toast(ui: &mut Ui) {
    if ui.add(Button::new("Save")).clicked() {
        Toast::new(ToastKind::Success, "Changes saved").show(ui.ctx());
    }
}
```

## アクセシビリティ

- **読み上げ：** ライブリージョン。情報と成功はステータスで、スクリーンリーダーの手が空いたときに読まれます。警告とエラーはアラートで、すぐに読まれます。
- **キーボード：** 自身はフォーカスを受けず、中のボタンは Tab で止まります。フォーカスやポインターがある間はタイマーが止まります。
- **名前の出どころ：** そのメッセージ。


