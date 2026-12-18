# Text Edit

灵活的文本输入样式，支持密码输入。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    with_state(ui, String::new(), |ui, email: &mut String| {
        let options = text_edit::Options::default().placeholder("Email");
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
}
```

## 状态

密码输入、无效值和禁用状态。

```rust
pub fn states(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(280.0);
    ui.spacing_mut().item_spacing.y = 12.0;
    with_state(ui, String::from("hunter2"), |ui, password: &mut String| {
        field::render(
            ui,
            "Password",
            |ui| {
                let options = text_edit::Options::default().input_type(text_edit::InputType::Password);
                text_edit::render(ui, password, text_edit::Style::new_outline_md(theme), options)
            },
            field::Style::new(theme).direction(field::FieldDirection::Vertical),
        );
    });
    with_state(ui, String::from("not-an-email"), |ui, email: &mut String| {
        let options = text_edit::Options::default().is_invalid(true);
        text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
    });
    let mut locked = String::from("Disabled");
    let options = text_edit::Options::default().disabled(true);
    text_edit::render(ui, &mut locked, text_edit::Style::new_outline_md(theme), options);
}
```

## API

```rust
pub fn render(
    ui: &mut Ui,
    text: &mut String,
    style: Style,
    options: Options<'_>,
) -> egui::Response

pub fn match_text_edit_palette(
    theme: &Theme,
    color: Option<Color>,
    variant: &TextEditVariant,
) -> InputPalette
```

| 函数 | 说明 |
| --- | --- |
| `render` | 绘制输入框。 |
| `match_text_edit_palette` | 某个变体和色阶对应的颜色。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `text` | `&mut String` | 文字，原地编辑。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn text_edit(ui: &mut Ui, theme: &Theme, email: &mut String) {
    let options = text_edit::Options::default().placeholder("you@example.com");
    text_edit::render(ui, email, text_edit::Style::new_outline_md(theme), options);
}
```

## Style

预设：`new` `new_subtle_xs` `new_subtle_sm` `new_subtle_md` `new_subtle_lg` `new_outline_xs` `new_outline_sm` `new_outline_md` `new_outline_lg` `new_flushed_xs` `new_flushed_sm` `new_flushed_md` `new_flushed_lg`。所有字段都是公开的，传入前可以修改预设。 多数预设还有带 `_color` 后缀的版本，例如 `new_subtle_xs_color`，用主题里的色阶上色。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `padding_x` | `f32` | 内容左右的留白。 |
| `height` | `f32` | 高度。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `text_size` | `f32` | 文字大小。 |
| `palette` | `InputPalette` | 各状态下的背景、文字和边框颜色。 |
| `width` | `Option<f32>` | 固定宽度；`None` 使用可用宽度。 |
| `variant` | `TextEditVariant` | subtle、outline 或 flushed。 |
| `password_toggle_style` | `icon_button::Style` | 显示密码按钮的样式。 |
| `max_rows` | `Option<usize>` | 多行输入框开始滚动前最多长到的行数。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `placeholder` | `&'a str` | `""` | 没有内容时显示的文字。 |
| `input_type` | `InputType` | `InputType::Text` | `Password` 隐藏文字并加上显示按钮。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `read_only` | `bool` | `false` | 可以聚焦、选中和复制，但不能编辑。 |
| `is_invalid` | `bool` | `false` | 画出无效边框，并告诉屏幕阅读器值无效。 |
| `password_toggle_aria_label` | `&'a str` | `"Show password"` | 显示密码按钮给屏幕阅读器读出的名称。 |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |
| `multiline` | `Option<usize>` | `None` | 至少显示的行数；`None` 为单行输入框。 |

## 无障碍

- **读屏器读作：** 文本输入；`multiline` 时是多行输入，也可以是密码输入。`is_invalid` 时标记为无效。显示密码的开关是按钮，密码可见时为按下状态。
- **键盘：** Tab 停靠点，显示密码的开关是下一个停靠点。Escape 放开焦点。
- **名称来源：** `aria_label`，或外层 `field` 的标签。开关取 `password_toggle_aria_label`。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
