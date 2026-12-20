# Tooltip

必要なときに表示する便利なヒント。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let response = ui.add(Button::new("Hover").style(outline));
    Tooltip::new(&response).show(|ui| ui.add(Text::new("Add to library")));
}
```

## API

### `Tooltip`

```rust
impl<'a> Tooltip<'a> {
    pub fn new(target: &'a Response) -> Self
    pub fn style(mut self, style: TooltipStyle) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn show<R>(self, content: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<R>>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | このレスポンスのツールチップ。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `close_behavior` | ポップアップが閉じるタイミング。既定ではクリックで閉じる。 |
| `show` | 表示されている間内容を描く。隠れている間は `None`。 |

最小の例：

```rust
pub fn tooltip(ui: &mut Ui) {
    let response = ui.add(Button::new("Hover"));
    Tooltip::new(&response).show(|ui| {
        ui.label("Add to library");
    });
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `TooltipStyle`

```rust
impl TooltipStyle {
    pub fn builder() -> TooltipStyleBuilder
}

impl TooltipStyleBuilder {
    pub fn build(self, ui: &Ui) -> TooltipStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `align` | `egui::RectAlign` | 対象に対して開く位置。 |
| `gap` | `f32` | 対象とツールチップの間隔。 |
| `frame` | `egui::Frame` | ツールチップの枠。 |

## アクセシビリティ

- **読み上げ：** 独自のロールのないポップアップで、説明として対象に結び付けられてはいません。
- **キーボード：** ポインターが乗ったときのほか、対象にキーボードフォーカスがある間も表示されます。Escape でフォーカスかポインターが離れるまで隠れます。
- **名前の出どころ：** なし。アイコンだけの対象には独自の名前を付けます。


