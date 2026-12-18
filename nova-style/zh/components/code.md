# Code

可读、可选择的代码，支持按语言进行语法高亮。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    // A `&str` draws read-only code; a `&mut String` would make it editable.
    let mut source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            code::render(ui, &mut source, "rs", code::Style::new(theme), Default::default());
        });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    code: &mut dyn TextBuffer,
    language: &str,
    style: Style,
    options: Options<'_>,
) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `code` | `&mut dyn TextBuffer` | 代码；传 `String` 可编辑，传 `&str` 只显示。 |
| `language` | `&str` | 高亮的语言，例如 `"rust"`。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn code(ui: &mut Ui, theme: &Theme, source: &mut String) {
    // A `String` is edited; pass `&mut "..."` for code that only shows.
    let options = code::Options::default().rows(6);
    code::render(ui, source, "rust", code::Style::new(theme), options);
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `size` | `f32` | 文字大小。 |
| `syntax_theme` | `Option<CodeTheme>` | 高亮配色；`None` 跟随主题的亮色或暗色模式。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `selectable` | `bool` | `true` | 只读代码可以选中和复制。 |
| `rows` | `usize` | `1` | 编辑器至少显示的行数。 |
| `aria_label` | `Option<&'a str>` | `None` | 编辑器给屏幕阅读器读出的名称。 |

## 无障碍

- **读屏器读作：** 多行文本输入；代码不可编辑时为只读。
- **键盘：** Tab 停靠点。编辑时 Tab 插入缩进而不是跳走，Escape 放开焦点。
- **名称来源：** `aria_label`；默认没有名称。


