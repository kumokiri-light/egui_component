# Toast

アプリの上に浮かび、自然に消える短い通知。context を持つコードならどこからでも出せます。

Toast は作業を止めずに出来事を伝えます。保存できた、ファイルのアップロードに失敗した、などです。Toast は `egui::Context` の中にあるので、context を持つコードならどこからでも出せます。context のクローンを持つバックグラウンドタスクからも出せます。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    ui.horizontal_wrapped(|ui| {
        for (label, kind, message) in [
            ("Info", ToastKind::Info, "Event has been created"),
            ("Success", ToastKind::Success, "Changes saved"),
            ("Warning", ToastKind::Warning, "Storage is almost full"),
            ("Error", ToastKind::Error, "Something went wrong"),
        ] {
            if ui.add(Button::new(label).style(outline.clone())).clicked() {
                Toast::new(kind, message).show(ui.ctx());
            }
        }
    });
}
```

## Toast を描く

フレームごとに、パネルのあとで `toast::draw` を 1 回呼ぶと、toast がその上に浮かびます：

```rust
use egui_component::toast;

fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
    // ...パネルとコンポーネント
    toast::draw(ui.ctx());
}
```

## Toast を出す

`Toast::new` は種類（`Info`、`Success`、`Warning`、`Error`。アイコンが決まります）とメッセージを取ります。`show` でキューに入り、id が返ります：

```rust
use egui_component::toast::{Toast, ToastKind};

Toast::new(ToastKind::Success, "Changes saved").show(ui.ctx());
```

## 表示時間

Toast は既定で 3 秒表示され、ポインターが上にあるときやフォーカスを持つときはタイマーが止まります。`.duration(None)` にすると、`toast::dismiss` で消すまで残ります：

```rust
use std::time::Duration;

let id = Toast::new(ToastKind::Info, "Uploading…").duration(None).show(ui.ctx());
// アップロードが終わったら：
toast::dismiss(ui.ctx(), id);
```

## 独自の中身

`.content` はメッセージの代わりに任意の UI を描きます。たとえば進捗バーです。スクリーンリーダーが読み上げるのはメッセージのままなので、その toast を説明するメッセージを渡してください：

```rust
Toast::new(ToastKind::Info, "Upload progress")
    .content(move |ui| {
        ui.add(Progress::new(Some(0.4)));
    })
    .show(ui.ctx());
```

## 位置

Toast は既定で右下に積み重なります。`toast::set_position` で context 全体の位置を変えられます：

```rust
toast::set_position(ui.ctx(), ToastPosition::TopCenter);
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


