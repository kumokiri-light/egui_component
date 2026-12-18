# Toast

作業を中断せずに伝える、軽く素早いフィードバック。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal_wrapped(|ui| {
        for (label, kind, message) in [
            ("Info", toast::ToastKind::Info, "Event has been created"),
            ("Success", toast::ToastKind::Success, "Changes saved"),
            ("Warning", toast::ToastKind::Warning, "Storage is almost full"),
            ("Error", toast::ToastKind::Error, "Something went wrong"),
        ] {
            if button::render(ui, label, button::Style::new_outline_md(theme), Default::default()).clicked() {
                toast::create(ui.ctx(), message, kind);
            }
        }
    });
}
```

## API

```rust
pub fn set_position(ctx: &Context, position: ToastPosition)

pub fn create(ctx: &Context, message: impl Into<String>, kind: ToastKind)

pub fn custom(
    ctx: &Context,
    kind: ToastKind,
    duration: Option<Duration>,
    announcement: Option<&str>,
    content: impl Fn(&mut Ui, &Theme) + Send + Sync + 'static,
) -> u64

pub fn dismiss(ctx: &Context, id: u64)

pub fn info(ctx: &Context, message: impl Into<String>)

pub fn success(ctx: &Context, message: impl Into<String>)

pub fn warning(ctx: &Context, message: impl Into<String>)

pub fn error(ctx: &Context, message: impl Into<String>)

pub fn renderer(ui: &mut Ui, theme: &Theme)
```

| 関数 | 説明 |
| --- | --- |
| `set_position` | toast を表示する位置。 |
| `create` | 種類を指定してメッセージを表示する。 |
| `custom` | 任意の内容を表示し、その id を返す。 |
| `dismiss` | id を指定して toast を閉じる。 |
| `info` | 情報メッセージを表示する。 |
| `success` | 成功メッセージを表示する。 |
| `warning` | 警告を表示する。 |
| `error` | エラーを表示する。 |
| `renderer` | toast を描く。毎フレーム、他の UI の後に 1 回呼ぶ。 |

最小の例：

```rust
pub fn toast(ui: &mut Ui) {
    if ui.button("Save").clicked() {
        toast::success(ui.ctx(), "Changes saved");
    }
}
```

### `Toast`

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `id` | `u64` | `dismiss` に使う id。 |
| `kind` | `ToastKind` | info、success、warning、error。 |
| `message` | `String` | メッセージ。 |
| `created_at` | `Instant` | 表示した時刻。 |
| `duration` | `Duration` | 表示しておく時間。 |

## アクセシビリティ

- **読み上げ：** ライブリージョン。info と success はステータスで、スクリーンリーダーの手が空いたときに読まれます。warning と error はアラートで、すぐに読まれます。
- **キーボード：** 自身はフォーカスを受けず、中のボタンが Tab で止まります。フォーカスかポインターがある間はタイマーが止まります。
- **名前の出どころ：** メッセージ。


