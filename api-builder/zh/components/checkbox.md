# Checkbox

选择一个或多个选项，支持部分选中的半选状态。

```rust
pub fn preview(ui: &mut egui::Ui) {
    with_state(ui, true, |ui, accepted: &mut bool| {
        ui.add(Checkbox::new(accepted, "Accept terms and conditions"));
    });
    with_state(ui, false, |ui, notify: &mut bool| {
        ui.add(Checkbox::new(notify, "Email me about updates"));
    });
    let mut off = false;
    ui.add_enabled(false, Checkbox::new(&mut off, "Disabled"));
}
```

## 全选

只选中部分子项时，父项显示半选状态。

```rust
pub fn select_all(ui: &mut egui::Ui) {
    with_state(ui, [true, false, true], |ui, items: &mut [bool; 3]| {
        let checked = items.iter().filter(|c| **c).count();
        let mut all = checked == items.len();
        // A dash while only some are checked.
        let some = checked > 0 && !all;
        let parent = Checkbox::new(&mut all, "All files").indeterminate(some);
        if ui.add(parent).changed() {
            *items = [all; 3];
        }
        ui.indent("files", |ui| {
            for (item, name) in items.iter_mut().zip(["notes.md", "draft.pdf", "photo.png"]) {
                ui.add(Checkbox::new(item, name));
            }
        });
    });
}
```

## API

### `Checkbox`

```rust
impl<'a> Checkbox<'a> {
    pub fn new(checked: &'a mut bool, label: impl Into<String>) -> Self
    pub fn without_text(checked: &'a mut bool) -> Self
    pub fn style(mut self, style: CheckboxStyle) -> Self
    pub fn indeterminate(mut self, indeterminate: bool) -> Self
    pub fn aria_label(mut self, label: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 旁边带标签的复选框；点击翻转 `bool`，点标签也一样。 |
| `without_text` | 只有方框，没有标签。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `indeterminate` | 显示一条横线，表示一组里部分勾选；点击会勾选。 |
| `aria_label` | 给屏幕阅读器读的名称，类似 `aria-label`；不会绘制出来。 |

最小示例：

```rust
pub fn checkbox(ui: &mut Ui, agreed: &mut bool) {
    ui.add(Checkbox::new(agreed, "I agree to the terms"));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `CheckboxStyle`

```rust
impl CheckboxStyle {
    pub fn builder() -> CheckboxStyleBuilder
}

impl CheckboxStyleBuilder {
    pub fn size(mut self, size: CheckboxSize) -> Self
    pub fn color(mut self, color: impl Into<Option<Color>>) -> Self
    pub fn build(self, ui: &Ui) -> CheckboxStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题在某个尺寸下的复选框，勾选时填充某个颜色；默认主色。 |
| `size` | 尺寸；不设置时为 `Md`。 |
| `color` | 主题里的一个色阶，比如 `colors.red`，或 `None` 用默认颜色。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `icon_width` | `f32` | 方框大小。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `checked_fill` | `Color32` | 勾选时方框的颜色。 |
| `stroke` | `Stroke` | 未勾选时方框的边框。 |
| `check_color` | `Color32` | 勾号颜色。 |
| `label_style` | `text::TextStyle` | 标签文字的样式。 |
| `icon_spacing` | `f32` | 方框和标签之间的间距。 |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |

## 无障碍

- **读屏器读作：** 复选框，已勾选或未勾选。
- **键盘：** Tab 停靠点；Space 切换。Enter 不切换，留给提交表单。
- **名称来源：** 它的标签，或用 `aria_label` 代替。点击标签也会切换。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
