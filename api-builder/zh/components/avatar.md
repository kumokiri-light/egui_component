# Avatar

紧凑的视觉标识，适用于个人、团队和账户。

```rust
pub fn preview(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 40.0), row, |ui| {
        ui.spacing_mut().item_spacing.x = 12.0;
        // With no image, or until it loads, the avatar shows the name's initial.
        let sm = AvatarStyle::builder().size(AvatarSize::Sm).build(ui);
        ui.add(Avatar::new("Ada Lovelace").style(sm));
        ui.add(Avatar::new("Grace Hopper"));
        let lg = AvatarStyle::builder().size(AvatarSize::Lg).build(ui);
        ui.add(Avatar::new("Katherine Johnson").style(lg.clone()));
        let primary = egui_component::theme::current(ui).colors.primary;
        let style = AvatarStyle {
            fill: primary.l1,
            text_color: primary.l7,
            ..lg
        };
        let clickable = Avatar::new("Margaret Hamilton").style(style).sense(egui::Sense::click());
        ui.add(clickable);
    });
}
```

## API

### `Avatar`

```rust
impl<'a> Avatar<'a> {
    pub fn new(name: impl Into<String>) -> Self
    pub fn image(mut self, image: impl Into<ImageSource<'a>>) -> Self
    pub fn style(mut self, style: AvatarStyle) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 这个人的头像；图片加载出来前显示名字的首字母。 |
| `image` | 图片 URI；加载需要对应的 `egui_extras` 图片加载器。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `sense` | 响应哪些输入；`Sense::click()` 让它成为 Tab 能到达的按钮。 |

最小示例：

```rust
pub fn avatar(ui: &mut Ui) {
    let url = "https://example.com/ada.png";
    ui.add(Avatar::new("Ada Lovelace").image(url));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `AvatarStyle`

```rust
impl AvatarStyle {
    pub fn builder() -> AvatarStyleBuilder
}

impl AvatarStyleBuilder {
    pub fn size(mut self, size: AvatarSize) -> Self
    pub fn build(self, ui: &Ui) -> AvatarStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个尺寸下的头像：带首字母的淡色圆。 |
| `size` | 尺寸；不设置时为 `Md`。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `size` | `f32` | 直径。 |
| `fill` | `Color32` | 字母后面的背景。 |
| `text_color` | `Color32` | 字母颜色。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 图片，类似 `<img alt>`；`sense` 接受点击时是按钮。
- **键盘：** 只有 `sense` 可聚焦时才获得焦点；此时 Space 或 Enter 点击它。
- **名称来源：** 传给 `new` 的名字，首字母也取自它。


