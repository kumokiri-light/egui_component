# Navigation

适用于侧边栏和目录的导航项，支持键盘操作。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(220.0);
    ui.spacing_mut().item_spacing.y = 2.0;
    with_state(ui, 0, |ui, current: &mut usize| {
        // The group is a navigation landmark for screen readers.
        Navigation::new("Settings").show(ui, |ui| {
            for (index, label) in ["Profile", "Account", "Notifications", "Billing"].into_iter().enumerate() {
                if ui.add(NavigationItem::new(label).current(*current == index)).clicked() {
                    *current = index;
                }
            }
        });
    });
}
```

## API

### `Navigation`

```rust
impl Navigation {
    pub fn new(aria_label: impl Into<String>) -> Self
    pub fn show<R>(self, ui: &mut Ui, add_contents: impl FnOnce(&mut Ui) -> R) -> InnerResponse<R>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 一个导航区域，带这个给屏幕阅读器的名称。 |
| `show` | 在里面绘制导航项。 |

### `NavigationItem`

```rust
impl NavigationItem {
    pub fn new(label: impl Into<String>) -> Self
    pub fn current(mut self, current: bool) -> Self
    pub fn current_kind(mut self, kind: Current) -> Self
    pub fn style(mut self, style: NavigationItemStyle) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这段文字的导航项。 |
| `current` | 标记为当前页面或位置。 |
| `current_kind` | 屏幕阅读器怎么读出当前项：页面、位置或步骤。 |
| `style` | 外观；默认 `NavigationItemStyle::builder().build(ui)`。 |

最小示例：

```rust
pub fn navigation(ui: &mut Ui, page: &mut usize) {
    Navigation::new("Main").show(ui, |ui| {
        for (index, label) in ["Home", "Settings"].into_iter().enumerate() {
            let item = NavigationItem::new(label).current(*page == index);
            if ui.add(item).clicked() {
                *page = index;
            }
        }
    });
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `NavigationItemStyle`

```rust
impl NavigationItemStyle {
    pub fn builder() -> NavigationItemStyleBuilder
}

impl NavigationItemStyleBuilder {
    pub fn build(self, ui: &Ui) -> NavigationItemStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的外观，没有可选项。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |
| `min_height` | `f32` | 高度；内容加上 `inner_margin` 更高时会变高。 |
| `inner_margin` | `egui::Margin` | 边缘和内容之间的空白；上下两边只在让它高于 `min_height` 时才起作用。 |
| `corner_radius` | `CornerRadius` | 圆角。 |
| `text` | `text::TextStyle` | 文字的样式。 |
| `selected_fill` | `Color32` | 当前项的背景。 |
| `hover_fill` | `Color32` | 指针悬停时其他项的背景。 |
| `selected_hover_fill` | `Color32` | 指针悬停时当前项的背景。 |
| `selected_text_color` | `Color32` | 当前项的文字颜色。 |

## 无障碍

- **读屏器读作：** 每一项是链接，当前项会被标记，类似 `aria-current`。`Navigation` 生成导航区域，类似 `<nav>`。
- **键盘：** 每一项是 Tab 停靠点；Space 或 Enter 打开它。
- **名称来源：** 每一项的文字；`Navigation` 用传给 `new` 的名称给区域命名。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
