# Icon Menu Button

紧凑的图标触发器，用于上下文菜单。

```rust
pub fn preview(ui: &mut egui::Ui) {
    // The first icon is the main action; the others are in the menu.
    let icons = [
        IconWithTooltip::new(lucide::TEXT_ALIGN_START, "Align left"),
        IconWithTooltip::new(lucide::TEXT_ALIGN_CENTER, "Align center"),
        IconWithTooltip::new(lucide::TEXT_ALIGN_END, "Align right"),
    ];
    let clicked = IconMenuButton::new(icons).id_salt("align").show(ui).inner;
    if let Some(index) = clicked {
        Toast::new(ToastKind::Info, format!("Picked icon {}", index + 1)).show(ui.ctx());
    }
}
```

## API

### `IconMenuButton`

```rust
impl<'a> IconMenuButton<'a> {
    pub fn new(icons: impl IntoIterator<Item = IconWithTooltip<'a>>) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: IconMenuButtonStyle) -> Self
    pub fn menu_handle_aria_label(mut self, label: impl Into<String>) -> Self
    pub fn close_behavior(mut self, close_behavior: egui::PopupCloseBehavior) -> Self
    pub fn popup_id(ui: &Ui, id_salt: impl egui::AsIdSalt) -> egui::Id
    pub fn show(self, ui: &mut Ui) -> InnerResponse<Option<usize>>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 第一个是主图标，后面是菜单里的图标。 |
| `id_salt` | 给菜单命名，以便用 `popup_id` 找到它。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `menu_handle_aria_label` | 菜单把手给屏幕阅读器读的名称。 |
| `close_behavior` | 弹出层何时关闭；默认点击时关闭。 |
| `popup_id` | 这个 `Ui` 里设置了 `id_salt` 的按钮的菜单 id。 |
| `show` | 绘制它；`inner` 是这一帧点击的图标序号（如果有）。 |

最小示例：

```rust
pub fn icon_menu_button(ui: &mut Ui) {
    let icons = [
        IconWithTooltip::new(lucide::COPY, "Copy"),
        IconWithTooltip::new(lucide::SCISSORS, "Cut"),
    ];
    let clicked = IconMenuButton::new(icons).id_salt("edit").show(ui).inner;
    if let Some(_index) = clicked {
        // Run the action at `_index`.
    }
}
```

### `IconWithTooltip`

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `icon` | `egui::ImageSource<'a>` | 图标。 |
| `tooltip` | `String` | 悬停时显示的文字，也是给屏幕阅读器的名称。 |

```rust
impl<'a> IconWithTooltip<'a> {
    pub fn new(icon: impl Into<egui::ImageSource<'a>>, tooltip: impl Into<String>) -> Self
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 一个图标，以及悬停时显示的文字。 |

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `IconMenuButtonStyle`

```rust
impl IconMenuButtonStyle {
    pub fn builder() -> IconMenuButtonStyleBuilder
}

impl IconMenuButtonStyleBuilder {
    pub fn build(self, ui: &Ui) -> IconMenuButtonStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的外观，没有可选项。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `button` | `icon_button::IconButtonStyle` | 主图标按钮的样式。 |
| `menu` | `MenuStyle` | 菜单的样式。 |
| `tooltip` | `tooltip::TooltipStyle` | 提示的样式。 |
| `item_spacing` | `f32` | 按钮和菜单把手之间的间距。 |
| `menu_handle_width` | `f32` | 打开菜单的把手宽度。 |
| `menu_handle_icon_size` | `f32` | 把手箭头的大小。 |

## 无障碍

- **读屏器读作：** 两个按钮：主操作，以及说明菜单是否打开的菜单把手，类似 `aria-expanded`。
- **键盘：** 每个都是 Tab 停靠点。在把手上按 Space、Enter 或方向键打开菜单。菜单里上下方向键移动并循环，Home 和 End 跳到两端，Tab 关闭菜单，焦点回到把手。
- **名称来源：** 主按钮取第一个图标的提示文字；把手取 `menu_handle_aria_label`。


