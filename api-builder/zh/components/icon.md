# Icon

小巧而富有表现力的符号，让界面更清晰。

```rust
pub fn preview(ui: &mut egui::Ui) {
    let red = egui_component::theme::current(ui).colors.red.l6;
    ui.horizontal(|ui| {
        ui.spacing_mut().item_spacing.x = 16.0;
        for image in [lucide::HOUSE, lucide::INBOX, lucide::CALENDAR, lucide::SEARCH, lucide::SETTINGS] {
            ui.add(Icon::new(image));
        }
        // A named icon is announced by screen readers; the others are decorative.
        let style = IconStyle {
            icon_size: 20.0,
            box_size: 20.0,
            color: red,
            ..IconStyle::builder().build(ui)
        };
        ui.add(Icon::new(lucide::HEART).style(style).aria_label("Favorite"));
    });
}
```

## API

### `Icon`

```rust
impl<'a> Icon<'a> {
    pub fn new(source: impl Into<ImageSource<'a>>) -> Self
    pub fn style(mut self, style: IconStyle) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 一个图标，例如 `lucide::HEART`。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `aria_label` | 给屏幕阅读器读的名称；不设置时图标当作装饰跳过。 |
| `sense` | 响应哪些输入；`Sense::click()` 让它成为 Tab 能到达的按钮。 |

最小示例：

```rust
pub fn icon(ui: &mut Ui) {
    ui.add(Icon::new(lucide::HEART).aria_label("Favorite"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `IconStyle`

```rust
impl IconStyle {
    pub fn builder() -> IconStyleBuilder
}

impl IconStyleBuilder {
    pub fn build(self, ui: &Ui) -> IconStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的图标：正文字号、文字颜色。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `box_size` | `f32` | 占用的空间。 |
| `icon_size` | `f32` | 绘制的图片大小。 |
| `color` | `egui::Color32` | 图片的着色。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 有 `aria_label` 时是图片，`sense` 接受点击时是按钮。没有 `aria_label` 时屏幕阅读器跳过它。
- **键盘：** 只有 `sense` 可聚焦时才获得焦点。
- **名称来源：** `aria_label`。可点击的图标没有它时，调试构建会给出警告。


