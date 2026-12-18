# Checkbox

选择一个或多个选项，支持部分选中的半选状态。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, true, |ui, accepted: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Accept terms and conditions");
        checkbox::render(ui, accepted, style, options);
    });
    with_state(ui, false, |ui, notify: &mut bool| {
        let style = checkbox::Style::new_md(theme);
        let options = checkbox::Options::default().label("Email me about updates");
        checkbox::render(ui, notify, style, options);
    });
    let mut off = false;
    let disabled = checkbox::Options::default().label("Disabled").disabled(true);
    checkbox::render(ui, &mut off, checkbox::Style::new_md(theme), disabled);
}
```

## 全选

只选中部分子项时，父项显示半选状态。

```rust
pub fn select_all(ui: &mut egui::Ui, theme: &Theme) {
    with_state(ui, [true, false, true], |ui, items: &mut [bool; 3]| {
        let checked = items.iter().filter(|c| **c).count();
        let mut all = checked == items.len();
        // A dash while only some are checked.
        let options = checkbox::Options::default()
            .label("All files")
            .indeterminate(checked > 0 && !all);
        if checkbox::render(ui, &mut all, checkbox::Style::new_md(theme), options).changed()
        {
            *items = [all; 3];
        }
        ui.indent("files", |ui| {
            for (item, name) in items.iter_mut().zip(["notes.md", "draft.pdf", "photo.png"]) {
                let options = checkbox::Options::default().label(name);
                checkbox::render(ui, item, checkbox::Style::new_md(theme), options);
            }
        });
    });
}
```

## API

```rust
pub fn render(ui: &mut Ui, checked: &mut bool, style: Style, options: Options<'_>) -> Response
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `checked` | `&mut bool` | 值，点击时翻转。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn checkbox(ui: &mut Ui, theme: &Theme, agreed: &mut bool) {
    let options = checkbox::Options::default().label("I agree to the terms");
    checkbox::render(ui, agreed, checkbox::Style::new_md(theme), options);
}
```

## Style

预设：`new` `new_sm` `new_md` `new_lg`。所有字段都是公开的，传入前可以修改预设。 多数预设还有带 `_color` 后缀的版本，例如 `new_sm_color`，用主题里的色阶上色。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `box_size` | `f32` | 方框大小。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `checked_bg` | `Color32` | 选中时方框的颜色。 |
| `border_color` | `Color32` | 未选中时方框的边框。 |
| `check_color` | `Color32` | 勾的颜色。 |
| `label_style` | `text::Style` | 标签文字的样式。 |
| `gap` | `f32` | 方框和标签之间的间距。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `indeterminate` | `bool` | `false` | 为部分选中的分组显示横线；点击后变为选中。 |
| `label` | `Option<&'a str>` | `None` | 方框旁的文字；点击文字也会切换。 |
| `aria_label` | `Option<&'a str>` | `None` | 屏幕阅读器读出的名称，相当于 `aria-label`；不会画出来。 |

## 无障碍

- **读屏器读作：** 复选框，读出是否勾选。
- **键盘：** Tab 停靠点；Space 切换。Enter 不切换，留给表单提交。
- **名称来源：** 它的 `label`，或用 `aria_label` 代替。点击标签也会切换。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
