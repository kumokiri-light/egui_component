# Icon

小巧而富有表现力的符号，让界面更清晰。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for image in [lucide::HOUSE, lucide::INBOX, lucide::CALENDAR, lucide::SEARCH, lucide::SETTINGS] {
            icon::render(ui, image, icon::Style::new(theme), Default::default());
        }
        // A named icon is announced by screen readers; the others are decorative.
        let style = icon::Style::new(theme).icon_size(20.0).box_size(20.0).color(theme.colors.red.l6);
        icon::render(ui, lucide::HEART, style, icon::Options::default().aria_label("Favorite"));
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    icon: egui::ImageSource,
    style: Style,
    options: Options<'_>,
) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `icon` | `egui::ImageSource` | 图像，例如 `lucide::HEART`。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn icon(ui: &mut Ui, theme: &Theme) {
    let options = icon::Options::default().aria_label("Favorite");
    icon::render(ui, lucide::HEART, icon::Style::new(theme), options);
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `box_size` | `f32` | 占用的空间。 |
| `icon_size` | `f32` | 绘制的图像大小。 |
| `color` | `egui::Color32` | 图像的着色。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称；不设置时图标被当作装饰跳过。 |
| `sense` | `egui::Sense` | `Sense::hover()` | 响应哪些输入，例如点击。 |

## 无障碍

- **读屏器读作：** 有 `aria_label` 时是图片，`sense` 接受点击时是按钮。没有 `aria_label` 时读屏器会跳过它。
- **键盘：** 只有 `sense` 可获得焦点时才获得焦点。
- **名称来源：** `aria_label`。可点击的图标没有它时，调试构建会警告。


