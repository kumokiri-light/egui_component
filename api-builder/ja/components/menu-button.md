# Menu Button

関連する操作をコンテキストメニューにまとめます。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let item = ButtonStyle {
        font_weight: FontWeight::Regular,
        ..ButtonStyle::builder().variant(ButtonVariant::Ghost).size(ButtonSize::Sm).build(ui)
    };
    let actions = ui.add(Button::new("Actions").style(outline).icon_right(lucide::CHEVRON_DOWN));
    MenuButton::new(&actions).show(|ui| {
        ui.set_width(180.0);
        ui.spacing_mut().item_spacing.y = 0.0;
        for action in ["New file", "Duplicate", "Archive"] {
            let button = Button::new(action)
                .style(item)
                .width(ui.available_width())
                .content_align(egui::Align::Min);
            if ui.add(button).clicked() {
                Toast::new(ToastKind::Info, action).show(ui.ctx());
            }
        }
    });
}
```

## アイコン付き

メニュー項目にアイコンを付けられます。

```rust
pub fn icon(ui: &mut egui::Ui) {
    let outline = IconButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
    let item = ButtonStyle::builder().variant(ButtonVariant::Ghost).size(ButtonSize::Sm).build(ui);
    let more = ui.add(IconButton::new(lucide::ELLIPSIS, "More options").style(outline));
    MenuButton::new(&more).show(|ui| {
        ui.set_width(160.0);
        ui.spacing_mut().item_spacing.y = 0.0;
        for (label, image) in [("Edit", lucide::PENCIL), ("Share", lucide::SHARE), ("Delete", lucide::TRASH)] {
            let button = Button::new(label)
                .style(item)
                .width(ui.available_width())
                .content_align(egui::Align::Min)
                .icon_left(image);
            ui.add(button);
        }
    });
}
```

## API

### `MenuButton`

```rust
impl<'a> MenuButton<'a> {
    pub fn new(button: &'a Response) -> Self
    pub fn id(mut self, id: egui::Id) -> Self
    pub fn style(mut self, style: MenuStyle) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn show<R>(self, menu: impl FnOnce(&mut Ui) -> R) -> Option<InnerResponse<R>>
}
```

| メソッド | 説明 |
| --- | --- |
| `new` | ボタンのレスポンスから開くメニュー。 |
| `id` | ポップアップの id。`egui::Popup::open_id` などで開閉する。 |
| `style` | 見た目。`XStyle::builder().build(ui)` がテーマの見た目を返す。渡す前にどのフィールドも変更できる。 |
| `close_behavior` | ポップアップが閉じるタイミング。既定ではクリックで閉じる。 |
| `show` | 開いている間メニューを描く。閉じている間は `None`。 |

最小の例：

```rust
pub fn menu_button(ui: &mut Ui) {
    let style = ButtonStyle::builder()
        .variant(ButtonVariant::Outline)
        .build(ui);
    let response = ui.add(Button::new("Actions").style(style));
    MenuButton::new(&response).show(|ui| {
        ui.label("Menu items");
    });
}
```

## スタイル

スタイルはただのデータ。`XStyle::builder()` はバリアント、サイズ、色などスタイルを決める選択肢を受け取り、それぞれに既定値がある。`build(ui)` は `egui_component::set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせてそれらを解決する。結果のフィールドはすべて公開されているので、構造体更新構文 `XStyle { width: 200.0, ..XStyle::builder().build(ui) }` でどれでも変更し、`.style()` に渡す。

### `MenuStyle`

```rust
impl MenuStyle {
    pub fn builder() -> MenuStyleBuilder
}

impl MenuStyleBuilder {
    pub fn build(self, ui: &Ui) -> MenuStyle
}
```

| メソッド | 説明 |
| --- | --- |
| `builder` | テーマの見た目。選ぶものはない。 |
| `build` | `set_theme` で設定したテーマから、`Ui` のライトまたはダークに合わせて選択肢を解決する。 |

| フィールド | 型 | 説明 |
| --- | --- | --- |
| `align` | `egui::RectAlign` | ボタンに対してメニューを開く位置。 |
| `gap` | `f32` | ボタンとメニューの間隔。 |
| `frame` | `egui::Frame` | メニューの枠。 |

## アクセシビリティ

- **読み上げ：** トリガーはあなたのボタンで、`aria-expanded` のように開閉が示されます。メニューの項目はボタンです。
- **キーボード：** トリガーで Space、Enter、矢印キーを押すとメニューが開きます。中では上下の矢印で移動して端で折り返し、Home と End で端へ移り、Tab で閉じてトリガーにフォーカスが戻ります。
- **名前の出どころ：** トリガー自身の名前。各項目はその文字。


