# Text

支持主题颜色、字重、下划线与删除线、可点击文字和字体管理的排版。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    text::render(ui, "The quick brown fox", text::Style::new_heading(theme), Default::default());
    text::render(
        ui,
        "Jumps over the lazy dog. Text wraps to the width it is given.",
        text::Style::new(theme),
        Default::default(),
    );
    let muted = text::Style::new(theme).size(theme.text_size.sm).color(theme.colors.gray.l6);
    text::render(ui, "Last updated two days ago", muted, Default::default());
}
```

## 字号

字号来自主题，从 `xs` 到 `xl`。

```rust
pub fn sizes(ui: &mut egui::Ui, theme: &Theme) {
    for (size, weight) in [
        (theme.text_size.xl, FontWeight::Bold),
        (theme.text_size.lg, FontWeight::Medium),
        (theme.text_size.md, FontWeight::Regular),
        (theme.text_size.sm, FontWeight::Regular),
        (theme.text_size.xs, FontWeight::Regular),
    ] {
        let style = text::Style::new(theme).size(size).font_weight(weight);
        text::render(ui, &format!("{size}pt text"), style, Default::default());
    }
}
```

## API

```rust
pub fn render(ui: &mut Ui, text: &str, style: Style, options: Options) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `text` | `&str` | 文字。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn text(ui: &mut Ui, theme: &Theme) {
    text::render(
        ui,
        "Hello",
        text::Style::new(theme),
        text::Options::default(),
    );
}
```

## Style

预设：`new` `new_heading`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `truncate` | `bool` | 保持在一行，超出部分以省略号结尾。 |
| `color` | `Color32` | 文字颜色。 |
| `size` | `f32` | 文字大小。 |
| `font_family` | `String` | 在 `FontManager` 注册的字体族。 |
| `font_weight` | `FontWeight` | 文字字重。 |
| `underline` | `Stroke` | 文字下划线。 |
| `strikethrough` | `Stroke` | 文字删除线。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `selectable` | `bool` | `true` | 可以选中和复制。 |
| `sense` | `Sense` | `Sense::hover()` | 响应的输入；可点击时可以获得焦点。 |

## 无障碍

- **读屏器读作：** 文字，照常读出。
- **键盘：** 不获得焦点。
- **名称来源：** 它自己的文字。


