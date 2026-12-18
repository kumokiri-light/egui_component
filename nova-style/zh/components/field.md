# Field

统一排列标签、控件和校验信息。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(320.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        field::render(
            ui,
            "Email",
            |ui| {
                let style = text_edit::Style::new_outline_md(theme).width(Some(ui.available_width()));
                let options = text_edit::Options::default().placeholder("you@example.com");
                text_edit::render(ui, email, style, options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
}
```

## 水平排列

标签放在控件旁边，适合设置列表。

```rust
pub fn horizontal(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    // Clicking a label focuses its control, and toggles a switch.
    with_state(ui, true, |ui, on: &mut bool| {
        field::render(
            ui,
            "Notifications",
            |ui| switch::render(ui, on, switch::Style::new(theme), Default::default()),
            field::Style::new(theme),
        );
    });
    with_state(ui, String::from("Ada"), |ui, name: &mut String| {
        field::render(
            ui,
            "Display name",
            |ui| text_edit::render(ui, name, text_edit::Style::new_outline_md(theme), Default::default()),
            field::Style::new(theme),
        );
    });
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    label: &str,
    input_content: impl FnOnce(&mut Ui) -> Response,
    style: Style,
) -> InnerResponse<Response>
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `label` | `&str` | 标签；它也是控件给屏幕阅读器读出的名称。 |
| `input_content` | `impl FnOnce(&mut Ui) -> Response` | 绘制控件并返回它的 `Response`。 |
| `style` | `Style` | 外观；从预设开始。 |

最小示例：

```rust
pub fn field(ui: &mut Ui, theme: &Theme, name: &mut String) {
    field::render(
        ui,
        "Name",
        |ui| {
            text_edit::render(
                ui,
                name,
                text_edit::Style::new_outline_md(theme),
                Default::default(),
            )
        },
        field::Style::new(theme),
    );
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `direction` | `FieldDirection` | 标签在左侧还是上方。 |
| `label_width` | `f32` | 左侧标签的宽度。 |
| `label_style` | `text::Style` | 标签文字的样式。 |
| `frame` | `Frame` | 填充、边框、边距和阴影。 |

## 无障碍

- **读屏器读作：** 没有自己的角色。它把标签和控件关联起来，类似 `<label for>`。
- **键盘：** 标签不是 Tab 停靠点。点击标签会聚焦控件，或切换复选框和开关。
- **名称来源：** 标签文字就是里面控件的名称。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
