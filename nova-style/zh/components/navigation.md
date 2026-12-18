# Navigation

适用于侧边栏和目录的导航项，支持键盘操作。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        navigation::group(ui, "Settings", |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                let style = navigation::Style::new(theme);
                if navigation::render(ui, label, *current == index, style, Default::default()).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

## API

```rust
pub fn group<R>(ui: &mut Ui, label: &str, add_contents: impl FnOnce(&mut Ui) -> R) -> R

pub fn render(ui: &mut Ui, label: &str, current: bool, style: Style, options: Options) -> Response
```

| 函数 | 说明 |
| --- | --- |
| `group` | 把其中绘制的导航项归为一个导航地标。 |
| `render` | 绘制一个导航项。 |

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `label` | `&str` | 导航项的文字。 |
| `current` | `bool` | 是否为当前项。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn navigation(ui: &mut Ui, theme: &Theme, page: &mut usize) {
    for (index, label) in ["Home", "Settings"].into_iter().enumerate() {
        let style = navigation::Style::new(theme);
        if navigation::render(ui, label, *page == index, style, Default::default()).clicked() {
            *page = index;
        }
    }
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `height` | `f32` | 导航项的高度。 |
| `padding` | `f32` | 文字左右的留白。 |
| `radius` | `u8` | 圆角。 |
| `text` | `text::Style` | 文字样式。 |
| `selected_background` | `Color32` | 当前项的背景。 |
| `hover_background` | `Color32` | 指针悬停时其他项的背景。 |
| `selected_hover_background` | `Color32` | 指针悬停时当前项的背景。 |
| `selected_color` | `Color32` | 当前项的文字颜色。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `current_kind` | `Current` | `Current::Page` | 屏幕阅读器如何读出当前项：page、location 或 step。 |

## 无障碍

- **读屏器读作：** 每一项是链接，当前项像 `aria-current` 一样被标记。`group` 生成导航地标，类似 `<nav>`。
- **键盘：** 每一项是 Tab 停靠点；Space 或 Enter 打开。
- **名称来源：** 项的文字；`group` 用参数 `label` 给地标命名。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
