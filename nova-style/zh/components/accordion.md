# Accordion

使用可独立展开的折叠区域展示补充内容。

```rust
pub fn preview(ui: &mut egui::Ui, theme: &Theme) {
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
            accordion::render(
                ui,
                ui.scope_id().with(index),
                title,
                Some(&mut open),
                |ui| {
                    ui.label(body);
                    // The body has no padding of its own, so leave room above the line.
                    ui.add_space(8.0);
                },
                accordion::Style::new(theme),
                Default::default(),
            );
            if open {
                *open_item = Some(index);
            } else if *open_item == Some(index) {
                *open_item = None;
            }
            separator::render(ui, 1.0);
        }
    });
}
```

## 独立展开

每个区域单独开合，可以同时展开多个。

```rust
pub fn independent(ui: &mut egui::Ui, theme: &Theme) {
    ui.set_width(360.0);
    ui.spacing_mut().item_spacing.y = 0.0;
    // Without `open`, egui remembers each item's state by its ID.
    accordion::render(
        ui,
        ui.scope_id().with("shipping"),
        "Shipping",
        None,
        |ui| {
            ui.label("We ship to most countries within five working days.");
            ui.add_space(8.0);
        },
        accordion::Style::new(theme).show_body_guide(true),
        accordion::Options::default()
            .default_open(true)
            .description("Times and costs"),
    );
    separator::render(ui, 1.0);
    accordion::render(
        ui,
        ui.scope_id().with("returns"),
        "Returns",
        None,
        |ui| {
            ui.label("Not available for this order.");
            ui.add_space(8.0);
        },
        accordion::Style::new(theme),
        accordion::Options::default().disabled(true),
    );
}
```

## API

```rust
pub fn render<R>(
    ui: &mut Ui,
    id: Id,
    title: impl Into<WidgetText>,
    open: Option<&mut bool>,
    body: impl FnOnce(&mut Ui) -> R,
    style: Style,
    options: Options<'_>,
) -> egui::CollapsingResponse<R>
```

`render` 的参数：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `ui` | `&mut Ui` | 绘制所在的 `Ui`。 |
| `id` | `Id` | 在帧之间保存是否展开。 |
| `title` | `impl Into<WidgetText>` | 标题文字。 |
| `open` | `Option<&mut bool>` | 调用方保存的展开状态；`None` 由 accordion 自己保存。 |
| `body` | `impl FnOnce(&mut Ui) -> R` | 展开时绘制内容。 |
| `style` | `Style` | 外观；从预设开始。 |
| `options` | `Options<'_>` | 外观以外的行为；用 `Default::default()` 取默认值。 |

最小示例：

```rust
pub fn accordion(ui: &mut Ui, theme: &Theme, open: &mut bool) {
    accordion::render(
        ui,
        ui.scope_id().with("faq"),
        "Is it accessible?",
        Some(open),
        |ui| ui.label("Yes. Enter or Space toggles it."),
        accordion::Style::new(theme),
        accordion::Options::default(),
    );
}
```

## Style

预设：`new`。所有字段都是公开的，传入前可以修改预设。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `focus_ring` | `FocusRing` | 获得键盘焦点时画的焦点环。 |
| `background` | `Color32` | 标题栏背景。 |
| `hover_background` | `Color32` | 指针悬停时的标题栏背景。 |
| `foreground` | `Color32` | 标题和箭头的颜色。 |
| `stroke` | `Stroke` | 边框。 |
| `corner_radius` | `egui::CornerRadius` | 圆角。 |
| `header_padding_y` | `i8` | 标题上下的留白。 |
| `body_indent` | `i8` | 显示引导线时内容的左缩进。 |
| `show_body_guide` | `bool` | 在展开的内容旁画一条竖线。 |

## Options

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `description` | `Option<&'a str>` | `None` | 标题下的第二行文字。 |
| `default_open` | `bool` | `false` | 没有传 `open` 时是否默认展开。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |

## 无障碍

- **读屏器读作：** 每个标题是一个展开按钮，会告诉读屏器内容是否展开，类似 `aria-expanded`。
- **键盘：** Tab 依次停在每个标题上；Space 或 Enter 展开或收起。
- **名称来源：** 标题文字。

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
