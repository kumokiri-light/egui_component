# Text

支持主题颜色、字重、下划线与删除线、可点击文字和字体管理的排版。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    let theme = egui_component::theme::current(ui);
    let heading = TextStyle::builder().variant(TextVariant::Heading).build(ui);
    ui.add(Text::new("The quick brown fox").style(heading));
    ui.add(Text::new("Jumps over the lazy dog. Text wraps to the width it is given."));
    let muted = TextStyle {
        size: theme.text_size.sm,
        color: theme.colors.gray.l6,
        ..TextStyle::builder().build(ui)
    };
    ui.add(Text::new("Last updated two days ago").style(muted));
}
```

## 字号

字号来自主题，从 `xs` 到 `xl`。

```rust
pub fn sizes(ui: &mut egui::Ui) {
    let sizes = egui_component::theme::current(ui).text_size;
    for (size, font_weight) in [
        (sizes.xl, FontWeight::Bold),
        (sizes.lg, FontWeight::Medium),
        (sizes.md, FontWeight::Regular),
        (sizes.sm, FontWeight::Regular),
        (sizes.xs, FontWeight::Regular),
    ] {
        let style = TextStyle {
            size,
            font_weight,
            ..TextStyle::builder().build(ui)
        };
        ui.add(Text::new(format!("{size}pt text")).style(style));
    }
}
```

## API

### `Text`

```rust
impl Text {
    pub fn new(text: impl Into<String>) -> Self
    pub fn style(mut self, style: TextStyle) -> Self
    pub fn selectable(mut self, selectable: bool) -> Self
    pub fn sense(mut self, sense: Sense) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 要显示的文字。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `selectable` | 能否选中复制；默认可以。 |
| `sense` | 响应哪些输入；可点击时能获得焦点。 |

最小示例：

```rust
pub fn text(ui: &mut Ui) {
    ui.add(Text::new("Hello"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `TextStyle`

```rust
impl TextStyle {
    pub fn builder() -> TextStyleBuilder
}

impl TextStyleBuilder {
    pub fn variant(mut self, variant: TextVariant) -> Self
    pub fn font_family(mut self, font_family: impl Into<Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> TextStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 前景色的正文或标题文字。 |
| `variant` | 变体。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `color` | `Color32` | 文字颜色。 |
| `size` | `f32` | 文字大小。 |
| `font_family` | `Option<Cow<'static, str>>` | 字体名，同 `font::set_default`；`None` 为默认字体。 |
| `font_weight` | `FontWeight` | 文字字重。 |
| `underline` | `Stroke` | 文字下划线。 |
| `strikethrough` | `Stroke` | 文字删除线。 |
| `truncate` | `bool` | 保持一行，以省略号结尾。 |

## 无障碍

- **读屏器读作：** 文字，照原样读出。
- **键盘：** 不获得焦点。
- **名称来源：** 它自己的文字。


