# Menu Button

関連する操作をコンテキストメニューにまとめます。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    menu_button::render(
        ui,
        ui.scope_id().with("menu"),
        |ui| {
            let style = button::Style::new_outline_md(theme)
                .icon_right(button::ButtonIcon::Some(lucide::CHEVRON_DOWN));
            button::render(ui, "Actions", style, Default::default())
        },
        |ui| {
            ui.set_width(180.0);
            ui.spacing_mut().item_spacing.y = 0.0;
            for action in ["New file", "Duplicate", "Archive"] {
                let style = button::Style::new_ghost_sm(theme)
                    .width(Some(ui.available_width()))
                    .content_align(egui::Align::Min)
                    .font_weight(egui_component::font::weight::FontWeight::Regular);
                if button::render(ui, action, style, Default::default()).clicked() {
                    toast::create(ui.ctx(), action, toast::ToastKind::Info);
                }
            }
        },
        menu_button::Style::new(theme),
        Default::default(),
    );
}
```

## アイコン付き

メニュー項目にアイコンを付けられます。

```rust
pub fn icon(ui: &mut egui::Ui, theme: &Theme) {
    menu_button::render(
        ui,
        ui.scope_id().with("more"),
        |ui| icon_button::render(ui, lucide::ELLIPSIS, "More options", icon_button::Style::new_outline_md(theme)),
        |ui| {
            ui.set_width(160.0);
            ui.spacing_mut().item_spacing.y = 0.0;
            for (label, image) in [("Edit", lucide::PENCIL), ("Share", lucide::SHARE), ("Delete", lucide::TRASH)] {
                let style = button::Style::new_ghost_sm(theme)
                    .width(Some(ui.available_width()))
                    .content_align(egui::Align::Min)
                    .icon_left(button::ButtonIcon::Some(image));
                button::render(ui, label, style, Default::default());
            }
        },
        menu_button::Style::new(theme),
        Default::default(),
    );
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    id: egui::Id,
    button_render: impl FnOnce(&mut Ui) -> Response,
    menu_render: impl FnOnce(&mut Ui),
    style: Style,
    options: Options,
)
```

`render` の引数：

| 引数 | 型 | 説明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 描画先の `Ui`。 |
| `id` | `egui::Id` | メニューが開いているかを保持する。 |
| `button_render` | `impl FnOnce(&mut Ui) -> Response` | メニューを開くボタンを描く。 |
| `menu_render` | `impl FnOnce(&mut Ui)` | メニューの内容を描く。 |
| `style` | `Style` | 見た目。プリセットから始める。 |
| `options` | `Options` | 見た目以外の動作。既定値は `Default::default()`。 |

最小の例：

```rust
pub fn menu_button(ui: &mut Ui, theme: &Theme) {
    menu_button::render(
        ui,
        ui.scope_id().with("actions"),
        |ui| {
            button::render(
                ui,
                "Actions",
                button::Style::new_outline_md(theme),
                Default::default(),
            )
        },
        |ui| {
            ui.label("Menu items");
        },
        menu_button::Style::new(theme),
        menu_button::Options::default(),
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

- **読み上げ：** トリガーは自分で描くボタンで、開閉が示されます（`aria-expanded` と同様）。メニューの項目はボタンです。
- **キーボード：** トリガーで Space、Enter か矢印キーを押すとメニューが開きます。中では上下の矢印で移動して循環し、Home と End で端へ、Tab で閉じてトリガーに戻ります。
- **名前の出どころ：** トリガー自身の名前。各項目はそのテキスト。


