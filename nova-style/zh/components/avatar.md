# Avatar

紧凑的视觉标识，适用于个人、团队和账户。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 40.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 12.0;
        // With no image, or until it loads, the avatar shows the name's initial.
        avatar::render(ui, "", "Ada Lovelace", avatar::Style::new_sm(theme), Default::default());
        avatar::render(ui, "", "Grace Hopper", avatar::Style::new_md(theme), Default::default());
        avatar::render(ui, "", "Katherine Johnson", avatar::Style::new_lg(theme), Default::default());
        let clickable = avatar::Options::default().sense(egui::Sense::click());
        let style = avatar::Style::new_lg(theme)
            .bg_color(theme.colors.primary.l1)
            .text_color(theme.colors.primary.l7);
        avatar::render(ui, "", "Margaret Hamilton", style, clickable);
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    url: impl Into<String>,
    name: impl Into<String>,
    style: Style,
    options: Options,
) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `url` | `impl Into<String>` | 图片 URI；加载需要对应的 `egui_extras` 加载器。 |
| `name` | `impl Into<String>` | 屏幕阅读器读出的名称；图片加载前显示它的首字母。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn avatar(ui: &mut Ui, theme: &Theme) {
    let url = "https://example.com/ada.png";
    avatar::render(
        ui,
        url,
        "Ada Lovelace",
        avatar::Style::new_md(theme),
        avatar::Options::default(),
    );
}
```

## Style

预设：`new` `new_sm` `new_md` `new_lg`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `size` | `f32` | 直径。 |
| `bg_color` | `Color32` | 字母后面的背景。 |
| `text_color` | `Color32` | 字母的颜色。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `sense` | `Sense` | `Sense::hover()` | `Sense::click()` 让它成为 Tab 能聚焦的按钮。 |

## 无障碍

- **读屏器读作：** 图片，类似 `<img alt>`；`sense` 接受点击时是按钮。
- **键盘：** 只有 `sense` 可获得焦点时才会被 Tab 停到，此时 Space 或 Enter 点击它。
- **名称来源：** 参数 `name`，缩写字母也取自它。


