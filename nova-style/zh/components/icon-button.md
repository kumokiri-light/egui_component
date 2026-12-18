# Icon Button

紧凑的图标操作，支持自定义交互状态。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        icon_button::render(ui, lucide::PLUS, "Add", icon_button::Style::new_solid_md(theme));
        icon_button::render(ui, lucide::PENCIL, "Edit", icon_button::Style::new_surface_md(theme));
        icon_button::render(ui, lucide::SHARE, "Share", icon_button::Style::new_outline_md(theme));
        let response = icon_button::render(ui, lucide::TRASH, "Delete", icon_button::Style::new_ghost_md(theme));
        // The aria label is not drawn, so a tooltip names the action for sighted users.
        tooltip::render(
            &response,
            |ui| {
                text::render(ui, "Delete", text::Style::new(theme), Default::default());
            },
            &tooltip::Style::new(theme),
            Default::default(),
        );
    });
}
```

## 尺寸

正方形按钮，尺寸与按钮一致。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for style in [
            icon_button::Style::new_outline_xs(theme),
            icon_button::Style::new_outline_sm(theme),
            icon_button::Style::new_outline_md(theme),
            icon_button::Style::new_outline_lg(theme),
        ] {
            icon_button::render(ui, lucide::SETTINGS, "Settings", style);
        }
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    icon: egui::ImageSource,
    aria_label: &str,
    style: Style,
) -> egui::Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `icon` | `egui::ImageSource` | 图标，例如 `lucide::TRASH`。 |
| `aria_label` | `&str` | 屏幕阅读器读出的名称；按钮没有文字，所以必填。 |
| `style` | `Style` | 外观；从预设开始。 |

最小示例：

```rust
pub fn icon_button(ui: &mut Ui, theme: &Theme) {
    let style = icon_button::Style::new_ghost_md(theme);
    if icon_button::render(ui, lucide::TRASH, "Delete", style).clicked() {
        // Delete.
    }
}
```

## Style

预设：`new` `new_solid_xs` `new_solid_sm` `new_solid_md` `new_solid_lg` `new_surface_xs` `new_surface_sm` `new_surface_md` `new_surface_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_ghost_xs` `new_ghost_sm` `new_ghost_md` `new_ghost_lg`。所有字段都是公开的，传入前可以修改预设。 多数预设还有带 `_color` 后缀的版本，例如 `new_solid_xs_color`，用主题里的色阶上色。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `width` | `f32` | 宽度。 |
| `height` | `f32` | 高度。 |
| `icon_size` | `f32` | 图标大小。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `palette` | `ButtonPalette` | 各状态下的背景、文字和边框颜色。 |

## 无障碍

- **读屏器读作：** 按钮。
- **键盘：** Tab 停靠点；Space 或 Enter 点击它。
- **名称来源：** 参数 `aria_label`；只显示图标，所以必须提供。


