# Accordion

使用可独立展开的折叠区域展示补充内容。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    let items = [
        ("Is it accessible?", "Yes. The header is a button and Enter or Space toggles it."),
        ("Is it styled?", "It comes with quiet defaults that match the other components."),
        ("Is it animated?", "Yes. It opens and closes smoothly."),
    ];
    // One item open at a time: the caller owns which one.
    with_state(ui, Some(0), |ui, open_item: &mut Option<usize>| {
        for (index, (title, body)) in items.into_iter().enumerate() {
            let mut open = *open_item == Some(index);
            Accordion::new(title).open(&mut open).show(ui, |ui| {
                ui.label(body);
                // The body has no padding of its own, so leave room above the line.
                ui.add_space(8.0);
            });
            if open {
                *open_item = Some(index);
            } else if *open_item == Some(index) {
                *open_item = None;
            }
            ui.add(Separator::new());
        }
    });
}
```

## 独立展开

每个区域单独开合，可以同时展开多个。

```rust
pub fn independent(ui: &mut egui::Ui) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    // Without `open`, egui remembers each item's state by its ID.
    let style = AccordionStyle {
        show_body_guide: true,
        ..AccordionStyle::builder().build(ui)
    };
    Accordion::new("Shipping")
        .description("Times and costs")
        .default_open(true)
        .style(style)
        .show(ui, |ui| {
            ui.label("We ship to most countries within five working days.");
            ui.add_space(8.0);
        });
    ui.add(Separator::new());
    ui.add_enabled_ui(false, |ui| {
        Accordion::new("Returns").show(ui, |ui| {
            ui.label("Not available for this order.");
            ui.add_space(8.0);
        });
    });
}
```

## API

### `Accordion`

```rust
impl<'a> Accordion<'a> {
    pub fn new(title: impl Into<WidgetText>) -> Self
    pub fn id_salt(mut self, id_salt: impl egui::AsIdSalt) -> Self
    pub fn style(mut self, style: AccordionStyle) -> Self
    pub fn description(mut self, description: impl Into<String>) -> Self
    pub fn default_open(mut self, default_open: bool) -> Self
    pub fn open(mut self, open: &'a mut bool) -> Self
    pub fn show<R>(self, ui: &mut Ui, body: impl FnOnce(&mut Ui) -> R) -> CollapsingResponse<R>
}
```

| 方法 | 说明 |
| --- | --- |
| `new` | 带这个标题的折叠面板；没设 `id_salt` 时，标题也用来区分它。 |
| `id_salt` | 区分标题相同的折叠面板。 |
| `style` | 外观。`XStyle::builder().build(ui)` 给出主题的外观；传入前可以改任意字段。 |
| `description` | 标题下的第二行文字。 |
| `default_open` | 没有 `open` 时是否默认展开。 |
| `open` | 把展开状态存在你的 `bool` 里，这样一组面板可以只展开一个。不设置时由 egui 保存每个的状态。 |
| `show` | 绘制标题，展开时再绘制内容。 |

最小示例：

```rust
pub fn accordion(ui: &mut Ui, open: &mut bool) {
    Accordion::new("Is it accessible?")
        .open(open)
        .show(ui, |ui| ui.label("Yes. Enter or Space toggles it."));
}
```

## 样式

样式是普通数据。`XStyle::builder()` 接收构成样式的选项，比如变体、尺寸和颜色，每项都有默认值；`build(ui)` 按 `Ui` 当前的浅色或深色模式，从 `egui_component::set_theme` 设置的主题解析出样式。结果的所有字段都是公开的，可以用结构体更新语法改任意字段，`XStyle { width: 200.0, ..XStyle::builder().build(ui) }`，再传给 `.style()`。

### `AccordionStyle`

```rust
impl AccordionStyle {
    pub fn builder() -> AccordionStyleBuilder
}

impl AccordionStyleBuilder {
    pub fn font_family(mut self, font_family: impl Into<std::borrow::Cow<'static, str>>) -> Self
    pub fn build(self, ui: &Ui) -> AccordionStyle
}
```

| 方法 | 说明 |
| --- | --- |
| `builder` | 主题的外观，没有可选项。 |
| `font_family` | 用哪个字体，名字同 `font::set_default`；不设置时用默认字体。 |
| `build` | 按 `Ui` 的浅色或深色模式，从 `set_theme` 设置的主题解析这些选项。 |

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时绘制的焦点环。 |
| `fill` | `Color32` | 标题背景。 |
| `hover_fill` | `Color32` | 指针悬停时的标题背景。 |
| `text_color` | `Color32` | 标题和箭头颜色。 |
| `font` | `egui_component::font::Font` | 文字的字体：`family`（字体名，同 `font::set_default`；`None` 为默认字体）、`size` 和 `weight`。 |
| `stroke` | `Stroke` | 边框。 |
| `corner_radius` | `egui::CornerRadius` | 圆角。 |
| `header_padding_y` | `i8` | 标题上下的留白。 |
| `body_indent` | `i8` | 显示引导线时内容的左缩进。 |
| `show_body_guide` | `bool` | 在展开的内容旁画一条竖线。 |

## 无障碍

- **读屏器读作：** 每个标题是一个展开按钮，会说明内容是否展开，类似 `aria-expanded`。
- **键盘：** Tab 到达每个标题；Space 或 Enter 展开或收起。
- **名称来源：** 标题文字。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
