# Menu Button

将相关操作整合到上下文菜单中。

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

## 带图标

菜单项可以带图标。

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

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id` | `egui::Id` | 保存菜单是否打开。 |
| `button_render` | `impl FnOnce(&mut Ui) -> Response` | 绘制打开菜单的按钮。 |
| `menu_render` | `impl FnOnce(&mut Ui)` | 绘制菜单内容。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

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

预设：`new`。所有字段都是公开的，传入前可以修改预设。

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `close_behavior` | `egui::PopupCloseBehavior` | `PopupCloseBehavior::CloseOnClick` | 弹出层何时关闭。 |

## 无障碍

- **读屏器读作：** 触发器是你自己的按钮，标记菜单是否打开，类似 `aria-expanded`。菜单项是按钮。
- **键盘：** 在触发器上按 Space、Enter 或方向键打开菜单。菜单里上下方向键移动并循环，Home 和 End 跳到两端，Tab 关闭菜单，焦点回到触发器。
- **名称来源：** 触发器自己的名称；每一项取它的文字。


