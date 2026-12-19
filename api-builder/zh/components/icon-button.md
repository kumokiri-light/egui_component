# Icon Button

紧凑的图标操作，支持自定义交互状态。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let style = |ui: &egui::Ui, variant| IconButtonStyle::from_theme(ui, variant, None, ButtonSize::Md);
        ui.add(IconButton::new(lucide::PLUS, "Add"));
        ui.add(IconButton::new(lucide::PENCIL, "Edit").style(style(ui, ButtonVariant::Surface)));
        ui.add(IconButton::new(lucide::SHARE, "Share").style(style(ui, ButtonVariant::Outline)));
        let delete = IconButton::new(lucide::TRASH, "Delete").style(style(ui, ButtonVariant::Ghost));
        let response = ui.add(delete);
        // The aria label is not drawn, so a tooltip names the action for sighted users.
        Tooltip::new(&response).show(|ui| ui.add(Text::new("Delete")));
    });
}
```

## 尺寸

正方形按钮，尺寸与按钮一致。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for size in [ButtonSize::Xs, ButtonSize::Sm, ButtonSize::Md, ButtonSize::Lg] {
            let style = IconButtonStyle::from_theme(ui, ButtonVariant::Outline, None, size);
            ui.add(IconButton::new(lucide::SETTINGS, "Settings").style(style));
        }
    });
}
```

## API

### `IconButton`

```rust
impl<'a> IconButton<'a> {
    pub fn new(icon: impl Into<ImageSource<'a>>, aria_label: impl Into<String>) -> Self
    pub fn style(mut self, style: IconButtonStyle) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这个图标和屏幕阅读器名称的按钮；因为没有文字，名称是必需的。 |
| `style` | 外观。`from_theme` 给出主题的外观；传入前可以改任意字段。 |

最小示例：

```rust
pub fn icon_button(ui: &mut Ui) {
    if ui.add(IconButton::new(lucide::TRASH, "Delete")).clicked() {
        // Delete.
    }
}
```

## 样式

样式是普通数据。`from_theme` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题构建它；所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`，再传给 `.style()`。

### `IconButtonStyle`

```rust
impl IconButtonStyle {
    pub fn from_theme(ui: &Ui, variant: ButtonVariant, color: Option<Color>, size: ButtonSize) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `from_theme` | 主题在某个变体、颜色和尺寸下的图标按钮；不给颜色时用前景色。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `palette` | `ButtonPalette` | 各状态下的背景、文字和边框颜色。 |
| `width` | `f32` | 宽度。 |
| `height` | `f32` | 高度。 |
| `icon_size` | `f32` | 图标大小。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 按钮。
- **键盘：** Tab 停靠点；Space 或 Enter 点击它。
- **名称来源：** 传给 `new` 的名称；只显示图标，所以必须有。


