# Text Edit

灵活的文本输入样式，支持密码输入。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        ui.add(TextEdit::singleline(email).hint_text("Email"));
    });
}
```

## 状态

密码输入、无效值和禁用状态。

```rust
pub fn states(ui: &mut egui::Ui) {
    ui.set_width(280.0);
    ui.spacing_mut().item_spacing.y = 12.0;
    let vertical = FieldStyle {
        direction: FieldDirection::Vertical,
        ..FieldStyle::builder().build(ui)
    };
    with_state(ui, String::from("hunter2"), |ui, password: &mut String| {
        Field::new("Password")
            .style(vertical)
            .show(ui, |ui| ui.add(TextEdit::singleline(password).password(true)));
    });
    with_state(ui, String::from("not-an-email"), |ui, email: &mut String| {
        ui.add(TextEdit::singleline(email).invalid(true));
    });
    let mut locked = String::from("Disabled");
    ui.add_enabled(false, TextEdit::singleline(&mut locked));
}
```

## API

### `TextEdit`

```rust
impl<'t> TextEdit<'t> {
    pub fn singleline(text: &'t mut String) -> Self
    pub fn multiline(text: &'t mut String) -> Self
    pub fn style(mut self, style: TextEditStyle) -> Self
    pub fn hint_text(mut self, hint_text: impl Into<String>) -> Self
    pub fn desired_rows(mut self, desired_rows: usize) -> Self
    pub fn password(mut self, password: bool) -> Self
    pub fn read_only(mut self, read_only: bool) -> Self
    pub fn invalid(mut self, invalid: bool) -> Self
    pub fn password_toggle_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `singleline` | 单行输入框，原地编辑 `String`。 |
| `multiline` | 多行输入框，原地编辑 `String`，至少显示 4 行。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `hint_text` | 没有内容时显示。 |
| `desired_rows` | 仅多行：至少显示的行数；长到 `max_rows` 后滚动。 |
| `password` | 仅单行：隐藏文字并加一个显示按钮。 |
| `read_only` | 能聚焦、选中和复制，但不能编辑。 |
| `invalid` | 绘制无效边框，并告诉屏幕阅读器值无效。 |
| `password_toggle_aria_label` | 显示密码按钮给屏幕阅读器读的名称。 |
| `aria_label` | 给屏幕阅读器读的名称，类似 `aria-label`；不会绘制出来。 |

最小示例：

```rust
pub fn text_edit(ui: &mut Ui, email: &mut String) {
    ui.add(TextEdit::singleline(email).hint_text("you@example.com"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `TextEditStyle`

```rust
impl TextEditStyle {
    pub fn builder() -> TextEditStyleBuilder
}

impl TextEditStyleBuilder {
    pub fn variant(mut self, variant: TextEditVariant) -> Self
    pub fn size(mut self, size: TextEditSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> TextEditStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个变体、颜色和尺寸下的输入框；颜色用于聚焦边框。 |
| `variant` | 变体。 |
| `size` | 尺寸；不设置时为 `Md`。 |
| `color` | 主题里的一个色阶，比如 `colors.red`，或 `None` 用默认颜色。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `min_height` | `f32` | 高度；内容加上 `inner_margin` 更高时会变高。 |
| `inner_margin` | `egui::Margin` | 边缘和内容之间的空白；上下两边只在让它高于 `min_height` 时才起作用。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `font` | `egui_component::font::Font` | 文字的字体：`family`（字体名，同 `font::set_default`；`None` 为默认字体）、`size` 和 `weight`。 |
| `palette` | `InputPalette` | 各状态下的背景、文字和边框颜色。 |
| `width` | `Option<f32>` | 固定宽度；`None` 占满可用宽度。 |
| `variant` | `TextEditVariant` | 淡色、描边或下划线。 |
| `password_toggle_style` | `icon_button::IconButtonStyle` | 显示密码按钮的样式。 |
| `max_rows` | `Option<usize>` | 多行输入框开始滚动前最多长到的行数。 |

## 无障碍

- **读屏器读作：** 文本输入框；用 `TextEdit::multiline` 时是多行输入框，也可以是密码输入框。`invalid` 时标记为无效。显示密码的切换是按钮，显示密码时为按下状态。
- **键盘：** Tab 停靠点，显示密码的切换是下一个。Escape 放弃焦点。
- **名称来源：** `aria_label`，或外层 `Field` 的标签。切换按钮取 `password_toggle_aria_label`。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
