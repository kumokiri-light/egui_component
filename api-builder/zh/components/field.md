# Field

统一排列标签、控件和校验信息。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    let vertical = FieldStyle {
        direction: FieldDirection::Vertical,
        ..FieldStyle::builder().build(ui)
    };
    with_state(ui, String::new(), |ui, email: &mut String| {
        Field::new("Email").style(vertical).show(ui, |ui| {
            let style = TextEditStyle {
                width: Some(ui.available_width()),
                ..TextEditStyle::builder().build(ui)
            };
            ui.add(TextEdit::singleline(email).style(style).hint_text("you@example.com"))
        });
    });
}
```

## 水平排列

标签放在控件旁边，适合设置列表。

```rust
pub fn horizontal(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    // Clicking a label focuses its control, and toggles a switch.
    with_state(ui, true, |ui, on: &mut bool| {
        Field::new("Notifications").show(ui, |ui| ui.add(Switch::new(on)));
    });
    with_state(ui, String::from("Ada"), |ui, name: &mut String| {
        Field::new("Display name").show(ui, |ui| ui.add(TextEdit::singleline(name)));
    });
}
```

## API

### `Field`

```rust
impl Field {
    pub fn new(label: impl Into<String>) -> Self
    pub fn style(mut self, style: FieldStyle) -> Self
    pub fn show(self, ui: &mut Ui, add_control: impl FnOnce(&mut Ui) -> Response) -> InnerResponse<Response>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这个标签的字段；标签也是控件给屏幕阅读器的名称。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `show` | 绘制标签和控件；闭包返回控件的 `Response`。 |

最小示例：

```rust
pub fn field(ui: &mut Ui, name: &mut String) {
    Field::new("Name").show(ui, |ui| ui.add(TextEdit::singleline(name)));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `FieldStyle`

```rust
impl FieldStyle {
    pub fn builder() -> FieldStyleBuilder
}

impl FieldStyleBuilder {
    pub fn build(self, ui: &Ui) -> FieldStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的字段：控件旁有一列标签。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `direction` | `FieldDirection` | 标签在左边还是上面。 |
| `label_width` | `f32` | 标签在左边时的宽度。 |
| `label_style` | `text::TextStyle` | 标签文字的样式。 |
| `frame` | `Frame` | 填充、边框、边距和阴影。 |

## 无障碍

- **读屏器读作：** 本身没有角色。它把标签和控件关联起来，类似 `<label for>`。
- **键盘：** 标签不是 Tab 停靠点。点击标签会聚焦控件，或切换复选框、开关。
- **名称来源：** 标签文字给里面的控件命名。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
