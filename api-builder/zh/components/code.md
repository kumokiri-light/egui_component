# Code

可读、可选择的代码，支持按语言进行语法高亮。

```rust
pub fn preview(ui: &mut egui::Ui) {
    // A `&str` draws read-only code; a `&mut String` would make it editable.
    let mut source = r#"fn main() {
    let name = "egui";
    println!("Hello, {name}!");
}"#;
    let theme = egui_component::theme::current(ui);
    egui::Frame::new()
        .fill(theme.colors.bg.subtle)
        .stroke(egui::Stroke::new(1.0, theme.colors.gray.l1))
        .corner_radius(theme.corner_radius.lg)
        .inner_margin(16)
        .show(ui, |ui| {
            ui.add(Code::new(&mut source, "rs"));
        });
}
```

## API

### `Code`

```rust
impl<'t> Code<'t> {
    pub fn new(code: &'t mut dyn TextBuffer, language: impl Into<String>) -> Self
    pub fn style(mut self, style: CodeStyle) -> Self
    pub fn selectable(mut self, selectable: bool) -> Self
    pub fn desired_rows(mut self, desired_rows: usize) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 显示某种语言的代码，例如 `"rust"` 或 `"rs"`；`String` 可编辑，`&str` 只显示。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `selectable` | 只显示的代码能否选中复制；默认可以。 |
| `desired_rows` | 编辑器至少显示的行数。 |
| `aria_label` | 编辑器给屏幕阅读器读的名称。 |

最小示例：

```rust
pub fn code(ui: &mut Ui, source: &mut String) {
    // A `String` is edited; pass `&mut "..."` for code that only shows.
    ui.add(Code::new(source, "rust").desired_rows(6));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `CodeStyle`

```rust
impl CodeStyle {
    pub fn builder() -> CodeStyleBuilder
}

impl CodeStyleBuilder {
    pub fn build(self, ui: &Ui) -> CodeStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的代码：正文字号，高亮随浅色或深色模式变化。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `size` | `f32` | 文字大小。 |
| `syntax_theme` | `Option<CodeTheme>` | 高亮颜色；`None` 跟随主题的浅色或深色模式。 |

## 无障碍

- **读屏器读作：** 多行文本输入框，代码不可编辑时为只读。
- **键盘：** Tab 停靠点。编辑时 Tab 用来缩进而不是移走焦点，Escape 放弃焦点。
- **名称来源：** `aria_label`；默认没有。


