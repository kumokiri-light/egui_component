# Button

触发一个操作。四种变体、四种尺寸，支持禁用和加载状态，图标可以放在文字任意一侧。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        for (text, variant) in [
            ("Solid", ButtonVariant::Solid),
            ("Surface", ButtonVariant::Surface),
            ("Outline", ButtonVariant::Outline),
            ("Ghost", ButtonVariant::Ghost),
        ] {
            let style = ButtonStyle::from_theme(ui, variant, None, ButtonSize::Md);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## 尺寸

从 `xs` 到 `lg` 四种尺寸，高度与同尺寸的输入框和选择器一致。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    // One row as tall as the tallest item, so each is centered in it.
    let row = egui::Layout::left_to_right(egui::Align::Center);
    ui.allocate_ui_with_layout(egui::vec2(ui.available_width(), 36.0), row, |ui| {
        for (text, size) in [
            ("Extra small", ButtonSize::Xs),
            ("Small", ButtonSize::Sm),
            ("Medium", ButtonSize::Md),
            ("Large", ButtonSize::Lg),
        ] {
            let style = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, size);
            ui.add(Button::new(text).style(style));
        }
    });
}
```

## 带图标

图标可以放在文字任意一侧。

```rust
pub fn icons(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
        ui.add(Button::new("New branch").style(outline).icon_left(lucide::GIT_BRANCH));
        ui.add(Button::new("Continue").icon_right(lucide::ARROW_RIGHT));
    });
}
```

## 状态

禁用的按钮用 `ui.add_enabled(false, ..)` 添加，`.loading(true)` 显示加载图标。两者都不属于样式，所以同一个 `ButtonStyle` 适用于所有状态。

```rust
pub fn states(ui: &mut egui::Ui) {
    ui.horizontal(|ui| {
        let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
        ui.add_enabled(false, Button::new("Disabled").style(outline));
        ui.add(Button::new("Saving").loading(true));
        // The spinner can go at the end instead, in place of the icon there.
        let sending = Button::new("Sending")
            .style(outline)
            .icon_right(lucide::ARROW_RIGHT)
            .loading(true)
            .spinner_side(Side::End);
        ui.add(sending);
    });
}
```

## 变体

`ButtonStyle::from_theme` 接收变体、尺寸和可选的色阶。默认是中性灰，传入主题中的色阶（比如 `colors.red`）就会用它上色：

```rust
let solid = ButtonStyle::from_theme(ui, ButtonVariant::Solid, None, ButtonSize::Md);
let outline = ButtonStyle::from_theme(ui, ButtonVariant::Outline, None, ButtonSize::Md);
let red = theme::current(ui).colors.red;
let danger = ButtonStyle::from_theme(ui, ButtonVariant::Solid, Some(red), ButtonSize::Md);
```

> [!TIP]
> `ButtonStyle` 只管外观：`palette` 是颜色，`metrics` 是尺寸。文字、图标、加载状态和屏幕阅读器读出的名称都在 `Button` 上设置。

## API

### `Button`

```rust
impl<'a> Button<'a> {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: ButtonStyle) -> Self
    pub fn icon_left(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn icon_right(mut self, icon: impl Into<ImageSource<'a>>) -> Self
    pub fn width(mut self, width: f32) -> Self
    pub fn content_align(mut self, align: Align) -> Self
    pub fn loading(mut self, loading: bool) -> Self
    pub fn spinner_side(mut self, side: Side) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这段文字的按钮；文字为空时是纯图标按钮。 |
| `style` | 外观。`from_theme` 给出主题的外观；传入前可以改任意字段。 |
| `icon_left` | 文字前的图标。 |
| `icon_right` | 文字后的图标。 |
| `width` | 固定宽度；放不下的文字以省略号结尾。不设置时按内容决定宽度。 |
| `content_align` | 按钮比内容宽时，图标和文字的对齐位置。 |
| `loading` | 用转圈代替图标；按钮保留焦点但不响应点击。 |
| `spinner_side` | 加载时转圈替换哪一侧的图标；默认是文字前面的。 |
| `aria_label` | 代替文字给屏幕阅读器读出的名称；只显示图标时必须设置。 |

最小示例：

```rust
pub fn button(ui: &mut Ui) {
    if ui.add(Button::new("Save")).clicked() {
        // Save.
    }
}
```

## 样式

样式是普通数据。`from_theme` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题构建它；所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::from_theme(ui, ..) }`，再传给 `.style()`。

### `ButtonStyle`

```rust
impl ButtonStyle {
    pub fn from_theme(ui: &Ui, variant: ButtonVariant, color: Option<Color>, size: ButtonSize) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `from_theme` | 主题在某个变体、颜色和尺寸下的按钮；不给颜色时用前景色。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `palette` | `ButtonPalette` | 各状态下的背景、文字和边框颜色。 |
| `metrics` | `ButtonMetrics` | 高度、留白、文字和图标大小、圆角和间距。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |
| `font_weight` | `FontWeight` | 文字字重。 |

## 无障碍

- **读屏器读作：** 按钮。
- **键盘：** Tab 停靠点；Space 或 Enter 点击它。用 `ui.add_enabled(false, ..)` 添加的禁用按钮两者都不响应。
- **名称来源：** 它的文字，或用 `aria_label` 代替。只显示图标的按钮需要 `aria_label`。


